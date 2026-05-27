# Agentic AI — Indian Market Commentary System

A multi-agent pipeline that fetches market data, runs seven specialised AI agents,
fuses their signals, and writes a professional **12 PM market commentary** — then
publishes it to a web dashboard, Telegram, and (optionally) X/Twitter.

> **Read this first — honest scope.**
> This repository is a **runnable MVP foundation**, not a finished fintech product.
> The full multi-agent commentary pipeline works **end-to-end out of the box** with
> zero API keys: it uses synthetic ("mock") market data and an offline template
> commentary writer. Every external dependency — real market data, a real LLM, real
> publishing — is wired behind a clean interface with a documented plug-in point, so
> you flip it from demo to production one provider at a time. The "extra features"
> (TTS, backtesting, admin panel, prediction probability) are scaffolded in the
> roadmap, not implemented. This is the skeleton you grow, deliberately kept small
> enough to read in one sitting.

---

## 1. What works right now

Clone, install, run **three commands**, and you get realistic commentary like:

> *"Nifty slips 0.12% to 24,680 in a muted midday session. Market breadth is
> marginally negative with Auto leading and Metal dragging. Option data shows a PCR
> of 0.94 with put writing building near 24,600, suggesting that level as immediate
> support…"*

…plus a Hindi version, a Twitter thread, a Telegram post, a YouTube-short script,
an AI confidence score, and a risk-desk note — all from a single pipeline run, no
keys required.

---

## 2. Architecture at a glance

```
                          ┌──────────────────────────────┐
                          │        FastAPI  (api/)        │
                          │  /commentary/generate  /ws    │
                          └───────────────┬──────────────┘
                                          │
                                 CommentaryService
                                          │
                                   Orchestrator
                                          │
   ┌──────────────────────────────────────────────────────────────────┐
   │                          AGENT PIPELINE                            │
   │                                                                    │
   │  Stage 1 (parallel ─ asyncio.gather)                               │
   │    ├─ MarketDataAgent  → indices, movers, RSI/EMA/MACD/VWAP/ATR    │
   │    ├─ SectorRotationAgent → strongest / weakest sectors            │
   │    ├─ NewsSentimentAgent  → bullish / bearish / neutral            │
   │    └─ MacroAgent          → USDINR, crude, US futures              │
   │                                                                    │
   │  Stage 2  OptionsChainAgent  → PCR, max-pain, support/resistance   │
   │  Stage 3  RiskAnalysisAgent  → volatility + intraday caution       │
   │  Stage 4  CommentaryAgent    → signal fusion → multi-format text   │
   └──────────────────────────────────────────────────────────────────┘
            │                       │                      │
      DataProvider             LLMClient             PublisherManager
   (mock | yfinance)    (mock | openai | gemini)  (Telegram | Twitter)
            │                                              │
        Indicators                                   Web dashboard (WS)
            │
   Database (SQLite default | Postgres)  ── snapshots + commentary history
```

The design choice worth knowing: each agent is a small async class behind an `Agent`
ABC, and every external service sits behind an ABC (`MarketDataProvider`, `LLMClient`,
publisher classes) resolved by a factory. That is what makes the demo→real switch a
config change rather than a rewrite, and it is also why the whole thing is testable
without a single network call. (CrewAI was deliberately *not* used — the plain-class
approach is easier to reason about and can be wrapped in CrewAI later if you want
that abstraction.)

---

## 3. Folder structure

```
agentic-market/
├── backend/
│   ├── app/
│   │   ├── core/         models, config, orchestrator, service, scheduler
│   │   ├── agents/       the 7 agents + base ABC
│   │   ├── data/         providers (mock/yfinance) + indicator maths
│   │   ├── llm/          LLM client (mock/openai/gemini)
│   │   ├── db/           SQLAlchemy async models + schema.sql
│   │   ├── publishers/   Telegram + Twitter + manager
│   │   └── api/          FastAPI app, routes, WebSocket
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   └── index.html        single-file dark trading-terminal dashboard
├── scripts/
│   └── run_once.py       CLI: run the pipeline once, print every output
├── Dockerfile
├── docker-compose.yml    api + postgres + redis
└── README.md
```

---

## 4. Quickstart (demo mode, no keys)

```bash
cd agentic-market/backend
pip install -r requirements.txt          # 1. install
cp .env.example .env                      # 2. optional — defaults already work
cd .. && PYTHONPATH=backend python scripts/run_once.py   # 3. run the pipeline once
```

To run the API + dashboard:

```bash
cd backend
PYTHONPATH=. uvicorn app.api.main:app --reload      # http://localhost:8000
```

