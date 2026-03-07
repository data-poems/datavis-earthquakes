# Earthquake Monitor

[![Live Site](https://img.shields.io/badge/live-dr.eamer.dev-c84444?style=flat-square)](https://dr.eamer.dev/datavis/dashboards/earthquakes/)
[![MIT License](https://img.shields.io/badge/license-MIT-555?style=flat-square)](LICENSE)

A full-viewport globe that plots live seismic activity straight from the USGS real-time feed. Every dot is a real earthquake. The map refreshes automatically every five minutes so you never have to touch it.

![Earthquake Monitor screenshot](earthquakes-social.png)

## What it shows

Earthquakes are plotted on a Natural Earth projection with three visual encodings:

- **Size** - circle radius scales exponentially with magnitude (M2.5 through whatever the largest event is)
- **Color** - depth zone: red for shallow (<70 km), amber for intermediate (70-300 km), blue for deep (>300 km)
- **Pulse** - earthquakes from the last 12 hours get an animated ring so you can spot the freshest activity at a glance

Magnitude labels appear on events M5.0 and above so you don't have to guess the big ones.

## Time windows

Switch between three USGS feeds using the buttons in the status bar:

| Button | Feed | Minimum magnitude |
|--------|------|-------------------|
| 24h | Past day | M2.5+ |
| 7d | Past week | M2.5+ |
| 30d | Past month | M4.5+ |

The status bar also shows total event count, the strongest quake in the current window, and the last fetch time.

## Hovering

Mouse over any circle to see a tooltip with location name, magnitude, depth in km, how many hours ago it happened, and lat/lon coordinates.

## Data source

USGS Earthquake Hazards Program GeoJSON feeds:

```
https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/2.5_day.geojson
https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/2.5_week.geojson
https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/4.5_month.geojson
```

If the USGS fetch fails (network issue, CORS problem), the map falls back to a small set of hardcoded sample events so the visualization stays usable offline.

## Tech

- [D3.js v7](https://d3js.org/) for the SVG map and data binding
- [TopoJSON v3](https://github.com/topojson/topojson) + [world-atlas](https://github.com/topojson/world-atlas) for country outlines
- USGS GeoJSON API for live earthquake data
- Vanilla JS, no build step

The whole thing is a single `index.html`. No dependencies to install, no server needed beyond a static file host.

## Running locally

```bash
# Serve with any static server
python3 -m http.server 8000
# then open http://localhost:8000/
```

Or just open `index.html` directly in a browser - USGS has permissive CORS headers so the fetch works from `file://` too.

## Author

Luke Steuber - [lukesteuber.com](https://lukesteuber.com) - [@lukesteuber.com](https://bsky.app/profile/lukesteuber.com) on Bluesky

More visualizations at [dr.eamer.dev/datavis](https://dr.eamer.dev/datavis/)

## License

MIT
