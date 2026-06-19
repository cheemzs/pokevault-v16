# PokéVault v16

Pokémon card & sealed product portfolio tracker with live prices (SGD), P/L dashboard, and trade analyser.

## What's new in v16

- **Sealed products** — fully searchable and addable to portfolio (cards + sealed in one search)
- **P/L Dashboard redesign** — Current tab shows Top Movers by % gain/loss (gainers + drops); Sold tab is an unbounded scrollable table of all transactions with ROI column
- **Trade Analyser** — compare card/sealed values from live prices, optional cash top-up (you pay / they pay), verdict: Fair (≤5%), Slight gap (5–15%), Unfair (>15%)
- **UI fixes** — P/L metric card no longer shows stray "Open" text, portfolio chart modal loading state cleaned up

## Stack

- **Frontend**: Vanilla JS + Chart.js (no framework)
- **Backend**: Vercel serverless functions (Node.js)
- **DB/Auth**: Supabase (PostgreSQL + Row Level Security)
- **Prices**: PokémonPriceTracker API v2

## Deployment (Vercel)

1. Push this folder to a new GitHub repo
2. Import to Vercel → it will detect `vercel.json` automatically
3. Set env vars in Vercel dashboard:
   - `POKEPRICE_API_KEY` — your PokémonPriceTracker bearer token
   - `SUPABASE_URL` — your Supabase project URL
   - `SUPABASE_SERVICE_KEY` — Supabase `service_role` key (never sent to client)
4. Deploy

## Database

Run `supabase_schema_v16.sql` in your Supabase SQL editor.

If upgrading from v15, only run the `trade_analyses` table creation block — everything else is unchanged.

## Env vars

| Variable | Where | Purpose |
|---|---|---|
| `POKEPRICE_API_KEY` | Vercel | PokémonPriceTracker API auth |
| `SUPABASE_URL` | Vercel (server) | Supabase project URL |
| `SUPABASE_SERVICE_KEY` | Vercel (server) | Supabase service role key |

The Supabase anon key in `app.js` is public by design — RLS protects all data.
