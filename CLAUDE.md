# CLAUDE.md

The landing page of the elpasaporte organisation, on GitHub Pages. `README.md` says what each page is for.

## Rules

- **Plain and static.** HTML and `site/assets/site.css` only: no framework, no build step, no JavaScript, no external fonts, images or trackers. The CSP `<meta>` in each page allows `'self'` images and styles only; loosen it only with a reason.
- **The header, the footer and the `<head>` are copied in every page.** A change to one is made in all three, and `aria-current="page"` marks the page's own menu item.
- **The design tokens are puente's** (`web-extension/theme.css` in elpasaporte/puente). Keep them in step; only `--link` and `--text-muted` differ, for 4.5:1 contrast.
- **`privacy.html` is the privacy policy the browser stores link to.** Keep its address, and change its date when its content changes.
- **A new repository in the organisation gets a card in `index.html`** and a row in the README's table, linked as `https://github.com/elpasaporte/<name>`.
- **This repository is public.** No email address, token, key or anything from a real password store.

## Commands

`just ci` runs biome (CSS, JSON), html-validate and lychee (skipped when it is not installed). `just fmt` formats. `just serve` previews.
