# Latest 5 — iOS Channel Feed (GitHub Pages Export)

A lightweight, zero-backend iOS web app that fetches the **5 latest videos** from any YouTube channel you add—designed to work cleanly on GitHub Pages and install to your iPhone Home Screen.

## Files Included

- `index.html` — Complete app (HTML, CSS, JavaScript)
- `manifest.webmanifest` — iOS / PWA web app manifest (uses relative paths so both root and subpath GitHub Pages URLs work)
- `sw.js` — Lightweight app-shell service worker for fast launches on iOS
- `apple-touch-icon.png` (180×180), `icon-192.png`, `icon-512.png` — Home Screen icons
- `.nojekyll` — Tells GitHub Pages to serve files directly

## Deploy to GitHub Pages (2 minutes)

### Option A: Upload in the Browser (No Git Needed)
1. Create a new public repository on GitHub (for example `latest5`).
2. Click **Add file → Upload files**, drag all files from this folder (or unzip `latest5-github-pages.zip`) into the repository root, and click **Commit changes**.
3. Open **Settings → Pages**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` and folder `/ (root)` → click **Save**.
4. Wait ~1 minute and open your live URL: `https://<your-username>.github.io/<repo-name>/`.

### Option B: Push via Git
```bash
cd github-pages-export
git init -b main
git add .
git commit -m "Deploy Latest 5 iOS channel feed"
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
Then enable **Settings → Pages → Deploy from branch (`main`, `/ (root)`)**.

## Install on iPhone (iOS)
1. Open your GitHub Pages URL in **Safari** on your iPhone.
2. Tap the **Share** button.
3. Tap **Add to Home Screen** → **Add**.

Your added channels, cached videos, and watched history are stored locally on your iPhone (`localStorage`), and you can back up or transfer your channel list anytime via the **Manage Channels** button (top-right sliders icon).
