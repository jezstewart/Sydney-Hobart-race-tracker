# Sydney to Hobart tracker

A single-page, installable web app for following the fleet on a phone, tablet or computer.

## Features

- Map of yacht positions, colour coded by IRC division, with a colour key
- Fleet list in order on the water, with a separate retired section
- Search by yacht or owner, and favourites
- Tap a yacht for owner, division, handicap places, speed, course, distance to go, elapsed time, wind and track trail
- Show the whole fleet or one division
- Start and finish lines (approximate)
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

Tap **Install app** at the top of the page. If nothing happens, use the browser menu:

| Browser | Steps |
|---|---|
| Chrome (Android) | **⋮** → **Add to Home screen** → **Install** |
| Samsung Internet | **☰** → **Add page to** → **Home screen** |
| Brave (Android) | **⋮** → **Add to Home screen** or **Install app** |
| Safari (iPhone, iPad) | **Share** → **Add to Home Screen** |

Menu wording can differ between browser versions.

If it doesn't install properly:

- Check that `manifest.json`, `sw.js` and the icon files are next to `index.html`.
- If you opened the page from a link inside another app, open it in your browser first.

The **Install app** button is hidden inside the installed app. The browser version also hides it once it knows the app is installed.

## Changing the race

Tap the **Race** button, enter the race number and confirm. The number is remembered in that browser. The start time and year come from the feed.

To find a number, open the official tracker with your browser's developer tools on the **Network** tab, and look for `races/NUMBER`. Check the start date and status, as more than one number can share a start time.

## Data sources

- Race data: the Cruising Yacht Club of Australia (CYCA) tracker feed. This is used without official documentation and may change or stop working.
- Wind and pressure: [Open-Meteo](https://open-meteo.com/) model estimates, not readings from the yachts.
- Map: © OpenStreetMap contributors, shown with [Leaflet](https://leafletjs.com/).

## Disclaimer

This is an unofficial personal project, not affiliated with or endorsed by the CYCA or Rolex. Do not use it for navigation or safety. Check the official tracker for results.
