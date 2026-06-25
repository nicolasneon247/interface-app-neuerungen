# Interface App – Neuerungen

Static release-notes page for the TRASER Interface App, published via GitHub Pages.

It is fully self-contained: React is bundled under `vendor/`, so the page renders
with no external CDN and works even behind a restrictive corporate network
(Google Fonts load from the web but degrade gracefully to system fonts if blocked).

## Files
- `index.html` – the page (renders a declarative template via the `support.js` runtime)
- `support.js` – the rendering runtime (loads React from `vendor/`)
- `vendor/` – React + ReactDOM (UMD, v18.3.1)
- `assets/` – TRASER logos
- `.nojekyll` – tells GitHub Pages to serve files as-is

## Local preview
Open `index.html` directly in a browser, or serve the folder:

```
python -m http.server 8000
```

then visit http://localhost:8000/
