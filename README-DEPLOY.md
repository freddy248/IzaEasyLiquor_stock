# IzaEasyLiquor_Stock — Installable PWA (GitHub Pages + Firebase)

This folder is a ready-to-deploy Progressive Web App. It works online and installs to phone & PC.
**Default demo logins:** `admin / admin123`, `manager / manager123`, `cashier / cashier123`

## Files
- `index.html` — your full single-file app (unchanged features), now PWA-ready.
- `manifest.webmanifest` — app metadata for install prompts.
- `sw.js` — service worker for offline caching.
- `icons/` — app icons (192, 512, maskable).
- `README-DEPLOY.md` — this guide.

---

## Quick Deploy: GitHub Pages
1. Create a new *public* repo on GitHub, e.g. **IzaEasyLiquor_Stock_PWA**.
2. Upload all files in this folder to the repo **root** (index.html must be at the top level).
3. In your repo: Settings → Pages → **Branch: `main` / folder: `/ (root)`** → Save.
4. Wait 1–2 minutes. Your site will appear at:
   `https://<your-username>.github.io/<repo-name>/`
5. Open that URL on phone/PC. You should see an **install** option in the browser menu.
   - Android Chrome: "Add to Home screen".
   - Desktop Chrome/Edge: Install icon in address bar.

> **Note**: The app needs to load once online so the service worker can cache assets.
> After that, it will open offline too.

---

## Deploy on Firebase Hosting (optional)
1. Install Node.js, then run:
   ```bash
   npm i -g firebase-tools
   firebase login
   firebase init hosting
   # ✔ Use existing project or create a new one
   # ✔ Public directory: .
   # ✔ Configure as a single-page app: Yes
   # ✔ Overwrite index.html: No
   firebase deploy
   ```
2. Open the hosting URL, then install to your device from the browser menu.

---

## Common Issues
- If you open `index.html` via `file://` (double-click), install prompts **won't** appear.
  You must serve it over `http(s)` — use GitHub Pages or Firebase.
- First load must be online so the CDN scripts (Tailwind, Chart.js) are cached.
- To reset the app data, use the **Reset demo** button on the login screen.

---

© 2025-10-31
