# Revisione di PLAN.md — 2026-11-30

## Sintesi

Il piano è molto migliorato. I contratti API, il formato degli errori, il contratto SSE e le regole di trading sono ora abbastanza precisi da essere implementati. Restano però alcune incoerenze con il codice del market data già scritto: il ritardo di Massive contro l'attesa di 2 s, il `MASSIVE_POLL_INTERVAL_SECONDS` non collegato, `remove()` che azzera lo stato della sessione. C'è anche un errore di fondo nel layout del container, che contraddice la regola su `DB_PATH`. Il punto principale da sistemare è il **layout del container e della "project root"** (punto 1), seguito dalla **concorrenza sui trade** (punto 3).

---

## Bloccanti

**1. §5 / §11: la regola "project root" e il layout Docker non sono coerenti**
- *Problema*: §5 definisce la project root come "parent of `backend/`" e dice che nel container `DB_PATH` diventa `/app/db/finally.db`. Ma §11 dice solo "Copy backend/" e `CMD: uvicorn app.main:app`, che richiede che la directory di lavoro sia la cartella del backend. Se `backend/` viene copiato in `/app`, il package si trova in `/app/app/` e il "parent of backend" è `/`, quindi il DB finirebbe in `/db`, fuori dal volume montato su `/app/db`. Anche il percorso di `StaticFiles(directory="static")` dipende dalla directory di lavoro, che non è indicata. In più `uvicorn` sarà nel PATH solo se si usa `uv run` o il venv viene aggiunto al PATH.
- *Proposta*: fissare il layout in §11: `WORKDIR /app/backend`, backend copiato in `/app/backend`, build statico in `/app/backend/static` e `CMD ["uv","run","--no-sync","uvicorn","app.main:app","--host","0.0.0.0","--port","8000"]` (oppure venv nel PATH). Calcolare la project root come `Path(__file__).resolve().parents[N]` e non dalla directory di lavoro, e risolvere anche il percorso `static` rispetto al file, non alla directory di lavoro.

**2. §8 (acquisto di un ticker non in watchlist, attesa ≤2 s) con Massive: fallisce sempre**
- *Problema*: `MassiveDataSource.add_ticker()` aggiunge il ticker solo alla lista ("will appear on next poll", `massive_client.py`). Il prezzo arriva quindi dopo fino a 15 s. Con Massive, ogni acquisto di un ticker nuovo (manuale o via LLM) restituisce `404 price_unavailable`. Il simulatore invece mette subito il prezzo nella cache, per cui il problema non si vede nei test.
- *Proposta*: scegliere una di queste due strade e scriverla nel piano.
  - (a) `add_ticker` di Massive esegue subito un poll mirato, solo per quel ticker, in background (costa una chiamata e va rispettato il limite di 5/min).
  - (b) Accettare il comportamento e documentarlo: "con Massive, comprare un ticker nuovo richiede di aggiungerlo prima e attendere il poll successivo".

  Va precisato anche se l'attesa di 2 s vale pure per un ticker *già* in watchlist ma senza prezzo (§6, "Missing prices", rimanda a §8, che però descrive l'attesa solo per il caso "not in watchlist").

**3. §8 / §9: nessuna regola sulla concorrenza dei trade**
- *Problema*: la sequenza leggi cash/posizione → verifica → scrivi non è atomica. Ci sono un'attesa fino a 2 s dentro l'acquisto e la chiamata LLM fino a 30 s. Un trade manuale e uno via chat possono quindi intrecciarsi, rendendo il cash negativo o vendendo due volte le stesse azioni. Il piano non dice nemmeno se l'accesso a SQLite è sincrono (endpoint `def` eseguiti nel threadpool, quindi thread veri) o asincrono.
- *Proposta*: aggiungere a §8: "Tutta l'esecuzione dei trade (endpoint, chat e reset) è serializzata da un unico `asyncio.Lock` (o `threading.Lock`), e ogni trade è una transazione SQLite (`BEGIN IMMEDIATE`). L'attesa del prezzo avviene *prima* di prendere il lock." Indicare anche la libreria (`sqlite3` standard con `check_same_thread=False`, oppure `aiosqlite`).

## Importanti

