# Weatherbuddy

Pakistan-focused weather map PWA with an interactive Leaflet map, district boundaries, current location details and a five-day forecast.

## Current features

- Responsive dark map centered on Pakistan.
- **Animated wind field:** particles move according to sampled 10 m wind speed and direction.
- **Weather fields:** temperature, precipitation, relative humidity, mean sea-level pressure and cloud cover.
- **Pakistan-wide sampling:** a 9 × 8 coordinate grid (72 locations) is requested in one Open-Meteo multi-location API request.
- **Province boundaries:** geoBoundaries ADM1 GeoJSON is used to outline and clip the weather visualization to Pakistan.
- **District boundaries:** optional ADM2 boundary layer; tap a district to load weather for its center.
- Search Pakistan cities and districts, tap the map to inspect a location, or use browser geolocation.
- Current conditions and a five-day daily forecast for the selected location.
- PWA manifest with an SVG app icon, versioned service-worker shell caching and a ten-minute local cache for the sampled weather grid.

## Weather visualization and interpretation

The scalar weather layers are spatial visualizations of sampled model values. The app blends the 72 sample points into a continuous-looking color field; it is not a radar image, satellite observation or a high-resolution official warning product.

Wind particles use the nearest sampled grid vector to determine their direction and speed. Their movement is an illustrative animation of the model wind field, not a physical atmospheric simulation.

Open-Meteo supplies model-based weather values. They are not direct observations from every district weather station, and the displayed conditions can differ from local station readings.

## Data sources

- [Open-Meteo Forecast API](https://open-meteo.com/en/docs) — current conditions, daily forecast and multiple-coordinate requests.
- [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api) — Pakistan place search.
- [geoBoundaries API](https://www.geoboundaries.org/api) — Pakistan ADM1 and ADM2 GeoJSON boundaries (the current API metadata identifies the supplied Pakistan layers as representing 2019).
- [Leaflet](https://leafletjs.com/) — interactive map.
- [CARTO basemaps](https://carto.com/basemaps/) and OpenStreetMap contributors — background map tiles.

## Run and PWA notes

The repository includes a GitHub Actions workflow at `.github/workflows/deploy.yml` for GitHub Pages. One-time repository setup is required: open **Settings → Pages**, then set **Build and deployment → Source** to **GitHub Actions**. After that, merging to `main` publishes the PWA at `https://tammarjan.github.io/Weatherbuddy/`; the workflow can also be run manually from the Actions tab.

For local testing, serve the repository over HTTPS or a local web server; service workers do not run from a `file://` URL. The map tiles, Open-Meteo weather and geocoding endpoints, and geoBoundaries data all require an internet connection. The service worker caches the app shell, not a complete offline copy of the live map or weather services.

## Validation

GitHub Actions checks the inline JavaScript syntax and PWA manifest JSON when changes are pushed or a pull request is opened.

## Planned improvements

1. Improve weather-grid resolution while keeping API usage and mobile performance reasonable.
2. Add district-level selection/search polish and local weather summaries.
3. Add time-step playback for hourly weather fields.
4. Add clearer data timestamps, model attribution and quality checks.
5. Add automated tests for geographic clipping and wind-vector calculations.
