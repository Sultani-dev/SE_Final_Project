# Agent instructions

## Scope
Static personal website in `src/index.html` (HTML, CSS, vanilla JS). Pages: About, Skills, Projects, Contact. Languages: kk, ru, en. No backend, no accounts, no database.

## Commands
- Run locally: open `src/index.html` in a browser, or `python -m http.server 8000` in `src/`.
- No build step and no dependencies.

## Conventions
- One HTML file; all text lives in the `T` dictionary (keys `en`, `ru`, `kk`) and in `data-i18n` attributes.
- Semantic HTML, visible keyboard focus, responsive layout, light and dark theme.
- No external scripts, fonts or images (system fonts only).
- Every AI change is logged in `ai/exchange-XX.md`.

## Acceptance criteria
- All three languages show the same sections and switch without reload.
- Works on mobile (360 px) and desktop.
- Navigation links reach every section.
- Site loads over HTTPS from the hosting platform.

- Public repository: no secrets or private data.
- All hosting platforms, URLs and assets use HTTPS.
