# Earthquake Monitor

[Live site](https://dr.eamer.dev/datavis/dashboards/earthquakes/)

A full-viewport globe that plots live seismic activity straight from the USGS real-time feed. Every dot is a real earthquake. The feed refreshes automatically every five minutes.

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

## Event details

Mouse over a circle or use Tab to focus it to see its location, magnitude, depth in km, how many hours ago it happened, and lat/lon coordinates. Each circle also has a text description for screen readers. Press Escape to dismiss the tooltip.

The help button opens a dialog. Tab moves through its controls, and Escape or the close button dismisses it and returns focus to the help button.

## Data source

USGS Earthquake Hazards Program GeoJSON feeds:

```
https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/2.5_day.geojson
https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/2.5_week.geojson
https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/4.5_month.geojson
```

If a USGS fetch fails, the dashboard retains the last successful data for the selected time window and marks it stale. The event count, maximum magnitude, and fetch time describe that retained data. If that window has no successful fetch yet, the dashboard shows an unavailable state with no events. Cached data lasts only until the page reloads.

Network access is required for D3, TopoJSON, map outlines, and live earthquake data. Map outlines load independently of earthquake data; an outline request failure shows a message while feed loading continues. The dashboard is not an offline map, and earthquake details require D3 to load.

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

More visualizations at [dr.eamer.dev/datavis](https://dr.eamer.dev/datavis/)

## License

[MIT](LICENSE)
