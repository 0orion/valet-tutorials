# Valet Tutorials & Grant

Standalone site (GitHub Pages) for the Valet wallet tutorials and the open grant
proposal. A satellite of [valet.finance](https://valet.finance) — the logo and the
off-site footer links (Features / Contact) point back to the live main site.

## Pages (3-item nav, shared across all)

- `index.html` — **Valet Wallet Tutorial** (landing page)
- `hosted-channel.html` — **Hosted Channel Tutorial**
- `grant.html` — **Grant** (open grant proposal + PDFs in `assets/`)

Donate lives inside the grant page (`#support`) and as a button in the footer of
the two tutorial pages (linking to `grant.html#support`).

## Assets

- `css/`, `js/` — shared tutorial styles + Markdown renderer
- `valet/`, `hosted-channel/` — per-tutorial Markdown (`en.md`) + images
- `assets/` — grant PDFs
- `images/` — Valet logo
- `.nojekyll` — disables Jekyll on Pages

Tutorial content is Markdown rendered client-side by `js/tutorial.js`, so it needs a
real HTTP server (Pages, or `python3 -m http.server`), not `file://`.

## Hosting

GitHub Pages, default branch root. Live at `https://0orion.github.io/valet-tutorials/`.
