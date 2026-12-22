# Vaughan Fire Services — Station Atlas

Explore response times, idle capacity, station comparisons and truck activity in Vaughan from 2023 to 2025.

Vaughan Fire and Rescue Service contributed the incident data.

## Incident locations

Blue circles show incident counts in approximate 500-metre areas. Larger circles represent more incidents. The Atlas matches street addresses to York Region address points locally, then groups the matches into grid cells. The circles represent area totals, not postal codes or individual properties. Unmatched incidents remain in the overall totals.

## View locally

Run `python -m http.server 8000 --bind 127.0.0.1 --directory dist` from this folder, then open http://localhost:8000. Internet access is needed for the OpenStreetMap basemap.

## GitHub Pages

Upload the contents of the supplied GitHub ZIP to a repository. Under **Settings → Pages**, choose **GitHub Actions**. The included workflow publishes `dist/` when changes are pushed to `main`, or can be run manually.

Map: © OpenStreetMap contributors. Municipal boundary: York Region. Built with Leaflet and Chart.js; their licences are included in `dist/vendor/`.

Rebuilding with `python scripts/build_data.py` automatically applies `scripts/privacy.py` before writing the distribution. Do not publish source CSVs or the local geocoding cache.
