# TWC MedCRM — GitHub Pages Frontend PWA

This folder contains the pre-built static PWA frontend bundle ready to serve directly from **GitHub Pages** (`/docs` or `gh-pages` branch or root static deploy).

## Contents
- `index.html` & `404.html` — Compiled Vite application shell (React Calling Console + Hospital CRM Suite).
- `assets/` — Compiled production JS & CSS bundles (hashed for cache busting).
- `config.js` — Runtime backend endpoint configuration (`window.TWC_GAS_BACKEND_URL`).
- `manifest.json`, `sw.js`, and PNG icons — Full iOS & Android installable PWA assets.
- `.nojekyll` — Disables Jekyll processing so static assets serve cleanly on GitHub Pages.

## Wiring to Google Apps Script Backend
1. Deploy `../gas/` as a Google Apps Script Web App (**Execute as: Me**, **Who has access: Anyone**).
2. Open `config.js` in this folder and set:
   ```js
   window.TWC_GAS_BACKEND_URL = 'https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec';
   ```
3. Publish the contents of this folder to GitHub Pages (or open the live URL with `?gasUrl=...` / configure it anytime via Login -> Backend Setup or Settings).
