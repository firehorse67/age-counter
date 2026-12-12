# Age Counter

A self-contained single-page web app that calculates exactly how old you are — in years, months, days, hours and minutes — based on your name, date, time and place of birth.

**Live:** [apps.goreythings.com](https://apps.goreythings.com/age-counter.html)

## Features

- Precise age calculation accounting for historical timezone rules (DST etc.)
- 24-hour time entry — leave blank to default to 12:00 noon
- 195 countries with correct IANA timezone assignments
- Timezone picker for multi-timezone countries (Australia, USA, Canada, Russia, Brazil, Mexico, Indonesia and more)
- Live counter updating every 10 seconds
- Fully responsive Material Design layout
- Single HTML file — no build step, no dependencies, no server required

## Usage

Open `public/age-counter.html` in any modern browser. No installation needed.

## Deployment

The app is a self-contained static file served from the `public/` directory.

- **Any static host:** upload `public/age-counter.html`.
- **Cloudflare Workers:** `npx wrangler deploy` (configured via `wrangler.jsonc`, which serves `public/` as static assets). Connected to this repo's `main` branch for automatic builds.

## Technology

- Vanilla HTML / CSS / JavaScript
- Google Fonts (Roboto, loaded from CDN)
- `Intl.DateTimeFormat` for accurate historical timezone conversion

## Made by

[Gorey Things](https://www.goreythings.com)
