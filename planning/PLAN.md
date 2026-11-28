# FinAlly — AI Trading Workstation

## Project Specification

## 1. Vision

FinAlly (Finance Ally) is a visually stunning AI-powered trading workstation that streams live market data, lets users trade a simulated portfolio, and integrates an LLM chat assistant that can analyze positions and execute trades on the user's behalf. It looks and feels like a modern Bloomberg terminal with an AI copilot.

This is the capstone project for an agentic AI coding course. It is built entirely by Coding Agents demonstrating how orchestrated AI agents can produce a production-quality full-stack application. Agents interact through files in `planning/`.

## 2. User Experience

### First Launch

The user runs a single Docker command (or a provided start script). A browser opens to `http://localhost:8000`. No login, no signup. They immediately see:

- A watchlist of 10 default tickers with live-updating prices in a grid
- $10,000 in virtual cash
- A dark, data-rich trading terminal aesthetic
- An AI chat panel ready to assist (with the previous conversation restored, if any)

### What the User Can Do

- **Watch prices stream** — prices flash green (uptick) or red (downtick) with subtle CSS animations that fade
- **View sparkline mini-charts** — price action beside each ticker in the watchlist, accumulated on the frontend from the SSE stream since page load (sparklines fill in progressively)
- **Click a ticker** to see a larger detailed chart in the main chart area (also built from data accumulated since page load — see §10)
- **Buy and sell shares** — market orders only, instant fill at current price, no fees, no confirmation dialog
- **Monitor their portfolio** — a heatmap (treemap) showing positions sized by weight and colored by P&L, plus a P&L chart tracking total portfolio value over time
- **View a positions table** — ticker, quantity, average cost, current price, unrealized P&L, % change
- **Chat with the AI assistant** — ask about their portfolio, get analysis, and have the AI execute trades and manage the watchlist through natural language
- **Manage the watchlist** — add/remove tickers manually or via the AI chat
- **Reset the account** — restore $10,000 cash, no positions and the default watchlist (§8, `POST /api/portfolio/reset`)

### Visual Design

- **Dark theme**: backgrounds around `#0d1117` or `#1a1a2e`, muted gray borders, no pure black
- **Price flash animations**: brief green/red background highlight on price change, fading over ~500ms via CSS transitions
- **Connection status indicator**: a small colored dot (green = connected, yellow = reconnecting, red = disconnected) visible in the header
- **Professional, data-dense layout**: inspired by Bloomberg/trading terminals — every pixel earns its place
- **Desktop-first**: the target is desktop, ≥1280px wide. Tablet is best-effort (layout must not break, but no dedicated tablet design). Mobile is out of scope.

### Color Scheme
- Accent Yellow: `#ecad0a`
- Blue Primary: `#209dd7`
- Purple Secondary: `#753991` (submit buttons)

## 3. Architecture Overview

### Single Container, Single Port

```
┌─────────────────────────────────────────────────┐
│  Docker Container (port 8000)                   │
│                                                 │
│  FastAPI (Python/uv) — single uvicorn worker    │
│  ├── /api/*          REST endpoints             │
│  ├── /api/stream/*   SSE streaming              │
│  └── /*              Static file serving        │
│                      (Next.js export)           │
│                                                 │
│  SQLite database (volume-mounted)               │
│  Background tasks: market data sim/poller,      │
│                    portfolio snapshots          │
└─────────────────────────────────────────────────┘
```

- **Frontend**: Next.js with TypeScript, built as a static export (`output: 'export'`), served by FastAPI as static files
- **Backend**: FastAPI (Python), managed as a `uv` project
- **Database**: SQLite, single file at `db/finally.db` (configurable via `DB_PATH`), volume-mounted for persistence
- **Real-time data**: Server-Sent Events (SSE) — simpler than WebSockets, one-way server→client push, works everywhere
- **AI integration**: LiteLLM → OpenRouter (Cerebras for fast inference), with structured outputs for trade execution
- **Market data**: Environment-variable driven — simulator by default, real data via Massive API if key provided

### Single-Process Requirement

The price cache and all background tasks live in memory inside the FastAPI process. The app **must run with exactly one uvicorn worker** (no `--workers N`, no gunicorn multi-worker). Multiple workers would each have their own cache and simulator, producing inconsistent prices.

### Why These Choices

