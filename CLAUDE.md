# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains two independent applications under a single repo:

1. **Corporate website** (root) — Static marketing site for Ikshana Technology. Files: `index.html`, `styles.css`, `script.js`. No build step; served directly via GitHub Pages.
2. **Portfolio Signal Analyzer** (`portfolio-analyzer/`) — Local-only investment decision-support tool with a Node.js backend and vanilla JS frontend. Connects to Fidelity via SnapTrade's OAuth consent flow.

## Commands

### Corporate website

Preview by opening `index.html` in a browser or any static server. Deploys automatically to GitHub Pages on push to `main` via `.github/workflows/deploy-pages.yml`.

### Portfolio Analyzer

```powershell
# Start the local server (serves frontend + API on localhost:8787)
node portfolio-analyzer/server.js

# Or from inside the directory
cd portfolio-analyzer && node server.js
```

No package.json, no npm install — the server uses only Node built-in modules (`node:http`, `node:fs`, `node:url`). No test runner or linter is configured.

## Architecture

### Corporate website

Pure static site. `script.js` only handles the mobile nav hamburger toggle. Fonts load from Google Fonts (Manrope + Fraunces). CSS uses custom properties defined in `:root`. Cache-busting via `?v=` query strings on asset URLs.

### Portfolio Analyzer

**Frontend** (`portfolio-analyzer/app.js`) — Single-file vanilla JS app. All state lives in a module-level `holdings` array. The `render()` function is the sole re-render entry point: it calls `analyzePortfolio()`, then updates the table, summary, and insights panel. Holdings can come from three sources: sample data, CSV import, or SnapTrade brokerage sync.

**Backend** (`portfolio-analyzer/server.js`) — Zero-dependency Node HTTP server. Serves static files from the `portfolio-analyzer/` directory and exposes these API routes:

| Route | Method | Purpose |
|---|---|---|
| `/api/brokerage/status` | GET | Check if SnapTrade env vars are set |
| `/api/brokerage/config` | POST | Save SnapTrade credentials to `.env` |
| `/api/brokerage/snaptrade/login` | POST | Get a SnapTrade connection portal URL |
| `/api/brokerage/holdings` | GET | Fetch holdings (returns 501 — not yet implemented) |

**Scoring engine** — `scorePosition()` in `app.js` produces a 0–100 score per holding based on expected return, momentum, volatility, concentration, allocation drift, and dividend yield. Thresholds: score >= 68 = BUY, score <= 38 = SELL, otherwise HOLD. All rules are configurable via the settings panel inputs.

**SnapTrade integration** — The server reads four env vars (`SNAPTRADE_CLIENT_ID`, `SNAPTRADE_CONSUMER_KEY`, `SNAPTRADE_USER_ID`, `SNAPTRADE_USER_SECRET`) from `portfolio-analyzer/.env`. The frontend credential dialog can write these via `POST /api/brokerage/config`. The `.env` file is gitignored.

## Important Constraints

- The portfolio analyzer must never store brokerage login credentials (Fidelity username/password). Only SnapTrade API keys go in `.env`.
- The analyzer must be served over `http://localhost:*`, not `file://`, because the frontend makes fetch calls to the local API.
- Signals are decision support, not financial advice — UI copy and exports must maintain this boundary.
- The GitHub Pages deployment uploads the entire repo root as a static artifact; the `portfolio-analyzer/` subdirectory is included but its server-side features won't work on Pages.