**4. §5 / §6: `MASSIVE_POLL_INTERVAL_SECONDS` non è collegato nel codice**
- *Problema*: `factory.py` crea `MassiveDataSource(api_key=..., price_cache=...)` senza `poll_interval`, quindi la variabile d'ambiente viene ignorata. Il piano segnala come lavoro da fare solo `session_open_price`.
- *Proposta*: aggiungere a §6 una seconda "Implementation note": la factory legge `MASSIVE_POLL_INTERVAL_SECONDS` (float, default 15, minimo ad esempio 2) e lo passa al costruttore. Aggiungere un test in `test_factory.py`.

**5. §6 "Tracked Tickers": manca chi sincronizza l'insieme e come lo fa**
- *Problema*: l'interfaccia (`interface.py`) offre solo `add_ticker` e `remove_ticker`. Il piano chiede che l'insieme sia watchlist ∪ posizioni, aggiornato dopo POST/DELETE sulla watchlist, dopo la vendita totale e dopo il reset ("resyncs"), ma non dice quale componente calcola la differenza. Inoltre `remove_ticker` chiama sempre `cache.remove()`. Ogni rimozione seguita da una nuova aggiunta azzera quindi il prezzo (nel simulatore riparte dal seed price, o da un valore casuale tra 50 e 300 per i ticker sconosciuti) e il `session_open_price`.
- *Proposta*: definire in §6 un'unica funzione backend, ad esempio `sync_tracked_tickers(db, source)`, che calcola `desired = watchlist ∪ positions` e chiama add/remove sulla differenza con `source.get_tickers()`, da invocare dopo ogni mutazione. Documentare che uscire dall'insieme tracciato azzera il prezzo e la sessione (comportamento accettabile, ma va reso esplicito).

**6. §6 SSE: la rimozione di un ticker non genera eventi; ruolo dell'SSE e di `GET /api/watchlist` per il pannello**
- *Problema*: `PriceCache.remove()` non incrementa `_version`, quindi lo stream non segnala la rimozione. Con Massive il primo evento successivo arriva dopo fino a 15 s. Non è nemmeno scritto se l'elenco del pannello watchlist viene da `GET /api/watchlist` o dalle chiavi dell'evento SSE. Se viene dall'SSE, un ticker in portafoglio ma rimosso dalla watchlist comparirebbe nel pannello.
- *Proposta*: scrivere in §10 che "le righe della watchlist provengono solo da `GET /api/watchlist` (ricaricato dopo ogni modifica, inclusa la chat); l'SSE fornisce solo i prezzi; le chiavi assenti da un evento non implicano una rimozione". Facoltativamente, far incrementare `version` anche in `remove()`.

**7. §8 / §10: tabella posizioni e heatmap non hanno prezzi live**
- *Problema*: solo il totale nell'header è calcolato in tempo reale (§8). `/api/portfolio` viene ricaricato soltanto dopo trade e reset, quindi `current_price` e `unrealized_pnl` della tabella e i colori della heatmap restano fermi tra un trade e l'altro, in un'app il cui valore principale sono i dati live.
- *Proposta*: stabilire che il frontend ricalcoli `current_price`, `market_value`, `unrealized_pnl(_percent)` e i pesi della heatmap da posizioni × prezzi SSE, con la stessa regola di fallback su `avg_cost` (va replicata lato frontend e dichiarata). In alternativa, polling di `/api/portfolio` ogni N secondi. Precisare anche come si aggiorna il grafico P&L (ad esempio ricaricare `/history` ogni 30 s e dopo ogni trade).

**8. §9: lo storico nel prompt rischia di duplicare il messaggio utente**
- *Problema*: il passo 1 salva il messaggio utente, il passo 3 carica gli ultimi 20 (che lo includono già) e il passo 4 aggiunge "the user's new message". Il messaggio comparirebbe due volte.
- *Proposta*: "gli ultimi 20 messaggi *precedenti* a quello appena salvato", oppure caricarli prima del passo 1.