| Decision | Rationale |
|---|---|
| SSE over WebSockets | One-way push is all we need; simpler, no bidirectional complexity, universal browser support |
| Static Next.js export | Single origin, no CORS issues, one port, one container, simple deployment |
| SQLite over Postgres | No auth = no multi-user = no need for a database server; self-contained, zero config |
| Single Docker container | Students run one command; no docker-compose, no service orchestration |
| uv for Python | Fast, modern Python project management; reproducible lockfile; what students should learn |
| Market orders only | Eliminates order book, limit order logic, partial fills — dramatically simpler portfolio math |

---

## 4. Directory Structure

```
finally/
├── frontend/                 # Next.js TypeScript project (static export)
├── backend/                  # FastAPI uv project (Python)
│   └── app/
│       ├── market/           # Market data (done): simulator, Massive client, cache, SSE
│       └── db/               # Schema definitions, seed data, lazy-init logic
├── planning/                 # Project-wide documentation for agents
│   ├── PLAN.md               # This document
│   └── ...                   # Additional agent reference docs
├── scripts/
│   ├── start.sh              # Launch Docker container (macOS/Linux)
│   ├── stop.sh               # Stop Docker container (macOS/Linux)
│   ├── start_windows.ps1     # Launch Docker container (Windows PowerShell)
│   └── stop_windows.ps1      # Stop Docker container (Windows PowerShell)
├── test/                     # Playwright E2E tests (run from the host)
├── db/                       # Volume mount target (SQLite file lives here at runtime)
│   └── .gitkeep              # Directory exists in repo; finally.db is gitignored
├── Dockerfile                # Multi-stage build (Node → Python)
├── .env                      # Environment variables (gitignored, .env.example committed)
└── .gitignore
```

There is no `docker-compose.yml`: the start/stop scripts are the single supported way to run the container.

### Key Boundaries

- **`frontend/`** is a self-contained Next.js project. It knows nothing about Python. It talks to the backend via `/api/*` endpoints and `/api/stream/*` SSE endpoints. Internal structure is up to the Frontend Engineer agent.
- **`backend/`** is a self-contained uv project with its own `pyproject.toml`. It owns all server logic including database initialization, schema, seed data, API routes, SSE streaming, market data, and LLM integration. Internal structure is up to the Backend/Market Data agents.
- **`backend/app/db/`** contains schema SQL definitions and seed logic (inside the `app` package, consistent with `backend/app/market/`, and to avoid confusion with the top-level runtime `db/` folder). The backend lazily initializes the database at startup — creating tables and seeding default data if the SQLite file doesn't exist or is empty.
- **`db/`** at the top level is the runtime volume mount point. The SQLite file (`db/finally.db`) is created here by the backend and persists across container restarts via Docker volume. It never contains code.
- **`planning/`** contains project-wide documentation, including this plan. All agents reference files here as the shared contract.
- **`test/`** contains Playwright E2E tests. Unit tests live within `frontend/` and `backend/` respectively, following each framework's conventions.
- **`scripts/`** contains start/stop scripts that wrap Docker commands.

---

## 5. Environment Variables

```bash
# Optional: OpenRouter API key — required only for the AI chat.
# Without it the app runs fully; /api/chat returns 503 (see §9).
OPENROUTER_API_KEY=your-openrouter-api-key-here

# Optional: Massive (Polygon.io) API key for real market data
# If not set, the built-in market simulator is used (recommended for most users)
MASSIVE_API_KEY=

# Optional: Massive polling interval in seconds (default 15, suitable for the free tier)
MASSIVE_POLL_INTERVAL_SECONDS=15

# Optional: Set to "true" for deterministic mock LLM responses (testing)
LLM_MOCK=false

# Optional: SQLite file path. Default: <project root>/db/finally.db
# In the container this resolves to /app/db/finally.db
DB_PATH=
```

### Behavior

- If `MASSIVE_API_KEY` is set and non-empty → backend uses Massive REST API for market data, polling every `MASSIVE_POLL_INTERVAL_SECONDS`
- If `MASSIVE_API_KEY` is absent or empty → backend uses the built-in market simulator
- If `LLM_MOCK=true` → backend returns deterministic mock LLM responses (§9) and never calls OpenRouter
- If `OPENROUTER_API_KEY` is missing and `LLM_MOCK` is not `true` → everything works except chat, which returns `503 llm_unavailable`
- `DB_PATH`: if empty, defaults to `<project root>/db/finally.db`. A relative path is resolved against the project root, **not** the current working directory, so running the backend from `backend/` during development still writes to the top-level `db/` folder.
- `.env` location: in Docker, variables are passed via `--env-file .env`. Outside Docker, the backend loads `.env` from the project root (the parent of `backend/`) with `python-dotenv`; real environment variables take precedence over `.env` values.

---

## 6. Market Data

### Two Implementations, One Interface

