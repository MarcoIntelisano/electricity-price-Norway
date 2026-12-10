# Electricity Price

A small installable web app (PWA) that shows today's and tomorrow's Norwegian electricity spot prices as a step chart, with the cheapest time window highlighted.

**Live app:** https://marcointelisano.github.io/electricity-price-Norway/

## Features

- Hourly spot price chart: Yesterday, Today, Tomorrow, Yesterday–today, Today–tomorrow or 3 days, with today's average and a "now" marker
- Key figures: current price, today's average, lowest and highest price, and tomorrow compared with today
- Cheapest time window (1–6 hours) across the coming hours, shown in the chart. Useful for planning the dishwasher, washing machine or EV charging
- Settings: price area (NO1–NO5), VAT (25%), estimated strømstøtte (electricity subsidy) and your contract markup (påslag)
- Hourly price table
- Interface in English, Italian or Norwegian: follows the device language by default, with IT / EN / NO buttons to switch (the choice is remembered)
- Installable on Android, iPhone and desktop. Refreshes automatically and shows the last downloaded prices if the connection drops

## Data

Spot prices come from Nord Pool through the free API at [hvakosterstrommen.no](https://www.hvakosterstrommen.no). Grid rent (nettleie) and grid taxes are not included. The strømstøtte calculation is an estimate (90% of the part above 75 øre/kWh excl. VAT).

## Install on your phone

1. Open the live app link in Chrome (Android) or Safari (iPhone).
2. Android: menu **⋮ → Install app**. iPhone: **Share → Add to Home Screen**.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The app: layout, chart and logic in a single page |
| `manifest.webmanifest` | App name, colours and icons for installation |
| `sw.js` | Service worker that keeps the app available offline |
| `icon-192.png`, `icon-512.png`, `icon-maskable.png`, `apple-touch-icon.png` | App icons |

## Hosting

The app is served by GitHub Pages from the `main` branch (root folder). It needs no build step.
