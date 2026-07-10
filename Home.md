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
- **[FAQ](FAQ)** — quick answers about datasources, tile servers, and what the
  plugin does and doesn't do.

## What it does

- **Vector tile layers** (MVT/PBF) — tile URL, source layer, geometry/paint,
  optional MapLibre filter, XYZ or TMS scheme, and an optional **ID field**
  (`promoteId`) for highlighting/de-dup on tiles with no feature id. Line layers
  support **dash styles** (solid/dashed/dotted/dash-dot); point (circle) layers can
  draw a **library icon** instead of a dot.
- **Marker layers from query data** (any datasource) — bound per query (`refId`),
  sized by a field, colored by fixed value / field / thresholds / regex, and drawn
  with a **searchable icon library** (~36 icons incl. telecom/fiber — handhole,
  vault, ONT, cabinet, splice closure, pole, …).
- **Point label views** — switch marker layers between the shape and text labels
  from the data (e.g. address, account id) at view time, with configurable font
  (style/family/size/color/halo).
- **Per-layer tooltips** — field include/exclude, title field, templated links.
- **Layer control** — one grouped box for tile + marker layers: show/hide, group
  show/hide (tri-state), collapse groups (with per-group default), a **drag-and-drop
  organizer** to order categories and layers, and the per-layer label-view picker.
- **Select features** — **box**, **lasso**, **line**/**trace**, or **Pick** (click
  features one at a time); results in a movable/resizable window grouped by layer,
  with **Copy** (formatted table for email/chat) and **CSV** export.
- **Measure** — a ruler in both imperial + metric; **Hold** pins a measurement to
  the map.
- **Temp markers** — drop session-only annotation markers (name/note/color/icon).
- **Search** — jump to an **address**, **account ID**, or **equipment ID** from
  query data; addresses can fall back to a geocoder (Nominatim default, or custom).
- **Basemaps** — OpenStreetMap, CARTO light/dark, Esri satellite, blank, custom XYZ,
  plus an optional **viewer basemap switcher** (curated list).
- **Grafana template-variable interpolation** in tile/basemap URLs and filters.

## Project links

- [Repository](https://github.com/dander1234/vectormap-panel)
- [Releases](https://github.com/dander1234/vectormap-panel/releases)
- [Deployment guide (docs/DEPLOY.md)](https://github.com/dander1234/vectormap-panel/blob/main/docs/DEPLOY.md)