Both the simulator and the Massive client implement the same abstract interface (`backend/app/market/interface.py`). The backend selects which to use based on the environment variable. All downstream code (SSE streaming, price cache, frontend) is agnostic to the source.

### Simulator (Default)

- Generates prices using geometric Brownian motion (GBM) with configurable drift and volatility per ticker
- Updates at ~500ms intervals
- Correlated moves across tickers (e.g., tech stocks move together)
- Occasional random "events" — sudden 2-5% moves on a ticker for drama
- Starts from realistic seed prices (e.g., AAPL ~$190, GOOGL ~$175, etc.); unknown tickers get a generated seed price
- Runs as an in-process background task — no external dependencies

### Massive API (Optional)

- REST API polling (not WebSocket) — simpler, works on all tiers
- Polls for the whole tracked set (see below) in one call every `MASSIVE_POLL_INTERVAL_SECONDS`
- Free tier (5 calls/min): poll every 15 seconds (default)
- Paid tiers: poll every 2-15 seconds depending on tier
- Parses REST response into the same format as the simulator
- Symbols Massive cannot price simply never appear in the cache (see "Missing prices" below)

### Tracked Tickers

The set of tickers priced by the market data source is **watchlist ∪ tickers with an open position**. Consequences:

- Removing a ticker from the watchlist while holding it keeps it priced (it disappears from the watchlist panel but stays in the positions table with live prices).
- When a position is fully sold and the ticker is not in the watchlist, it is removed from the source.
- Buying a ticker that is not in the watchlist auto-adds it to the watchlist (§8, trade rules).

### Shared Price Cache

- A single background task (simulator or Massive poller) writes to an in-memory price cache
- The cache holds, per ticker: latest price, previous price, timestamp, and **session open price** (the first price the backend saw for that ticker since process start)
- SSE streams read from this cache and push updates to connected clients
- This architecture supports future multi-user scenarios without changes to the data layer

### "Daily Change" = Session Change

There is no market open/close in the simulator, so "daily change %" is defined as **session change**: `(price − session_open_price) / session_open_price × 100`, computed by the backend and sent in the SSE payload as `session_change_percent`. Same definition for both simulator and Massive. The frontend never computes it.

> Implementation note: the current `PriceCache`/`PriceUpdate` do not yet track the session open price. Add a `session_open_price` field (set on the first update of a ticker) and `session_change_percent` to `to_dict()`.

### Missing Prices

A ticker can have no cached price (startup before the first tick, or a symbol Massive cannot price). Rules:

- Watchlist UI shows `—` for price and change.
- Trades on a ticker with no price are rejected with `price_unavailable` (after the short wait described in §8).
- Valuation (`/api/portfolio`, snapshots, LLM context) uses the position's `avg_cost` as fallback price, so total value stays stable. `/api/portfolio` flags such positions with `"price_stale": true`.

### SSE Streaming — Contract

- Endpoint: `GET /api/stream/prices`
- Long-lived SSE connection; client uses native `EventSource` API; the server sends `retry: 1000` so the browser reconnects after 1 s
- Events use the default (unnamed) event type — listen with `onmessage`
- **One batched event per tick**, containing all tracked tickers, keyed by ticker. Sent only when the cache has changed, checked every ~500ms
- **Full snapshot on connect**: the first event after connecting contains every cached ticker, so the UI is populated immediately
- Payload (`data:` line, JSON):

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

| Field | Type | Meaning |
|---|---|---|
| `ticker` | string | Symbol, uppercase |
| `price` | number | Latest price |
| `previous_price` | number | Price at the previous update |
| `timestamp` | number | **Unix epoch seconds (float, UTC)** — the one exception to the ISO-8601 rule (§7), because it is what the existing stream emits and what Lightweight Charts consumes directly |
| `change` | number | `price − previous_price` |
| `change_percent` | number | Tick-to-tick % change (used for flash direction) |
| `direction` | `"up"` \| `"down"` \| `"flat"` | Tick direction |
| `session_change_percent` | number | Session change % shown as "daily change" (to be added, see above) |

---

## 7. Database

### SQLite with Lazy Initialization

The backend checks for the SQLite database at startup. If the file doesn't exist or tables are missing, it creates the schema and seeds default data. This means:

- No separate migration step
- No manual database setup
- Fresh Docker volumes start with a clean, seeded database automatically

### Conventions

