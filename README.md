# FX Sentiment Analysis Engine

> Real-time NLP-powered sentiment dashboard for Forex markets — Python · Dash · Plotly · Anthropic API

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python&logoColor=white)
![Dash](https://img.shields.io/badge/Dash-Plotly-008DE4?style=flat&logo=plotly&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)
![Status](https://img.shields.io/badge/Status-Production--ready-brightgreen?style=flat)

---

## What it does

Instead of reading 50 financial news articles every morning, open this dashboard and immediately know:

- Which currencies have **bullish or bearish news flow** right now
- Whether **sentiment is leading or lagging price movement**
- Which **high-impact events** (FOMC, NFP, CPI) are driving the signal

The engine collects news from 9 real-time RSS sources, scores each article through a cascade of NLP models, aggregates directional scores per currency, and displays everything in an interactive dark-themed dashboard — refreshed every 30 seconds.

---

## Architecture overview

```
RSS Feeds (9 sources)
        │
        ▼
┌─────────────────────────────┐
│     NLP Cascade Pipeline    │
│  FinBERT → OpenAI → VADER   │
│         → TextBlob          │
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│   Weighted Scoring Engine   │
│  • Time decay (half-life 4h)│
│  • Source credibility weight│
│  • High-impact event boost  │
│  • Normalized to [-5, +5]   │
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐        ┌──────────────────┐
│       SQLite Database       │◄───────│   Price Feed     │
│  articles · scores · prices │        │ OANDA → MT5 →    │
└─────────────┬───────────────┘        │    yfinance      │
              │                        └──────────────────┘
              ▼
┌─────────────────────────────┐
│   Dash / Plotly Dashboard   │
│       localhost:8052        │
└─────────────────────────────┘
```

---

## Dashboard — 8 interactive charts

| # | Chart | Description |
|---|-------|-------------|
| 1 | **Sentiment Gauges** | Radial gauge per currency (-5 → +5), color-coded bull/bear |
| 2 | **Directional Bars** | Horizontal comparison of all currency scores |
| 3 | **Score History** | Time-series curve with high-impact event markers (⭐) |
| 4 | **Price vs Sentiment** | 3-panel: price / sentiment bars / momentum % |
| 5 | **Stacked Area** | Hourly volume of bullish / neutral / bearish articles |
| 6 | **Article Scatter** | Each point = 1 article · X=time · Y=NLP score · color=currency |
| 7 | **Bubble Chart** | Currency map: sentiment × price variation × article volume |
| 8 | **NLP Distribution** | Histogram of all scores with high-impact average line |

All charts include:
- ⛶ **Fullscreen mode** (native browser API)
- **ℹ Info panel** explaining how to read each chart
- **Time selectors** 1h / 4h / 12h / 24h where applicable

---

## NLP Pipeline — cascade logic

```python
# Priority order — falls back automatically if model unavailable
FinBERT  →  confidence > 0.5  →  use result
OpenAI   →  confidence > 0.4  →  use result
VADER    →  confidence > 0.2  →  use result
TextBlob →  confidence > 0.1  →  use result
```

**FinBERT** (`ProsusAI/finbert`) is a BERT model fine-tuned on financial text — significantly more accurate than general-purpose sentiment models for news about central banks, inflation, and economic indicators.

---

## Scoring formula

For each currency, scores are aggregated with exponential time decay:

```
score(t) = Σ  sentiment_i × relevance_i × source_weight_i × e^(-λ × Δt)

where λ = ln(2) / 4h   (half-life = 4 hours)
```

High-impact events (FOMC, NFP, CPI, rate decisions) receive a **×1.5 boost**.  
Final score is normalized to **[-5, +5]**.

---

## Tech stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.11+ |
| Dashboard | Dash 2.x + Plotly |
| NLP | `transformers` (FinBERT), `openai`, `nltk` (VADER), `textblob` |
| Scheduling | APScheduler |
| RSS | feedparser |
| Price data | OANDA API / MetaTrader 5 / yfinance |
| Storage | SQLite (local, no external DB needed) |
| HTTP | requests |
| Data | pandas, numpy |
| UI | Dash Bootstrap Components |

---

## Currencies covered

`EUR` · `GBP` · `USD` · `JPY` · `CHF` · `AUD` · `CAD`

Pairs tracked: `EURUSD` · `GBPUSD` · `USDJPY` · `USDCHF` · `AUDUSD` · `USDCAD`

---

## RSS Sources (9 feeds)

- Reuters Markets + UK Focus News
- Investing.com Forex
- FXStreet
- ForexLive
- MarketWatch Market Pulse
- CNBC Business
- ECB Press Releases
- Federal Reserve Press Releases

---

## Quick start

### 1. Clone and install

```bash
git clone https://github.com/YOUR_USERNAME/fx-sentiment-engine.git
cd fx-sentiment-engine

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### 2. Configure environment

```bash
cp .env.example .env
# Edit .env with your API keys (all optional — see below)
```

### 3. Run

```bash
python sentiment_engine.py
```

Open **http://127.0.0.1:8052** in your browser.

> **No API keys required to run.** The engine falls back to demo articles if `feedparser` is not installed, and to `yfinance` if OANDA/MT5 are not configured.

---

## Environment variables

Copy `.env.example` to `.env` and fill in what you need:

```env
# OANDA (optional — real-time prices)
OANDA_TOKEN=your_token_here
OANDA_ENV=practice
OANDA_ACCOUNT=your_account_id

# OpenAI (optional — GPT fallback in NLP cascade)
OPENAI_API_KEY=your_key_here
```

| Variable | Required | Description |
|----------|----------|-------------|
| `OANDA_TOKEN` | No | Real-time FX prices via OANDA API |
| `OANDA_ENV` | No | `practice` or `live` |
| `OANDA_ACCOUNT` | No | Your OANDA account ID |
| `OPENAI_API_KEY` | No | Enables GPT-4o-mini in NLP cascade |

> MetaTrader 5 integration works automatically if MT5 is running on the same machine (`pip install MetaTrader5`).

---

## Installation — optional dependencies

```bash
# FinBERT (recommended, ~500MB model download)
pip install transformers torch

# VADER lexicon
python -m nltk.downloader vader_lexicon

# TextBlob corpora
python -m textblob.download_corpora

# RSS feed collection
pip install feedparser

# Real-time prices via MetaTrader 5 (Windows only)
pip install MetaTrader5
```

The engine runs without any of the above — it degrades gracefully.

---

## requirements.txt

```
dash>=2.14
dash-bootstrap-components
plotly>=5.17
pandas>=2.0
numpy>=1.24
requests
pytz
feedparser
apscheduler
python-dotenv
textblob
nltk
```

---

## Project structure

```
fx-sentiment-engine/
│
├── sentiment_engine.py      # Main application — all-in-one
├── requirements.txt
├── .env.example
├── .gitignore               # Excludes .env and sentiment.db
├── README.md
│
└── sentiment.db             # Auto-created on first run (gitignored)
```

---

## Key design decisions

**Why SQLite?**  
All data stays local. No database server to configure or pay for. SQLite handles the load of a single-user dashboard easily, and the schema (3 tables, 4 indexes) is fast enough for 24h of rolling data.

**Why a NLP cascade instead of one model?**  
FinBERT requires a GPU or accepts slower CPU inference. OpenAI costs money per request. VADER and TextBlob are free but less accurate. The cascade ensures the best available model is always used without breaking the pipeline if a dependency is missing.

**Why Dash instead of Streamlit?**  
Dash gives full control over the layout, CSS, and JavaScript — necessary for the fullscreen API, custom SVG icons, and the glassmorphism card design. Streamlit would constrain the UI too much for a financial dashboard.

**Why exponential time decay?**  
A Reuters article from 20 hours ago should influence the current sentiment signal much less than one from 30 minutes ago. The 4-hour half-life is calibrated for intraday Forex trading — adjust `sentiment_decay_h` in CFG for longer-term views.

---

## Extending the engine

**Add a new currency:**
1. Add keywords to `CURRENCY_KEYWORDS` dict
2. Add color to `CCY_COLORS`
3. Add the pair to `CFG["pairs"]`

**Add a new RSS source:**
```python
RSS_SOURCES.append(
    ("Source Name", "https://feed.url/rss", weight, "en")
)
```

**Change the time decay half-life:**
```python
CFG["sentiment_decay_h"] = 8  # 8-hour half-life for swing trading
```

**Use a different NLP model:**  
Replace `_score_finbert()` with any HuggingFace pipeline returning `positive/negative/neutral` labels.

---

## Screenshots

> Dashboard running with live data from 9 RSS sources.

*(Add your screenshots here)*

---

## Author

**Miguel** — Python Developer · Data Engineering · AI Systems  
Frankfurt, Germany · Available for freelance projects

[Upwork Profile](https://www.upwork.com) · [LinkedIn](https://www.linkedin.com)

---

## License

MIT — free to use, modify, and distribute.
