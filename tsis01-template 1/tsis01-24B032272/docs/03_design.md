# Design

## Sitemap and wireframes
Single page.
```
[Header: nav About | Skills | Projects | Contact      KK RU EN]
[Hero: name + tagline]
[About]
[Skills: tags]
[Projects: cards]
[Contact: email]
[Footer]
```

## UML diagrams
Put diagram files in `diagram/` (e.g. use case: Visitor -> View sections, Switch language, Open email link).

## Architecture and page structure
One static file `src/index.html` with embedded CSS and JS. No server, no build tools.

## Navigation
Sticky header with anchor links (`#about`, `#skills`, `#projects`, `#contact`).

## Language switching
Buttons KK / RU / EN. A JS dictionary `T` holds all strings; elements with `data-i18n` are updated and `<html lang>` is changed. Default: saved choice, else browser language, else English.

## Storage
`localStorage` key `lang` stores the language only. Wrapped in try/catch; the site works if storage is blocked.

## Design decisions and trade-offs
- One file: simple to host and review, but less modular.
- System fonts: fast and no licensing issue, but less unique look.
- No form: no data collection, but visitors must use their own email app.
- Colours are inspired by the Kazakhstan flag (sky blue and gold).

## Reused components
None. No libraries or templates.
