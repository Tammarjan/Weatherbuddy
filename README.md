# Weatherbuddy

Pakistan-focused weather map foundation, built as a mobile-friendly installable web app.

## Current foundation
- Responsive Leaflet map with CARTO dark basemap.
- Open-Meteo current conditions and 5-day forecast for searched or selected coordinates.
- Search places through Open-Meteo geocoding.
- Optional browser geolocation.
- Province boundary overlay attempts to load geoBoundaries ADM1 data.
- PWA manifest and basic service worker.

## Data and accuracy
Weather values are retrieved from Open-Meteo forecast endpoints. They are model-based forecast/current-condition fields, not direct readings from every district weather station. The first boundary layer is administrative province boundaries; district-level boundary data and spatial weather visualization remain future work. Earth Nullschool itself is not treated as a public API.

The current layer selector updates the legend and selected weather panel. A scientifically grounded animated wind field still requires a gridded wind-vector dataset; it is not yet implemented in this foundation.

## Run
Open index.html through a local web server or deploy the repository with GitHub Pages / Cloudflare Pages. External map tiles and weather/geocoding endpoints require internet access.

## Sources
- Open-Meteo Forecast API: https://open-meteo.com/en/docs
- Open-Meteo Geocoding API: https://open-meteo.com/en/docs/geocoding-api
- geoBoundaries: https://www.geoboundaries.org/
- Leaflet: https://leafletjs.com/
- CARTO basemaps: https://carto.com/basemaps/

## Next milestones
1. Verify and normalize Pakistan ADM1 and ADM2 GeoJSON boundaries.
2. Add district search and click-to-select polygons.
3. Build weather grid sampling and a real vector-based wind particle layer.
4. Add temperature, precipitation, humidity, pressure and cloud raster overlays.
5. Add caching, error handling, attribution and mobile performance checks.
