# Sydney to Hobart 2026 tracker

A single-page, installable web app for following the fleet on a phone, tablet or computer.

## Features

- Map of yacht positions, colour coded by IRC division, with a colour key
- Fleet list in order on the water, with a separate retired section
- Search by yacht or owner, and favourites
- Tap a yacht for owner, division, handicap places, speed, course, distance to go, elapsed time, wind and track trail
- Rhumb line, wind and pressure overlay, and a nautical mile / km scale (each can be switched off)

## Files

| File | Purpose |
|---|---|
| `index.html` | The app |
| `manifest.json`, `sw.js` | Make it installable |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App icons |

## Setup with GitHub Pages

1. Upload all the files to the root of a public repository.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, then **main** and **/ (root)**.
3. Open the address shown after a few minutes.

## Install

- **Android:** tap **Install app**, or use the browser menu.
- **iPhone and iPad:** in Safari, tap **Share → Add to Home Screen**.

## Changing the race

The app is set to race `199` (2026). To view another race, add `?race=NUMBER` to the address. For a new year, also change the start time (`START`), the title and the race number in `index.html`.

## Data sources

- Race data: the Cruising Yacht Club of Australia (CYCA) tracker feed. This is used without official documentation and may change or stop working.
- Wind and pressure: [Open-Meteo](https://open-meteo.com/) model estimates, not readings from the yachts.
- Map: © OpenStreetMap contributors, shown with [Leaflet](https://leafletjs.com/).

## Disclaimer

This is an unofficial personal project, not affiliated with or endorsed by the CYCA or Rolex. Do not use it for navigation or safety. Check the official tracker for results.
