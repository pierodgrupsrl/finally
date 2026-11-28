# FinAlly — Postazione di trading con AI

## Specifiche del progetto

## 1. Visione

FinAlly (Finance Ally) è una postazione di trading con AI, di grande impatto visivo, che trasmette dati di mercato in tempo reale, permette agli utenti di fare trading con un portafoglio simulato e integra un assistente di chat basato su LLM in grado di analizzare le posizioni ed eseguire operazioni per conto dell'utente. Ha l'aspetto e la sensazione di un moderno terminale Bloomberg con un copilota AI.

È il progetto finale di un corso di programmazione agentica con l'AI. Viene costruito interamente da Coding Agent, per dimostrare come agenti AI orchestrati possano produrre un'applicazione full-stack di qualità da produzione. Gli agenti interagiscono tramite i file in `planning/`.

## 2. Esperienza utente

### Primo avvio

L'utente esegue un singolo comando Docker (oppure uno degli script di avvio forniti). Il browser si apre su `http://localhost:8000`. Nessun login, nessuna registrazione. L'utente vede subito:

- Una watchlist di 10 ticker predefiniti, con prezzi aggiornati in tempo reale in una griglia
- 10.000 $ di liquidità virtuale
- Un'estetica da terminale di trading scuro e ricco di dati
- Un pannello di chat AI pronto ad aiutare (con la conversazione precedente ripristinata, se esiste)

### Cosa può fare l'utente

- **Guardare i prezzi in streaming**: i prezzi lampeggiano in verde (rialzo) o in rosso (ribasso) con leggere animazioni CSS che sfumano
- **Vedere i mini-grafici sparkline**: l'andamento del prezzo accanto a ogni ticker della watchlist, accumulato nel frontend dallo stream SSE a partire dal caricamento della pagina (le sparkline si riempiono progressivamente)
- **Cliccare su un ticker** per vedere un grafico più grande e dettagliato nell'area principale dei grafici (anch'esso costruito con i dati accumulati dal caricamento della pagina, vedi §10)
- **Comprare e vendere azioni**: solo ordini a mercato, eseguiti istantaneamente al prezzo corrente, senza commissioni e senza finestra di conferma
- **Monitorare il portafoglio**: una heatmap (treemap) che mostra le posizioni dimensionate in base al peso e colorate in base al P&L, più un grafico del P&L che segue il valore totale del portafoglio nel tempo
- **Vedere la tabella delle posizioni**: ticker, quantità, costo medio, prezzo corrente, P&L non realizzato, variazione %
- **Chattare con l'assistente AI**: fare domande sul portafoglio, ottenere analisi e far eseguire all'AI operazioni e modifiche alla watchlist in linguaggio naturale
- **Gestire la watchlist**: aggiungere o rimuovere ticker manualmente o tramite la chat AI
- **Azzerare l'account**: ripristinare 10.000 $ di liquidità, nessuna posizione e la watchlist predefinita (§8, `POST /api/portfolio/reset`)

### Design visivo

- **Tema scuro**: sfondi intorno a `#0d1117` o `#1a1a2e`, bordi grigio tenue, mai nero puro
- **Animazioni di lampeggio dei prezzi**: breve evidenziazione verde/rossa dello sfondo al cambio di prezzo, che sfuma in circa 500 ms tramite transizioni CSS
- **Indicatore dello stato di connessione**: un piccolo pallino colorato (verde = connesso, giallo = riconnessione in corso, rosso = disconnesso) visibile nell'intestazione
- **Layout professionale e denso di dati**: ispirato ai terminali Bloomberg e di trading, ogni pixel deve guadagnarsi il suo posto
- **Pensato per desktop**: l'obiettivo è il desktop, con larghezza ≥1280px. Il tablet è gestito al meglio possibile (il layout non deve rompersi, ma non c'è un design dedicato). Il mobile è fuori dal perimetro.

### Schema dei colori
- Giallo di accento: `#ecad0a`
- Blu primario: `#209dd7`
- Viola secondario: `#753991` (pulsanti di invio)

## 3. Panoramica dell'architettura

### Un solo container, una sola porta

```
┌─────────────────────────────────────────────────┐
│  Container Docker (porta 8000)                  │
│                                                 │
│  FastAPI (Python/uv) — un solo worker uvicorn   │
│  ├── /api/*          Endpoint REST              │
│  ├── /api/stream/*   Streaming SSE              │
│  └── /*              File statici               │
│                      (export Next.js)           │
│                                                 │
│  Database SQLite (su volume)                    │
│  Task in background: simulatore/poller dati,    │
│                      snapshot del portafoglio   │
└─────────────────────────────────────────────────┘
```

