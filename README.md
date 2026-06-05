# GlobeTime — World Clock

Live global time zone dashboard. Single-file HTML app showing current time simultaneously for 12 major cities worldwide.

## Features

- **12 cities** — New York, London, Paris, Berlin, Dubai, Mumbai, Singapore, Tokyo, Sydney, São Paulo, Mexico City, Los Angeles
- **Live clocks** — HH:MM:SS updates every second
- **Day/Night indicators** — ☀️ during daytime (06:00–17:59), 🌙 at night
- **Auto-sort** — Daytime cities rise to top
- **Search/filter** — Type to filter by city or country name
- **Bilingual** — English / Indonesian (Bahasa) toggle
- **Mobile-first** — 2-column grid on phones, 3 on tablet, 4 on desktop
- **Dark editorial theme** — Deep navy background, warm gold (#D4A574) and cream (#F5F0E8) accents

## Usage

Open `index.html` in any modern browser. No build step, no server required.

## Tech

- Vanilla JavaScript (ES6)
- CSS Grid + Custom Properties
- Google Fonts: DM Serif Display, DM Mono
- Single-file (`index.html`) — embedded CSS + JS
- Zero dependencies

## Timezone Handling

City times are derived from `Date()` + `getTimezoneOffset()`, using static UTC offsets (no DST adjustment):

| City | UTC Offset |
|------|-----------|
| Los Angeles | UTC−8 |
| Mexico City | UTC−6 |
| New York | UTC−5 |
| São Paulo | UTC−3 |
| London | UTC+0 |
| Paris | UTC+1 |
| Berlin | UTC+1 |
| Dubai | UTC+4 |
| Mumbai | UTC+5:30 |
| Singapore | UTC+8 |
| Tokyo | UTC+9 |
| Sydney | UTC+10 |

Cities that observe daylight saving time will be ±1 hour off during DST periods.

## Project Structure

```
/projects/globetime/
├── index.html   — Single-file application
├── README.md    — This file
└── meta.json    — Project metadata
```

## License

MIT
