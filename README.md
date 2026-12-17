# elpasaporte.github.io

![El Pasaporte logo: a passport with a key on its cover, on a night-blue tile](https://raw.githubusercontent.com/elpasaporte/.github/main/brand/app-icon.svg)

_El pasaporte_ is Spanish for "the passport": one [gopass](https://www.gopass.pw/) password store, on every device. This repository is the organisation's landing page, served by GitHub Pages at <https://elpasaporte.github.io/>.

## Pages

- `index.html`: what elpasaporte is, with a card for each client and tool and a link to its repository.
- `install.html`: how to install the clients on Android, in the browser (from the browsers' stores), on macOS and on Linux.
- `privacy.html`: the privacy policy of every elpasaporte app and extension, and of this site. The Chrome Web Store and Firefox Add-ons link to it.

## How it is built

The site is plain HTML and one stylesheet in `site/`, with no build step, no JavaScript, no external fonts and no trackers. Each page carries a Content Security Policy that allows only its own images and stylesheet. The look is the frosted glass over an aurora background of [puente](https://github.com/elpasaporte/puente), with the same tokens, in light and dark.

## Development

You need [just](https://just.systems/), Node.js and pnpm. [lychee](https://lychee.cli.rs/) is optional; without it the link check is skipped.

```bash
just serve   # preview on http://localhost:8000
just ci      # biome (CSS, JSON), html-validate and the link check
just fmt     # format the CSS and JSON
```

CI runs the same checks, and the link check with lychee checks the links between the pages. `just links-online` also checks the links to other sites. Every push to `main` deploys `site/` to GitHub Pages; in the repository's settings, **Pages, Source** must be **GitHub Actions**.

## The family

| Repository                                                            | What it is                            |
| --------------------------------------------------------------------- | ------------------------------------- |
| [pasaporte-android](https://github.com/elpasaporte/pasaporte-android) | Android client                        |
| [puente](https://github.com/elpasaporte/puente)                       | Browser extension                     |
| [pilar](https://github.com/elpasaporte/pilar)                         | The extension's native host           |
| [pasaporte-mac](https://github.com/elpasaporte/pasaporte-mac)         | macOS AutoFill                        |
| [pasaporte-linux](https://github.com/elpasaporte/pasaporte-linux)     | Linux app                             |
| [pasaporte-ios](https://github.com/elpasaporte/pasaporte-ios)         | iPhone AutoFill                       |
| [reloj](https://github.com/elpasaporte/reloj)                         | One-time codes on a Wear OS watch     |
| [tienda](https://github.com/elpasaporte/tienda)                       | F-Droid repository                    |
| [revisor](https://github.com/elpasaporte/revisor)                     | Checks a store for problems           |
| [respaldo](https://github.com/elpasaporte/respaldo)                   | Recovery kit for the GPG key          |
| [herencia](https://github.com/elpasaporte/herencia)                   | Emergency access with Shamir shares   |
| [llavero](https://github.com/elpasaporte/llavero)                     | Secrets bound to one Mac's enclave    |
| [vigia](https://github.com/elpasaporte/vigia)                         | GitHub Action that guards a store     |
| [mudanza](https://github.com/elpasaporte/mudanza)                     | Import from other password managers   |
| [compartir](https://github.com/elpasaporte/compartir)                 | Page for one-off share links          |
| [formato](https://github.com/elpasaporte/formato)                     | The store format and its test vectors |
| [homebrew-tap](https://github.com/elpasaporte/homebrew-tap)           | Homebrew formulae                     |
| [habilidad](https://github.com/elpasaporte/habilidad)                 | A Claude Code skill for gopass        |

## License

[MIT](LICENSE)
