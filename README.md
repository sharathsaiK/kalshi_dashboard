# Kalshi Dashboard

A React + Vite + Tailwind dashboard UI for a Kalshi mention-market trading bot. Currently runs on mock data; designed to be wired to a local pipeline (SQLite + FastAPI) for live trades, speaker profiles, transcripts, and news.

## Pages

- **Live** — live event feed, open markets, positions, upcoming events
- **Markets / History / Analytics** — trade log, P&L charts, win rate
- **Model** — model version, features, calibration
- **Speakers** — per-speaker hit rates and profiles
- **News & Transcripts** — cached news and transcript browser
- **System** — service health and bot controls

## Run

```bash
npm install
npm run dev
```
