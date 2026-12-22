# FinBoard

Compare indices, ETFs and currencies on one dashboard.

**[Get started](#getting-started)** · [Español](docs/README.es.md) · [Contact](https://github.com/Santiagoc57/Finboard/issues/new?title=Contact%20%7C%20FinBoard) · [![CI](https://github.com/Santiagoc57/Finboard/actions/workflows/ci.yml/badge.svg)](https://github.com/Santiagoc57/Finboard/actions/workflows/ci.yml)

**Try it.** Start the FastAPI backend and the Next.js frontend. Check `localhost:8000/docs`, then open `localhost:3000` and compare the timestamps for two instruments. Public feeds may be delayed or incomplete.

<img src="docs/assets/social-preview.png" width="480" alt="FinBoard · Markets · Data visualization">

FinBoard pulls market data from free sources (FRED, Stooq and Yahoo Finance), lines everything up in one table with
sparklines and KPIs, and lets you open any instrument in a Yahoo-style detail page. An analysis view adds portfolio
tools such as a Markowitz efficient frontier, and an AI assistant (Gemini, with your own key) answers questions about
what is on screen.

> [!NOTE]
> This is a personal research tool, not investment advice. Data comes from public sources and can be delayed or
> incomplete.

## Features

| Feature | Description |
| --- | --- |
| **Indices & ETFs / Currencies** | Two markets with a snapshot table or a matrix by period, sparklines colored by their real slope, and KPI cards (biggest gain and loss in 24 h, active alerts, system status). |
| **Filters as chips** | Range, timeframe, frequency, instrument and refresh, remembered per market. |
| **Live refresh progress** | `POST /api/fetch/stream` (Server-Sent Events) reports progress instrument by instrument. A TTL cache avoids repeated calls. |
| **Detail page** | One instrument at a time with its chart and stats, including custom sources and symbols. |
| **Analysis** | Portfolio view with summary and matrix tables, line charts and a **Markowitz** efficient frontier where you can pin a portfolio. |
| **AI assistant** | Ask about the data in view; it uses Gemini with the key stored in Settings. |
| **Add instruments** | Add your own tickers from a modal. |
| **Export** | Excel export that respects your filters, and PDF export of views. |
| **Settings** | FRED key and API providers, stored on the backend. |

## How it works

```mermaid
flowchart LR
  ui["Next.js frontend<br/>/indices-etfs · /monedas · /detalle · /analisis · /ajustes"]
  api["FastAPI backend<br/>/api/fetch · /api/fetch/stream · /api/detail · /api/export · /api/settings"]
  cache[("TTL cache")]
  fred["FRED"]
  stooq["Stooq"]
  yahoo["Yahoo Finance"]
  gem["Gemini<br/>(your key)"]
  ui -->|"REST + SSE"| api
  api --> cache
  api --> fred & stooq & yahoo
  ui --> gem
  api -->|"xlsx"| ui
```

A legacy single-file Streamlit version (`app.py`) is kept as a fallback prototype.

## Getting started

### Backend

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
export FRED_KEY="..."            # optional but recommended
uvicorn backend.app.main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
cp .env.example .env.local       # NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
npm run dev
```

Open `http://localhost:3000` (frontend) and `http://localhost:8000/docs` (API docs).

| Variable | Where | What it is |
| --- | --- | --- |
| `FRED_KEY` | backend | FRED API key (can also be set in Settings) |
| `GEMINI_API_KEY` | backend | optional, for the AI assistant (can also be set in Settings) |
| `FETCH_CACHE_TTL_SECONDS`, `FETCH_CACHE_MAX_ITEMS` | backend | cache tuning |
| `NEXT_PUBLIC_API_BASE_URL` | frontend | backend URL |

### Useful commands

```bash
python -m pytest -q backend/tests    # run from the root with the virtual environment active
npm --prefix frontend run test       # frontend tests (Vitest)
npm --prefix frontend run dev:reset  # clean .next and start dev
```

## Deploy

- **Backend on Render** (free plan): root `backend`, build `pip install -r requirements.txt`, start
  `uvicorn app.main:app --host 0.0.0.0 --port $PORT`, and set `FRED_KEY`. Free services sleep when idle, so the
  first request can be slow.
- **Frontend on Netlify**: deploy `frontend/` and set `NEXT_PUBLIC_API_BASE_URL` to the Render URL.

The Spanish README has the exact commands and a note on moving the API into Next.js routes to drop the separate
backend.

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | health check |
| `GET` | `/api/assets?market=indices_etfs\|monedas` | instruments per market |
| `POST` | `/api/fetch` | prices and returns |
| `POST` | `/api/fetch/stream` | the same, with progress (SSE) |
| `POST` | `/api/detail` | one instrument |
| `POST` | `/api/export` | Excel file |
| `GET` / `POST` | `/api/settings` | keys and providers |

## Project structure

```text
backend/app/        FastAPI app, schemas, config
backend/app/services market data, fetch cache, settings store
backend/tests/      pytest
frontend/app/       pages: indices-etfs, monedas, detalle, analisis, ajustes
frontend/components dashboard, tables, charts, Markowitz, AI assistant, export
app.py              legacy Streamlit prototype
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Contact and contributions

Interested in FinBoard or a collaboration? [Feel free to contact me on GitHub](https://github.com/Santiagoc57/Finboard/issues/new?title=Contact%20%7C%20FinBoard).

[Report a bug](https://github.com/Santiagoc57/Finboard/issues/new?template=bug.md) or [suggest a feature](https://github.com/Santiagoc57/Finboard/issues/new?template=feature.md). For a first contribution, try the setup guide and send a correction for any step that was unclear.

Issues are public. Leave out personal data and credentials. If this helped, consider a star or [explore my other projects](https://github.com/Santiagoc57?tab=repositories).
