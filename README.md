# Screen Log

A personal log of every film and TV show I watch: a poster wall or list grouped by month, with filters for year, month, type, genre, country, cast and director/creator, plus one-tap logging from a TMDB search.

This repo holds **only the app**: one `index.html`, a manifest and icons. It contains no viewing data, no keys and no tokens.

## How privacy works

- The viewing log lives in a separate **private** repo (`screen-log-data`), as one JSON file per year plus `index.json` and `overrides.json`.
- The app reads and writes that repo through the GitHub API, using a fine-grained token scoped to that one repo (Contents: Read and write, nothing else).
- The token, the TMDB API key and a passcode are entered once per device and kept in that browser's local storage. They are never committed anywhere.
- **Be aware:** this page's URL is public, as every GitHub Pages site on a free account is. Anyone who finds it sees only a setup or passcode screen and no data. The passcode is a convenience lock, not real security. The real protection is the private data repo and the token.

## Setting up a device

1. Open the site and enter a passcode, your GitHub username, `screen-log-data`, your token and your TMDB API key.
2. On a tablet or phone: Share → **Add to Home Screen** for a full-screen app.

## Importing history

Settings (⚙) → **Import from IMDb** → pick a year's list exports (`.xlsx` or `.csv`) → review → Save.
Same title on the same date counts as a duplicate. The same title on different dates is kept as two viewings, unless `overrides.json` says to skip one.

## Hand corrections (`overrides.json` in the data repo)

- `"tt…": { "tmdb": ["tv", 123] }` uses this TMDB entry for an IMDb ID.
- `"tt…": { "patch": { ... } }` corrects fields (e.g. country, alternative titles).
- `"tt…": { "manual": { ... } }` is a hand-built record for titles TMDB lacks.
- `"tt…@YYYY-MM-DD": { "skip": true }` leaves one IMDb row out of imports.
- `"tt…@YYYY-MM-DD": { "season": 2 }` marks one viewing as a specific season.

The **Find match** button on a flagged title writes these for you.

## Troubleshooting

- **Red dot / "GitHub rejected the access token (401)"**: the token has expired or has the wrong permissions. Make a new one and update it in Settings. Changes made meanwhile stay on the device and sync once it works.
- **404**: check the username and repo name in Settings (they are case-sensitive).

This product uses the TMDB API but is not endorsed or certified by TMDB.