- **Timestamps**: all `TEXT` timestamps are ISO 8601 in UTC with a `Z` suffix (e.g. `2026-11-28T14:03:12.481Z`). The same format is used in every REST response. (Only the SSE `timestamp` is epoch seconds — see §6.)
- **Money**: `cash_balance` is rounded to cents (2 decimals) after every trade to avoid float drift.
- **Quantities**: fractional shares supported, stored rounded to 4 decimals.
- **`user_id`**: every table has a `user_id` column defaulting to `"default"` — hardcoded for now (single-user) but enables future multi-user support. **Exception:** `users_profile`, whose `id` *is* the user id; do not add a separate `user_id` column there.

### Schema

**users_profile** — User state (cash balance)
- `id` TEXT PRIMARY KEY (default: `"default"`) — this is the user id
- `cash_balance` REAL (default: `10000.0`)
- `created_at` TEXT (ISO timestamp)

**watchlist** — Tickers the user is watching
- `user_id` TEXT (default: `"default"`)
- `ticker` TEXT
- `added_at` TEXT (ISO timestamp)
- PRIMARY KEY `(user_id, ticker)`

**positions** — Current holdings (one row per ticker per user)
- `user_id` TEXT (default: `"default"`)
- `ticker` TEXT
- `quantity` REAL (fractional shares supported)
- `avg_cost` REAL
- `updated_at` TEXT (ISO timestamp)
- PRIMARY KEY `(user_id, ticker)`

Composite primary keys (no surrogate UUID) make upserts trivial: `INSERT … ON CONFLICT(user_id, ticker) DO UPDATE …`.

**trades** — Trade history (append-only log)
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `ticker` TEXT
- `side` TEXT (`"buy"` or `"sell"`)
- `quantity` REAL (fractional shares supported)
- `price` REAL
- `executed_at` TEXT (ISO timestamp)

**portfolio_snapshots** — Portfolio value over time (for P&L chart). Recorded every 30 seconds by a background task, and immediately after each trade execution.
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `total_value` REAL
- `recorded_at` TEXT (ISO timestamp)
- Retention: the snapshot task deletes rows older than **7 days** (checked at startup and once per hour). `GET /api/portfolio/history` returns the last 24 h by default.

**chat_messages** — Conversation history with LLM
- `id` TEXT PRIMARY KEY (UUID)
- `user_id` TEXT (default: `"default"`)
- `role` TEXT (`"user"` or `"assistant"`)
- `content` TEXT (for assistant messages: the final text shown to the user, including any appended execution notes — §9)
- `actions` TEXT (JSON — results of trades and watchlist changes, same shape as `actions` in the `/api/chat` response; null for user messages)
- `created_at` TEXT (ISO timestamp)

### Default Seed Data

- One user profile: `id="default"`, `cash_balance=10000.0`
- Ten watchlist entries: AAPL, GOOGL, MSFT, AMZN, TSLA, NVDA, META, JPM, V, NFLX

---

## 8. API Endpoints

### Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/stream/prices` | SSE stream of live price updates (contract in §6) |
| GET | `/api/portfolio` | Current positions, cash balance, total value, unrealized P&L |
| POST | `/api/portfolio/trade` | Execute a market order: `{ticker, quantity, side}` |
| GET | `/api/portfolio/history` | Portfolio value snapshots (for P&L chart) |
| POST | `/api/portfolio/reset` | Reset cash, positions, trades, snapshots, chat and watchlist to defaults |
| GET | `/api/watchlist` | Current watchlist tickers |
| POST | `/api/watchlist` | Add a ticker: `{ticker}` |
| DELETE | `/api/watchlist/{ticker}` | Remove a ticker |
| POST | `/api/chat` | Send a message, receive complete JSON response (message + executed actions) |
| GET | `/api/chat/history` | Persisted conversation, oldest first |
| GET | `/api/health` | Health check (for Docker/deployment) |

### Common Rules

**Ticker normalization & validation** (applies to every endpoint that accepts a ticker, including LLM actions):
- Trim whitespace and uppercase.
- Must match `^[A-Z][A-Z.]{0,9}$` (1–10 chars, letters and dots, e.g. `BRK.B`). Otherwise `422 invalid_ticker`.
- Whether the symbol actually exists is not checked up front: the simulator prices anything, and a symbol Massive cannot price simply has no price (§6, "Missing prices").

**Error format** — every non-2xx response has this body:

```json
{ "error": "insufficient_cash", "detail": "Need $1,905.20, available $1,200.00" }
```

| Status | When | `error` codes |
|---|---|---|
| 400 | Business-rule violation | `insufficient_cash`, `insufficient_shares` |
| 404 | Resource not found | `not_in_watchlist`, `price_unavailable` |
| 422 | Malformed input | `invalid_ticker`, `invalid_quantity`, `invalid_side`, `validation_error` |
| 502 | LLM call failed (timeout, bad response after retry) | `llm_error` |
| 503 | LLM not configured | `llm_unavailable` |

