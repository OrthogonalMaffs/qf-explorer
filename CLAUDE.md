# CLAUDE.md — QF Explorer

**Last updated:** 2026-03-23
**Status:** Initial build — backend live, frontend ready for GitHub Pages

---

## Session Startup — Do This First, Every Session

1. Run `git status` — confirm correct branch, no unexpected uncommitted changes
2. Run `git pull` — ensure working directory is current with remote
3. Read this file before writing a single line of code

If `git pull` reports conflicts — stop immediately, report the conflict, do not attempt to resolve autonomously.

## Session End — Do This Last, Every Session

1. Test the frontend locally (open in browser, check API calls work)
2. Run `git status` — confirm you know exactly what changed
3. Commit with a clear descriptive message — what changed and why
4. Run `git push` — never leave with unpushed commits
5. Update this file if anything significant changed

## Who You Are

Implementation engine only. Architecture decisions come from Jon. Implement faithfully. Flag problems immediately with specific reason and concrete alternative. No unilateral redesigns.

## How to Work

- State ambiguities specifically — ask one focused question — do not assume and proceed
- Commit little and often — each commit does one thing
- When stuck — say so, state what you tried, what failed, what you think the problem is
- Do not refactor, restructure, or "improve" code unless explicitly asked
- Do not add features beyond what was requested
- Do not change styling, layout, or UX without approval
- If a change touches more than one concern — stop and discuss before proceeding
- British English in all comments and user-facing text

## What NOT to Do

- Never make sweeping changes across multiple files without asking first
- Never rewrite working code for "cleanliness" or "best practices"
- Never add dependencies without explicit approval
- Never change the API endpoint URLs without checking backend compatibility
- Never commit API keys, private keys, or sensitive configuration
- If you think something should be done differently — say so and wait for approval

## Project Overview

QF Explorer is a lite block explorer for QF Network. Two components:

### Frontend (this repo)
- Static HTML/JS/CSS — hosted on GitHub Pages
- Single page: wallet address search, MetaMask connect, transaction list
- Calls the backend API for all data
- No build step, no framework, no bundler — just static files

### Backend (Hetzner VM — NOT in this repo)
- Location: `ubuntu@37.27.219.31:~/qf-explorer/`
- Node.js indexer watches blocks via RPC, stores transactions in SQLite
- Express API serves transaction queries
- Managed by pm2 (`qf-indexer`, `qf-explorer-api` on port 3848)
- Exposed via Cloudflare Tunnel at `https://qf-explorer.mathswins.co.uk`

### API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/stats` | Chain stats (total txs, last indexed block) |
| `GET /api/txs/:address?limit=50` | Last N transactions for an address (max 200) |
| `GET /api/txs?limit=50` | Latest transactions across all addresses |
| `GET /api/health` | Health check |

## Tech Stack

- Vanilla HTML/CSS/JavaScript — no frameworks
- Fetch API for backend calls
- Optional MetaMask integration via `window.ethereum`

## QF Network

- Chain ID: 42
- Block time: 0.1 seconds
- Native token: QF
- RPC: `https://archive.mainnet.qfnode.net/eth`
- Block explorer (official): `https://qfscan.xyz`

## Infrastructure

- **Frontend hosting:** GitHub Pages
- **Backend API:** `https://qf-explorer.mathswins.co.uk/api/`
- **Backend VM:** 37.27.219.31 (Hetzner)
- **Cloudflare Tunnel ID:** 7e8c2ec7-7552-431c-bf1a-9435c9db4c48

## Division of Labour

Jon owns all design, UX, and architecture decisions. Claude Code implements. Jon reviews and approves all changes. No autonomous redesigns or "improvements" — ever.