- **Frontend**: Next.js con TypeScript, compilato come export statico (`output: 'export'`) e servito da FastAPI come file statici
- **Backend**: FastAPI (Python), gestito come progetto `uv`
- **Database**: SQLite, un unico file in `db/finally.db` (configurabile con `DB_PATH`), montato su volume per la persistenza
- **Dati in tempo reale**: Server-Sent Events (SSE), più semplici dei WebSocket, push unidirezionale server→client, funzionano ovunque
- **Integrazione AI**: LiteLLM → OpenRouter (Cerebras per un'inferenza veloce), con output strutturati per l'esecuzione delle operazioni
- **Dati di mercato**: guidati da variabili d'ambiente, simulatore di default, dati reali tramite l'API Massive se viene fornita una chiave

### Requisito di processo singolo

La cache dei prezzi e tutti i task in background vivono in memoria dentro il processo FastAPI. L'app **deve girare con esattamente un worker uvicorn** (niente `--workers N`, niente gunicorn multi-worker). Con più worker ognuno avrebbe la propria cache e il proprio simulatore, con prezzi incoerenti.

### Perché queste scelte

| Decisione | Motivazione |
|---|---|
| SSE invece di WebSocket | Serve solo il push unidirezionale; più semplice, nessuna complessità bidirezionale, supporto universale nei browser |
| Export statico di Next.js | Un'unica origine, nessun problema di CORS, una porta, un container, deploy semplice |
| SQLite invece di Postgres | Niente autenticazione = niente multiutente = nessun bisogno di un server di database; autosufficiente, zero configurazione |
| Un solo container Docker | Gli studenti eseguono un solo comando; niente docker-compose, nessuna orchestrazione di servizi |
| uv per Python | Gestione dei progetti Python veloce e moderna; lockfile riproducibile; ciò che gli studenti dovrebbero imparare |
| Solo ordini a mercato | Elimina order book, logica degli ordini limite ed esecuzioni parziali, semplificando molto i calcoli del portafoglio |

---

## 4. Struttura delle directory

```
finally/
├── frontend/                 # Progetto Next.js TypeScript (export statico)
├── backend/                  # Progetto uv FastAPI (Python)
│   └── app/
│       ├── market/           # Dati di mercato (completato): simulatore, client Massive, cache, SSE
│       └── db/               # Definizioni dello schema, dati iniziali, logica di inizializzazione lazy
├── planning/                 # Documentazione di progetto per gli agenti
│   ├── PLAN.md               # Questo documento
│   └── ...                   # Altri documenti di riferimento per gli agenti
├── scripts/
│   ├── start.sh              # Avvia il container Docker (macOS/Linux)
│   ├── stop.sh               # Arresta il container Docker (macOS/Linux)
│   ├── start_windows.ps1     # Avvia il container Docker (Windows PowerShell)
│   └── stop_windows.ps1      # Arresta il container Docker (Windows PowerShell)
├── test/                     # Test E2E Playwright (eseguiti dall'host)
├── db/                       # Destinazione del volume (qui risiede il file SQLite in esecuzione)
│   └── .gitkeep              # La directory esiste nel repo; finally.db è in .gitignore
├── Dockerfile                # Build multi-stage (Node → Python)
├── .env                      # Variabili d'ambiente (in .gitignore; si committa .env.example)
└── .gitignore
```

Non c'è un `docker-compose.yml`: gli script di avvio/arresto sono l'unico modo supportato per eseguire il container.

### Confini principali

- **`frontend/`** è un progetto Next.js autonomo. Non sa nulla di Python. Comunica con il backend tramite gli endpoint `/api/*` e gli endpoint SSE `/api/stream/*`. La struttura interna è a discrezione dell'agente Frontend Engineer.
- **`backend/`** è un progetto uv autonomo con il proprio `pyproject.toml`. Gestisce tutta la logica lato server, compresi inizializzazione del database, schema, dati iniziali, route API, streaming SSE, dati di mercato e integrazione con l'LLM. La struttura interna è a discrezione degli agenti Backend/Market Data.
- **`backend/app/db/`** contiene le definizioni SQL dello schema e la logica di popolamento iniziale (dentro il package `app`, coerente con `backend/app/market/`, e per non confonderlo con la cartella `db/` di runtime nella root). Il backend inizializza il database in modo lazy all'avvio, creando le tabelle e inserendo i dati predefiniti se il file SQLite non esiste o è vuoto.
- **`db/`** nella root è il punto di montaggio del volume in esecuzione. Il file SQLite (`db/finally.db`) viene creato qui dal backend e persiste tra i riavvii del container grazie al volume Docker. Non contiene mai codice.
- **`planning/`** contiene la documentazione di progetto, incluso questo piano. Tutti gli agenti fanno riferimento ai file qui presenti come contratto condiviso.
- **`test/`** contiene i test E2E Playwright. Gli unit test stanno rispettivamente dentro `frontend/` e `backend/`, secondo le convenzioni di ciascun framework.
- **`scripts/`** contiene gli script di avvio/arresto che incapsulano i comandi Docker.

---

## 5. Variabili d'ambiente

```bash
# Opzionale: chiave API di OpenRouter, necessaria solo per la chat AI.
# Senza la chiave l'app funziona comunque; /api/chat restituisce 503 (vedi §9).
OPENROUTER_API_KEY=your-openrouter-api-key-here

# Opzionale: chiave API di Massive (Polygon.io) per dati di mercato reali
# Se non impostata, si usa il simulatore di mercato integrato (consigliato per la maggior parte degli utenti)
MASSIVE_API_KEY=

# Opzionale: intervallo di polling di Massive in secondi (default 15, adatto al piano gratuito)
MASSIVE_POLL_INTERVAL_SECONDS=15

# Opzionale: impostare a "true" per risposte LLM simulate e deterministiche (test)
LLM_MOCK=false

# Opzionale: percorso del file SQLite. Default: <root del progetto>/db/finally.db
# Nel container corrisponde a /app/db/finally.db
DB_PATH=
```

### Comportamento

- Se `MASSIVE_API_KEY` è impostata e non vuota → il backend usa l'API REST di Massive per i dati di mercato, con polling ogni `MASSIVE_POLL_INTERVAL_SECONDS`
- Se `MASSIVE_API_KEY` è assente o vuota → il backend usa il simulatore di mercato integrato
- Se `LLM_MOCK=true` → il backend restituisce risposte LLM simulate e deterministiche (§9) e non chiama mai OpenRouter
- Se `OPENROUTER_API_KEY` manca e `LLM_MOCK` non è `true` → tutto funziona tranne la chat, che restituisce `503 llm_unavailable`
- `DB_PATH`: se vuota, il default è `<root del progetto>/db/finally.db`. Un percorso relativo viene risolto rispetto alla root del progetto, **non** rispetto alla directory corrente, così lanciando il backend da `backend/` in sviluppo il database finisce comunque nella cartella `db/` della root.
- Posizione di `.env`: in Docker le variabili vengono passate con `--env-file .env`. Fuori da Docker il backend carica `.env` dalla root del progetto (la cartella che contiene `backend/`) con `python-dotenv`; le variabili d'ambiente reali hanno la precedenza sui valori di `.env`.

---

## 6. Dati di mercato

### Due implementazioni, un'unica interfaccia

Sia il simulatore sia il client Massive implementano la stessa interfaccia astratta (`backend/app/market/interface.py`). Il backend sceglie quale usare in base alla variabile d'ambiente. Tutto il codice a valle (streaming SSE, cache dei prezzi, frontend) è indipendente dalla sorgente.

### Simulatore (predefinito)

- Genera i prezzi con un moto browniano geometrico (GBM), con drift e volatilità configurabili per ticker
- Si aggiorna a intervalli di circa 500 ms
- Movimenti correlati tra ticker (es. i titoli tecnologici si muovono insieme)
- "Eventi" casuali occasionali: movimenti improvvisi del 2-5% su un ticker, per dare spettacolo
- Parte da prezzi iniziali realistici (es. AAPL ~190 $, GOOGL ~175 $, ecc.); i ticker sconosciuti ricevono un prezzo iniziale generato
- Gira come task in background nello stesso processo, senza dipendenze esterne

### API Massive (opzionale)

- Polling dell'API REST (non WebSocket), più semplice e funzionante su tutti i piani
- Interroga l'intero insieme dei ticker seguiti (vedi sotto) con una sola chiamata ogni `MASSIVE_POLL_INTERVAL_SECONDS`
- Piano gratuito (5 chiamate/min): polling ogni 15 secondi (default)
- Piani a pagamento: polling ogni 2-15 secondi a seconda del piano
- Converte la risposta REST nello stesso formato del simulatore
- I simboli che Massive non sa prezzare semplicemente non compaiono mai nella cache (vedi "Prezzi mancanti" più sotto)

### Ticker seguiti

L'insieme dei ticker prezzati dalla sorgente dati è **watchlist ∪ ticker con una posizione aperta**. Conseguenze:

- Se si rimuove dalla watchlist un ticker che si possiede, il suo prezzo continua ad aggiornarsi (sparisce dal pannello watchlist ma resta nella tabella delle posizioni con prezzi in tempo reale).
- Quando una posizione viene venduta del tutto e il ticker non è in watchlist, viene rimosso dalla sorgente.
- Comprare un ticker che non è in watchlist lo aggiunge automaticamente alla watchlist (§8, regole delle operazioni).

### Cache dei prezzi condivisa

- Un unico task in background (simulatore o poller di Massive) scrive in una cache dei prezzi in memoria
- La cache conserva, per ogni ticker: ultimo prezzo, prezzo precedente, timestamp e **prezzo di apertura della sessione** (il primo prezzo visto dal backend per quel ticker dall'avvio del processo)
- Gli stream SSE leggono da questa cache e inviano gli aggiornamenti ai client connessi
- Questa architettura supporta futuri scenari multiutente senza modifiche al livello dati

### "Variazione giornaliera" = variazione di sessione

Il simulatore non ha apertura e chiusura di mercato, quindi la "variazione giornaliera %" è definita come **variazione di sessione**: `(price − session_open_price) / session_open_price × 100`, calcolata dal backend e inviata nel payload SSE come `session_change_percent`. Stessa definizione per simulatore e Massive. Il frontend non la calcola mai.

> Nota di implementazione: `PriceCache`/`PriceUpdate` attualmente non tengono traccia del prezzo di apertura della sessione. Aggiungere un campo `session_open_price` (impostato al primo aggiornamento di un ticker) e `session_change_percent` in `to_dict()`.

### Prezzi mancanti

Un ticker può non avere un prezzo in cache (all'avvio prima del primo tick, oppure per un simbolo che Massive non sa prezzare). Regole:

- La watchlist mostra `—` per prezzo e variazione.
- Le operazioni su un ticker senza prezzo vengono rifiutate con `price_unavailable` (dopo la breve attesa descritta in §8).
- La valorizzazione (`/api/portfolio`, snapshot, contesto per l'LLM) usa il `avg_cost` della posizione come prezzo di ripiego, così il valore totale resta stabile. `/api/portfolio` segnala queste posizioni con `"price_stale": true`.

### Streaming SSE — contratto

- Endpoint: `GET /api/stream/prices`
- Connessione SSE di lunga durata; il client usa l'API nativa `EventSource`; il server invia `retry: 1000` così il browser si riconnette dopo 1 s
- Gli eventi usano il tipo predefinito (senza nome): si ascoltano con `onmessage`
- **Un solo evento aggregato per tick**, con tutti i ticker seguiti, indicizzati per ticker. Viene inviato solo quando la cache è cambiata, controllata ogni ~500 ms
- **Fotografia completa alla connessione**: il primo evento dopo la connessione contiene tutti i ticker in cache, così l'interfaccia si popola subito
- Payload (riga `data:`, JSON):

```json
{
  "AAPL": {
    "ticker": "AAPL",
    "price": 190.52,
    "previous_price": 190.47,
    "timestamp": 1764326400.512,
    "change": 0.05,
    "change_percent": 0.0263,
    "direction": "up",
    "session_change_percent": 0.84
  },
  "GOOGL": { "...": "..." }
}
```

| Campo | Tipo | Significato |
|---|---|---|
| `ticker` | string | Simbolo, maiuscolo |
| `price` | number | Ultimo prezzo |
| `previous_price` | number | Prezzo all'aggiornamento precedente |
| `timestamp` | number | **Secondi epoch Unix (float, UTC)**: l'unica eccezione alla regola ISO 8601 (§7), perché è ciò che lo stream esistente emette e ciò che Lightweight Charts usa direttamente |
| `change` | number | `price − previous_price` |
| `change_percent` | number | Variazione % da un tick all'altro (usata per la direzione del lampeggio) |
| `direction` | `"up"` \| `"down"` \| `"flat"` | Direzione del tick |
| `session_change_percent` | number | Variazione di sessione % mostrata come "variazione giornaliera" (da aggiungere, vedi sopra) |

---

## 7. Database

### SQLite con inizializzazione lazy

All'avvio il backend controlla il database SQLite. Se il file non esiste o mancano delle tabelle, crea lo schema e inserisce i dati predefiniti. Questo significa:

- Nessun passaggio di migrazione separato
- Nessuna configurazione manuale del database
- I volumi Docker nuovi partono automaticamente con un database pulito e popolato

### Convenzioni

- **Timestamp**: tutti i timestamp `TEXT` sono in ISO 8601 UTC con suffisso `Z` (es. `2026-11-28T14:03:12.481Z`). Lo stesso formato si usa in tutte le risposte REST. (Solo il `timestamp` dell'SSE è in secondi epoch, vedi §6.)
- **Denaro**: `cash_balance` viene arrotondato ai centesimi (2 decimali) dopo ogni operazione, per evitare derive dovute ai float.
- **Quantità**: sono supportate le azioni frazionarie, memorizzate arrotondate a 4 decimali.
- **`user_id`**: ogni tabella ha una colonna `user_id` con default `"default"`, fissa per ora (utente singolo) ma che permette in futuro il multiutente. **Eccezione:** `users_profile`, il cui `id` *è* l'id utente; lì non va aggiunta una colonna `user_id` separata.

### Schema

**users_profile**: stato dell'utente (liquidità)
- `id` TEXT PRIMARY KEY (default: `"default"`), è l'id utente
- `cash_balance` REAL (default: `10000.0`)
- `created_at` TEXT (timestamp ISO)

**watchlist**: ticker seguiti dall'utente
- `user_id` TEXT (default: `"default"`)
- `ticker` TEXT
- `added_at` TEXT (timestamp ISO)
- PRIMARY KEY `(user_id, ticker)`

**positions**: posizioni correnti (una riga per ticker per utente)
- `user_id` TEXT (default: `"default"`)
- `ticker` TEXT
- `quantity` REAL (azioni frazionarie supportate)
- `avg_cost` REAL
- `updated_at` TEXT (timestamp ISO)
- PRIMARY KEY `(user_id, ticker)`

Le chiavi primarie composte (senza UUID surrogato) rendono banali gli upsert: `INSERT … ON CONFLICT(user_id, ticker) DO UPDATE …`.

**trades**: storico delle operazioni (log in sola aggiunta)
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `ticker` TEXT
- `side` TEXT (`"buy"` o `"sell"`)
- `quantity` REAL (azioni frazionarie supportate)
- `price` REAL
- `executed_at` TEXT (timestamp ISO)

**portfolio_snapshots**: valore del portafoglio nel tempo (per il grafico del P&L). Registrato ogni 30 secondi da un task in background, e subito dopo ogni operazione eseguita.
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `total_value` REAL
- `recorded_at` TEXT (timestamp ISO)
- Conservazione: il task degli snapshot cancella le righe più vecchie di **7 giorni** (all'avvio e una volta all'ora). `GET /api/portfolio/history` restituisce di default le ultime 24 ore.

**chat_messages**: storico della conversazione con l'LLM
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `role` TEXT (`"user"` o `"assistant"`)
- `content` TEXT (per i messaggi dell'assistente: il testo finale mostrato all'utente, comprese eventuali note di esecuzione aggiunte, vedi §9)
- `actions` TEXT (JSON: esiti delle operazioni e delle modifiche alla watchlist, con la stessa forma di `actions` nella risposta di `/api/chat`; null per i messaggi dell'utente)
- `created_at` TEXT (timestamp ISO)

### Dati iniziali predefiniti

- Un profilo utente: `id="default"`, `cash_balance=10000.0`
- Dieci voci in watchlist: AAPL, GOOGL, MSFT, AMZN, TSLA, NVDA, META, JPM, V, NFLX

---

## 8. Endpoint API

### Panoramica

| Metodo | Percorso | Descrizione |
|--------|----------|-------------|
| GET | `/api/stream/prices` | Stream SSE degli aggiornamenti dei prezzi (contratto in §6) |
| GET | `/api/portfolio` | Posizioni correnti, liquidità, valore totale, P&L non realizzato |
| POST | `/api/portfolio/trade` | Esegue un ordine a mercato: `{ticker, quantity, side}` |
| GET | `/api/portfolio/history` | Snapshot del valore del portafoglio (per il grafico del P&L) |
| POST | `/api/portfolio/reset` | Riporta liquidità, posizioni, operazioni, snapshot, chat e watchlist ai valori predefiniti |
| GET | `/api/watchlist` | Ticker attualmente in watchlist |
| POST | `/api/watchlist` | Aggiunge un ticker: `{ticker}` |
| DELETE | `/api/watchlist/{ticker}` | Rimuove un ticker |
| POST | `/api/chat` | Invia un messaggio e riceve una risposta JSON completa (messaggio + azioni eseguite) |
| GET | `/api/chat/history` | Conversazione salvata, dalla più vecchia |
| GET | `/api/health` | Health check (per Docker/deploy) |

### Regole comuni

**Normalizzazione e validazione dei ticker** (vale per ogni endpoint che accetta un ticker, comprese le azioni dell'LLM):
- Rimozione degli spazi e conversione in maiuscolo.
- Deve rispettare `^[A-Z][A-Z.]{0,9}$` (1–10 caratteri, lettere e punti, es. `BRK.B`). Altrimenti `422 invalid_ticker`.
- L'esistenza reale del simbolo non viene verificata in anticipo: il simulatore prezza qualsiasi cosa, e un simbolo che Massive non sa prezzare semplicemente non ha prezzo (§6, "Prezzi mancanti").

**Formato degli errori**: ogni risposta non 2xx ha questo corpo:

```json
{ "error": "insufficient_cash", "detail": "Need $1,905.20, available $1,200.00" }
```

| Stato | Quando | Codici `error` |
|---|---|---|
| 400 | Violazione di una regola di business | `insufficient_cash`, `insufficient_shares` |
| 404 | Risorsa non trovata | `not_in_watchlist`, `price_unavailable` |
| 422 | Input malformato | `invalid_ticker`, `invalid_quantity`, `invalid_side`, `validation_error` |
| 502 | Chiamata all'LLM fallita (timeout, risposta errata dopo il nuovo tentativo) | `llm_error` |
| 503 | LLM non configurato | `llm_unavailable` |

Gli errori di validazione predefiniti di FastAPI vanno convertiti in questo formato (`validation_error`).

### Portafoglio

**`GET /api/portfolio`** → 200

```json
{
  "cash_balance": 4820.15,
  "positions_value": 5310.40,
  "total_value": 10130.55,
  "unrealized_pnl": 130.55,
  "positions": [
    {
      "ticker": "AAPL",
      "quantity": 10,
      "avg_cost": 190.10,
      "current_price": 191.25,
      "market_value": 1912.50,
      "unrealized_pnl": 11.50,
      "unrealized_pnl_percent": 0.60,
      "price_stale": false
    }
  ]
}
```

- `current_price` ripiega su `avg_cost` quando non c'è un prezzo in cache (`price_stale: true`).
- Il valore totale aggiornato in tempo reale nell'intestazione è **calcolato nel frontend**: posizioni di questo endpoint × ultimi prezzi SSE + liquidità. Il frontend richiede di nuovo `/api/portfolio` dopo ogni operazione (manuale o via chat) e dopo un reset.

**`POST /api/portfolio/trade`**: corpo `{"ticker": "AAPL", "quantity": 10, "side": "buy"}` → 200

```json
{
  "trade": {
    "id": "8f0c…",
    "ticker": "AAPL",
    "side": "buy",
    "quantity": 10,
    "price": 190.52,
    "executed_at": "2026-11-28T14:03:12.481Z"
  },
  "cash_balance": 8094.80
}
```

Regole delle operazioni:
- `side` è `"buy"` o `"sell"`, altrimenti `422 invalid_side`.
- `quantity` deve essere > 0 e viene arrotondata a 4 decimali; se dopo l'arrotondamento vale `0` → `422 invalid_quantity`.
- Prezzo di esecuzione = prezzo corrente in cache. Costi e ricavi arrotondati ai centesimi.
- **Acquisto di un ticker non in watchlist**: il ticker viene aggiunto automaticamente alla watchlist (e quindi alla sorgente dati); il backend attende fino a 2 s il primo prezzo. Se non arriva → `404 price_unavailable` (il ticker resta in watchlist).
- La **vendita** richiede una posizione esistente con azioni sufficienti, altrimenti `400 insufficient_shares`. Se la quantità residua è `< 1e-6`, la riga della posizione viene cancellata.
- Acquisto con liquidità insufficiente → `400 insufficient_cash`.
- `avg_cost` in acquisto = media ponderata; invariato in vendita.
- Ogni operazione riuscita viene aggiunta a `trades` e registra uno snapshot del portafoglio.

**`GET /api/portfolio/history?hours=24`** → 200 (`hours` opzionale, default 24, massimo 168)

```json
{
  "snapshots": [
    { "recorded_at": "2026-11-28T13:00:00.000Z", "total_value": 10000.00 },
    { "recorded_at": "2026-11-28T13:00:30.000Z", "total_value": 10012.40 }
  ]
}
```

**`POST /api/portfolio/reset`** → 200 `{"status": "ok"}`. Cancella posizioni, operazioni, snapshot e messaggi di chat; riporta la liquidità a 10.000; ripristina la watchlist predefinita; risincronizza i ticker seguiti. Sempre attivo: è denaro finto, e i test E2E lo usano per partire da uno stato noto.

### Watchlist

**`GET /api/watchlist`** → 200

```json
{ "tickers": [ { "ticker": "AAPL", "added_at": "2026-11-28T12:00:00.000Z" } ] }
```

I prezzi **non** sono inclusi di proposito: arrivano con la fotografia SSE alla connessione (§6).

**`POST /api/watchlist`**: corpo `{"ticker": "pypl"}` → 200

```json
{ "ticker": "PYPL", "added": true }
```

Idempotente: aggiungere un ticker già presente restituisce 200 con `"added": false`. Il ticker viene aggiunto subito alla sorgente dati.

**`DELETE /api/watchlist/{ticker}`** → 200 `{"ticker": "PYPL", "removed": true}`. Se non è in watchlist → `404 not_in_watchlist`. Se c'è una posizione aperta, il ticker continua a essere prezzato (§6, "Ticker seguiti").

### Chat

**`POST /api/chat`**: corpo `{"message": "Buy 5 NVDA"}` → 200

```json
{
  "message": "Done — bought 5 NVDA at $142.10.",
  "actions": {
    "trades": [
      { "ticker": "NVDA", "side": "buy", "quantity": 5, "status": "executed", "price": 142.10, "error": null }
    ],
    "watchlist_changes": [
      { "ticker": "PYPL", "action": "add", "status": "executed", "error": null }
    ]
  }
}
```

- `status` è `"executed"` o `"failed"`; in caso di fallimento `error` contiene il codice di errore (es. `"insufficient_cash"`) e `price` è null.
- Errori: `503 llm_unavailable`, `502 llm_error` (vedi §9). In entrambi i casi il messaggio dell'utente viene comunque salvato.

**`GET /api/chat/history?limit=50`** → 200 (`limit` opzionale, default 50, massimo 200)

```json
{
  "messages": [
    { "id": "…", "role": "user", "content": "Buy 5 NVDA", "actions": null, "created_at": "…" },
    { "id": "…", "role": "assistant", "content": "Done — …", "actions": { "trades": [], "watchlist_changes": [] }, "created_at": "…" }
  ]
}
```

Il pannello di chat lo carica all'apertura della pagina, così la conversazione sopravvive a un ricaricamento.

### Sistema

**`GET /api/health`** → 200 `{"status": "ok"}`

---

## 9. Integrazione con l'LLM

Quando si scrive codice che chiama un LLM, usare la skill cerebras-inference per usare LiteLLM tramite OpenRouter con il modello `openrouter/openai/gpt-oss-120b` e Cerebras come provider di inferenza. Per interpretare i risultati vanno usati gli Structured Outputs.

C'è una OPENROUTER_API_KEY nel file .env nella root del progetto.

### Come funziona

Quando l'utente invia un messaggio in chat, il backend:

1. Salva il messaggio dell'utente in `chat_messages`
2. Carica il contesto attuale del portafoglio (liquidità, posizioni con P&L, watchlist con prezzi in tempo reale, valore totale, con le stesse regole di valorizzazione di `/api/portfolio`)
3. Carica gli **ultimi 20 messaggi** della conversazione da `chat_messages`
4. Costruisce un prompt con un messaggio di sistema, il contesto del portafoglio, lo storico della conversazione e il nuovo messaggio dell'utente
5. Chiama l'LLM tramite LiteLLM → OpenRouter, richiedendo un output strutturato, usando la skill cerebras-inference (timeout: 30 s)
6. Analizza e valida la risposta JSON strutturata completa
7. Esegue automaticamente le modifiche alla watchlist e le operazioni (ordine indicato sotto)
8. Aggiunge al messaggio una nota deterministica per ogni azione fallita
9. Salva il messaggio finale e gli esiti delle azioni in `chat_messages`
10. Restituisce al frontend la risposta JSON completa (niente streaming token per token: l'inferenza di Cerebras è abbastanza veloce da bastare un indicatore di caricamento)

### Schema dell'output strutturato

All'LLM viene chiesto di rispondere con un JSON conforme a questo schema. Tutti e tre i campi sono **obbligatori**; `trades` e `watchlist_changes` possono essere array vuoti (gli structured output in modalità strict richiedono che ogni campo sia presente, e così il parser resta semplice):

```json
{
  "message": "Your conversational response to the user",
  "trades": [
    {"ticker": "AAPL", "side": "buy", "quantity": 10}
  ],
  "watchlist_changes": [
    {"ticker": "PYPL", "action": "add"}
  ]
}
```

- `message`: il testo di conversazione mostrato all'utente
- `trades`: operazioni da eseguire automaticamente; `side` è `"buy"` o `"sell"`, `quantity` > 0. Ogni operazione passa esattamente per la stessa validazione di `POST /api/portfolio/trade`
- `watchlist_changes`: `action` è `"add"` o `"remove"`; stesse regole degli endpoint della watchlist

### Esecuzione automatica

Le operazioni indicate dall'LLM vengono eseguite automaticamente, senza finestra di conferma. È una scelta di design deliberata:
- È un ambiente simulato con denaro finto, quindi non c'è nessun rischio
- Crea un'esperienza dimostrativa fluida e d'impatto
- Dimostra le capacità dell'AI agentica, tema centrale del corso

**Ordine e atomicità**: le azioni vengono eseguite in modo **indipendente** (sono ammessi successi parziali, nessun rollback), in quest'ordine:
1. Modifiche alla watchlist, nell'ordine indicato
2. Vendite, nell'ordine indicato (così un ribilanciamento libera prima la liquidità)
3. Acquisti, nell'ordine indicato

Ogni esito (eseguito o fallito, con codice di errore) viene registrato in `actions`.

**Note sui fallimenti**: il messaggio viene generato *prima* dell'esecuzione, quindi l'LLM non può sapere se un'operazione è riuscita. Invece di una seconda chiamata all'LLM, il backend aggiunge al messaggio una riga deterministica per ogni azione fallita, ad esempio:

```
⚠ Trade failed: buy 10 AAPL — insufficient_cash
⚠ Watchlist change failed: remove XYZ — not_in_watchlist
```

Il frontend mostra anche ogni azione in linea come conferma (verde se eseguita, rossa se fallita).

### Gestione degli errori

- `OPENROUTER_API_KEY` mancante (e `LLM_MOCK` diverso da true) → `503 llm_unavailable`, con detail "AI chat is not configured. Set OPENROUTER_API_KEY in .env."
- Timeout o errore del provider → `502 llm_error`
- Risposta non conforme allo schema → **un nuovo tentativo**; se fallisce di nuovo → `502 llm_error`
- In tutti i casi di errore nessuna azione viene eseguita; il pannello di chat mostra il testo di `detail` come messaggio di errore. Il resto dell'app non ne risente.

### Indicazioni per il prompt di sistema

L'LLM va presentato come "FinAlly, an AI trading assistant", con l'istruzione di:
- Analizzare composizione del portafoglio, concentrazione del rischio e P&L
- Suggerire operazioni motivandole
- Eseguire operazioni quando l'utente lo chiede o è d'accordo
- Gestire la watchlist in modo proattivo
- Essere conciso e basato sui dati
- Rispondere sempre con un JSON strutturato valido

### Modalità mock dell'LLM

Con `LLM_MOCK=true` il backend restituisce risposte simulate e deterministiche invece di chiamare OpenRouter. Questo permette:
- Test E2E veloci, gratuiti e riproducibili
- Sviluppo senza chiave API
- Pipeline CI/CD

La risposta simulata viene scelta in base alla **prima regola che corrisponde** al messaggio dell'utente in minuscolo; le azioni risultanti passano per la normale esecuzione:

| Il messaggio contiene | `message` | `trades` | `watchlist_changes` |
|---|---|---|---|
| `buy` | `"Mock: buying 1 AAPL."` | `[{"ticker":"AAPL","side":"buy","quantity":1}]` | `[]` |
| `sell` | `"Mock: selling 1 AAPL."` | `[{"ticker":"AAPL","side":"sell","quantity":1}]` | `[]` |
| `watch` | `"Mock: adding PYPL to your watchlist."` | `[]` | `[{"ticker":"PYPL","action":"add"}]` |
| qualsiasi altra cosa | `"Mock: I am FinAlly, your AI trading assistant."` | `[]` | `[]` |

---

## 10. Design del frontend

### Layout

Il frontend è una single-page application con un layout denso, ispirato ai terminali. L'architettura dei componenti e il sistema di layout sono a discrezione del Frontend Engineer, ma l'interfaccia deve includere questi elementi:

- **Pannello watchlist**: griglia/tabella dei ticker seguiti con simbolo, prezzo corrente (che lampeggia in verde/rosso al cambio), variazione giornaliera % (`session_change_percent` dall'SSE) e una sparkline (accumulata dall'SSE dal caricamento della pagina). `—` finché non c'è un prezzo.
- **Area grafico principale**: grafico più grande per il ticker selezionato, con almeno il prezzo nel tempo. Cliccando un ticker nella watchlist lo si seleziona qui. I dati sono lo stesso buffer nel browser usato per le sparkline, accumulato dal caricamento della pagina per ogni ticker (quindi dopo un minuto sulla pagina ogni ticker ha già uno storico). Nessun endpoint di storico prezzi nel backend.
- **Heatmap del portafoglio**: visualizzazione treemap in cui ogni rettangolo è una posizione, dimensionato in base al peso nel portafoglio e colorato in base al P&L (verde = profitto, rosso = perdita)
- **Grafico del P&L**: grafico a linee del valore totale del portafoglio nel tempo, con i dati di `GET /api/portfolio/history`
- **Tabella delle posizioni**: vista tabellare di tutte le posizioni: ticker, quantità, costo medio, prezzo corrente, P&L non realizzato, variazione %
- **Barra di trading**: semplice area di input con campo ticker, campo quantità, pulsante compra e pulsante vendi. Ordini a mercato, esecuzione istantanea. Gli errori vengono mostrati in linea dal campo `detail`.
- **Pannello chat AI**: barra laterale ancorata/comprimibile. Carica `GET /api/chat/history` all'apertura della pagina. Campo di input, storico della conversazione scorrevole, indicatore di caricamento in attesa della risposta dell'LLM. Le operazioni eseguite e le modifiche alla watchlist sono mostrate in linea come conferme (eseguite/fallite).
- **Intestazione**: valore totale del portafoglio (calcolato in tempo reale nel frontend da posizioni × prezzi SSE + liquidità), indicatore dello stato di connessione, liquidità, pulsante di reset

### Note tecniche

- Usare `EventSource` per la connessione SSE a `/api/stream/prices` (contratto in §6). Collegare gli stati di `EventSource` al pallino di stato: `OPEN` → verde, `CONNECTING` → giallo, `CLOSED` → rosso.
- Tenere in memoria un buffer limitato per ticker (es. gli ultimi 1.000 punti) per alimentare sparkline e grafico principale.
- **Grafici**: [Lightweight Charts](https://github.com/tradingview/lightweight-charts) (canvas) per il grafico principale dei prezzi e per il grafico del P&L. Sparkline e treemap sono semplici componenti SVG/CSS (Lightweight Charts non ha la treemap, e una libreria di grafici completa è eccessiva per le sparkline).
- Effetto di lampeggio del prezzo: alla ricezione di un nuovo prezzo, applicare brevemente una classe CSS con una transizione del colore di sfondo, poi rimuoverla
- Tutte le chiamate API vanno alla stessa origine (`/api/*`): nessuna configurazione CORS necessaria
- Tailwind CSS per lo stile, con un tema scuro personalizzato
- Viewport di riferimento: larghezza ≥1280px; tablet al meglio possibile (§2)

---

## 11. Docker e deploy

### Dockerfile multi-stage

```
Stage 1: Node 20 slim
  - Copia frontend/
  - npm install && npm run build (produce l'export statico)

Stage 2: Python 3.12 slim
  - Installa uv
  - Copia backend/
  - uv sync (installa le dipendenze Python dal lockfile)
  - Copia l'output della build del frontend in una directory static/
  - Espone la porta 8000
  - CMD: uvicorn app.main:app --host 0.0.0.0 --port 8000   (un solo worker, vedi §3)
```

FastAPI serve i file statici del frontend e tutte le route API sulla porta 8000:
- Tutti i router API (`/api/*`, `/api/stream/*`) vengono registrati **prima** del mount statico.
- L'export statico viene montato per ultimo su `/` con `StaticFiles(directory="static", html=True)`, così `/` serve `index.html`.
- I percorsi `/api/*` sconosciuti restituiscono un 404 JSON nel formato comune degli errori, mai `index.html`.

### Volume Docker

Il database SQLite persiste tramite un volume Docker con nome:

```bash
docker run -v finally-data:/app/db -p 8000:8000 --env-file .env finally
```

Il volume è montato su `/app/db`, che è la posizione predefinita di `DB_PATH` dentro il container. Il backend scrive lì `finally.db`.

### Script di avvio/arresto

**`scripts/start.sh`** (macOS/Linux):
- Costruisce l'immagine Docker se non esiste già (o se viene passato il flag `--build`)
- Avvia il container con il volume, la mappatura della porta e il file `.env`
- Stampa l'URL per accedere all'app
- Facoltativamente apre il browser

**`scripts/stop.sh`** (macOS/Linux):
- Arresta e rimuove il container in esecuzione
- NON rimuove il volume (i dati persistono)

**`scripts/start_windows.ps1`** / **`scripts/stop_windows.ps1`**: equivalenti PowerShell per Windows.

Tutti gli script devono essere idempotenti, cioè sicuri da eseguire più volte.

### Deploy opzionale in cloud

Il container è pensato per il deploy su AWS App Runner, Render o qualsiasi piattaforma a container. Una configurazione Terraform per App Runner può essere fornita in una directory `deploy/` come obiettivo extra, ma non fa parte della build principale. La piattaforma deve eseguire una sola istanza (§3).

---

## 12. Strategia di test

### Unit test (dentro `frontend/` e `backend/`)

**Backend (pytest)**:
- Dati di mercato: il simulatore genera prezzi validi, la matematica del GBM è corretta, il parsing delle risposte dell'API Massive funziona, entrambe le implementazioni rispettano l'interfaccia astratta, la variazione di sessione % è corretta
- Portafoglio: logica di esecuzione delle operazioni, calcoli del P&L, casi limite (vendere più di quanto si possiede, comprare con liquidità insufficiente, vendere in perdita, vendere fino a ~0, comprare un ticker non in watchlist, ripiego per prezzo mancante)
- LLM: il parsing dell'output strutturato gestisce tutti gli schemi validi, gestione corretta delle risposte malformate (nuovo tentativo poi 502), validazione delle operazioni nel flusso della chat, ordine delle azioni (vendite prima degli acquisti), note sui fallimenti, regole del mock
- Route API: codici di stato corretti, forma delle risposte, formato comune degli errori, normalizzazione dei ticker

**Frontend (React Testing Library o simili)**:
- Rendering dei componenti con dati simulati
- L'animazione di lampeggio del prezzo si attiva correttamente al cambio di prezzo
- Operazioni CRUD sulla watchlist
- Calcoli mostrati nel portafoglio (valore totale in tempo reale dai prezzi SSE)
- Rendering dei messaggi di chat, caricamento dello storico, conferme in linea delle azioni e stato di caricamento

### Test E2E (in `test/`)

**Infrastruttura**: Playwright gira sull'host (`npx playwright test` da `test/`) contro il container dell'app avviato con il normale script di avvio e `LLM_MOCK=true`. Nessun container Playwright dedicato e nessun `docker-compose.test.yml`: le dipendenze del browser restano comunque fuori dall'immagine di produzione.

**Isolamento**: ogni test (o file di test) chiama `POST /api/portfolio/reset` nel setup, così i test non dipendono l'uno dall'altro né da un volume nuovo.

**Scenari principali**:
- Primo avvio: compare la watchlist predefinita, viene mostrato il saldo di 10.000 $, i prezzi sono in streaming
- Aggiungere e rimuovere un ticker dalla watchlist
- Comprare azioni: la liquidità diminuisce, compare la posizione, il portafoglio si aggiorna
- Vendere azioni: la liquidità aumenta, la posizione si aggiorna o scompare
- Visualizzazione del portafoglio: la heatmap viene mostrata con i colori corretti, il grafico del P&L ha dei punti dati
- Chat AI (simulata): messaggio con "buy" → viene mostrata la risposta, compare in linea la conferma dell'operazione su AAPL, compare la posizione; dopo il ricaricamento lo storico viene ripristinato
- Resilienza dell'SSE: disconnettere e verificare la riconnessione

---

## 13. Registro delle decisioni

*La revisione del documento del 2026-11-26 ha sollevato 27 domande/chiarimenti e 8 opportunità di semplificazione. Sono state tutte risolte il 2026-11-28 e integrate nelle sezioni precedenti. Questo registro indica dove si trova ogni decisione.*

| # | Argomento | Decisione | Sezione |
|---|---|---|---|
| 1 | Riferimento della "variazione giornaliera %" | Variazione di sessione rispetto al primo prezzo visto dal backend; inviata come `session_change_percent` | §6 |
| 2 | Quali ticker vengono prezzati | Watchlist ∪ posizioni aperte | §6 |
| 3 | Operare su un ticker non in watchlist | L'acquisto lo aggiunge, attende ≤2 s un prezzo, altrimenti `price_unavailable` | §8 |
| 4 | Validazione dei ticker | Trim + maiuscolo, `^[A-Z][A-Z.]{0,9}$`, aggiunta idempotente | §8 |
| 5 | Messaggio dell'LLM vs. operazioni fallite | Note di fallimento deterministiche aggiunte dal backend | §9 |
| 6 | Più operazioni dall'LLM | Indipendenti; watchlist → vendite → acquisti | §9 |
| 7 | Storico della chat | `GET /api/chat/history`; ultimi 20 messaggi nel prompt | §8, §9 |
| 8 | Reset | `POST /api/portfolio/reset`, sempre attivo; usato dagli E2E | §8, §12 |
| 9 | LLM non disponibile | 503 / 502 con detail leggibile; un nuovo tentativo; chiave opzionale | §5, §9 |
| 10 | Forma delle risposte ed errori | Esempi JSON, formato comune degli errori, codici di stato | §8 |
| 11 | Formato SSE | Documentato il contratto esistente (aggregato, fotografia alla connessione) | §6 |
| 12 | Valore totale in tempo reale | Calcolato nel frontend; nuova richiesta dopo le operazioni | §8, §10 |
| 13 | Valorizzazione con prezzo mancante | Ripiego su `avg_cost`, flag `price_stale` | §6, §8 |
| 14 | Quantità e precisione | > 0, 4 decimali, epsilon `1e-6`, liquidità ai centesimi | §7, §8 |
| 15 | Crescita degli snapshot | Conservazione 7 giorni; storico di default 24 h | §7, §8 |
| 16 | Processo singolo | Esattamente un worker uvicorn | §3, §11 |
| 17 | Percorso del DB in sviluppo vs. container | `DB_PATH` risolto rispetto alla root del progetto; `.env` dalla root | §5 |
| 18 | Posizione del codice dello schema | `backend/app/db/` | §4 |
| 19 | File statici | Prima i router, `StaticFiles(html=True)` per ultimo | §11 |
| 20 | `users_profile.user_id` | Eccezione esplicita: `id` è l'id utente | §7 |
| 21 | Timestamp | ISO 8601 UTC ovunque, tranne i secondi epoch dell'SSE | §6, §7 |
| 22 | Intervallo di polling di Massive | `MASSIVE_POLL_INTERVAL_SECONDS` (default 15) | §5 |
| 23 | Libreria di grafici | Lightweight Charts + sparkline e treemap in SVG/CSS | §10 |
| 24 | Storico del grafico principale | Accettato: dal caricamento della pagina, nessun endpoint backend | §10 |
| 25 | Comportamento del mock LLM | Tabella di regole per parole chiave | §9 |
| 26 | Rigidità dello schema | Tutti i campi obbligatori, array anche vuoti | §9 |
| 27 | Tablet | Obiettivo desktop ≥1280px, tablet al meglio possibile | §2 |
| S1 | UUID surrogati | Chiave primaria composta su `watchlist`, `positions` | §7 |
| S2 | docker-compose vs. script | `docker-compose.yml` eliminato | §4 |
| S3 | Nomi degli script | `start.sh` / `stop.sh` | §4, §11 |
| S4 | Infrastruttura E2E | Playwright sull'host, nessun container di test | §12 |
| S5 | Note sui fallimenti in chat | Deterministiche (come #5) | §9 |
| S6 | Variazione giornaliera | Variazione di sessione (come #1) | §6 |
| S7 | `GET /api/watchlist` snello | Solo ticker; prezzi dall'SSE | §8 |
| S8 | Limite allo storico degli snapshot | Conservazione 7 giorni, finestra di default 24 h | §7 |
