# Flightlog — Cloudflare Pages starter

A small personal flight-log prototype with a light MapLibre map.

## Current features
- Add and delete flights manually
- Flight count, approximate distance, air time and unique airport statistics
- Map routes for the airport codes included in the starter dataset
- Export your entries as JSON
- Browser-local storage (data stays in this browser)

## Important limitations
- This is not live flight tracking and does not look up flight numbers yet.
- Data is stored in browser local storage. It is not synced between devices and clearing browser data can erase it. Export backups regularly.
- Route distances are calculated only for airport codes in the included coordinate list. Add more airport coordinates in `index.html` as needed.
- The map uses MapLibre GL JS from a CDN and CARTO's public Positron style. Review their terms and usage policies before relying on them for a public/high-traffic service.

## Deploy to Cloudflare Pages
1. Create a private GitHub repository and upload `index.html` and this README.
2. In Cloudflare, open **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Select the repository. Framework preset: **None**.
4. Build command: leave blank. Build output directory: `/` (or `.` if the dashboard requires it).
5. Deploy. Cloudflare will give you a `*.pages.dev` address.

You can add a custom subdomain and Cloudflare Access protection after verifying the Pages deployment.
