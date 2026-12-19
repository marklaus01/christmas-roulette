# Christmas Roulette — iPhone PWA

## What's included
- `index.html` — your original roulette game with PWA metadata and service-worker registration.
- `manifest.webmanifest` — iPhone-installable app metadata.
- `sw.js` — offline cache for the app shell.
- `icons/` — app icons for supported install surfaces.

The roulette prizes, probabilities, wheel artwork, animation, snowfall, and sound code have been preserved.

## Publish it over HTTPS
A PWA must be served from HTTPS (or localhost for testing). You can use GitHub Pages or Netlify.

### GitHub Pages
1. Create a GitHub repository (for example, `christmas-roulette`).
2. Upload all files and the `icons` folder from this package to the repository root.
3. In repository Settings → Pages, deploy from the `main` branch and `/ (root)`.
4. Open the generated HTTPS website on your iPhone in Safari.

### Install on iPhone
1. Open the HTTPS website in Safari.
2. Tap the Share button.
3. Choose **Add to Home Screen**.
4. Keep **Open as Web App** enabled if shown, then tap **Add**.
5. Launch Christmas Roulette from the Home Screen.

## Notes
- The first visit requires an internet connection to load the site and cache the app.
- After the service worker has installed and cached the files, the app shell can open offline.
- Sound behavior can depend on iOS audio policies; tap Spin to enable playback.
