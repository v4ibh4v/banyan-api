# banyan-api

Backend for **Banyan**, a private stock-alert tool for Indian equities with one user, Vaibhav Khanna.

Banyan watches all listed NSE and BSE stocks in the background. Each day it checks them against Vaibhav's hard rules (market cap, Graham Number, DCF value, price below the 200-day average, Piotroski F-score). Stocks that pass go on a watchlist, and Banyan sends a Telegram alert only when a watched stock shows a rebound signal with acceptable risk/reward. It then follows each alert until it closes and keeps two track records: Banyan's own and Vaibhav's. No live alert goes out before a point-in-time backtest and a paper-trading period are signed off.

Market data comes from a broker data API (Upstox, read-only). Hosting is free: a GitHub Actions schedule runs the daily scan, and Firebase serves the dashboard. This repo will hold the Python/FastAPI backend and the scheduled jobs. The dashboard lives in `banyan-web`.

## Documents

- `docs/banyan-prd-v2.3.md` / `.pdf`: PRD v2.3, approved by Vaibhav Khanna on 19 Dec 2026.
- `docs/banyan-prd-v2.2.md` / `.pdf`: the previous version, kept for history.

## Status

Documents only. **No application code is written until the tech spec is signed off by Vaibhav.** Banyan is a private research tool. Not investment advice.
