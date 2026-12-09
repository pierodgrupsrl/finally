# Market Data Backend — Design di dettaglio (v2)

Documento di progettazione **pronto per l'implementazione** del sottosistema market data di FinAlly:
API unificata, price cache, simulatore GBM, client Massive (ex Polygon.io), streaming SSE e
integrazione con il resto del backend (watchlist, posizioni, trade, reset).

- Tutto il codice vive in `backend/app/market/` (Python 3.12, FastAPI, `uv`).
- Il testo è in italiano; codice, commenti e docstring restano in inglese, coerenti con il codebase.
- Fonte di verità per i requisiti: `planning/PLAN.md` (§3, §5, §6, §8, §11, §12).
- Sostituisce `planning/archive/MARKET_DATA_DESIGN.md` (v1), che descrive il codice com'è oggi ma
  **non** copre le decisioni prese il 2026-11-28 (session change, ticker tracciati, `price_unavailable`,
  `MASSIVE_POLL_INTERVAL_SECONDS`, ecc.).

---

## Indice

0. [Stato attuale e delta da implementare](#0-stato-attuale-e-delta-da-implementare)
1. [Architettura e flusso dei dati](#1-architettura-e-flusso-dei-dati)
2. [Struttura dei file](#2-struttura-dei-file)
3. [Modello dati — `models.py`](#3-modello-dati--modelspy)
4. [Price cache — `cache.py`](#4-price-cache--cachepy)
5. [Normalizzazione ticker — `tickers.py`](#5-normalizzazione-ticker--tickerspy)
6. [API unificata — `interface.py`](#6-api-unificata--interfacepy)
7. [Seed prices e parametri — `seed_prices.py`](#7-seed-prices-e-parametri--seed_pricespy)
8. [Simulatore GBM — `simulator.py`](#8-simulatore-gbm--simulatorpy)
9. [Client Massive — `massive_client.py`](#9-client-massive--massive_clientpy)
10. [Factory — `factory.py`](#10-factory--factorypy)
11. [Streaming SSE — `stream.py`](#11-streaming-sse--streampy)
12. [Facciata per il resto del backend — `service.py`](#12-facciata-per-il-resto-del-backend--servicepy)
13. [Integrazione nel ciclo di vita FastAPI](#13-integrazione-nel-ciclo-di-vita-fastapi)
14. [Come lo usano gli altri moduli (trade, portfolio, watchlist, LLM)](#14-come-lo-usano-gli-altri-moduli)
15. [Casi limite e gestione errori](#15-casi-limite-e-gestione-errori)
16. [Strategia di test](#16-strategia-di-test)
17. [Riepilogo configurazione](#17-riepilogo-configurazione)
18. [Checklist di implementazione](#18-checklist-di-implementazione)

---

## 0. Stato attuale e delta da implementare

Il sottosistema esiste già (8 moduli, 73 test verdi). Questo design ne descrive la forma **finale**,
cioè il codice attuale più le modifiche richieste da `PLAN.md`. Ogni sezione segnala con
**[NUOVO]** o **[MODIFICA]** cosa cambia rispetto al codice di oggi.

| # | Delta | Motivo (PLAN.md) | File |
|---|---|---|---|
| D1 | `session_open_price` nella cache e `session_change_percent` nel payload SSE | §6 "Daily change = Session change" | `models.py`, `cache.py` |
| D2 | **Bug**: `snap.last_trade.timestamp` non esiste nel pacchetto `massive` (il campo è `sip_timestamp`, in **nanosecondi**). Oggi ogni snapshot reale viene scartato con `AttributeError`. I test passano solo perché usano `MagicMock` | §6 Massive | `massive_client.py` |
| D3 | Prezzo Massive con catena di fallback (`last_trade` → `min` → `day` → `prev_day`) | §6 "Missing prices" | `massive_client.py` |
| D4 | `MASSIVE_POLL_INTERVAL_SECONDS` letto dalla factory | §5 | `factory.py` |
| D5 | Ticker tracciati = watchlist ∪ posizioni aperte; `sync_tickers()` sull'interfaccia + facciata `MarketDataService` | §6 "Tracked tickers" | `interface.py`, `service.py` |
| D6 | `wait_for_price(ticker, timeout=2.0)` per i buy di ticker nuovi → `price_unavailable` | §8 trade rules | `cache.py` |
| D7 | Poll anticipato (rate-limited) quando Massive riceve un ticker nuovo | §8 (attesa ≤2 s) | `massive_client.py` |
| D8 | Validazione ticker condivisa `^[A-Z][A-Z.]{0,9}$` | §8 Common rules | `tickers.py` |
| D9 | `remove()` incrementa la `version` (la UI riceve subito lo snapshot senza il ticker) | §6 SSE | `cache.py` |
| D10 | Router SSE creato dentro la factory (niente router a livello di modulo — review 3.6) + heartbeat | §6 SSE | `stream.py` |
| D11 | `version` letta sotto lock; `timestamp=0` non più trattato come "assente"; update no-op ignorati | robustezza | `cache.py` |
| D12 | Il simulatore riprende dall'ultimo prezzo se un ticker viene rimosso e ri-aggiunto (niente salti) | §6 session change | `simulator.py` |
| D13 | Il `GBMSimulator` esiste da subito nel `SimulatorDataSource` (oggi `add_ticker()` prima di `start()` è un no-op silenzioso) | robustezza | `simulator.py` |
| D14 | RNG iniettabile (`seed`) per test deterministici | §12 | `simulator.py` |

---

## 1. Architettura e flusso dei dati

```
                          ┌──────────────────────────────┐
  MASSIVE_API_KEY? ──────▶│ create_market_data_source()  │  (factory.py)
                          └──────────────┬───────────────┘
                                         │ restituisce UNA delle due
                   ┌─────────────────────┴─────────────────────┐
                   ▼                                           ▼
       SimulatorDataSource                          MassiveDataSource
       (GBM, tick ogni 500 ms)                      (REST poll ogni N s)
                   │      implementano MarketDataSource (ABC)  │
                   └─────────────────────┬─────────────────────┘
                                         │ cache.update(ticker, price, ts)
                                         ▼
                              ┌─────────────────────┐
                              │     PriceCache      │  thread-safe, in memoria
                              │ price, prev, ts,    │  version counter
                              │ session_open_price  │
                              └──────────┬──────────┘
            ┌────────────────────────────┼─────────────────────────────┐
            ▼                            ▼                             ▼
  GET /api/stream/prices       trade / portfolio / snapshot       contesto LLM
  (SSE, poll 500 ms)           (get / wait_for_price)             (get_all)

  Watchlist / posizioni (SQLite) ──▶ MarketDataService.sync(watchlist ∪ posizioni)
                                      └─▶ source.add_ticker / remove_ticker
```

Principi:

1. **Strategy pattern**: un'unica interfaccia, due implementazioni; il codice a valle non sa quale è attiva.
2. **Push nella cache**: le sorgenti scrivono nella `PriceCache` con il proprio ritmo; i consumatori leggono
   solo dalla cache. Nessuno chiede prezzi direttamente alla sorgente.
3. **Un solo processo** (PLAN §3): cache e task in background vivono nel processo uvicorn; **un solo worker**.
4. **Il set di ticker tracciati** è deciso dal DB (watchlist ∪ posizioni) e imposto alla sorgente tramite
   `MarketDataService.sync()`. La sorgente non legge mai il DB.

---

## 2. Struttura dei file

```
backend/app/market/
├── __init__.py          # re-export dell'API pubblica
├── models.py            # PriceUpdate (dataclass immutabile)            [MODIFICA D1]
├── cache.py             # PriceCache                                    [MODIFICA D1, D6, D9, D11]
├── tickers.py           # normalize_ticker, InvalidTickerError          [NUOVO D8]
├── interface.py         # MarketDataSource (ABC) + sync_tickers()       [MODIFICA D5]
├── seed_prices.py       # SEED_PRICES, TICKER_PARAMS, correlazioni      (invariato)
├── simulator.py         # GBMSimulator + SimulatorDataSource            [MODIFICA D12-D14]
├── massive_client.py    # MassiveDataSource, parse_snapshot, CallBudget [MODIFICA D2, D3, D7]
├── factory.py           # create_market_data_source()                   [MODIFICA D4]
├── stream.py            # create_stream_router()                        [MODIFICA D10]
└── service.py           # MarketDataService (facciata + lock di sync)   [NUOVO D5]
```

Regola d'import per il resto del backend: **solo** `from app.market import ...`, mai dai sottomoduli.

---

## 3. Modello dati — `models.py`

`PriceUpdate` è l'unica struttura che esce dal layer market data. È immutabile, quindi condivisibile tra
task async e thread senza copie. I campi derivati sono `@property` e non possono mai essere incoerenti.

```python
"""Data models for market data."""

from __future__ import annotations

import time
from dataclasses import dataclass, field
from typing import Literal

Direction = Literal["up", "down", "flat"]


@dataclass(frozen=True, slots=True)
class PriceUpdate:
    """Immutable snapshot of a single ticker's price at a point in time."""

    ticker: str
    price: float
    previous_price: float
    timestamp: float = field(default_factory=time.time)  # Unix epoch seconds (UTC, float)
    session_open_price: float | None = None  # first price seen since process start

    def __post_init__(self) -> None:
        # Backwards compatible: if no session open is given, the update opens its own session.
        if self.session_open_price is None:
            object.__setattr__(self, "session_open_price", self.price)

    @property
    def change(self) -> float:
        """Absolute tick-to-tick change."""
        return round(self.price - self.previous_price, 4)

    @property
    def change_percent(self) -> float:
        """Tick-to-tick % change (drives the green/red flash)."""
        if self.previous_price == 0:
            return 0.0
        return round((self.price - self.previous_price) / self.previous_price * 100, 4)

    @property
    def direction(self) -> Direction:
        if self.price > self.previous_price:
            return "up"
        if self.price < self.previous_price:
            return "down"
        return "flat"

    @property
    def session_change_percent(self) -> float:
        """'Daily change' = change vs the first price seen this session (PLAN §6)."""
        open_price = self.session_open_price or 0.0
        if open_price == 0:
            return 0.0
        return round((self.price - open_price) / open_price * 100, 4)

    def to_dict(self) -> dict:
        """Serialize for SSE. Keys match the PLAN §6 contract exactly."""
        return {
            "ticker": self.ticker,
            "price": self.price,
            "previous_price": self.previous_price,
            "timestamp": self.timestamp,
            "change": self.change,
            "change_percent": self.change_percent,
            "direction": self.direction,
            "session_change_percent": self.session_change_percent,
        }
```

Note:

- `session_open_price` è un campo con default, quindi `PriceUpdate("AAPL", 190.0, 189.5, ts)` (usato nei test
  esistenti) continua a funzionare.
- `session_open_price` **non** è nel payload SSE: il contratto §6 espone solo `session_change_percent`,
  calcolato dal backend. Il frontend non lo ricalcola mai.

Esempio:

```python
>>> u = PriceUpdate("AAPL", price=191.60, previous_price=191.55, timestamp=1764326400.5,
...                 session_open_price=190.00)
>>> u.to_dict()
{'ticker': 'AAPL', 'price': 191.6, 'previous_price': 191.55, 'timestamp': 1764326400.5,
 'change': 0.05, 'change_percent': 0.0261, 'direction': 'up', 'session_change_percent': 0.8421}
```

---

## 4. Price cache — `cache.py`

Hub centrale: le sorgenti scrivono, SSE / portfolio / trade / LLM leggono. Usa `threading.Lock` (non
`asyncio.Lock`) perché il client Massive gira in `asyncio.to_thread()`, cioè in un thread OS vero.

Responsabilità aggiunte rispetto a oggi:

| Responsabilità | Dettaglio |
|---|---|
| Session open (D1) | `_session_open[ticker]` si imposta al **primo** update e **sopravvive** a `remove()`: la definizione è "primo prezzo visto dal processo" (PLAN §6). Si azzera solo al riavvio. |
| Update no-op (D11) | Se prezzo e timestamp sono identici all'ultimo, non crea un nuovo update e non incrementa `version`. Evita eventi SSE inutili quando Massive ripolla a mercato chiuso. |
| Timestamp monotono | Per ticker, il timestamp non torna mai indietro (`max(ts, prev.ts)`): Lightweight Charts richiede tempi non decrescenti. |
| Remove visibile (D9) | `remove()` incrementa `version`, così lo stream SSE invia subito uno snapshot senza il ticker. |
| Attesa prezzo (D6) | `wait_for_price()` async con timeout (default 2 s) per i buy di ticker non ancora prezzati. |
| Validazione input | Prezzi non finiti o ≤ 0 sono rifiutati (`ValueError`) — protegge da snapshot Massive sporchi. |

```python
"""Thread-safe in-memory price cache."""

from __future__ import annotations

import asyncio
import math
import time
from threading import Lock

from .models import PriceUpdate


class PriceCache:
    """Thread-safe in-memory cache of the latest price for each ticker.

    Writers: exactly one MarketDataSource (simulator or Massive poller).
    Readers: SSE stream, portfolio valuation, trade execution, LLM context.
    """

    def __init__(self) -> None:
        self._prices: dict[str, PriceUpdate] = {}
        self._session_open: dict[str, float] = {}  # survives remove(); reset only on restart
        self._lock = Lock()
        self._version = 0  # bumped on every visible change (update or remove)

    # --- writes ---------------------------------------------------------------

    def update(self, ticker: str, price: float, timestamp: float | None = None) -> PriceUpdate:
        """Record a new price. Returns the current PriceUpdate for the ticker.

        - First update of a ticker: previous_price == price, direction 'flat',
          and the price becomes the session open price.
        - A repeat of the exact same (price, timestamp) is a no-op: the existing
          update is returned and `version` is not bumped.
        """
        if price is None or not math.isfinite(price) or price <= 0:
            raise ValueError(f"invalid price for {ticker}: {price!r}")

        price = round(float(price), 2)
        with self._lock:
            ts = time.time() if timestamp is None else float(timestamp)
            prev = self._prices.get(ticker)
            if prev is not None:
                ts = max(ts, prev.timestamp)  # never go back in time per ticker
                if prev.price == price and prev.timestamp == ts:
                    return prev  # nothing new (e.g. Massive re-poll, market closed)

            session_open = self._session_open.setdefault(ticker, price)
            update = PriceUpdate(
                ticker=ticker,
                price=price,
                previous_price=prev.price if prev else price,
                timestamp=ts,
                session_open_price=session_open,
            )
            self._prices[ticker] = update
            self._version += 1
            return update

    def remove(self, ticker: str) -> None:
        """Stop exposing a ticker. Its session open price is kept (PLAN §6)."""
        with self._lock:
            if self._prices.pop(ticker, None) is not None:
                self._version += 1

    # --- reads ----------------------------------------------------------------

    def get(self, ticker: str) -> PriceUpdate | None:
        with self._lock:
            return self._prices.get(ticker)

    def get_price(self, ticker: str) -> float | None:
        update = self.get(ticker)
        return update.price if update else None

    def get_all(self) -> dict[str, PriceUpdate]:
        """Shallow copy of all current prices (safe to iterate without the lock)."""
        with self._lock:
            return dict(self._prices)

    def snapshot(self) -> tuple[int, dict[str, PriceUpdate]]:
        """Atomically read (version, prices) — used by the SSE stream."""
        with self._lock:
            return self._version, dict(self._prices)

    @property
    def version(self) -> int:
        with self._lock:
            return self._version

    async def wait_for_price(
        self, ticker: str, timeout: float = 2.0, poll_interval: float = 0.05
    ) -> PriceUpdate | None:
        """Wait up to `timeout` seconds for a first price. None if it never arrives.

        Polling (50 ms) instead of an asyncio.Event keeps the cache free of any
        event-loop affinity: writers may live in other threads.
        """
        loop = asyncio.get_running_loop()
        deadline = loop.time() + timeout
        while True:
            update = self.get(ticker)
            if update is not None:
                return update
            remaining = deadline - loop.time()
            if remaining <= 0:
                return None
            await asyncio.sleep(min(poll_interval, remaining))

    def __len__(self) -> int:
        with self._lock:
            return len(self._prices)

    def __contains__(self, ticker: str) -> bool:
        with self._lock:
            return ticker in self._prices
```

Esempio di sessione:

```python
cache = PriceCache()
cache.update("AAPL", 190.00, timestamp=1.0)   # open = 190.00, direction flat, session 0.0 %
cache.update("AAPL", 191.90, timestamp=2.0)   # direction up, session_change_percent = 1.0
cache.remove("AAPL")                          # version +1, 'AAPL' sparisce dallo stream
cache.update("AAPL", 188.10, timestamp=3.0)   # open resta 190.00 → session_change_percent = -1.0
cache.update("AAPL", 188.10, timestamp=3.0)   # no-op: stessa (price, ts), version invariata
```

---

## 5. Normalizzazione ticker — `tickers.py`

[NUOVO D8] Le regole del §8 valgono per ogni endpoint e per le azioni dell'LLM. Le mettiamo in un unico
helper nel layer market, così API e chat usano esattamente lo stesso codice. Le sorgenti assumono di
ricevere ticker **già normalizzati**.

```python
"""Ticker normalization and validation shared by API routes and LLM actions."""

from __future__ import annotations

import re

TICKER_RE = re.compile(r"^[A-Z][A-Z.]{0,9}$")


class InvalidTickerError(ValueError):
    """Raised for tickers that do not match ^[A-Z][A-Z.]{0,9}$ (→ 422 invalid_ticker)."""


def normalize_ticker(raw: object) -> str:
    """Trim + uppercase + validate. Returns the canonical ticker."""
    if not isinstance(raw, str):
        raise InvalidTickerError(f"ticker must be a string, got {type(raw).__name__}")
    ticker = raw.strip().upper()
    if not TICKER_RE.fullmatch(ticker):
        raise InvalidTickerError(f"invalid ticker: {raw!r}")
    return ticker
```

| Input | Output |
|---|---|
| `" pypl "` | `"PYPL"` |
| `"brk.b"` | `"BRK.B"` |
| `"1ABC"`, `""`, `"TOOLONGTICKER"`, `"AA-PL"` | `InvalidTickerError` → `422 invalid_ticker` |

L'esistenza del simbolo **non** è verificata: il simulatore prezza qualunque ticker valido, e un simbolo
che Massive non conosce semplicemente non comparirà mai in cache (§6 "Missing prices").

---

## 6. API unificata — `interface.py`

L'interfaccia resta minimale (5 metodi astratti) e guadagna un metodo **concreto** `sync_tickers()`
[MODIFICA D5], scritto una volta sola in termini di `add_ticker` / `remove_ticker`, così le due
implementazioni lo ereditano gratis.

```python
"""Abstract interface for market data sources."""

from __future__ import annotations

from abc import ABC, abstractmethod
from collections.abc import Iterable
from dataclasses import dataclass, field


@dataclass(frozen=True)
class SyncResult:
    added: list[str] = field(default_factory=list)
    removed: list[str] = field(default_factory=list)


class MarketDataSource(ABC):
    """Contract for market data providers.

    Implementations push prices into a shared PriceCache on their own schedule.
    Downstream code never asks the source for prices: it reads the cache.

    Lifecycle:
        source = create_market_data_source(cache)
        await source.start(["AAPL", "GOOGL", ...])   # exactly once
        await source.add_ticker("TSLA")               # any time after construction
        await source.remove_ticker("GOOGL")
        await source.sync_tickers({"AAPL", "TSLA"})   # converge to a desired set
        await source.stop()                           # idempotent

    All tickers passed in are expected to be normalized (see tickers.normalize_ticker).
    """

    @abstractmethod
    async def start(self, tickers: list[str]) -> None:
        """Begin producing prices for `tickers` (background task). Call once."""

    @abstractmethod
    async def stop(self) -> None:
        """Cancel the background task. Safe to call multiple times."""

    @abstractmethod
    async def add_ticker(self, ticker: str) -> None:
        """Start tracking `ticker`. No-op if already tracked."""

    @abstractmethod
    async def remove_ticker(self, ticker: str) -> None:
        """Stop tracking `ticker` and remove it from the cache. No-op if unknown."""

    @abstractmethod
    def get_tickers(self) -> list[str]:
        """Currently tracked tickers (a copy)."""

    async def sync_tickers(self, desired: Iterable[str]) -> SyncResult:
        """Converge the tracked set to `desired` (watchlist ∪ open positions)."""
        desired_set = set(desired)
        current = set(self.get_tickers())
        removed = sorted(current - desired_set)
        added = sorted(desired_set - current)
        for ticker in removed:
            await self.remove_ticker(ticker)
        for ticker in added:
            await self.add_ticker(ticker)
        return SyncResult(added=added, removed=removed)
```

Perché la sorgente **scrive** in cache invece di restituire prezzi: il simulatore va a 500 ms, Massive a
15 s, lo stream SSE legge sempre a 500 ms. Nessun consumatore deve conoscere la cadenza della sorgente.

---

## 7. Seed prices e parametri — `seed_prices.py`

Invariato. Solo costanti, nessuna logica.

```python
SEED_PRICES: dict[str, float] = {
    "AAPL": 190.00, "GOOGL": 175.00, "MSFT": 420.00, "AMZN": 185.00, "TSLA": 250.00,
    "NVDA": 800.00, "META": 500.00, "JPM": 195.00, "V": 280.00, "NFLX": 600.00,
}

# sigma = annualized volatility, mu = annualized drift
TICKER_PARAMS: dict[str, dict[str, float]] = {
    "AAPL": {"sigma": 0.22, "mu": 0.05},
    "GOOGL": {"sigma": 0.25, "mu": 0.05},
    "MSFT": {"sigma": 0.20, "mu": 0.05},
    "AMZN": {"sigma": 0.28, "mu": 0.05},
    "TSLA": {"sigma": 0.50, "mu": 0.03},   # high vol
    "NVDA": {"sigma": 0.40, "mu": 0.08},   # high vol, strong drift
    "META": {"sigma": 0.30, "mu": 0.05},
    "JPM": {"sigma": 0.18, "mu": 0.04},    # low vol (bank)
    "V": {"sigma": 0.17, "mu": 0.04},      # low vol (payments)
    "NFLX": {"sigma": 0.35, "mu": 0.05},
}
DEFAULT_PARAMS: dict[str, float] = {"sigma": 0.25, "mu": 0.05}

CORRELATION_GROUPS: dict[str, set[str]] = {
    "tech": {"AAPL", "GOOGL", "MSFT", "AMZN", "META", "NVDA", "NFLX"},
    "finance": {"JPM", "V"},
}
INTRA_TECH_CORR = 0.6
INTRA_FINANCE_CORR = 0.5
CROSS_GROUP_CORR = 0.3   # cross-sector and unknown tickers
TSLA_CORR = 0.3          # TSLA does its own thing
```

Per aggiungere un ticker "noto" al simulatore basta aggiungere una riga a `SEED_PRICES` e
`TICKER_PARAMS` (ed eventualmente a un gruppo di correlazione). I ticker sconosciuti ricevono un prezzo
casuale in `[50, 300)` e `DEFAULT_PARAMS`.

---

## 8. Simulatore GBM — `simulator.py`

Due classi:

- `GBMSimulator` — motore matematico puro e sincrono (nessun I/O, nessun asyncio), facile da testare.
- `SimulatorDataSource` — implementazione di `MarketDataSource`: loop asyncio che chiama `step()` ogni
  500 ms e scrive in cache.

### 8.1 La matematica

Ad ogni tick ogni prezzo evolve con il moto browniano geometrico:

```
S(t+dt) = S(t) · exp( (μ − σ²/2)·dt + σ·√dt·Z )
```

- `dt = 0.5 s / (252 giorni × 6.5 h × 3600 s) = 0.5 / 5 896 800 ≈ 8.48e-8` (frazione di anno di borsa)
- `Z` normale standard **correlata** tra ticker: `Z = L · ε`, con `ε ~ N(0, I)` e `L = cholesky(C)`
- `exp()` è sempre positivo → il prezzo non può diventare negativo

Ordini di grandezza (utili per tarare e per scrivere test sensati):

| Grandezza | AAPL (σ = 0.22, S = 190 $) | TSLA (σ = 0.50, S = 250 $) |
|---|---|---|
| dev. std. per tick `σ·√dt` | 0.0064 % ≈ 0.012 $ | 0.0146 % ≈ 0.036 $ |
| dev. std. su 1 ora `σ·√(3600/5 896 800)` | 0.54 % ≈ 1.03 $ | 1.24 % ≈ 3.09 $ |

Gli **eventi shock** (drammaticità visiva): con probabilità `p = 0.001` per ticker per tick, il prezzo
salta del ±2–5 %. Con 10 ticker × 2 tick/s = 20 estrazioni/s → in media un evento ogni ~50 s.

La **matrice di correlazione** `C` ha 1 in diagonale e fuori diagonale:

| Coppia | ρ |
|---|---|
| uno dei due è TSLA | 0.3 |
| entrambi tech | 0.6 |
| entrambi finance | 0.5 |
| tutto il resto (cross-sector, ticker sconosciuti) | 0.3 |

Viene ricostruita (O(n²), n < 50) ad ogni add/remove.

### 8.2 `GBMSimulator`

Novità: RNG iniettabile (D14), ripresa del prezzo dopo una rimozione (D12), fallback se Cholesky fallisce.

```python
"""GBM-based market simulator."""

from __future__ import annotations

import asyncio
import logging
import math
import random

import numpy as np

from .cache import PriceCache
from .interface import MarketDataSource
from .seed_prices import (
    CORRELATION_GROUPS,
    CROSS_GROUP_CORR,
    DEFAULT_PARAMS,
    INTRA_FINANCE_CORR,
    INTRA_TECH_CORR,
    SEED_PRICES,
    TICKER_PARAMS,
    TSLA_CORR,
)

logger = logging.getLogger(__name__)


class GBMSimulator:
    """Correlated Geometric Brownian Motion for a dynamic set of tickers."""

    TRADING_SECONDS_PER_YEAR = 252 * 6.5 * 3600  # 5,896,800
    DEFAULT_DT = 0.5 / TRADING_SECONDS_PER_YEAR  # ~8.48e-8 (one 500 ms tick)

    def __init__(
        self,
        tickers: list[str] | None = None,
        dt: float = DEFAULT_DT,
        event_probability: float = 0.001,
        seed: int | None = None,
    ) -> None:
        self._dt = dt
        self._sqrt_dt = math.sqrt(dt)
        self._event_prob = event_probability
        self._np_rng = np.random.default_rng(seed)
        self._rng = random.Random(seed)

        self._tickers: list[str] = []
        self._prices: dict[str, float] = {}           # unrounded internal state
        self._params: dict[str, dict[str, float]] = {}
        self._retired: dict[str, float] = {}           # last price of removed tickers
        self._cholesky: np.ndarray | None = None

        for ticker in tickers or []:
            self._add_ticker_internal(ticker)
        self._rebuild_cholesky()

    # --- public API -----------------------------------------------------------

    def step(self) -> dict[str, float]:
        """Advance every ticker by one dt. Returns {ticker: price rounded to cents}."""
        n = len(self._tickers)
        if n == 0:
            return {}

        z = self._np_rng.standard_normal(n)
        if self._cholesky is not None:
            z = self._cholesky @ z

        result: dict[str, float] = {}
        for i, ticker in enumerate(self._tickers):
            mu = self._params[ticker]["mu"]
            sigma = self._params[ticker]["sigma"]
            drift = (mu - 0.5 * sigma * sigma) * self._dt
            diffusion = sigma * self._sqrt_dt * z[i]
            price = self._prices[ticker] * math.exp(drift + diffusion)

            if self._rng.random() < self._event_prob:
                shock = self._rng.uniform(0.02, 0.05) * self._rng.choice((-1, 1))
                price *= 1 + shock
                logger.debug("Shock event on %s: %+.1f%%", ticker, shock * 100)

            self._prices[ticker] = price
            result[ticker] = round(price, 2)
        return result

    def add_ticker(self, ticker: str) -> None:
        if ticker in self._prices:
            return
        self._add_ticker_internal(ticker)
        self._rebuild_cholesky()

    def remove_ticker(self, ticker: str) -> None:
        if ticker not in self._prices:
            return
        self._retired[ticker] = self._prices.pop(ticker)  # resume from here if re-added
        self._tickers.remove(ticker)
        del self._params[ticker]
        self._rebuild_cholesky()

    def get_price(self, ticker: str) -> float | None:
        return self._prices.get(ticker)

    def get_tickers(self) -> list[str]:
        return list(self._tickers)

    # --- internals ------------------------------------------------------------

    def _initial_price(self, ticker: str) -> float:
        if ticker in self._retired:
            return self._retired.pop(ticker)
        if ticker in SEED_PRICES:
            return SEED_PRICES[ticker]
        return self._rng.uniform(50.0, 300.0)

    def _add_ticker_internal(self, ticker: str) -> None:
        if ticker in self._prices:
            return
        self._tickers.append(ticker)
        self._prices[ticker] = self._initial_price(ticker)
        self._params[ticker] = dict(TICKER_PARAMS.get(ticker, DEFAULT_PARAMS))

    def _rebuild_cholesky(self) -> None:
        n = len(self._tickers)
        if n <= 1:
            self._cholesky = None
            return
        corr = np.eye(n)
        for i in range(n):
            for j in range(i + 1, n):
                rho = self._pairwise_correlation(self._tickers[i], self._tickers[j])
                corr[i, j] = corr[j, i] = rho
        try:
            self._cholesky = np.linalg.cholesky(corr)
        except np.linalg.LinAlgError:
            # Cannot happen with the current constants, but never kill the feed over it.
            logger.warning("Correlation matrix not positive definite; using independent moves")
            self._cholesky = None

    @staticmethod
    def _pairwise_correlation(t1: str, t2: str) -> float:
        if t1 == "TSLA" or t2 == "TSLA":
            return TSLA_CORR
        tech, finance = CORRELATION_GROUPS["tech"], CORRELATION_GROUPS["finance"]
        if t1 in tech and t2 in tech:
            return INTRA_TECH_CORR
        if t1 in finance and t2 in finance:
            return INTRA_FINANCE_CORR
        return CROSS_GROUP_CORR
```

### 8.3 `SimulatorDataSource`

Il `GBMSimulator` viene creato nel costruttore (D13), quindi `add_ticker()` funziona anche prima di
`start()`. Ogni ticker aggiunto viene **subito** scritto in cache: un buy su un ticker nuovo trova il
prezzo immediatamente e `wait_for_price()` ritorna al primo giro.

```python
class SimulatorDataSource(MarketDataSource):
    """MarketDataSource backed by GBMSimulator, ticking every `update_interval` seconds."""

    def __init__(
        self,
        price_cache: PriceCache,
        update_interval: float = 0.5,
        event_probability: float = 0.001,
        seed: int | None = None,
    ) -> None:
        self._cache = price_cache
        self._interval = update_interval
        self._sim = GBMSimulator(event_probability=event_probability, seed=seed)
        self._task: asyncio.Task | None = None

    async def start(self, tickers: list[str]) -> None:
        for ticker in tickers:
            self._sim.add_ticker(ticker)
            self._seed_cache(ticker)  # SSE has data on its very first event
        self._task = asyncio.create_task(self._run_loop(), name="simulator-loop")
        logger.info("Simulator started with %d tickers", len(tickers))

    async def stop(self) -> None:
        if self._task and not self._task.done():
            self._task.cancel()
            try:
                await self._task
            except asyncio.CancelledError:
                pass
        self._task = None
        logger.info("Simulator stopped")

    async def add_ticker(self, ticker: str) -> None:
        if ticker in self._sim.get_tickers():
            return
        self._sim.add_ticker(ticker)
        self._seed_cache(ticker)
        logger.info("Simulator: added %s", ticker)

    async def remove_ticker(self, ticker: str) -> None:
        self._sim.remove_ticker(ticker)
        self._cache.remove(ticker)
        logger.info("Simulator: removed %s", ticker)

    def get_tickers(self) -> list[str]:
        return self._sim.get_tickers()

    def _seed_cache(self, ticker: str) -> None:
        price = self._sim.get_price(ticker)
        if price is not None:
            self._cache.update(ticker, price)

    async def _run_loop(self) -> None:
        while True:
            try:
                for ticker, price in self._sim.step().items():
                    self._cache.update(ticker, price)
            except Exception:
                logger.exception("Simulator step failed")  # one bad tick never kills the feed
            await asyncio.sleep(self._interval)
```

Nota sulla concorrenza: `step()`, `add_ticker()` e `remove_ticker()` girano tutti sull'event loop
(nessun `await` all'interno di `step()`), quindi non servono lock nel simulatore. `step()` costa
microsecondi per 10–50 ticker: non serve spostarlo in un thread.

---

## 9. Client Massive — `massive_client.py`

Usato quando `MASSIVE_API_KEY` è valorizzata. Interroga l'endpoint snapshot per **tutti** i ticker
tracciati con **una sola** chiamata per ciclo.

### 9.1 Riferimento API (verificato sul pacchetto `massive` installato)

```python
from massive import RESTClient
from massive.exceptions import AuthError, BadResponse
from massive.rest.models import SnapshotMarketType

client = RESTClient(api_key="...", connect_timeout=5.0, read_timeout=10.0, retries=1)
snaps = client.get_snapshot_all(
    market_type=SnapshotMarketType.STOCKS,
    tickers=["AAPL", "MSFT"],   # the client joins the list with commas
)
# → GET /v2/snapshot/locale/us/markets/stocks/tickers?tickers=AAPL,MSFT
```

Modello restituito (`massive.rest.models.TickerSnapshot`) — **solo** i campi che usiamo:

| Attributo Python | Tipo | Chiave JSON | Note |
|---|---|---|---|
| `ticker` | `str` | `ticker` | |
| `last_trade.price` | `float` | `lastTrade.p` | prezzo primario |
| `last_trade.sip_timestamp` | `int` | `lastTrade.t` | **nanosecondi** (non esiste `last_trade.timestamp`!) |
| `min.close` / `min.timestamp` | `float` / `int` | `min.c` / `min.t` | ultima barra al minuto (t in ms) |
| `day.close` | `float` | `day.c` | 0 o assente prima dell'apertura (lo snapshot si azzera a mezzanotte ET) |
| `prev_day.close` | `float` | `prevDay.c` | chiusura del giorno precedente |
| `updated` | `int` | `updated` | nanosecondi |

Errori del client: `AuthError` (chiave mancante, alla costruzione), `BadResponse` (qualunque status ≠ 200:
401 chiave errata, 403 piano non abilitato all'endpoint, 429 rate limit; il body JSON è nel messaggio),
più le eccezioni di rete di `urllib3`. Il client ha retry interni (`retries`, default 3): li riduciamo a 1
perché il poll successivo è comunque un retry.

Rate limit: piano free = **5 chiamate/minuto** → intervallo di default 15 s (4 chiamate/min, ne resta
una libera per il poll anticipato, §9.4). Piani a pagamento: 2–15 s.

Simboli che Massive non conosce **non compaiono** nella risposta: non entrano mai in cache, la UI mostra
`—` e i trade falliscono con `price_unavailable` (PLAN §6).

### 9.2 Parsing robusto dello snapshot (D2, D3)

Funzioni pure a livello di modulo, testabili senza rete. Il prezzo segue una catena di fallback; i
timestamp vengono convertiti in **secondi epoch** deducendo l'unità dall'ordine di grandezza (Massive
usa ns per i trade, ms per le barre).

```python
def to_epoch_seconds(raw: float | int | None) -> float | None:
    """Convert a Massive timestamp (s, ms, µs or ns) to Unix epoch seconds."""
    if raw is None or raw <= 0:
        return None
    if raw > 1e17:   # nanoseconds  (e.g. 1764326400512000000)
        return raw / 1e9
    if raw > 1e14:   # microseconds
        return raw / 1e6
    if raw > 1e11:   # milliseconds (e.g. 1764326400512)
        return raw / 1e3
    return float(raw)


# (attribute on the snapshot, price field, timestamp fields in priority order)
_PRICE_SOURCES: tuple[tuple[str, str, tuple[str, ...]], ...] = (
    ("last_trade", "price", ("sip_timestamp", "participant_timestamp")),
    ("min", "close", ("timestamp",)),
    ("day", "close", ("timestamp",)),
    ("prev_day", "close", ("timestamp",)),
)


def parse_snapshot(snap: object) -> tuple[str, float, float] | None:
    """Extract (ticker, price, epoch_seconds) from a TickerSnapshot, or None if unusable."""
    ticker = (getattr(snap, "ticker", None) or "").strip().upper()
    if not ticker:
        return None
    for attr, price_field, ts_fields in _PRICE_SOURCES:
        part = getattr(snap, attr, None)
        if part is None:
            continue
        price = getattr(part, price_field, None)
        if not isinstance(price, (int, float)) or not math.isfinite(price) or price <= 0:
            continue
        ts = next(
            (s for f in ts_fields if (s := to_epoch_seconds(getattr(part, f, None))) is not None),
            None,
        )
        if ts is None:
            ts = to_epoch_seconds(getattr(snap, "updated", None)) or time.time()
        return ticker, float(price), ts
    return None
```

Esempio di risposta grezza e risultato del parsing:

```json
{
  "ticker": "AAPL",
  "lastTrade": { "p": 191.42, "s": 100, "t": 1764326400512000000, "x": 4 },
  "min":       { "c": 191.40, "t": 1764326340000 },
  "day":       { "o": 190.10, "h": 192.00, "l": 189.80, "c": 191.42 },
  "prevDay":   { "c": 189.95 },
  "updated":   1764326400512000000
}
```

```python
parse_snapshot(snap)  # → ("AAPL", 191.42, 1764326400.512)
```

Se `lastTrade` manca (piano senza trade, ticker poco liquido) si usa `min.c`; prima dell'apertura,
con `day.c == 0`, si scende fino a `prevDay.c`.

### 9.3 Budget di chiamate

```python
class CallBudget:
    """Sliding-window limiter: at most `max_calls` per `window` seconds (0 = unlimited)."""

    def __init__(self, max_calls: int, window: float = 60.0, clock=time.monotonic) -> None:
        self._max = max_calls
        self._window = window
        self._clock = clock
        self._calls: deque[float] = deque()

    def _prune(self, now: float) -> None:
        while self._calls and now - self._calls[0] >= self._window:
            self._calls.popleft()

    def seconds_until_available(self) -> float:
        if self._max <= 0:
            return 0.0
        now = self._clock()
        self._prune(now)
        if len(self._calls) < self._max:
            return 0.0
        return self._window - (now - self._calls[0])

    def try_acquire(self) -> bool:
        if self.seconds_until_available() > 0:
            return False
        if self._max > 0:
            self._calls.append(self._clock())
        return True
```

Default: `max_calls_per_minute = 5` se `poll_interval >= 12` s (piano free plausibile), altrimenti
illimitato (piano a pagamento). È un parametro del costruttore, non una variabile d'ambiente.

### 9.4 `MassiveDataSource`

Comportamenti chiave:

- **Poll immediato** in `start()` → la cache si popola subito (se la chiave funziona).
- **Poll anticipato** (D7): `add_ticker()` sveglia il loop; se il budget lo consente si polla subito,
  altrimenti il ticker arriva al poll programmato. Con il piano free questo dà ~1 poll extra al minuto,
  sufficiente per il caso tipico "buy di un ticker nuovo" entro i 2 s di attesa.
- **Lista ticker fotografata** prima di andare nel thread, e i risultati di ticker **rimossi durante la
  chiamata** vengono scartati (altrimenti `remove_ticker()` verrebbe annullato dal poll in volo).
- **Mai eccezioni dal loop**: ogni errore è loggato; la cache conserva gli ultimi prezzi noti.

```python
"""Massive (formerly Polygon.io) REST poller."""

from __future__ import annotations

import asyncio
import logging
import math
import time
from collections import deque

from massive import RESTClient
from massive.exceptions import AuthError, BadResponse
from massive.rest.models import SnapshotMarketType

from .cache import PriceCache
from .interface import MarketDataSource

logger = logging.getLogger(__name__)

# to_epoch_seconds, parse_snapshot, CallBudget: see §9.2 and §9.3


class MassiveDataSource(MarketDataSource):
    """Polls GET /v2/snapshot/locale/us/markets/stocks/tickers for all tracked tickers."""

    def __init__(
        self,
        api_key: str,
        price_cache: PriceCache,
        poll_interval: float = 15.0,
        max_calls_per_minute: int | None = None,
        client_factory=RESTClient,   # injectable for tests
    ) -> None:
        self._api_key = api_key
        self._cache = price_cache
        self._interval = poll_interval
        if max_calls_per_minute is None:
            max_calls_per_minute = 5 if poll_interval >= 12 else 0
        self._budget = CallBudget(max_calls_per_minute)
        self._client_factory = client_factory
        self._client: RESTClient | None = None
        self._tickers: list[str] = []
        self._task: asyncio.Task | None = None
        self._wake = asyncio.Event()
        self._last_poll = 0.0           # time.monotonic() of the last attempted poll
        self._consecutive_failures = 0

    # --- MarketDataSource -----------------------------------------------------

    async def start(self, tickers: list[str]) -> None:
        self._client = self._client_factory(
            api_key=self._api_key, connect_timeout=5.0, read_timeout=10.0, retries=1
        )
        for ticker in tickers:
            if ticker not in self._tickers:
                self._tickers.append(ticker)
        await self._poll_once()   # cache populated before the first SSE event
        self._task = asyncio.create_task(self._poll_loop(), name="massive-poller")
        logger.info("Massive poller started: %d tickers, every %.1fs",
                    len(self._tickers), self._interval)

    async def stop(self) -> None:
        if self._task and not self._task.done():
            self._task.cancel()
            try:
                await self._task
            except asyncio.CancelledError:
                pass
        self._task = None
        self._client = None
        logger.info("Massive poller stopped")

    async def add_ticker(self, ticker: str) -> None:
        if ticker in self._tickers:
            return
        self._tickers.append(ticker)
        self._wake.set()   # ask for an early poll (budget permitting)
        logger.info("Massive: added %s", ticker)

    async def remove_ticker(self, ticker: str) -> None:
        if ticker in self._tickers:
            self._tickers.remove(ticker)
        self._cache.remove(ticker)
        logger.info("Massive: removed %s", ticker)

    def get_tickers(self) -> list[str]:
        return list(self._tickers)

    # --- polling --------------------------------------------------------------

    async def _poll_loop(self) -> None:
        while True:
            due_in = max(0.0, self._last_poll + self._interval - time.monotonic())
            early = await self._wait_for_wake(due_in)
            if early and self._budget.seconds_until_available() > 0:
                continue  # no spare call: the new ticker arrives with the scheduled poll
            wait = self._budget.seconds_until_available()
            if wait > 0:
                await asyncio.sleep(wait)
            await self._poll_once()

    async def _wait_for_wake(self, timeout: float) -> bool:
        """True if woken early by add_ticker(), False if the scheduled time arrived."""
        try:
            await asyncio.wait_for(self._wake.wait(), timeout)
            return True
        except TimeoutError:
            return False
        finally:
            self._wake.clear()

    async def _poll_once(self) -> None:
        tickers = list(self._tickers)          # snapshot: the list may change meanwhile
        if not tickers or self._client is None:
            return
        if not self._budget.try_acquire():
            logger.debug("Massive poll skipped: call budget exhausted")
            return
        self._last_poll = time.monotonic()

        try:
            snapshots = await asyncio.to_thread(self._fetch_snapshots, tickers)
        except (AuthError, BadResponse) as exc:
            self._on_failure(f"API error: {str(exc)[:200]}")
            return
        except Exception as exc:  # network errors, timeouts, decode errors
            self._on_failure(f"{type(exc).__name__}: {exc}")
            return

        self._consecutive_failures = 0
        updated = 0
        for snap in snapshots or []:
            parsed = parse_snapshot(snap)
            if parsed is None:
                logger.warning("Massive: unusable snapshot for %s", getattr(snap, "ticker", "?"))
                continue
            ticker, price, ts = parsed
            if ticker not in self._tickers:    # removed while the request was in flight
                continue
            self._cache.update(ticker, price, ts)
            updated += 1

        missing = set(tickers) - {getattr(s, "ticker", None) for s in snapshots or []}
        if missing:
            logger.debug("Massive: no data for %s", ", ".join(sorted(missing)))
        logger.debug("Massive poll: %d/%d tickers updated", updated, len(tickers))

    def _fetch_snapshots(self, tickers: list[str]) -> list:
        """Blocking HTTP call — always run via asyncio.to_thread."""
        return self._client.get_snapshot_all(
            market_type=SnapshotMarketType.STOCKS,
            tickers=tickers,
        )

    def _on_failure(self, reason: str) -> None:
        self._consecutive_failures += 1
        # Log the first failure loudly, then every 10th, to avoid flooding the logs.
        if self._consecutive_failures == 1 or self._consecutive_failures % 10 == 0:
            logger.error("Massive poll failed (%d in a row): %s",
                         self._consecutive_failures, reason)
```

### 9.5 Matrice degli errori

| Situazione | Comportamento | Effetto utente |
|---|---|---|
| 401 chiave errata | `BadResponse` loggato, retry al ciclo successivo | nessun prezzo (`—`), SSE connesso; correggere `.env` e riavviare |
| 403 piano non abilitato allo snapshot | come sopra; il messaggio contiene `NOT_AUTHORIZED` | idem |
| 429 rate limit | loggato; il budget evita che succeda con il nostro solo processo | ritardo di un ciclo |
| timeout / rete | loggato; retry al ciclo successivo | prezzi fermi agli ultimi noti |
| snapshot senza alcun prezzo valido | ticker saltato con warning | quel ticker resta `—` |
| simbolo inesistente | assente dalla risposta | `—`, trade → `price_unavailable` |
| mercato chiuso | stesso `last_trade` ad ogni poll → update no-op in cache | nessun flash, nessun evento SSE |

---

## 10. Factory — `factory.py`

[MODIFICA D4] Legge anche `MASSIVE_POLL_INTERVAL_SECONDS`. Accetta un mapping `env` opzionale per test
senza `monkeypatch`.

```python
"""Factory for creating market data sources."""

from __future__ import annotations

import logging
import os
from collections.abc import Mapping

from .cache import PriceCache
from .interface import MarketDataSource
from .massive_client import MassiveDataSource
from .simulator import SimulatorDataSource

logger = logging.getLogger(__name__)

DEFAULT_MASSIVE_POLL_SECONDS = 15.0
MIN_MASSIVE_POLL_SECONDS = 1.0


def _poll_interval(raw: str | None) -> float:
    if raw is None or not raw.strip():
        return DEFAULT_MASSIVE_POLL_SECONDS
    try:
        value = float(raw)
    except ValueError:
        logger.warning("Invalid MASSIVE_POLL_INTERVAL_SECONDS=%r; using %.0fs",
                       raw, DEFAULT_MASSIVE_POLL_SECONDS)
        return DEFAULT_MASSIVE_POLL_SECONDS
    return max(value, MIN_MASSIVE_POLL_SECONDS)


def create_market_data_source(
    price_cache: PriceCache, env: Mapping[str, str] | None = None
) -> MarketDataSource:
    """MASSIVE_API_KEY non-empty → MassiveDataSource, else SimulatorDataSource. Not started."""
    env = os.environ if env is None else env
    api_key = env.get("MASSIVE_API_KEY", "").strip()
    if api_key:
        interval = _poll_interval(env.get("MASSIVE_POLL_INTERVAL_SECONDS"))
        logger.info("Market data source: Massive API (poll every %.1fs)", interval)
        return MassiveDataSource(api_key=api_key, price_cache=price_cache, poll_interval=interval)
    logger.info("Market data source: GBM simulator")
    return SimulatorDataSource(price_cache=price_cache)
```

| Env | Risultato |
|---|---|
| `MASSIVE_API_KEY` assente / `""` / `"   "` | `SimulatorDataSource` |
| `MASSIVE_API_KEY=abc` | `MassiveDataSource`, 15 s |
| `+ MASSIVE_POLL_INTERVAL_SECONDS=5` | 5 s, budget illimitato |
| `+ MASSIVE_POLL_INTERVAL_SECONDS=0.2` | 1 s (minimo) |
| `+ MASSIVE_POLL_INTERVAL_SECONDS=abc` | 15 s + warning |

---

## 11. Streaming SSE — `stream.py`

### 11.1 Contratto (PLAN §6, riassunto)

- `GET /api/stream/prices`, `text/event-stream`, eventi senza nome (`onmessage`).
- Prima riga: `retry: 1000` (il browser si riconnette dopo 1 s).
- **Primo evento = snapshot completo** di tutti i ticker in cache.
- Poi **un evento batch per tick** con tutti i ticker tracciati, **solo se la cache è cambiata**
  (controllo ogni ~500 ms tramite `version`).
- Heartbeat: un commento `: ping` ogni 15 s senza eventi (con Massive possono passare 15 s senza dati);
  `EventSource` ignora i commenti, ma proxy e load balancer vedono traffico e non chiudono la connessione.

### 11.2 Implementazione

[MODIFICA D10] Il router è creato **dentro** la factory: chiamarla due volte (es. nei test) non registra
due volte la stessa route.

```python
"""SSE streaming endpoint for live price updates."""

from __future__ import annotations

import asyncio
import json
import logging
from collections.abc import AsyncGenerator

from fastapi import APIRouter, Request
from fastapi.responses import StreamingResponse

from .cache import PriceCache

logger = logging.getLogger(__name__)

SSE_HEADERS = {
    "Cache-Control": "no-cache",
    "Connection": "keep-alive",
    "X-Accel-Buffering": "no",  # disable proxy buffering (nginx & co.)
}


def create_stream_router(
    price_cache: PriceCache, interval: float = 0.5, heartbeat: float = 15.0
) -> APIRouter:
    router = APIRouter(prefix="/api/stream", tags=["streaming"])

    @router.get("/prices")
    async def stream_prices(request: Request) -> StreamingResponse:
        return StreamingResponse(
            generate_events(price_cache, request, interval, heartbeat),
            media_type="text/event-stream",
            headers=SSE_HEADERS,
        )

    return router


def format_event(prices: dict) -> str:
    payload = {ticker: update.to_dict() for ticker, update in prices.items()}
    return f"data: {json.dumps(payload, separators=(',', ':'))}\n\n"


async def generate_events(
    price_cache: PriceCache,
    request: Request,
    interval: float = 0.5,
    heartbeat: float = 15.0,
) -> AsyncGenerator[str, None]:
    yield "retry: 1000\n\n"

    client = request.client.host if request.client else "unknown"
    logger.info("SSE client connected: %s", client)
    loop = asyncio.get_running_loop()

    version, prices = price_cache.snapshot()
    yield format_event(prices)          # full snapshot on connect (may be {} at boot)
    last_version, last_sent = version, loop.time()

    try:
        while not await request.is_disconnected():
            await asyncio.sleep(interval)
            version, prices = price_cache.snapshot()
            if version != last_version:
                last_version = version
                last_sent = loop.time()
                yield format_event(prices)
            elif loop.time() - last_sent >= heartbeat:
                last_sent = loop.time()
                yield ": ping\n\n"
    except asyncio.CancelledError:
        pass
    finally:
        logger.info("SSE client disconnected: %s", client)
```

Perché poll-and-push invece di notifiche dalla sorgente: cadenza regolare e prevedibile (ottima per
sparkline), nessun accoppiamento tra sorgente e connessioni, e un evento ogni 500 ms al massimo anche se
la sorgente scrivesse più spesso.

### 11.3 Wire format ed esempio client

```
retry: 1000

data: {"AAPL":{"ticker":"AAPL","price":190.52,"previous_price":190.47,"timestamp":1764326400.512,"change":0.05,"change_percent":0.0263,"direction":"up","session_change_percent":0.2737},"GOOGL":{...}}

data: {"AAPL":{...},"GOOGL":{...}}

: ping

```

Consumo lato frontend (solo come riferimento per l'agente frontend):

```ts
const es = new EventSource("/api/stream/prices");
es.onmessage = (e) => {
  const batch: Record<string, PriceTick> = JSON.parse(e.data);
  for (const tick of Object.values(batch)) {
    // timestamp is epoch seconds: Lightweight Charts consumes it directly.
    // Equal timestamps are possible (no new trade): update the last point, don't append.
    pushToBuffer(tick.ticker, tick.timestamp, tick.price);
  }
};
// status dot: es.readyState → OPEN=green, CONNECTING=yellow, CLOSED=red
```

---

## 12. Facciata per il resto del backend — `service.py`

[NUOVO D5] Il resto del backend non deve gestire direttamente `source` e `cache`, né preoccuparsi di
sync concorrenti (es. un trade da chat e un DELETE della watchlist contemporanei). `MarketDataService`
incapsula entrambi e serializza le modifiche al set tracciato con un `asyncio.Lock`.

```python
"""Facade over PriceCache + MarketDataSource for the rest of the backend."""

from __future__ import annotations

import asyncio
import logging
from collections.abc import Iterable

from .cache import PriceCache
from .interface import MarketDataSource, SyncResult
from .models import PriceUpdate

logger = logging.getLogger(__name__)

PRICE_WAIT_SECONDS = 2.0  # PLAN §8: wait up to 2 s for a first price on buy


class MarketDataService:
    def __init__(self, cache: PriceCache, source: MarketDataSource) -> None:
        self.cache = cache
        self.source = source
        self._lock = asyncio.Lock()

    async def start(self, tickers: Iterable[str]) -> None:
        await self.source.start(sorted(set(tickers)))

    async def stop(self) -> None:
        await self.source.stop()

    async def sync(self, tracked: Iterable[str]) -> SyncResult:
        """Converge to the given set (watchlist ∪ open positions). Idempotent."""
        async with self._lock:
            result = await self.source.sync_tickers(tracked)
        if result.added or result.removed:
            logger.info("Tracked tickers sync: +%s -%s", result.added, result.removed)
        return result

    async def ensure_tracked(self, ticker: str) -> None:
        """Start tracking one ticker right away (watchlist add, buy auto-add)."""
        async with self._lock:
            if ticker not in self.source.get_tickers():
                await self.source.add_ticker(ticker)

    def get(self, ticker: str) -> PriceUpdate | None:
        return self.cache.get(ticker)

    async def get_price_for_trade(self, ticker: str) -> PriceUpdate | None:
        """Current price, or wait ≤2 s for the first one. None → 404 price_unavailable."""
        update = self.cache.get(ticker)
        if update is not None:
            return update
        await self.ensure_tracked(ticker)
        return await self.cache.wait_for_price(ticker, timeout=PRICE_WAIT_SECONDS)

    def valuation_price(self, ticker: str, avg_cost: float) -> tuple[float, bool]:
        """(price, stale) — falls back to avg_cost when no price is cached (PLAN §6)."""
        price = self.cache.get_price(ticker)
        return (avg_cost, True) if price is None else (price, False)
```

**Regola d'oro per chi scrive le route**: dopo *ogni* modifica a `watchlist` o `positions` nel DB,
chiamare `await market.sync(await db.tracked_tickers())`. È idempotente e costa pochissimo; così le
regole del §6 ("rimosso dalla watchlist ma in portafoglio resta prezzato", "venduto tutto e non in
watchlist → smette di essere prezzato") valgono automaticamente, senza logica caso per caso.

Query lato DB (in `app/db/`, mostrata qui per completezza):

```sql
SELECT ticker FROM watchlist WHERE user_id = :uid
UNION
SELECT ticker FROM positions WHERE user_id = :uid;
```

---

## 13. Integrazione nel ciclo di vita FastAPI

`backend/app/main.py` (estratto relativo al market data). Richiede `python-dotenv`
(`uv add python-dotenv`).

```python
from contextlib import asynccontextmanager
from pathlib import Path

from dotenv import load_dotenv
from fastapi import FastAPI, Request

from app.market import (
    MarketDataService,
    PriceCache,
    create_market_data_source,
    create_stream_router,
)

PROJECT_ROOT = Path(__file__).resolve().parents[2]       # backend/app/main.py → finally/
load_dotenv(PROJECT_ROOT / ".env", override=False)        # real env vars win (PLAN §5)


@asynccontextmanager
async def lifespan(app: FastAPI):
    # 1. DB lazy-init (schema + seed) — owned by app/db
    db = await init_database()
    app.state.db = db

    # 2. Cache + source + facade
    cache = PriceCache()
    market = MarketDataService(cache, create_market_data_source(cache))
    app.state.market = market

    # 3. Start tracking watchlist ∪ open positions
    await market.start(await db.tracked_tickers())

    # 4. Other background tasks (portfolio snapshots every 30 s, retention) start here

    try:
        yield
    finally:
        await market.stop()


app = FastAPI(title="FinAlly", lifespan=lifespan)

# Routers are registered at import time (BEFORE the static mount, PLAN §11).
# The stream router needs the cache, which only exists in lifespan → read it lazily:
app.include_router(create_lazy_stream_router())   # see below
# ... other /api routers ...
# app.mount("/", StaticFiles(directory="static", html=True), name="static")   # LAST


def get_market(request: Request) -> MarketDataService:
    """FastAPI dependency."""
    return request.app.state.market
```

Il router SSE va registrato **prima** del mount statico, ma la cache nasce nel `lifespan`. Due opzioni
equivalenti; consigliata la prima:

```python
# Option A (recommended): create the cache at module level, outside lifespan.
#   It's just a dict + lock, has no I/O and no event-loop affinity.
price_cache = PriceCache()
app.include_router(create_stream_router(price_cache))
# ...and in lifespan: market = MarketDataService(price_cache, create_market_data_source(price_cache))

# Option B: a stream route that reads request.app.state.market.cache on every request.
```

---

## 14. Come lo usano gli altri moduli

### 14.1 Trade (`POST /api/portfolio/trade` e azioni LLM)

```python
async def execute_trade(db, market: MarketDataService, raw_ticker, side, quantity):
    ticker = normalize_ticker(raw_ticker)                  # 422 invalid_ticker
    # ... validate side / quantity (422) ...

    if side == "buy" and not await db.in_watchlist(ticker):
        await db.add_to_watchlist(ticker)                  # PLAN §8: auto-add on buy
        await market.ensure_tracked(ticker)

    update = await market.get_price_for_trade(ticker)      # waits ≤ 2 s if needed
    if update is None:
        raise ApiError(404, "price_unavailable", f"No price available for {ticker}")
    fill_price = update.price

    # ... cash / shares checks (400), write position + trade + snapshot ...

    await market.sync(await db.tracked_tickers())          # e.g. full sell of non-watched ticker
```

### 14.2 Valutazione portafoglio (`GET /api/portfolio`, snapshot, contesto LLM)

```python
positions_out = []
for pos in await db.positions():
    price, stale = market.valuation_price(pos.ticker, pos.avg_cost)
    market_value = round(pos.quantity * price, 2)
    pnl = round((price - pos.avg_cost) * pos.quantity, 2)
    positions_out.append({
        "ticker": pos.ticker,
        "quantity": pos.quantity,
        "avg_cost": pos.avg_cost,
        "current_price": price,
        "market_value": market_value,
        "unrealized_pnl": pnl,
        "unrealized_pnl_percent": round((price / pos.avg_cost - 1) * 100, 2),
        "price_stale": stale,
    })
```

### 14.3 Watchlist

```python
@router.post("/watchlist")
async def add(body: WatchlistAdd, market=Depends(get_market), db=Depends(get_db)):
    ticker = normalize_ticker(body.ticker)
    added = await db.add_to_watchlist(ticker)          # False if already present
    await market.ensure_tracked(ticker)                # simulator: priced immediately
    return {"ticker": ticker, "added": added}


@router.delete("/watchlist/{ticker}")
async def remove(ticker: str, market=Depends(get_market), db=Depends(get_db)):
    ticker = normalize_ticker(ticker)
    if not await db.remove_from_watchlist(ticker):
        raise ApiError(404, "not_in_watchlist", f"{ticker} is not in the watchlist")
    await market.sync(await db.tracked_tickers())      # stays priced if a position is open
    return {"ticker": ticker, "removed": True}
```

### 14.4 Reset (`POST /api/portfolio/reset`)

```python
await db.reset_to_defaults()                    # cash 10k, no positions, default watchlist
await market.sync(await db.tracked_tickers())   # drops extra tickers, re-adds defaults
```

`session_open_price` **non** viene azzerato dal reset: è legato al processo, non all'account.

### 14.5 Contesto LLM

```python
watchlist_ctx = [
    {"ticker": t, "price": u.price if (u := market.get(t)) else None,
     "session_change_percent": u.session_change_percent if u else None}
    for t in await db.watchlist_tickers()
]
```

---

## 15. Casi limite e gestione errori

| Caso | Comportamento |
|---|---|
| Avvio con watchlist vuota e nessuna posizione | sorgenti inattive; SSE invia `{}` come snapshot iniziale e poi nulla finché non si aggiunge un ticker |
| Buy di ticker nuovo — simulatore | `ensure_tracked` scrive subito in cache → `get_price_for_trade` ritorna immediatamente |
| Buy di ticker nuovo — Massive | poll anticipato se c'è budget; altrimenti dopo 2 s `404 price_unavailable` (il ticker resta in watchlist e verrà prezzato al poll successivo) |
| Ticker rimosso durante un poll Massive in volo | risultato scartato, non "resuscita" in cache |
| Rimozione e ri-aggiunta (simulatore) | riparte dall'ultimo prezzo; `session_change_percent` resta coerente |
| Ticker sconosciuto al simulatore | prezzo seed casuale in [50, 300), parametri di default, correlazione 0.3 |
| Massive a mercato chiuso | stesso trade a ogni poll → no-op in cache → niente eventi SSE inutili |
| Timestamp che tornerebbe indietro (fallback a `prev_day`) | bloccato a `max(ts, prev.ts)` |
| Prezzo `NaN`, `inf`, `≤ 0` | `ValueError` in `PriceCache.update`; Massive filtra prima in `parse_snapshot` |
| Eccezione nel loop del simulatore | loggata, il tick successivo riparte |
| Client SSE che si disconnette | `request.is_disconnected()` chiude il generatore; il browser si riconnette dopo 1 s e riceve uno snapshot completo |
| Più worker uvicorn | **non supportato** (PLAN §3): ogni worker avrebbe la sua cache e il suo simulatore |

Thread safety: l'unica struttura condivisa tra thread è la `PriceCache` (lock su ogni accesso, sezioni
critiche di pochi microsecondi). Il simulatore e la lista ticker di Massive sono toccati solo dall'event
loop; `_fetch_snapshots` riceve una **copia** della lista.

---

## 16. Strategia di test

Test in `backend/tests/market/` (pytest, `asyncio_mode = "auto"`). I 73 test esistenti restano; quelli
sotto si aggiungono. I test Massive devono costruire snapshot con le **classi reali** del pacchetto
(`TickerSnapshot.from_dict`), non `MagicMock`, altrimenti bug come D2 restano invisibili.

### 16.1 Modello e cache

```python
from app.market.cache import PriceCache
from app.market.models import PriceUpdate


def test_session_change_percent_in_payload():
    cache = PriceCache()
    cache.update("AAPL", 200.0, timestamp=1.0)
    u = cache.update("AAPL", 202.0, timestamp=2.0)
    assert u.to_dict()["session_change_percent"] == 1.0


def test_session_open_survives_remove():
    cache = PriceCache()
    cache.update("AAPL", 100.0, timestamp=1.0)
    cache.remove("AAPL")
    u = cache.update("AAPL", 110.0, timestamp=2.0)
    assert u.session_open_price == 100.0
    assert u.session_change_percent == 10.0


def test_remove_bumps_version_only_if_present():
    cache = PriceCache()
    cache.update("AAPL", 100.0)
    v = cache.version
    cache.remove("AAPL")
    assert cache.version == v + 1
    cache.remove("AAPL")
    assert cache.version == v + 1


def test_identical_update_is_noop():
    cache = PriceCache()
    first = cache.update("AAPL", 100.0, timestamp=5.0)
    v = cache.version
    assert cache.update("AAPL", 100.0, timestamp=5.0) is first
    assert cache.version == v


def test_timestamp_zero_is_respected_and_monotonic():
    cache = PriceCache()
    assert cache.update("X", 10.0, timestamp=0.0).timestamp == 0.0
    cache.update("X", 11.0, timestamp=10.0)
    assert cache.update("X", 12.0, timestamp=3.0).timestamp == 10.0


def test_rejects_bad_prices():
    cache = PriceCache()
    for bad in (0, -1, float("nan"), float("inf")):
        with pytest.raises(ValueError):
            cache.update("X", bad)


def test_legacy_constructor_still_works():
    u = PriceUpdate("AAPL", 190.0, 189.0, 1.0)
    assert u.session_open_price == 190.0 and u.session_change_percent == 0.0


async def test_wait_for_price_returns_when_price_arrives():
    cache = PriceCache()
    asyncio.get_running_loop().call_later(0.1, cache.update, "NEW", 42.0)
    u = await cache.wait_for_price("NEW", timeout=1.0)
    assert u is not None and u.price == 42.0


async def test_wait_for_price_times_out():
    assert await PriceCache().wait_for_price("NOPE", timeout=0.1) is None
```

### 16.2 Interfaccia e facciata

```python
async def test_sync_tickers_converges():
    cache = PriceCache()
    src = SimulatorDataSource(cache, update_interval=10)
    await src.start(["AAPL", "GOOGL"])
    result = await src.sync_tickers({"GOOGL", "PYPL"})
    assert result.added == ["PYPL"] and result.removed == ["AAPL"]
    assert set(src.get_tickers()) == {"GOOGL", "PYPL"}
    assert "AAPL" not in cache and "PYPL" in cache
    await src.stop()


async def test_get_price_for_trade_auto_tracks_with_simulator():
    cache = PriceCache()
    market = MarketDataService(cache, SimulatorDataSource(cache, update_interval=10))
    await market.start(["AAPL"])
    assert (await market.get_price_for_trade("ZZZZ")) is not None
    await market.stop()


def test_valuation_fallback_to_avg_cost():
    market = MarketDataService(PriceCache(), SimulatorDataSource(PriceCache()))
    assert market.valuation_price("NONE", 12.5) == (12.5, True)
```

### 16.3 Simulatore

```python
def test_deterministic_with_seed():
    a, b = GBMSimulator(["AAPL", "TSLA"], seed=42), GBMSimulator(["AAPL", "TSLA"], seed=42)
    assert [a.step() for _ in range(50)] == [b.step() for _ in range(50)]


def test_resume_after_remove():
    sim = GBMSimulator(["AAPL", "MSFT"], seed=1)
    for _ in range(100):
        sim.step()
    last = sim.get_price("AAPL")
    sim.remove_ticker("AAPL")
    sim.add_ticker("AAPL")
    assert sim.get_price("AAPL") == last


def test_cholesky_for_full_default_set_and_many_unknowns():
    sim = GBMSimulator(list(SEED_PRICES) + [f"X{i}" for i in range(40)])
    assert sim._cholesky is not None


def test_per_tick_volatility_matches_sigma():
    """Std of log-returns ≈ sigma·sqrt(dt) (no shocks)."""
    sim = GBMSimulator(["AAPL"], event_probability=0.0, seed=7)
    prices = [sim.step()["AAPL"] for _ in range(20_000)]
    # use unrounded internal prices in the real test; rounding to cents adds noise
    ...


async def test_add_ticker_before_start_is_not_lost():
    cache = PriceCache()
    src = SimulatorDataSource(cache, update_interval=10)
    await src.add_ticker("PYPL")
    assert "PYPL" in src.get_tickers() and "PYPL" in cache
```

### 16.4 Massive (snapshot reali del pacchetto)

```python
from massive.rest.models import TickerSnapshot

from app.market.massive_client import CallBudget, MassiveDataSource, parse_snapshot, to_epoch_seconds


def snap(d: dict) -> TickerSnapshot:
    return TickerSnapshot.from_dict(d)


def test_parse_last_trade_with_ns_timestamp():
    s = snap({"ticker": "AAPL", "lastTrade": {"p": 191.42, "t": 1764326400512000000}})
    assert parse_snapshot(s) == ("AAPL", 191.42, 1764326400.512)


def test_parse_falls_back_to_minute_then_prev_day():
    s = snap({"ticker": "AAPL", "min": {"c": 190.0, "t": 1764326340000}})
    assert parse_snapshot(s)[1:] == (190.0, 1764326340.0)
    s = snap({"ticker": "AAPL", "day": {"c": 0}, "prevDay": {"c": 189.95},
              "updated": 1764326400000000000})
    assert parse_snapshot(s)[1:] == (189.95, 1764326400.0)


def test_parse_unusable_returns_none():
    assert parse_snapshot(snap({"ticker": "BAD"})) is None
    assert parse_snapshot(snap({"lastTrade": {"p": 1.0}})) is None


def test_to_epoch_seconds_units():
    assert to_epoch_seconds(1764326400) == 1764326400
    assert to_epoch_seconds(1764326400512) == 1764326400.512
    assert to_epoch_seconds(1764326400512000000) == 1764326400.512
    assert to_epoch_seconds(None) is None


class FakeClient:
    def __init__(self, **kwargs):
        self.calls: list[list[str]] = []
        self.payload: list[dict] = []

    def get_snapshot_all(self, market_type, tickers):
        self.calls.append(list(tickers))
        return [TickerSnapshot.from_dict(d) for d in self.payload]


async def test_poll_writes_cache_and_skips_removed_tickers():
    cache = PriceCache()
    client = FakeClient()
    client.payload = [{"ticker": "AAPL", "lastTrade": {"p": 190.5, "t": 1764326400000000000}},
                      {"ticker": "GONE", "lastTrade": {"p": 10.0, "t": 1764326400000000000}}]
    src = MassiveDataSource("k", cache, poll_interval=60, client_factory=lambda **kw: client)
    src._client = client
    src._tickers = ["AAPL"]            # GONE was removed while the request was in flight
    await src._poll_once()
    assert cache.get_price("AAPL") == 190.5
    assert "GONE" not in cache


async def test_api_error_keeps_last_prices():
    ...  # FakeClient raising BadResponse('{"status":"NOT_AUTHORIZED"}') → no exception, cache unchanged


def test_call_budget_sliding_window():
    now = [0.0]
    b = CallBudget(2, window=60, clock=lambda: now[0])
    assert b.try_acquire() and b.try_acquire() and not b.try_acquire()
    now[0] = 59.9
    assert b.seconds_until_available() == pytest.approx(0.1)
    now[0] = 60.0
    assert b.try_acquire()
```

### 16.5 Factory e SSE

```python
def test_factory_poll_interval_from_env():
    src = create_market_data_source(PriceCache(), env={"MASSIVE_API_KEY": "k",
                                                       "MASSIVE_POLL_INTERVAL_SECONDS": "5"})
    assert isinstance(src, MassiveDataSource) and src._interval == 5.0


class FakeRequest:
    client = None
    def __init__(self, polls_before_disconnect: int):
        self._n = polls_before_disconnect
    async def is_disconnected(self):
        self._n -= 1
        return self._n < 0


async def test_sse_snapshot_on_connect_then_only_changes():
    cache = PriceCache()
    cache.update("AAPL", 190.0)
    gen = generate_events(cache, FakeRequest(3), interval=0.01, heartbeat=999)
    assert await anext(gen) == "retry: 1000\n\n"
    first = await anext(gen)
    assert first.startswith("data: ") and '"session_change_percent"' in first
    cache.update("AAPL", 191.0)
    assert '"price":191.0' in await anext(gen)


def test_create_stream_router_twice_has_one_route_each():
    r1, r2 = create_stream_router(PriceCache()), create_stream_router(PriceCache())
    assert len(r1.routes) == 1 and len(r2.routes) == 1
```

### 16.6 E2E collegati (in `test/`, Playwright, `LLM_MOCK=true`)

Il market data è coperto da: "Fresh start: prezzi in streaming" (verificare che il prezzo di AAPL cambi
entro qualche secondo), "SSE resilience" (interrompere lo stream con `page.route` e verificare il pallino
giallo → verde e lo snapshot completo dopo la riconnessione), "Add ticker" (prezzo visibile entro 1 s con
il simulatore).

---

## 17. Riepilogo configurazione

| Parametro | Dove | Default | Descrizione |
|---|---|---|---|
| `MASSIVE_API_KEY` | env | `""` | se valorizzata → Massive, altrimenti simulatore |
| `MASSIVE_POLL_INTERVAL_SECONDS` | env | `15` | intervallo di poll Massive (min 1 s) |
| `update_interval` | `SimulatorDataSource` | `0.5` s | cadenza tick del simulatore |
| `event_probability` | `GBMSimulator` | `0.001` | prob. di shock ±2–5 % per ticker per tick |
| `dt` | `GBMSimulator` | `≈ 8.48e-8` | passo GBM in anni di borsa |
| `seed` | `GBMSimulator` / `SimulatorDataSource` | `None` | RNG deterministico (test) |
| `max_calls_per_minute` | `MassiveDataSource` | `5` se intervallo ≥ 12 s, altrimenti illimitato | budget chiamate |
| `connect_timeout` / `read_timeout` / `retries` | `RESTClient` | `5` / `10` / `1` | parametri HTTP Massive |
| `PRICE_WAIT_SECONDS` | `service.py` | `2.0` | attesa del primo prezzo su buy |
| `interval` SSE | `create_stream_router` | `0.5` s | controllo modifiche cache |
| `heartbeat` SSE | `create_stream_router` | `15` s | commento `: ping` in assenza di eventi |
| `retry` SSE | `generate_events` | `1000` ms | ritardo di riconnessione del browser |

### `__init__.py` finale

```python
"""Market data subsystem for FinAlly."""

from .cache import PriceCache
from .factory import create_market_data_source
from .interface import MarketDataSource, SyncResult
from .models import PriceUpdate
from .service import MarketDataService
from .stream import create_stream_router
from .tickers import InvalidTickerError, normalize_ticker

__all__ = [
    "PriceUpdate",
    "PriceCache",
    "MarketDataSource",
    "SyncResult",
    "MarketDataService",
    "create_market_data_source",
    "create_stream_router",
    "normalize_ticker",
    "InvalidTickerError",
]
```

---

## 18. Checklist di implementazione

Ordine consigliato (ogni passo lascia la suite verde):

1. [ ] `models.py`: `session_open_price` + `session_change_percent` in `to_dict()` (D1)
2. [ ] `cache.py`: session open persistente, no-op, timestamp monotono, `remove()` con version, `snapshot()`, `wait_for_price()`, validazione prezzi, `version` sotto lock (D1, D6, D9, D11)
3. [ ] `tickers.py`: `normalize_ticker` + `InvalidTickerError` (D8)
4. [ ] `interface.py`: `SyncResult` + `sync_tickers()` (D5)
5. [ ] `simulator.py`: simulatore creato nel costruttore, `seed`, `_retired`, fallback Cholesky (D12–D14)
6. [ ] `massive_client.py`: `to_epoch_seconds`, `parse_snapshot` (fix `sip_timestamp`), `CallBudget`, poll anticipato, scarto dei ticker rimossi, log degli errori con contatore (D2, D3, D7)
7. [ ] `factory.py`: `MASSIVE_POLL_INTERVAL_SECONDS`, parametro `env` (D4)
8. [ ] `stream.py`: router dentro la factory, snapshot iniziale, heartbeat, `generate_events` pubblico (D10)
9. [ ] `service.py`: `MarketDataService` (D5, D6)
10. [ ] `__init__.py`: nuovi export; aggiornare `backend/CLAUDE.md` e `planning/MARKET_DATA_SUMMARY.md`
11. [ ] Test §16 (Massive con `TickerSnapshot.from_dict`, non `MagicMock`); `uv run --extra dev pytest` e `ruff check`
12. [ ] `market_data_demo.py`: mostrare anche `session_change_percent`
13. [ ] Integrazione in `main.py` (§13) quando il resto del backend viene sviluppato: `python-dotenv`, lifespan, regola "sync dopo ogni modifica a watchlist/posizioni"