**9. §9: va distinto l'errore di schema dal fallimento della singola azione**
- *Problema*: "Response that does not validate against the schema → one retry" si sovrappone a "Each trade goes through exactly the same validation". Un ticker con caratteri non validi, `quantity` ≤ 0 o un `side` sconosciuto generano un retry e poi un 502, oppure un'azione `failed`? Inoltre non tutti i provider supportano `exclusiveMinimum` o `enum` in strict mode.
- *Proposta*: lo schema strict impone solo la struttura e i tipi (string/number, con `side` e `action` come enum se supportati). Tutto il resto (regex del ticker, `quantity > 0`, arrotondamento) è validazione di business, che produce un'azione `failed` con codice `invalid_ticker` / `invalid_quantity` e nessun retry. Precisare anche che un timeout non dà diritto al retry (già implicito) e che la latenza massima è quindi circa 60 s, per il loading indicator.

**10. §12: i test E2E cancellano i dati reali dell'utente e dipendono dal `.env`**
- *Problema*: gli E2E usano "the normal start script" con `LLM_MOCK=true` e chiamano `reset` a ogni test. Questo cancella il portafoglio nel volume `finally-data` dell'utente. Inoltre lo script usa `--env-file .env`: il piano non spiega come forzare `LLM_MOCK=true`, e se `.env` contiene `MASSIVE_API_KEY` gli E2E girano su dati reali, lenti e non deterministici.
- *Proposta*: aggiungere agli script un'opzione (ad esempio `--test` / `-Test`) che usa nome container, volume e porta separati (`finally-test`, `finally-test-data`, 8001) e forza `-e LLM_MOCK=true -e MASSIVE_API_KEY=`. Le variabili passate con `-e` hanno precedenza su `--env-file`.

**11. §12: asserzioni E2E non deterministiche**
- *Problema*: "heatmap renders with correct colors" e "position updates" dipendono dal GBM casuale: subito dopo un acquisto il P&L può essere ±0. Non è nemmeno indicato come simulare "disconnect" nel test di resilienza SSE.
- *Proposta*: verificare la presenza e la coerenza del colore con il segno del P&L mostrato, non un colore fisso. Oppure introdurre `SIMULATOR_SEED` (env, solo per i test). Per la disconnessione: `context.setOffline(true/false)` o `page.route` abort, verificando il passaggio del pallino giallo/rosso → verde.

**12. §4 / repo: `.gitignore` non adatto al frontend e al DB**
- *Problema*: il `.gitignore` attuale è il template Python. Ignora `lib/`, che colpirebbe `frontend/src/lib/`, una cartella molto comune in Next.js. Non ignora `node_modules/`, `.next/`, `out/`, `db/*.db` (il piano dice "finally.db is gitignored", ma oggi c'è solo `db.sqlite3`) né i report di Playwright. Inoltre `db/.gitkeep` e `.env.example`, citati in §4, non esistono ancora.
- *Proposta*: aggiungere a §4 (o come primo task) le regole: `/lib/` ancorato alla root invece di `lib/`, `node_modules/`, `frontend/.next/`, `frontend/out/`, `db/*.db*`, `!db/.gitkeep`, `test/test-results/`, `test/playwright-report/`, e creare `.env.example`.

**13. §8 Error format: codici mancanti per i casi generici**
- *Problema*: "every non-2xx response" deve rispettare il formato, ma non sono definiti i codici per il 404 su path `/api/*` sconosciuto (§11), il 405 e il 500 non gestito.
- *Proposta*: aggiungere alla tabella `404 not_found`, `405 method_not_allowed` e `500 internal_error` (con `detail` generico, senza stack trace).

## Minori

**14. §8: ordine delle validazioni non definito.** Una vendita su un ticker non posseduto e senza prezzo restituisce `insufficient_shares` o `price_unavailable`? *Proposta*: fissare l'ordine `invalid_ticker` → `invalid_side` → `invalid_quantity` → (sell) `insufficient_shares` → `price_unavailable` → (buy) `insufficient_cash`. Questo rende deterministici i test e le note di fallimento della chat.

**15. §8 / §9: l'auto-add alla watchlist durante un acquisto via chat non compare in `actions`.** *Proposta*: dichiarare che non viene riportato in `watchlist_changes` (che contiene solo le azioni chieste dall'LLM) e che il frontend ricarica `GET /api/watchlist` dopo ogni risposta della chat.

**16. §8: la regex `^[A-Z][A-Z.]{0,9}$` accetta `A.`, `A..B`.** *Proposta*: `^[A-Z]{1,6}(\.[A-Z]{1,3})?$`, oppure accettare la cosa in modo esplicito.

