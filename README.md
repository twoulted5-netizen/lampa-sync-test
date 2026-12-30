# Lampa Sync Test publication

This repository is a static GitHub Pages publication target for the **Test** and **Debug** bundles built from the `test` branch of [lampa-sync](https://github.com/twoulted5-netizen/lampa-sync).

The source code and build workflows live in `lampa-sync`. This repository contains a small landing page and published artifacts only:

- `index.html`
- `Lampa-Sync-test.js`
- `Lampa-Sync-debug.js`
- `.nojekyll`

The source workflow updates only the two JavaScript bundles and `.nojekyll`. Do not add application source code or run a second build here.

## GitHub Pages setup

Enable Pages from the `main` branch, root directory. Then copy the exact URL shown under **Settings → Pages** into the source repository's Actions variable `TEST_PAGES_URL`.

The source repository also needs:

- Actions variable `TEST_PAGES_REPOSITORY=twoulted5-netizen/lampa-sync-test`
- Actions secret `TEST_PAGES_DEPLOY_TOKEN` with Contents read/write access to this repository
