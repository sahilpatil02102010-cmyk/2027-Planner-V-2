# ORBIT / 2027 Planner

A static, responsive personal planner built with HTML, CSS and vanilla JavaScript. Designed for GitHub Pages; no build step, backend, account or API key is required.

## Files
- `index.html` — page structure
- `styles.css` — dark visual system, responsive layout, animations and theme variables
- `app.js` — tabs, planner features, local saving and settings

## Run locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Create a GitHub repository (for example `my-2027-planner`).
2. Upload **all three files** (`index.html`, `styles.css`, `app.js`) to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish, then open the URL shown there.

## Data and limitations
- Planner data is stored in the browser's `localStorage` on the device/browser being used. It does not automatically sync between devices or browsers.
- Use Settings → Export backup to download a JSON backup; Import backup restores it.
- The Trading Lab is a **paper-trading learning journal only**. It does not connect to brokers or place trades.
- This is a customizable planner, not a connected generative-AI assistant. A real AI feature would require a secure backend and an AI API; never put a private API key in public GitHub code.
- Google Fonts are loaded online; the rest of the site works as static files.
