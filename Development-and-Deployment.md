# Development and Deployment

## Run locally

Requires Python 3. Run this command in the directory containing `index.html`:

```bash
python -c "import http.server as s; s.SimpleHTTPRequestHandler.extensions_map['.mjs'] = 'text/javascript'; s.test(HandlerClass=s.SimpleHTTPRequestHandler, port=8000, bind='127.0.0.1')"
```

Open <http://127.0.0.1:8000>. There is no build step. The browser loads the ES modules in the source directly.

## Directory structure

```
index.html  privacy.html  terms.html  profile.json   pages and legacy vocabularies
library/     official design library official.json and releases/ for each version
assets/      fonts, images
vendor/      third-party code
src/
  app.mjs    entry point
  engine/    draw engine, design library read/write and upgrades
  studio/    Studio: character sheet, row editor, AI Autofill
  library/   Library page
  history/   history page, deletion, backup archives, local archive read/write
  images/    Images: endpoints, tasks, drawer, masonry grid, viewer, brush mask
  cloud/     Google sign-in, Drive, Cloud gallery
  tools/     Tools page: denoise (WebGPU inference runs in a worker)
  ui/        shared controls, localization
  sky/       background star field and moon
styles/      styles
tools/       build scripts and deployment manifest
```

Test files `*.test.mjs` are kept in the same directory as the modules they test.

## Tests and build

Requires Node.js 24.

```bash
npm test          # node --test, runs all unit tests
npm run build     # generates dist/, the content deployed to GitHub Pages
```

`tools/site-assets.mjs` lists every file to deploy. The build copies only files in the list. Add new modules or styles to the list. Tests check that all files referenced by pages, styles, and modules are in the list.

After changing interface text, rebuild the Chinese font subset. See `assets/fonts/README.md` for steps.

## Modify the official design library

When changing `library/official.json`, also increment `profileVersion` and copy the previous version to `library/releases/<旧版本>.json`. Browsers with a saved old version use this file to check whether the user changed the design library, then decide whether to update automatically or merge. `engine-golden-v2.json` records the prompt for a set of selections. Regenerate it if the prompt format changes.

## GitHub Pages deployment

For the first deployment, set the source to **GitHub Actions** under repository **Settings → Pages → Build and deployment**. The workflow runs tests and builds on PRs, then publishes `dist/` when `main` is updated. You can also run it manually from the Actions page.

The site address is `https://yatsukirenka.github.io/MoonlightTheater/`. The OAuth client's **Authorized JavaScript origin** and the custom gateway's CORS allowlist entries are both set to `https://yatsukirenka.github.io`. Update both if you switch to a custom domain.

## Browser support

Supported browsers are stable releases of Chrome, Edge, Firefox, macOS Safari, and iOS Safari released within the 24 months before the website version's release date. The supported range moves forward with each release. The app uses feature detection and fallbacks for newer APIs.
