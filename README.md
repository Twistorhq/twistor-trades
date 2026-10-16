# twistor-trades

Twistor Trades prelaunch site, served at **https://twistortrades.co** via GitHub Pages.

## Source of truth

The canonical source is `src/pages/trades/index.astro` (+ `src/styles/trades-launch.css`)
in [Twistorhq/twistor-website](https://github.com/Twistorhq/twistor-website).
This repo is a **deploy mirror**: `index.html` is the built `/trades/` page with the
trades CSS inlined (zero external assets), so it serves standalone at the domain root.

## Updating

1. In `twistor-website`, build: `npm run build`
2. Regenerate: inline `src/styles/trades-launch.css` into `dist/trades/index.html`
   replacing the `/_astro/*.css` link, save as `index.html` here.
3. Commit + push. Pages redeploys automatically.

When the trades site graduates beyond a prelaunch page, this repo becomes its home
and the mirror note above gets retired.
