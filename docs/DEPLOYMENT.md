# Deployment Guide

This guide covers deploying MacroPulse OSINT to production with Vercel, Supabase, and external cron scheduling.

## Prerequisites

- GitHub account with repository push access
- Vercel account (free tier available)
- Supabase account (free tier available)
- Google Gemini API key
- External cron service (see options below)

## Step 1: Supabase Setup

### Create a New Project

1. Go to [supabase.com](https://supabase.com) and sign in
2. Click "New Project"
3. Fill in:
   - **Name:** macropulse-osint (or your preference)
   - **Database Password:** Generate strong password (save this)
   - **Region:** Choose closest to your users
4. Wait for project initialization (~2 min)

### Initialize Database Schema

1. Go to your Supabase project dashboard
2. Navigate to **SQL Editor** (left sidebar)
3. Click "New Query"
4. Copy the entire contents of `schema.sql` from the repository root
5. Paste into the SQL editor
6. Click "Run"
7. Verify: The `events` table appears under **Tables** in left sidebar

### Get Connection Strings

1. Go to **Project Settings** → **API**
2. Copy and save these values:
   - `NEXT_PUBLIC_SUPABASE_URL` (Project URL)
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY` (Anon public key)
   - `SUPABASE_SERVICE_ROLE_KEY` (Service role secret key)

## Step 2: Google Gemini API Key

1. Go to [ai.google.dev](https://ai.google.dev)
2. Click "Get API Key"
3. Create a new API key (or use existing)
4. Copy and save: `GEMINI_API_KEY`

## Step 3: Vercel Deployment

### Connect Repository

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click "Add New..." → "Project"
3. Import your MacroPulse repository
4. Configure project:
   - **Framework Preset:** Next.js
   - **Root Directory:** ./ (leave blank)
   - **Build Command:** `npm run build`
   - **Output Directory:** .next

### Set Environment Variables

1. In Vercel project settings, go to **Environment Variables**
2. Add the following (mark Production as checked):
   ```
   NEXT_PUBLIC_SUPABASE_URL=<your_supabase_url>
   NEXT_PUBLIC_SUPABASE_ANON_KEY=<your_anon_key>
   SUPABASE_SERVICE_ROLE_KEY=<your_service_role_key>
   GEMINI_API_KEY=<your_gemini_api_key>
   CRON_SECRET=<generate_strong_random_secret>
   ```

3. Click "Deploy"
4. Wait for deployment to complete (~5 min)
5. Copy your deployment URL: `https://your-project.vercel.app`

## Step 4: Configure Cron Jobs

MacroPulse uses a two-phase architecture:

- **Phase 1:** Fetch and ingest RSS articles (every 6 hours)
- **Phase 2:** Analyze pending events with Gemini (every 30 minutes)

Choose one cron service below:

### Option A: Vercel Cron (Recommended)

Vercel Pro subscribers can use built-in cron scheduling.

1. Create file `vercel.json` in repository root:
   ```json
   {
     "crons": [
       {
         "path": "/api/cron/fetch-news?secret=YOUR_CRON_SECRET",
         "schedule": "0 */6 * * *"
       },
       {
         "path": "/api/cron/enrich-news?secret=YOUR_CRON_SECRET",
         "schedule": "*/30 * * * *"
       }
     ]
   }
   ```

2. Replace `YOUR_CRON_SECRET` with your `CRON_SECRET` value

3. Push to GitHub and redeploy on Vercel

### Option B: AWS EventBridge (Free Tier Available)

1. Go to AWS Console → **EventBridge**
2. Click "Create Rule"
3. Configure Rule 1 (Fetch News):
   - **Name:** macropulse-fetch-news
   - **Schedule Expression:** `cron(0 */6 * * ? *)` (every 6 hours UTC)
   - **Target:** HTTP endpoint
   - **Endpoint:** `https://your-project.vercel.app/api/cron/fetch-news`
   - **HTTP method:** GET
   - **Headers:** Add `secret: YOUR_CRON_SECRET`

4. Create Rule 2 (Enrich News):
   - **Name:** macropulse-enrich-news
   - **Schedule Expression:** `cron(*/30 * * * ? *)` (every 30 minutes UTC)
   - **Target:** Same setup, endpoint `/api/cron/enrich-news`

### Option C: EasyCron (Simple, Free)

1. Go to [easycron.com](https://easycron.com)
2. Sign up with GitHub/email
3. Create Cron Job 1:
   - **URL:** `https://your-project.vercel.app/api/cron/fetch-news?secret=YOUR_CRON_SECRET`
   - **Cron Expression:** `0 */6 * * *` (every 6 hours)
   - **HTTP Method:** GET

4. Create Cron Job 2:
   - **URL:** `https://your-project.vercel.app/api/cron/enrich-news?secret=YOUR_CRON_SECRET`
   - **Cron Expression:** `*/30 * * * *` (every 30 minutes)
   - **HTTP Method:** GET

### Option D: Self-Hosted Cron (Linux Server)

Using `curl` with systemd timer or crontab:

```bash
# Add to crontab (crontab -e):
0 */6 * * * curl -s "https://your-project.vercel.app/api/cron/fetch-news?secret=YOUR_CRON_SECRET"
*/30 * * * * curl -s "https://your-project.vercel.app/api/cron/enrich-news?secret=YOUR_CRON_SECRET"
```

## Step 5: Verify Deployment

### Test API Endpoints

1. **Health Check:**
   ```bash
   curl https://your-project.vercel.app/api/health
   ```
   Expected: `{"rss":"yellow","ai":"yellow","db":"green","mkt":"green"}`

2. **Manually trigger ingestion (optional):**
   ```bash
   curl "https://your-project.vercel.app/api/cron/fetch-news?secret=YOUR_CRON_SECRET"
   ```
   Expected: `{"message":"RSS raw ingestion completed",...}`

3. **Check database:**
   - Go to Supabase dashboard
   - Open **Table Editor**
   - Click `events` table
   - Verify rows appear after running fetch-news

### Monitor Cron Execution

For Vercel Cron:
- Dashboard → Deployments → Click latest → View Cron Executions

For EasyCron:
- Dashboard → View cron job → Check execution history

For EventBridge:
- CloudWatch → Logs → View execution logs

## Environment Variables Reference

| Variable | Required | Source | Notes |
|----------|----------|--------|-------|
| NEXT_PUBLIC_SUPABASE_URL | Yes | Supabase API settings | Project URL |
| NEXT_PUBLIC_SUPABASE_ANON_KEY | Yes | Supabase API settings | Public key (safe in frontend) |
| SUPABASE_SERVICE_ROLE_KEY | Yes | Supabase API settings | Secret key (backend only) |
| GEMINI_API_KEY | Yes | Google AI Studio | Keep secret |
| CRON_SECRET | Yes | Generate yourself | Use strong random string |
| RSS_FEEDS | No | Custom | Comma-separated feed URLs (optional) |

## Custom RSS Feeds

To use different news sources, set `RSS_FEEDS` environment variable:

```bash
RSS_FEEDS=https://feed1.com/rss,https://feed2.com/rss,https://feed3.com/rss
```

Default feeds (11 sources):
- BBC Business
- The Guardian (Business & World)
- MarketWatch
- New York Times (Economy)
- MoneyControl
- Economic Times
- LiveMint
- CNBC
- Bloomberg
- Reuters (via feeds.bloomberg.com)

## Troubleshooting

### Cron jobs not running

**Check:**
1. Vercel dashboard → Cron Executions tab
2. CloudWatch logs (if using EventBridge)
3. EasyCron execution history

**Common issues:**
- `CRON_SECRET` mismatch – Verify it matches in environment variables
- Endpoint timeout – Vercel limits functions to 60s; fetch-news may timeout with many feeds
- Rate limiting – Gemini API has rate limits; Phase 2 includes 5s delays between requests

### "Not enough data to generate narrative"

**Cause:** Narrative generation requires analyzed events

**Fix:**
1. Run `/api/cron/fetch-news` manually
2. Wait 2-5 minutes
3. Run `/api/cron/enrich-news` manually
4. Refresh dashboard

### Gemini API errors

**Check:**
1. API key is valid and active
2. Quota not exceeded (check Google AI Studio dashboard)
3. Rate limit not hit (Phase 2 should handle this with 5s delays)

**Temporary fix:** Manually run enrichment with fewer pending events

### Database connection errors

**Check:**
1. Supabase project is active (check dashboard)
2. Connection string is correct
3. Service role key hasn't been rotated

**Reset connection:**
1. Go to Supabase → Project Settings → API
2. Regenerate keys (if needed)
3. Update environment variables on Vercel

## Performance Optimization

- **Cache durations:** Hardcoded in API routes (5-60 min)
- **RSS deduplication:** URL-based; prevents duplicate analysis
- **Rate limiting:** 5s between Gemini requests to respect API limits
- **Batch processing:** Phase 2 processes 5 events max per run

## Scaling Considerations

For production use with higher volume:

1. **Increase Phase 2 batch size:** Edit `MAX_ITEMS_PER_RUN` in `src/lib/services/newsIngestionService.ts`
2. **Add more cron jobs:** Deploy multiple instances running enrich-news concurrently
3. **Monitor Gemini quota:** Set up billing alerts on Google AI Studio
4. **Database optimization:** Add PostgreSQL connection pooling (Supabase PgBouncer add-on)

## Next Steps

1. Monitor dashboard at `https://your-project.vercel.app`
2. Check `/api/health` regularly
3. Review docs/INTELLIGENCE_AUDIT.md for known limitations
4. Customize `RSS_FEEDS` environment variable as needed
5. Consider setting up Sentry or similar for error tracking
