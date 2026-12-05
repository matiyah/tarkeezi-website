# Tarkeezi website

Static site for the Tarkeezi iPhone app: home, features, FAQ, support and privacy policy.
Served at https://tarkeezi.com with GitHub Pages from the `main` branch root (see `CNAME`). No build step.

- `index.html`, `features.html`, `faq.html`, `support.html`, `privacy.html`
- `assets/` holds the shared stylesheet and icons

Preview locally: `python3 -m http.server 8000` then open http://localhost:8000.

The privacy page URL is used in the app's Settings and in App Store Connect, so keep `privacy.html` at the same path.
