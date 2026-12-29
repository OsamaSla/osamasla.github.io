# osamasla.github.io

Root GitHub Pages site for the `OsamaSla` account.

- `/.well-known/assetlinks.json` — Android Digital Asset Links for the `io.github.osamasla.twa` TWA, so the APK opens standalone without browser UI.
- `index.html` — redirects to the app at `/live-arabic-bible-pwa/`.
- `.nojekyll` — required so GitHub Pages serves the `.well-known` folder.

When the signing key or package id changes, update the SHA-256 fingerprint or package name in `.well-known/assetlinks.json`.