FastAPI's default validation errors must be converted to this format (`validation_error`).

### Portfolio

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

- `current_price` falls back to `avg_cost` when no price is cached (`price_stale: true`).
- The header's live total value is **computed on the frontend**: positions from this endpoint × latest SSE prices + cash. The frontend re-fetches `/api/portfolio` after every trade (manual or via chat) and after a reset.

**`POST /api/portfolio/trade`** — body `{"ticker": "AAPL", "quantity": 10, "side": "buy"}` → 200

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

Trade rules:
- `side` is `"buy"` or `"sell"`, otherwise `422 invalid_side`.
- `quantity` must be > 0 and is rounded to 4 decimals; `0` after rounding → `422 invalid_quantity`.
- Fill price = current cached price. Cost/proceeds rounded to cents.
- **Buy of a ticker not in the watchlist**: the ticker is auto-added to the watchlist (and thus to the market data source); the backend waits up to 2 s for a first price. If none arrives → `404 price_unavailable` (the ticker stays in the watchlist).
- **Sell** requires an existing position with enough shares, otherwise `400 insufficient_shares`. If the remaining quantity is `< 1e-6`, the position row is deleted.
- Buy with not enough cash → `400 insufficient_cash`.
- `avg_cost` on buy = weighted average; unchanged on sell.
- Every successful trade appends to `trades` and records a portfolio snapshot.

**`GET /api/portfolio/history?hours=24`** → 200 (`hours` optional, default 24, max 168)

```json
{
  "snapshots": [
    { "recorded_at": "2026-11-28T13:00:00.000Z", "total_value": 10000.00 },
    { "recorded_at": "2026-11-28T13:00:30.000Z", "total_value": 10012.40 }
  ]
}
```

**`POST /api/portfolio/reset`** → 200 `{"status": "ok"}`. Deletes positions, trades, snapshots and chat messages; sets cash to 10,000; restores the default watchlist; resyncs the tracked tickers. Always enabled — it is fake money, and E2E tests rely on it to start from a known state.

### Watchlist

**`GET /api/watchlist`** → 200

```json
{ "tickers": [ { "ticker": "AAPL", "added_at": "2026-11-28T12:00:00.000Z" } ] }
```

Prices are deliberately **not** included: they arrive via the SSE snapshot on connect (§6).

**`POST /api/watchlist`** — body `{"ticker": "pypl"}` → 200

```json
{ "ticker": "PYPL", "added": true }
```

Idempotent: adding a ticker already present returns 200 with `"added": false`. The ticker is added to the market data source immediately.

**`DELETE /api/watchlist/{ticker}`** → 200 `{"ticker": "PYPL", "removed": true}`. Not in the watchlist → `404 not_in_watchlist`. If a position is open, the ticker stays priced (§6, "Tracked tickers").

### Chat

**`POST /api/chat`** — body `{"message": "Buy 5 NVDA"}` → 200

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

- `status` is `"executed"` or `"failed"`; for failures `error` holds the error code (e.g. `"insufficient_cash"`) and `price` is null.
- Errors: `503 llm_unavailable`, `502 llm_error` (see §9). The user message is still stored in both cases.

**`GET /api/chat/history?limit=50`** → 200 (`limit` optional, default 50, max 200)

```json
{
  "messages": [
    { "id": "…", "role": "user", "content": "Buy 5 NVDA", "actions": null, "created_at": "…" },
    { "id": "…", "role": "assistant", "content": "Done — …", "actions": { "trades": [], "watchlist_changes": [] }, "created_at": "…" }
  ]
}
```

The chat panel loads this on page load, so the conversation survives a reload.

### System

**`GET /api/health`** → 200 `{"status": "ok"}`

---

## 9. LLM Integration

When writing code to make calls to LLMs, use cerebras-inference skill to use LiteLLM via OpenRouter to the `openrouter/openai/gpt-oss-120b` model with Cerebras as the inference provider. Structured Outputs should be used to interpret the results.

There is an OPENROUTER_API_KEY in the .env file in the project root.

### How It Works

When the user sends a chat message, the backend:

