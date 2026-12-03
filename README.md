# Weatherbuddy

A Pakistan-focused, installable weather-map PWA with interactive location lookup, province and district boundaries, model-based weather visualizations, and a five-day local forecast.

## Features

- Mobile-first responsive dashboard with current conditions and a five-day forecast.
- Interactive Pakistan map with city search, device geolocation, and tap-to-inspect weather.
- Animated 10 m wind-flow illustration based on sampled model vectors.
- Interpolated map layers for temperature, precipitation, relative humidity, sea-level pressure, and cloud cover.
- Province boundaries and optional district boundaries from geoBoundaries.
- Pakistan-wide weather sampling from a 9 × 8 grid (72 coordinate points) using one Open-Meteo multi-location request.
- PWA manifest, app icon, versioned service-worker shell caching, and a ten-minute cache for sampled weather data.

## Data interpretation

Weather values come from Open-Meteo forecast models. The 72 grid points are interpolated into a continuous-looking map field; this is a visualization of model output, not a radar image, satellite observation, or direct weather-station reading for every district. Wind particles illustrate sampled model wind vectors and are not a physical atmospheric simulation. Forecasts may differ from local station observations.

## Data sources and map attribution

- [Open-Meteo Forecast API](https://open-meteo.com/en/docs) — current conditions, daily forecast, and multi-coordinate requests.
- [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api) — Pakistan city and place search.
- [geoBoundaries API](https://www.geoboundaries.org/api) — Pakistan ADM1 and ADM2 GeoJSON boundaries.
- [Leaflet](https://leafletjs.com/) — interactive map library.
- [OpenStreetMap](https://www.openstreetmap.org/copyright) — standard raster tiles and visible map attribution.

The map uses the official tile.openstreetmap.org raster endpoint. It requests tiles for the current interactive viewport only; it does not prefetch or offer offline map downloads. See the [OpenStreetMap tile usage policy](https://operations.osmfoundation.org/policies/tiles/).

The previous CARTO raster endpoint displayed an API-key-required watermark after CARTO introduced mandatory keys for its basemaps. Weatherbuddy no longer depends on CARTO tiles.

## Deploy to GitHub Pages

The repository includes a GitHub Actions deployment workflow. In the repository, open Settings → Pages and set Build and deployment → Source to GitHub Actions. The workflow deploys the repository root after pushes to main.

Expected URL: https://tammarjan.github.io/Weatherbuddy/

## Offline behavior

The service worker caches the app shell for a basic offline launch. Weather APIs, geocoding, boundary downloads, Leaflet assets, and live map tiles require an internet connection. Standard OpenStreetMap tiles are not cached for offline map use.

## Validation

GitHub Actions validates the inline JavaScript syntax and PWA manifest JSON on pushes and pull requests.
