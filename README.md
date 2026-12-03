# Weatherbuddy

A Pakistan-focused, installable weather map with an Earth Nullschool-inspired animated wind field, pressure-level controls, convergence diagnostics and local forecasts.

## Wind chart

The wind view uses NOAA GFS fields through the Open-Meteo GFS API. It requests five wind levels over a regional grid covering Pakistan and neighbouring areas:

- Surface (10 m)
- 850 hPa
- 700 hPa
- 500 hPa
- 250 hPa

The 725 regularly spaced sample locations are interpolated in the browser using bilinear u/v-vector interpolation. Animated particles follow the resulting vector field and are colored by wind speed. The chart also includes:

- **850 hPa convergence/divergence:** calculated from horizontal wind-vector derivatives on the sampled grid. Positive values indicate convergence; negative values indicate divergence.
- **500 hPa geopotential-height contours:** shows the shape and southward dips of mid-tropospheric height contours used to inspect upper-air trough patterns.
- A displayed GFS valid time, selectable pressure levels, and an adjustable map view over Pakistan and the surrounding region.

This is an independent implementation inspired by the general wind-field visualization approach used by Earth Nullschool; it is not the Earth Nullschool website or a pixel-for-pixel copy. Earth Nullschool identifies GFS as its weather-data source and documents its pressure-level wind overlays. The original open-source Earth project describes bilinear interpolation and canvas-based particle animation.

## Interpretation and limitations

The wind field is based on GFS model values sampled at approximately 1-degree spacing for this regional chart, not a full native-resolution GRIB grid. Bilinear interpolation creates a smoother flow between sampled points but does not add new meteorological detail.

Convergence is a calculated horizontal-wind diagnostic at 850 hPa. It is not, by itself, proof of rainfall, thunderstorms or surface convergence. For trough analysis, inspect the southward curvature of the 500 hPa geopotential-height contours together with the wind flow; do not treat a single contour bend as an automatic warning.

The map uses model output and should be compared with official Pakistan Meteorological Department bulletins and other observations before operational decisions.

## Other app features

- Mobile-first weather dashboard with current conditions and a five-day local forecast.
- City/district search, device geolocation, map tap-to-inspect and province/district boundary layers.
- Scalar weather layers: temperature, precipitation, relative humidity, sea-level pressure and cloud cover.
- PWA manifest, SVG app icon, versioned service-worker shell caching and local weather-grid caching.

## Data sources and attribution

- [Open-Meteo GFS API](https://open-meteo.com/en/docs/gfs-api) — GFS wind speeds/directions at pressure levels, geopotential height and vertical velocity.
- [Open-Meteo Forecast API](https://open-meteo.com/en/docs) — local current weather and five-day forecast.
- [geoBoundaries](https://www.geoboundaries.org/api) — Pakistan ADM1 and ADM2 GeoJSON boundaries.
- [Leaflet](https://leafletjs.com/) — interactive map.
- [OpenStreetMap](https://www.openstreetmap.org/copyright) — map tiles and attribution.
- [Earth Nullschool](https://earth.nullschool.net/about) and [its open-source Earth project](https://github.com/cambecc/earth) — reference for the wind-visualization concept and public implementation notes.

The map uses the standard OpenStreetMap raster tile endpoint and only requests tiles for the visible map area. It does not prefetch or provide offline map downloads. See the [OpenStreetMap tile usage policy](https://operations.osmfoundation.org/policies/tiles/).

## Deploy to GitHub Pages

The repository includes a GitHub Actions deployment workflow. In repository Settings → Pages, set Build and deployment → Source to GitHub Actions.

Expected app URL: https://tammarjan.github.io/Weatherbuddy/

## Offline behavior

The service worker caches the app shell for a basic offline launch. GFS/forecast weather requests, geocoding, boundary downloads, Leaflet assets and live map tiles require an internet connection.

## Validation

GitHub Actions checks inline JavaScript syntax, PWA manifest JSON and icon assets on pushes and pull requests.
