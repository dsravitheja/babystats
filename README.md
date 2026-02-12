# BabyLog

A simple, private baby tracker for feed, diaper, and sleep logging. All data stays on your device — nothing is sent to any server.

## Setup (GitHub Pages)

1. Create a new **private** repository on GitHub (e.g., `babylog`)
2. Upload all three files (`index.html`, `sw.js`, `manifest.json`) to the repository
3. Go to **Settings → Pages**
4. Under "Source", select **Deploy from a branch**
5. Select `main` branch, `/ (root)` folder, and click **Save**
6. Wait 1-2 minutes. Your app will be live at `https://yourusername.github.io/babylog/`

## Adding to iPhone Home Screen

1. Open the URL in **Safari** (not Chrome)
2. Tap the **Share** button (square with arrow)
3. Scroll down and tap **Add to Home Screen**
4. Tap **Add**

The app will now work offline — the service worker caches everything after the first load.

## Privacy

- All data is stored in your browser's localStorage
- No data is ever sent to GitHub, any server, or any third party
- The hosted files are just the app code (HTML/CSS/JS) — completely static
- Even if someone finds your GitHub Pages URL, they see an empty tracker

## Features

- **Feed tracking**: Timer-based or quick log
- **Diaper tracking**: Pee, Poop, or Both (combo counts toward both stats)
- **Sleep tracking**: Timer-based or quick log
- **Dashboard**: Daily stats, 7-day trends, wet diaper adequacy indicator
- **Export**: CSV (for pediatrician), JSON backup/restore, shareable daily snapshot
- **Dark mode**: Automatic based on system setting
- **Offline**: Works without internet after first load