1. Stores the user message in `chat_messages`
2. Loads the user's current portfolio context (cash, positions with P&L, watchlist with live prices, total portfolio value — same valuation rules as `/api/portfolio`)
3. Loads the **last 20 messages** of conversation history from `chat_messages`
4. Constructs a prompt with a system message, portfolio context, conversation history, and the user's new message
5. Calls the LLM via LiteLLM → OpenRouter, requesting structured output, using the cerebras-inference skill (timeout: 30 s)
6. Parses and validates the complete structured JSON response
7. Auto-executes watchlist changes and trades (order below)
8. Appends a deterministic note for every failed action to the message
9. Stores the final message and the action results in `chat_messages`
10. Returns the complete JSON response to the frontend (no token-by-token streaming — Cerebras inference is fast enough that a loading indicator is sufficient)

### Structured Output Schema

The LLM is instructed to respond with JSON matching this schema. All three fields are **required**; `trades` and `watchlist_changes` may be empty arrays (strict structured outputs need every field present, and it keeps the parser simple):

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

- `message`: the conversational text shown to the user
- `trades`: trades to auto-execute; `side` is `"buy"` or `"sell"`, `quantity` > 0. Each trade goes through exactly the same validation as `POST /api/portfolio/trade`
- `watchlist_changes`: `action` is `"add"` or `"remove"`; same rules as the watchlist endpoints

### Auto-Execution

Trades specified by the LLM execute automatically — no confirmation dialog. This is a deliberate design choice:
- It's a simulated environment with fake money, so the stakes are zero
- It creates an impressive, fluid demo experience
- It demonstrates agentic AI capabilities — the core theme of the course

**Ordering and atomicity**: actions are executed **independently** (partial success allowed, no rollback), in this order:
1. Watchlist changes, in the order given
2. Sells, in the order given (so a rebalance frees cash first)
3. Buys, in the order given

Each result (executed or failed, with error code) is recorded in `actions`.

**Failure notes**: the message is generated *before* execution, so the LLM cannot know whether a trade succeeded. Instead of a second LLM call, the backend appends one deterministic line per failed action to the message, e.g.:

```
⚠ Trade failed: buy 10 AAPL — insufficient_cash
⚠ Watchlist change failed: remove XYZ — not_in_watchlist
```

The frontend also renders each action inline as a confirmation (green for executed, red for failed).

### Error Handling

- `OPENROUTER_API_KEY` missing (and `LLM_MOCK` not true) → `503 llm_unavailable`, detail "AI chat is not configured. Set OPENROUTER_API_KEY in .env."
- Timeout or provider error → `502 llm_error`
- Response that does not validate against the schema → **one retry**; if it fails again → `502 llm_error`
- In all error cases no action is executed; the chat panel displays the `detail` text as an error bubble. The rest of the app is unaffected.

### System Prompt Guidance

The LLM should be prompted as "FinAlly, an AI trading assistant" with instructions to:
- Analyze portfolio composition, risk concentration, and P&L
- Suggest trades with reasoning
- Execute trades when the user asks or agrees
- Manage the watchlist proactively
- Be concise and data-driven in responses
- Always respond with valid structured JSON

### LLM Mock Mode

When `LLM_MOCK=true`, the backend returns deterministic mock responses instead of calling OpenRouter. This enables:
- Fast, free, reproducible E2E tests
- Development without an API key
- CI/CD pipelines

Mock responses are chosen by the **first matching rule** on the lowercased user message; the resulting actions go through normal execution:

| User message contains | `message` | `trades` | `watchlist_changes` |
|---|---|---|---|
| `buy` | `"Mock: buying 1 AAPL."` | `[{"ticker":"AAPL","side":"buy","quantity":1}]` | `[]` |
| `sell` | `"Mock: selling 1 AAPL."` | `[{"ticker":"AAPL","side":"sell","quantity":1}]` | `[]` |
| `watch` | `"Mock: adding PYPL to your watchlist."` | `[]` | `[{"ticker":"PYPL","action":"add"}]` |
| anything else | `"Mock: I am FinAlly, your AI trading assistant."` | `[]` | `[]` |

---

## 10. Frontend Design

### Layout

The frontend is a single-page application with a dense, terminal-inspired layout. The specific component architecture and layout system is up to the Frontend Engineer, but the UI should include these elements:

- **Watchlist panel** — grid/table of watched tickers with: ticker symbol, current price (flashing green/red on change), daily change % (`session_change_percent` from SSE), and a sparkline mini-chart (accumulated from SSE since page load). `—` when no price yet.
- **Main chart area** — larger chart for the currently selected ticker, with at minimum price over time. Clicking a ticker in the watchlist selects it here. Data is the same in-browser buffer used for sparklines, accumulated since page load for every ticker (so after a minute on the page any ticker already has history). No backend price-history endpoint.
- **Portfolio heatmap** — treemap visualization where each rectangle is a position, sized by portfolio weight, colored by P&L (green = profit, red = loss)
- **P&L chart** — line chart showing total portfolio value over time, using `GET /api/portfolio/history`
- **Positions table** — tabular view of all positions: ticker, quantity, avg cost, current price, unrealized P&L, % change
- **Trade bar** — simple input area: ticker field, quantity field, buy button, sell button. Market orders, instant fill. Errors shown inline from the `detail` field.
- **AI chat panel** — docked/collapsible sidebar. Loads `GET /api/chat/history` on page load. Message input, scrolling conversation history, loading indicator while waiting for LLM response. Trade executions and watchlist changes shown inline as confirmations (executed/failed).
- **Header** — portfolio total value (computed live on the frontend from positions × SSE prices + cash), connection status indicator, cash balance, reset button

### Technical Notes