Then open `frontend/index.html` in a browser and hit **Run Pipeline**. The dashboard
reads `/snapshot/latest` and `/commentary/latest`, subscribes to `/ws` for live
updates, and renders the ticker, commentary (EN/HI tabs), confidence meter, sector
heatmap, movers, options stats, news cards, and risk desk.

---

## 5. Environment variables

Everything has a working default; an empty `.env` runs in full demo mode.

| Variable | Default | Purpose |
|---|---|---|
| `DATA_PROVIDER` | `mock` | `mock` (synthetic) or `yfinance` (real indices/macro) |
| `LLM_PROVIDER` | `mock` | `mock` (offline template), `openai`, or `gemini` |
| `OPENAI_API_KEY` / `OPENAI_MODEL` | — / `gpt-4o-mini` | OpenAI path |
| `GEMINI_API_KEY` / `GEMINI_MODEL` | — / `gemini-1.5-flash` | Gemini path |
| `DATABASE_URL` | SQLite file | swap for `postgresql+asyncpg://…` in prod |
| `REDIS_URL` | — | optional cache |
| `TIMEZONE` / `COMMENTARY_HOUR` / `COMMENTARY_MINUTE` | `Asia/Kolkata` / `12` / `0` | cron trigger |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | — | Telegram publishing (free) |
| `TWITTER_BEARER_TOKEN` | — | X/Twitter (paid API tier) |
| `NEWS_API_KEY` | — | real news headlines |

---

## 6. Going from mock → real, one piece at a time

**Market data.** Set `DATA_PROVIDER=yfinance` to pull real NIFTY/BANKNIFTY/FINNIFTY,
USDINR, crude, and US futures from free Yahoo data. For *intraday options chain* and
true FII/DII flows you need a broker SDK — implement a new subclass of
`MarketDataProvider` in `data/providers.py` (the ABC defines exactly the methods to
fill) for **Zerodha Kite** or **AngelOne SmartAPI**. Note the NSE option-chain
endpoint is session/cookie-gated and rate-limited; a broker API is the reliable route.

**LLM.** Set `LLM_PROVIDER=openai` (or `gemini`) plus the key. The `CommentaryAgent`
already emits a structured JSON prompt and parses headline / English body / Hindi body
/ Twitter thread / Telegram post / YouTube script from the model. If the LLM call
returns empty (the mock case), it silently falls back to the deterministic template
renderer — so the pipeline never breaks.

**News.** Add `NEWS_API_KEY` and extend the news provider method; the
`NewsSentimentAgent` classifies via the LLM with a keyword heuristic as fallback.

**Publishing.** Add `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID` (create a bot through
@BotFather) and Telegram posting works immediately. X/Twitter requires the **paid**
v2 API tier; the `TwitterPublisher` currently logs the thread so you can verify
output before paying for access.

---

## 7. API reference

| Method | Route | Description |
|---|---|---|
| `GET` | `/health` | liveness check |
| `POST` | `/commentary/generate?publish=false` | run the full pipeline; set `publish=true` to push to Telegram/Twitter |
| `GET` | `/commentary/latest` | most recent commentary |
| `GET` | `/commentary/history` | past commentaries |
| `GET` | `/snapshot/latest` | full market snapshot (all agent outputs) |
| `WS` | `/ws` | live broadcast + heartbeat |

---

## 8. Database

SQLite by default (zero install). Two tables: `commentary` and `snapshots` (the full
agent payload stored as JSON). For production set `DATABASE_URL` to Postgres — the
async SQLAlchemy models are Postgres-ready and `db/schema.sql` has the reference DDL.

---

## 9. Deployment

```bash
docker compose up --build      # api on :8000 + postgres + redis, DATA_PROVIDER=yfinance
```

The APScheduler cron inside the app fires the pipeline at 12:00 IST, Mon–Fri. For a
leaner setup, drop the in-app scheduler and trigger `POST /commentary/generate?publish=true`
from an external cron / GitHub Action.

---

## 10. Roadmap — the "extra features" not yet built

These are intentionally left as next steps, each with an obvious home in the codebase:
voice commentary via **TTS** (feed `body_en` to an Edge-TTS/ElevenLabs call in a new
publisher), a **backtesting** module (replay stored snapshots and score the bias
calls), an **admin panel** (a protected set of FastAPI routes + a second dashboard
view), **market-prediction probability** (the confidence-fusion logic in
`commentary_agent.py` is the natural anchor), and richer **FII/DII** integration once
a broker provider is in place.

---

## 11. One honest note before you publish

Putting out automated market commentary publicly in India touches investment-advisory
and research-analyst rules (SEBI), so if you intend to publish to real users, look
into that and add the appropriate disclaimers — I'm flagging it, not giving legal
advice. Also budget for the paid X API if Twitter auto-posting matters to you. Neither
blocks you from building, learning, or running this privately.
