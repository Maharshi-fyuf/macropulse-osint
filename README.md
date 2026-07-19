# MacroPulse OSINT

Real-time financial intelligence from geopolitical news using AI-powered analysis and quantitative forecasting.

MacroPulse ingests global news feeds, analyzes macroeconomic impact via Google Gemini, and projects asset price movements using Geometric Brownian Motion. Built with Next.js, TypeScript, and Supabase.

## Features

- **RSS News Ingestion** – Fetches from 11 configured feeds (BBC, Guardian, MarketWatch, NYT, Bloomberg, etc.)
- **AI Event Analysis** – Google Gemini evaluates market impact, assigns severity (1-10), categorizes asset classes
- **Market Narrative Generation** – Synthesizes recent events into coherent trading themes and risk narratives
- **Price Forecasting** – GBM-based probability bounds with sentiment-adjusted drift
- **Real-Time Dashboard** – 3-pane terminal UI: feed, charts, and quantitative tape
- **Health Monitoring** – Live connectivity checks for RSS, AI, database, and market data sources
- **Progressive Web App** – Works offline; installable on desktop and mobile

## Tech Stack

- **Frontend:** Next.js 16 · React 19 · TypeScript · Tailwind CSS
- **Backend:** Next.js API routes · Node.js
- **Database:** Supabase (PostgreSQL) with Row-Level Security
- **AI:** Google Gemini 2.5 Flash API
- **Market Data:** Yahoo Finance API
- **Data Feeds:** RSS Parser
- **Validation:** Zod

## System Architecture

### Data Flow

```
RSS Feeds (11 sources)
       ↓
[Cron] /api/cron/fetch-news (Phase 1: Ingestion)
       ↓
Supabase events table (status: pending)
       ↓
[Cron] /api/cron/enrich-news (Phase 2: AI Analysis)
       ↓
Gemini API (analyzeWithGemini)
       ↓
Supabase events table (status: analyzed)
       ↓
Frontend (real-time polling via SWR)
```

### Key Components

**Backend Services**
- `src/lib/rss/feedFetcher.ts` – RSS parsing with error recovery and deduplication
- `src/lib/ai/geminiClient.ts` – Gemini integration with Zod schema validation
- `src/lib/services/newsIngestionService.ts` – Two-phase pipeline orchestration

**API Endpoints**
- `/api/cron/fetch-news` – Fetch and ingest RSS articles (Phase 1)
- `/api/cron/enrich-news` – Analyze pending events with Gemini (Phase 2)
- `/api/predict` – GBM price projection endpoint
- `/api/market-movers` – Top bullish/bearish events (24h)
- `/api/risk-index` – Global risk score
- `/api/narrative` – Latest market narrative
- `/api/health` – System health status
- `/api/prices` – Current asset prices

**Frontend Components**
- `Sidebar` – Navigation between feed, intel, and quant panes
- `MarketNarrative` – AI-generated market narrative
- `FeedItem` – Event card with severity and impact
- `MarketMovers` – Bullish/bearish catalysts
- `QuantTape` – Live price ticker

## Getting Started

### Prerequisites

- Node.js 18+
- Supabase account (free tier sufficient)
- Google Gemini API key
- External cron service (Vercel Cron, AWS EventBridge, etc.)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Maharshi-fyuf/macropulse-osint.git
   cd macropulse-osint
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   ```bash
   cp env.local.example .env.local
   ```

   Edit `.env.local` with your credentials:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
   GEMINI_API_KEY=your_gemini_api_key
   CRON_SECRET=your_random_secret_token
   ```

4. **Initialize the database:**
   - Go to your Supabase project dashboard
   - Open SQL editor
   - Copy and run the schema from `schema.sql`

5. **Configure cron jobs:**
   - Set up your external cron service to call:
     - `https://yourapp.com/api/cron/fetch-news?secret=YOUR_CRON_SECRET` (every 6 hours)
     - `https://yourapp.com/api/cron/enrich-news?secret=YOUR_CRON_SECRET` (every 30 minutes)
   - See [DEPLOYMENT.md](./DEPLOYMENT.md) for provider-specific instructions

6. **Run locally:**
   ```bash
   npm run dev
   ```
   Open http://localhost:3000

## API Reference

### News Ingestion (`/api/cron/fetch-news`)

**Method:** GET  
**Auth:** Bearer token via `Authorization` header or `secret` query parameter  
**Response:**
```json
{
  "message": "RSS raw ingestion completed",
  "total_fresh_from_feeds": 15,
  "new_after_dedup": 8,
  "successfully_inserted": 8,
  "feedResults": [...]
}
```

### Event Analysis (`/api/cron/enrich-news`)

**Method:** GET  
**Auth:** Bearer token via `Authorization` header or `secret` query parameter  
**Response:**
```json
{
  "message": "Enrichment batch completed",
  "attempted": 5,
  "successful": 4,
  "processed": [...]
}
```

### Price Prediction (`/api/predict`)

**Method:** GET  
**Query Parameters:**
- `symbol` (required) – Ticker symbol (e.g., `MRF`, `^NSEI`, `GC=F`)
- `sentimentScore` (optional) – Catalyst adjustment [-1, 1], default 0
- `days` (optional) – Forecast horizon [1-30], default 5

**Response:**
```json
{
  "currentPrice": 2850.45,
  "upperBound": 2920.31,
  "lowerBound": 2780.59,
  "projectedDrift": 0.000125,
  "volatility": 0.0185,
  "resolvedSymbol": "MRF.NS",
  "horizon": 5
}
```

