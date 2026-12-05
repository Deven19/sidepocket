# Sidepocket: website, support and privacy pages

Static pages for the Chrome Web Store links: no scripts, no trackers, no external requests (fonts are bundled).

In the extension's repo the pages are generated: `npm run store-assets` makes the pictures in `img/`, then `npm run site` writes the three HTML files (the privacy page from `docs/PRIVACY.md`). Edit `scripts/site.mjs`, not the HTML.

| Page | Store field |
|---|---|
| `index.html` | Official URL / Homepage |
| `support.html` | Support URL |
| `privacy.html` | Privacy policy URL |

## Publishing (public repo + GitHub Pages)

The extension's repository is private, so these pages live in a separate **public** repository that also takes the public issues:

1. Create a public repo `Deven19/sidepocket` (Issues on).
2. Copy the contents of this folder to its root (including `.github/` and `.nojekyll`) and push to `main`.
3. Settings → Pages → Deploy from branch → `main` / root.
4. The pages appear at `https://deven19.github.io/sidepocket/`. Paste the three URLs into the store listing (`store/listing.md` → Links).
5. After the store update is live, replace `https://chromewebstore.google.com/search/Sidepocket` in `index.html` and `support.html` with the item's own URL.

If you pick another repo name or host, update the URLs in `support.html`, `index.html`, `.github/ISSUE_TEMPLATE/config.yml`, `docs/PRIVACY.md` and `store/listing.md`.

Fonts: Geist (SIL Open Font License, `OFL-Geist.txt`).
