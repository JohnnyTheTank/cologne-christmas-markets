# Cologne at Christmas

[Open the live map](https://cologne-christmas.swninja.dev/)

A mobile-first map of Cologne's 2026 Christmas markets. Coordinates are stored in `cologne-markets.json`; no geocoding service or API key is required at runtime. Map tiles are served by OpenStreetMap and require an internet connection. Geolocation requires HTTPS or localhost and browser permission. Distances are straight-line distances, while navigation links request walking directions.

The app can be installed from a supported browser. Its interface and market data are available offline after the first visit; map tiles and walking directions require an internet connection.

The live site uses the self-hosted Umami instance at `analytics.swninja.dev` for page-view analytics. Tracking is restricted to the production domain.

## Development

```sh
npm ci
npm run dev
```

## Docker

```sh
docker build -t cologne-christmas .
docker run --rm -p 8080:80 cologne-christmas
```

Open http://localhost:8080. Visited markets are stored in the browser's localStorage.
