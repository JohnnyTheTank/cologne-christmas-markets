# Cologne at Christmas

A mobile-first map of Cologne's 2026 Christmas markets. Coordinates are stored in `cologne-markets.json`; no geocoding service or API key is required at runtime. Map tiles are served by CARTO using OpenStreetMap data and require an internet connection. Geolocation requires HTTPS or localhost and browser permission. Distances are straight-line distances, while navigation links request walking directions.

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
