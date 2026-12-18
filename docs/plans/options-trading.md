# Options trading simulation: plan (draft for review)

Status: **idea / not started**. Logged 2026-12-18 from a design conversation. Nothing here is built yet.

## Where things stand (shipped)

- **Price range forecast** (stock_analysis v0.4.x, stock-terminal v0.5.x): `GET /api/stock/{ticker}/forecast?days=`.
  - EWMA volatility (RiskMetrics, lambda 0.94) sets the width.
  - Lognormal quantiles turn it into 68% / 95% bands (`src/forecast.rs`). Drift is set so expected price = today's price.
  - Walk-forward backtest reports how often past forecasts contained the real price. It does not change the bands.
  - Range only, no direction. Backtest showed good calibration for SPY/KO, overconfident for strong uptrends at 3M (AAPL 57%, NVDA 59% inside the 68% band).
- **Price history cache** (`price_history_cache` table, 12h expiry, stale fallback if FMP fails), shared by `/price-history` and `/forecast`. Independent of the 12h screener/discovery refresh job.
- **Glossary** has a "Price Forecast" category (EWMA, lognormal range, backtest coverage).

## Idea

Use the forecast range to drive option strategies, starting with a **simulated** portfolio (like the AI Portfolio but separate): the Wheel (cash-secured puts, then covered calls after assignment, with rolls), then other strategies.

## How the forecast maps to the Wheel

- Put strikes below the lower band, call strikes above the upper band. A strike at the 95% bound has roughly a 2.5% model chance of finishing in the money.
- Compare premium collected to the model's assignment probability.
- The model uses historical vol; the market prices implied vol. The gap between them is much of the Wheel's edge, so log both.
- Backtest coverage becomes the per-ticker accuracy measure.

## What is missing

1. **Option chain data** (blocker). No options endpoint in `src/fmp.rs`; FMP does not offer chains on most plans. Recommended provider: **Tradier** (strikes, expiries, bid/ask, IV, delta).
2. **Historical option prices** for true backtests are expensive (Polygon, ORATS, CBOE). Plan: forward-test by recording real quotes daily. Fallback for what-ifs: Black-Scholes with our EWMA vol (rough: no skew).
3. **Simulator**: positions state machine (`cash -> short put -> assigned -> shares -> short call -> called away -> cash`), contract ledger, cash reserve for puts (strike x 100 per contract), daily job (mark-to-market, expiry, assignment, rolls), selection rules, fills at mid minus slippage plus commissions, and metrics (premium income, assignment rate, return on capital, drawdown, band breaches, vs buy-and-hold).

## Tradier notes (checked via docs, 2026-12)

- Tradier is a brokerage. Production API (`api.tradier.com`) needs a brokerage account and can **place real option orders**.
- Sandbox (`sandbox.tradier.com`): free paper trading, own token, market data delayed ~15 min. Tokens do not cross environments (401).
- Not confirmed: which individual sandbox endpoints are limited. Check the endpoint reference before relying on one.
- **Safety stance:** read-only market data first; simulator keeps its own ledger and never calls order endpoints; use a sandbox token only; live order placement would be a separate, deliberate project with its own approval and guardrails. Keys in Railway env vars + `.env.local`, never in a tracked file.

## Beyond the Wheel

Record every trade as **legs** (type, strike, expiry, side, quantity) so strategies are just rule sets on one position model:
- Credit spreads (bull put, bear call): defined risk, strikes from band edges.
- Iron condors: short strikes outside the 68%/95% band.
- Long options / straddles around earnings: compare implied move with the forecast range (implied > forecast favors selling premium).
- Standalone cash-secured puts on stocks you would own.

## Phases

1. Tradier provider, read-only (chains, IV, delta), sandbox token, debug endpoint.
2. Strike advisor on the stock page: suggested put/call strikes from bands next to real premiums and IV. Useful on its own.
3. Generic simulated options portfolio (legs ledger, daily mark-to-market, expiry/roll handling). The Wheel is the first strategy.
4. Forward-test for a few weeks; compare against buy-and-hold; then add spreads/condors.
5. Only if wanted: live order placement, as its own project.

Recommendation: do phases 1 and 2 first (proves the data and shows whether our bands compete with market-implied ranges).

## Caveats

- Wheel simulations look better than live results: assignment on a falling stock, early assignment, dividends, bid/ask spreads are easy to ignore. It often loses to buy-and-hold in strong rallies.
- Simulation for learning, not trading advice.

## Open questions

1. Will you sign up for a Tradier sandbox token (no funded account needed)?
2. Starting capital and number of tickers (a cash-secured put ties up strike x 100 per contract).
3. Only trade stocks from the existing screener / AI Portfolio picks, or any ticker?
4. Where do keys go: Railway env vars + `.env.local`?

## Other notes

- GitHub Action "Deploy to Railway" fails with `Invalid RAILWAY_TOKEN` (since 2026-09); Railway deploys from GitHub on its own, so this is noise. Fix the secret or delete the workflow if the red X bothers you.
