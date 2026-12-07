# PolyMind AI — Polymarket copy-trading SaaS in Telegram

A subscription service that mirrors trades of proven profitable Polymarket wallets onto subscribers' own wallets, fully managed from Telegram. It ran on real user funds and reached about 20 paying subscribers before the project was closed (the business partners left).

> Built at Nexa AI (co-founder, product and architecture), May – Aug 2026.

## How it works

```
Celery beat ──► poll_tracked_wallets (every ~15 s)
                  │  fetch recent fills of each whitelisted wallet (Polymarket Data API)
                  │  aggregate sliced BUY fills per market/outcome
                  │  filters: fresh trade, min size, fast-resolving liquid market
                  ▼
               signal ──► risk gates ──► position sizing ──► CLOB V2 order per subscriber
                  │
                  └──► AI analysis (LLM, strict JSON schema) ──► Telegram notification
                                                                  
manage_positions ──► hold to resolution ──► auto-redeem on-chain ──► back to collateral
```

- **Wallet discovery and scoring** — a whitelist of "donor" wallets is built and re-scored from leaderboard and on-chain history (`core/wallet_discovery.py`, `core/wallet_score.py`, `core/donor_scout.py`).
- **Signal detection** — Polymarket splits one large order into many small fills; they are aggregated before deciding to copy, with debounce so users are not spammed (`worker/tasks/poll_tracked_wallets.py`).
- **Risk controls** — pure, unit-tested gates: total exposure cap, per-event correlation cap, drawdown circuit breaker, daily loss limit, max trades per day (`core/risk.py`).
- **Position sizing** — fractional Kelly with a fixed per-trade cap and exchange-minimum fallback (`core/sizing.py`).
- **AI analysis** — an LLM returns only a risk score and structured fields via `json_schema`; the label and emoji shown to the user are derived deterministically from the score, so they can never contradict each other (`worker/tasks/ai_filter.py`, `core/risk_label.py`).
- **Execution and settlement** — orders through Polymarket CLOB V2, position state machine, stop-loss, auto-redeem of resolved markets (`worker/tasks/execute_copy.py`, `worker/tasks/manage_positions.py`).
- **Shadow engine** — a read-only paper-trading engine that replays signals with virtual execution to test strategy changes before they touch real money (`worker/shadow_engine.py`, `core/shadow_model.py`).
- **Telegram bots** — user bot (deposit, withdraw, settings, positions, P&L) and a separate admin bot (subscriptions, access codes, wallets) (`api/routers/`).

## Stack

Python 3.12 · FastAPI · python-telegram-bot · Celery (gevent pool) + Redis · Supabase (Postgres) · web3.py · Polymarket CLOB V2 · OpenAI API · Docker Compose

## Project layout

```
api/          FastAPI app, Telegram user and admin bots
core/         domain logic: trading clients, risk, sizing, scoring, DB access
worker/       Celery tasks: polling, execution, position management, AI analysis
migrations/   SQL schema migrations (Supabase)
scripts/      one-off audits and diagnostics used during production support
tests/        unit tests for pure logic (risk, sizing, order fills, shadow model)
```

## Running locally

```bash
cp .env.example .env          # fill in your own keys
docker compose up --build     # api, worker, beat (exactly one replica), redis
pytest                        # unit tests
```

Trading must run from a region where Polymarket is available.

## Notes

The service was custodial (it held encrypted user keys), so most engineering time went into safety: idempotent order execution, deduplication across processes, risk gates that fail closed, and root-cause analyses of every production incident (documented in `CURSOR.md`).