- Use `EventSource` for SSE connection to `/api/stream/prices` (contract in §6). Map `EventSource` states to the status dot: `OPEN` → green, `CONNECTING` → yellow, `CLOSED` → red.
- Keep a bounded in-memory buffer per ticker (e.g. last 1,000 points) to feed sparklines and the main chart.
- **Charts**: [Lightweight Charts](https://github.com/tradingview/lightweight-charts) (canvas) for the main price chart and the P&L chart. Sparklines and the treemap are plain SVG/CSS components (Lightweight Charts has no treemap; a full charting library is overkill for sparklines).
- Price flash effect: on receiving a new price, briefly apply a CSS class with background color transition, then remove it
- All API calls go to the same origin (`/api/*`) — no CORS configuration needed
- Tailwind CSS for styling with a custom dark theme
- Target viewport: ≥1280px wide; tablet best-effort (§2)

---

## 11. Docker & Deployment

### Multi-Stage Dockerfile

```
Stage 1: Node 20 slim
  - Copy frontend/
  - npm install && npm run build (produces static export)

Stage 2: Python 3.12 slim
  - Install uv
  - Copy backend/
  - uv sync (install Python dependencies from lockfile)
  - Copy frontend build output into a static/ directory
  - Expose port 8000
  - CMD: uvicorn app.main:app --host 0.0.0.0 --port 8000   (single worker — see §3)
```

FastAPI serves the static frontend files and all API routes on port 8000:
- All API routers (`/api/*`, `/api/stream/*`) are registered **before** the static mount.
- The static export is mounted last at `/` with `StaticFiles(directory="static", html=True)`, so `/` serves `index.html`.
- Unknown `/api/*` paths return a JSON 404 in the common error format, never `index.html`.

### Docker Volume

The SQLite database persists via a named Docker volume:

```bash
docker run -v finally-data:/app/db -p 8000:8000 --env-file .env finally
```

The volume is mounted at `/app/db`, which is the default `DB_PATH` location inside the container. The backend writes `finally.db` there.

### Start/Stop Scripts

**`scripts/start.sh`** (macOS/Linux):
- Builds the Docker image if not already built (or if `--build` flag passed)
- Runs the container with the volume mount, port mapping, and `.env` file
- Prints the URL to access the app
- Optionally opens the browser

**`scripts/stop.sh`** (macOS/Linux):
- Stops and removes the running container
- Does NOT remove the volume (data persists)

**`scripts/start_windows.ps1`** / **`scripts/stop_windows.ps1`**: PowerShell equivalents for Windows.

All scripts should be idempotent — safe to run multiple times.

### Optional Cloud Deployment

The container is designed to deploy to AWS App Runner, Render, or any container platform. A Terraform configuration for App Runner may be provided in a `deploy/` directory as a stretch goal, but is not part of the core build. The platform must run a single instance (§3).

---

## 12. Testing Strategy

### Unit Tests (within `frontend/` and `backend/`)

**Backend (pytest)**:
- Market data: simulator generates valid prices, GBM math is correct, Massive API response parsing works, both implementations conform to the abstract interface, session change % is correct
- Portfolio: trade execution logic, P&L calculations, edge cases (selling more than owned, buying with insufficient cash, selling at a loss, selling down to ~0, buying a ticker not in the watchlist, missing price fallback)
- LLM: structured output parsing handles all valid schemas, graceful handling of malformed responses (retry then 502), trade validation within chat flow, action ordering (sells before buys), failure notes, mock rules
- API routes: correct status codes, response shapes, common error format, ticker normalization

**Frontend (React Testing Library or similar)**:
- Component rendering with mock data
- Price flash animation triggers correctly on price changes
- Watchlist CRUD operations
- Portfolio display calculations (live total value from SSE prices)
- Chat message rendering, history loading, inline action confirmations and loading state

### E2E Tests (in `test/`)

**Infrastructure**: Playwright runs on the host (`npx playwright test` from `test/`) against the app container started by the normal start script with `LLM_MOCK=true`. No dedicated Playwright container and no `docker-compose.test.yml` — browser dependencies stay out of the production image either way.

**Isolation**: each test (or test file) calls `POST /api/portfolio/reset` in its setup, so tests do not depend on each other or on a fresh volume.

**Key Scenarios**:
- Fresh start: default watchlist appears, $10k balance shown, prices are streaming
- Add and remove a ticker from the watchlist
- Buy shares: cash decreases, position appears, portfolio updates
- Sell shares: cash increases, position updates or disappears
- Portfolio visualization: heatmap renders with correct colors, P&L chart has data points
- AI chat (mocked): "buy" message → response shown, AAPL trade confirmation appears inline, position appears; reload → history restored
- SSE resilience: disconnect and verify reconnection

---

## 13. Decision Log

*Document review of 2026-11-26 raised 27 questions/clarifications and 8 simplification opportunities. All were resolved on 2026-11-28 and integrated into the sections above. This log records where each decision lives.*

| # | Topic | Decision | Section |
|---|---|---|---|
| 1 | "Daily change %" reference | Session change vs. first price seen by the backend; sent as `session_change_percent` | §6 |
| 2 | Which tickers are priced | Watchlist ∪ open positions | §6 |
| 3 | Trading a ticker not in the watchlist | Buy auto-adds it, waits ≤2 s for a price, else `price_unavailable` | §8 |
| 4 | Ticker validation | Trim + uppercase, `^[A-Z][A-Z.]{0,9}$`, idempotent add | §8 |
| 5 | LLM message vs. failed trades | Deterministic failure notes appended by the backend | §9 |
| 6 | Multiple LLM trades | Independent; watchlist → sells → buys | §9 |
| 7 | Chat history | `GET /api/chat/history`; last 20 messages in the prompt | §8, §9 |
| 8 | Reset | `POST /api/portfolio/reset`, always enabled; used by E2E | §8, §12 |
| 9 | LLM unavailable | 503 / 502 with readable detail; one retry; key optional | §5, §9 |
| 10 | Response shapes & errors | JSON examples, common error format, status codes | §8 |
| 11 | SSE format | Documented existing contract (batched, snapshot on connect) | §6 |
| 12 | Live total value | Computed on the frontend; re-fetch after trades | §8, §10 |
| 13 | Missing price valuation | Fallback to `avg_cost`, `price_stale` flag | §6, §8 |
| 14 | Quantities & precision | > 0, 4 decimals, epsilon `1e-6`, cash to cents | §7, §8 |
| 15 | Snapshot growth | 7-day retention; history default 24 h | §7, §8 |
| 16 | Single process | Exactly one uvicorn worker | §3, §11 |
| 17 | DB path dev vs. container | `DB_PATH` resolved against project root; `.env` from project root | §5 |
| 18 | Schema code location | `backend/app/db/` | §4 |
| 19 | Static file serving | Routers first, `StaticFiles(html=True)` last | §11 |
| 20 | `users_profile.user_id` | Explicit exception: `id` is the user id | §7 |
| 21 | Timestamps | ISO 8601 UTC everywhere, except SSE epoch seconds | §6, §7 |
| 22 | Massive poll interval | `MASSIVE_POLL_INTERVAL_SECONDS` (default 15) | §5 |
| 23 | Chart library | Lightweight Charts + SVG/CSS sparklines and treemap | §10 |
| 24 | Main chart history | Accepted: since page load, no backend endpoint | §10 |
| 25 | LLM mock behaviour | Keyword rules table | §9 |
| 26 | Schema strictness | All fields required, arrays may be empty | §9 |
| 27 | Tablet | Desktop ≥1280px target, tablet best-effort | §2 |
| S1 | Surrogate UUIDs | Composite PK on `watchlist`, `positions` | §7 |
| S2 | docker-compose vs. scripts | `docker-compose.yml` dropped | §4 |
| S3 | Script names | `start.sh` / `stop.sh` | §4, §11 |
| S4 | E2E infrastructure | Playwright on the host, no test container | §12 |
| S5 | Chat failure notes | Deterministic (same as #5) | §9 |
| S6 | Daily change | Session change (same as #1) | §6 |
| S7 | Slim `GET /api/watchlist` | Tickers only; prices from SSE | §8 |
| S8 | Snapshot history cap | 7-day retention, 24 h default window | §7 |