**17. §7: l'arrotondamento di `avg_cost` non è specificato** (cash a 2 decimali, quantità a 4). *Proposta*: salvarlo non arrotondato (o a 4 decimali) e arrotondare solo in output.

**18. §7 / §8: l'epsilon `1e-6` è ridondante.** Con le quantità già arrotondate a 4 decimali, la quantità residua è 0 oppure ≥ 0.0001. *Proposta*: "se la quantità residua arrotondata è 0, la riga viene cancellata".

**19. §7: snapshot dopo il reset e all'avvio.** Dopo un reset il grafico P&L resta vuoto fino a 30 s. *Proposta*: registrare uno snapshot subito dopo il reset e al primo avvio.

**20. §8 `GET /api/chat/history`: "oldest first" con `limit` è ambiguo.** *Proposta*: "gli ultimi `limit` messaggi, restituiti in ordine cronologico".

**21. §2 / §10: "% change" nella tabella posizioni è ambiguo** (`unrealized_pnl_percent` o `session_change_percent`?). *Proposta*: indicare `unrealized_pnl_percent`.

**22. §6 / §10: timestamp e Lightweight Charts.** Lightweight Charts richiede tempi strettamente crescenti per serie. Con Massive, `last_trade.timestamp` può restare uguale tra due poll (nessun nuovo trade), e il P&L usa stringhe ISO. *Proposta*: nel buffer, ignorare i punti con timestamp ≤ all'ultimo, e convertire gli ISO in epoch seconds per il grafico P&L.

**23. §5 / §11: sviluppo locale del frontend non descritto.** Con `next dev` sulla porta 3000 e FastAPI sulla 8000 servono CORS o un proxy, e il piano dice "no CORS". *Proposta*: specificare `rewrites` verso `localhost:8000` attive solo in dev, oppure CORS abilitato solo con una variabile d'ambiente di sviluppo.

**24. Codice: `stream.py` usa un `router` a livello di modulo.** `create_stream_router()` lo decora a ogni chiamata, quindi più chiamate (ad esempio una app di test per ciascun test) registrano la rotta due volte. *Proposta*: creare l'`APIRouter` dentro la factory. È una piccola correzione da segnalare all'agente backend.

**25. §5: dipendenze mancanti in `pyproject.toml`.** Mancano `python-dotenv` e `litellm`. *Proposta*: elencare in §3 o §5 le dipendenze da aggiungere, così l'agente non deve dedurle.

**26. §11: manca `HEALTHCHECK` nel Dockerfile**, nonostante `/api/health` esista "for Docker". *Proposta*: aggiungerlo (ad esempio con `python -c "urllib.request.urlopen(...)"`, perché l'immagine slim non ha curl).

## Semplificazioni

**S1. Togliere l'attesa di 2 s nel caso del simulatore.** Il simulatore inserisce già il prezzo nella cache dentro `add_ticker()`. L'attesa serve solo a Massive (vedi il punto 2). Si può implementare come semplice polling della cache con timeout, comune a entrambe le sorgenti, senza logiche specifiche.

**S2. Mock LLM: aggiungere una regola per testare i fallimenti senza nuova logica.** Ad esempio `fail` → sell 1000000 AAPL, che produce `insufficient_shares`. Copre le note di fallimento e le conferme rosse negli E2E a costo zero. Si noti che anche oggi `sell` su un portafoglio vuoto fallisce: va reso esplicito come caso di test voluto.

**S3. Valore totale nell'header.** Se si adotta il punto 7 (ricalcolo lato frontend di tutte le posizioni), header, tabella e heatmap condividono un unico selettore derivato, quindi la regola diventa una sola.

**S4. Retention degli snapshot.** Invece di un task orario separato, la pulizia oltre i 7 giorni può avvenire nello stesso loop dello snapshot da 30 s (una `DELETE` ogni 120 iterazioni), così c'è un task in background in meno.

---

## Domande aperte
- Con Massive, è accettabile che l'acquisto di ticker nuovi richieda un'aggiunta preventiva alla watchlist (punto 2)?
- Accesso al DB: sincrono nel threadpool o `aiosqlite` (punto 3)?
- La tabella posizioni deve aggiornarsi in tempo reale o solo dopo i trade (punto 7)?
- Gli E2E devono poter girare sulla stessa macchina dell'utente senza toccarne i dati (punto 10)?
