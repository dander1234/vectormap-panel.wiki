# Vectormap panel for Grafana

A [MapLibre GL JS](https://maplibre.org/) panel plugin for Grafana that renders
**vector tile** layers (MVT/PBF) and **data-driven markers** on an interactive
map. It is built for geospatial overlays that don't scale as static GeoJSON —
fiber routes, plant infrastructure, anything with a lot of vertices — by
streaming vector tiles so the browser only loads what's in view.

Plugin ID: `dander1234-vectormap-panel`

## Start here

- **[Installation](Installation)** — drop the prebuilt zip into Grafana, or build
  from source. Includes the unsigned-plugin allowance and Docker examples.
- **[Getting Started](Getting-Started)** — add a basemap, markers, and a vector
  tile layer in a few minutes, using only built-in Grafana data and a public
  demo tile URL (no backend required).
- **[Troubleshooting](Troubleshooting)** — the panel is blank, tiles 404, markers
  don't show, CORS errors, and other common issues.
- **[FAQ](FAQ)** — quick answers about datasources, tile servers, signing, and
  what the plugin does and doesn't do.

## What it does

- **Vector tile layers** (MVT/PBF) — tile URL, source layer, geometry/paint,
  optional MapLibre filter, XYZ or TMS scheme.
- **Marker layers from query data** (any datasource) — bound per query (`refId`),
  with selectable shapes (circle, square, triangle, diamond, star, cross,
  hexagon) and color by fixed value, field, thresholds, or regex.
- **Per-layer tooltips** — field include/exclude, title field, templated links.
- **Select area** — draw a box or freehand lasso to list every feature inside it
  (lines/plant segments included), in a movable/resizable window with CSV export.
- **Address search** — jump to an address; matches query data first (a layer's
  address field), then a geocoder (Nominatim default, or custom).
- **Unified grouped layer control** for both tile and marker layers.
- **Basemaps** — OpenStreetMap, CARTO light/dark, Esri satellite, blank, custom XYZ.
- **Grafana template-variable interpolation** in tile/basemap URLs and filters.

## Project links

- [Repository](https://github.com/dander1234/vectormap-panel)
- [Releases](https://github.com/dander1234/vectormap-panel/releases)
- [Deployment guide (docs/DEPLOY.md)](https://github.com/dander1234/vectormap-panel/blob/main/docs/DEPLOY.md)
