# My Daily Tracker — PWA v1.2.1

A personal, offline-first habit tracker inspired by the contribution-grid concept described in Loggd's public article. This is an independent implementation; it does not copy Loggd's source code, branding, assets, or backend.

## Features
- Six editable starter habits
- Edit habit name, icon and daily target
- Archive habits without losing contribution history
- Restore archived habits
- Permanently delete habits and their associated logs with confirmation
- Daily check-ins with configurable targets (1–4 per day)
- Overall rolling 365-day contribution heatmap
- Separate rolling 365-day contribution grid for every habit
- Per-habit current streak, best streak, active days and 30-day completion rate
- Current and best streaks
- Monthly completion rate
- Local browser storage
- JSON export/import backups
- PWA manifest and service worker for offline use

## Run locally
Serve this folder over localhost (service workers require HTTPS or localhost):

```bash
python -m http.server 8000
```

Open http://localhost:8000.

## Install on Android
1. Deploy this folder to a static HTTPS host (GitHub Pages, Netlify, or Cloudflare Pages).
2. Open the HTTPS site in Chrome on Android.
3. Open Chrome menu (⋮) → **Install app** or **Add to Home screen**.
4. Launch from the new home-screen icon. Load once while online so the service worker caches the app.

## Data and backups
Data is stored in localStorage in the browser profile on that device. It is not synced between devices. Export a JSON backup periodically and import it on a new device. Clearing Chrome site data can erase the local database.

## Notes
- Overall and per-habit contribution grids show a rolling 365-day window. Each habit is shaded independently; partial completion is shown separately from a fully completed daily target.
- Streaks are secondary; missing a day does not remove prior contribution history.
- This initial build intentionally avoids accounts, cloud sync, analytics, notifications, and third-party services.

## Updating an installed PWA
After deploying new files, open the site in Chrome while online, close all open tabs/windows for that site and reopen it. This service worker uses `skipWaiting()` and `clients.claim()` so new versions activate promptly. Do not clear site data; habit records are stored separately in localStorage.
