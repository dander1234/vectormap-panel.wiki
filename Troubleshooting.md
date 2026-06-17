# Troubleshooting

## The plugin doesn't appear in Grafana

- It is **unsigned**, so Grafana won't load it unless allowed. Confirm
  `allow_loading_unsigned_plugins = dander1234-vectormap-panel` is in
  `grafana.ini` (or the `GF_PLUGINS_ALLOW_LOADING_UNSIGNED_PLUGINS` env var), then
  restart Grafana. See [Installation](Installation#allowing-the-unsigned-plugin).
- The install folder must be named **exactly** `dander1234-vectormap-panel` and
  contain `plugin.json` at its top level.
- Check the Grafana server log at startup for lines mentioning the plugin ID —
  it logs why a plugin was skipped.

## The panel is blank / no basemap

- Set **Basemap** to OpenStreetMap (or another non-blank option) to rule out a
  custom URL problem. If OSM renders, your custom XYZ URL is the issue.
- The browser must be able to reach the basemap tile host. Open the browser
  **DevTools → Network** tab and look for failing tile requests (see CORS below).
- A WebGL context is required. Very old browsers or headless environments without
  GPU/swiftshader may fail to create one.

## Vector tiles don't show

Work down this list — most tile problems are one of these:

1. **Wrong source layer name.** A vector tile contains one or more *named* layers;
   you must enter the exact name (e.g. `countries`). The wrong name renders
   nothing silently. Check your tile server's TileJSON / capabilities for the
   layer names.
2. **Wrong tile scheme.** GeoServer GWC and other TMS endpoints flip the Y axis.
   If tiles look scrambled, mis-placed, or empty, toggle **Tile scheme** between
   **XYZ** and **TMS**.
3. **Geometry type mismatch.** A `fill` paint won't show line data and vice
   versa. Match **Geometry type** to the layer's geometry (line / fill / circle).
4. **Tiles 404.** Open the failing tile URL from DevTools directly. For GeoServer
   GWC, the layer must publish the **`application/vnd.mapbox-vector-tile`** format
   — by default new GWC layers are created with only png/jpeg.
5. **GeoServer GWC "400 / by zero".** If GWC returns a 400 with a divide-by-zero,
   the layer's **gridset metaWidthHeight** is `0,0`; set it to `1,1` (or higher).
6. **Zoom range.** A layer only has data within its min/max zoom. The MapLibre
   demo tiles, for instance, only serve zoom 0–6 — zoom in too far and they
   disappear.

## CORS errors on tiles

The browser fetches tiles **directly** from the tile URL, so that server must
send `Access-Control-Allow-Origin` headers the browser accepts. Symptoms: tiles
fail in DevTools with a CORS message even though the URL works when opened
directly.

- Add permissive CORS headers on the tile server, **or**
- Put the tile server behind the same reverse proxy as Grafana (e.g. proxy
  `/tiles` → tile server) so requests are same-origin and add the header there.

## Markers don't show

- **Lat/Lng fields.** If auto-detect doesn't find them, set the **Lat** and
  **Lng** fields explicitly to your query's column names. Rows with missing or
  non-numeric coordinates are skipped.
- **Coordinate order / sign.** Latitude is roughly −90…90, longitude −180…180.
  Swapped lat/lng or a wrong sign places markers in the ocean or off-map.
- **Query binding (refId).** If a marker layer has a **blank refId**, it reads
  **all** queries on the panel, which can pull in rows you didn't expect. Bind
  each marker layer to a specific query's refId.
- **Time range / no data.** Confirm the query actually returns rows for the
  dashboard's time range (switch to a Table panel to check).

## Markers show but colors/shapes look wrong

- **Legend vs map mismatch** was fixed in v1.2.0 — make sure you're on the
  current release.
- For **regex** color mode, rules are evaluated in order; a broad pattern earlier
  in the list can shadow a more specific one. Order from most to least specific.
- For **thresholds**, values map to the band they fall into (ascending). Confirm
  the field you colored by is numeric.

## Templated tooltip links don't resolve

- Placeholders use `${fieldName}` and are filled from the **clicked feature's**
  fields, plus Grafana dashboard variables. A typo'd or missing field leaves the
  placeholder unfilled. Verify the field name appears in the tooltip first.

## Still stuck?

Open an issue with your Grafana version, the panel JSON (Panel → Inspect →
Panel JSON), and any failing requests from DevTools:
<https://github.com/dander1234/vectormap-panel/issues>