### Market Movers (`/api/market-movers`)

**Method:** GET  
**Response:**
```json
{
  "bullish": [
    {
      "id": "...",
      "title": "RBI cuts rates",
      "netSentimentScore": 0.8,
      ...
    }
  ],
  "bearish": [...]
}
```

### Global Risk Index (`/api/risk-index`)

**Method:** GET  
**Response:**
```json
{
  "score": 62,
  "explanation": "62 — Elevated risk driven by 12 recent events",
  "dominantDriver": "Forex"
}
```

### System Health (`/api/health`)

**Method:** GET  
**Response:**
```json
{
  "rss": "green",
  "ai": "yellow",
  "db": "green",
  "mkt": "green"
}
```

See [API_REFERENCE.md](./API_REFERENCE.md) for complete endpoint documentation.

## Database Schema

Single `events` table with AI analysis results:

| Column | Type | Purpose |
|--------|------|---------|
| id | UUID | Primary key |
| title | TEXT | Article headline |
| source | VARCHAR | Feed source name |
| url | TEXT | Original article URL (unique) |
| published_at | TIMESTAMPTZ | Article publication time |
| created_at | TIMESTAMPTZ | Ingestion timestamp |
| raw_content | TEXT | Raw article text |
| analysis_status | VARCHAR | pending \| processing \| analyzed \| failed |
| is_market_moving | BOOLEAN | AI flagged as market-relevant |
| severity_score | SMALLINT | 1-10 impact assessment |
| rationale | TEXT | 1-sentence explanation |
| asset_class | VARCHAR | Energy \| Metals \| Forex \| Equities \| None |
| bullish_assets | TEXT[] | Array of bullish tickers |
| bearish_assets | TEXT[] | Array of bearish tickers |
| first_order_impact | TEXT | Immediate market reaction |
| second_order_effect | TEXT | Structural consequence |
| hidden_vulnerability | TEXT | Non-obvious exposed sector |

Additional `narratives` table auto-created by Supabase stores aggregated market themes.

## Deployment

See [DEPLOYMENT.md](./DEPLOYMENT.md) for:
- Vercel deployment guide
- Supabase project setup
- Cron job configuration (Vercel Cron, AWS EventBridge, EasyCron)
- Environment variable checklist

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for contribution guidelines, local development setup, and testing procedures.

## Engineering Notes

### GBM Price Projection

Uses Geometric Brownian Motion to forecast 1σ confidence intervals:

```
drift = (μ - ½σ²) × days
spread = σ × √days
upperBound = S₀ × exp(drift + spread)
lowerBound = S₀ × exp(drift - spread)
```

Where:
- **μ** = historical mean daily log-return
- **σ** = sample standard deviation (Bessel-corrected)
- **S₀** = current price
- **days** = forecast horizon

Sentiment scores adjust drift: `μ_adjusted = μ + sentimentScore × 0.001`

This provides a modest ±0.1% daily drift adjustment per sentiment unit, meaningful without overfitting.

### Risk Index Formula

Based on events from the last 24 hours:

```
avgSeverity = sum(severity_score) / count
countFactor = min(20, count / 2)
score = min(100, round(30 + (avgSeverity × 4) + countFactor))
```

**Known limitation:** The base offset (30) compresses the range to 35-90. A severity-10 "black swan" event is diluted by numerous low-severity articles. See [docs/INTELLIGENCE_AUDIT.md](./docs/INTELLIGENCE_AUDIT.md) for proposed improvements.

### Cron Job Architecture

Two-phase pipeline:

1. **Phase 1 (fetch-news):** Parallel RSS ingestion, URL deduplication, raw insertion
   - Runs: Every 6 hours
   - Processes: All fresh items from 11 feeds
   - Stores: As pending events

2. **Phase 2 (enrich-news):** Sequential Gemini analysis with rate limiting
   - Runs: Every 30 minutes
   - Processes: Up to 5 pending events
   - Rate limit: 5s between Gemini requests
   - Generates: Market narrative (throttled 1/hour)

### Regional Ticker Resolution

Supports NSE (India), US, and forex symbols:
- Bare Indian tickers → try `.NS` suffix first (e.g., `MRF` → `MRF.NS`)
- Already-suffixed → use directly (e.g., `GC=F`, `EURUSD=X`)
- Falls back to bare symbol if `.NS` fails

## Known Limitations

- **Risk Index:** Conservative formula; high-severity events underweighted against noise. Improvements proposed in docs/INTELLIGENCE_AUDIT.md
- **Narrative Prompts:** Basic summarization; lacks deep causal reasoning and counter-narratives
- **No Local Development Cron:** Phase 2 enrichment requires external cron job; cannot run locally without modification
- **UI:** Terminal aesthetic; limited mobile optimization for non-app-installed browsers

## Performance & Caching

- **Risk Index:** 5-minute cache
- **Prices:** 5-minute cache
- **Narrative:** 60-second cache
- **Health:** 60-second cache

All caches use Next.js `revalidate` for server-side revalidation on each request.

## License

No license specified. See repository settings for licensing details.

## Author

Built by [Maharshi-fyuf](https://github.com/Maharshi-fyuf)

---

**Questions?** Open an issue or check [ARCHITECTURE.md](./ARCHITECTURE.md) for system design details.
