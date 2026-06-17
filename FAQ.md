# FAQ

### What is Vectormap for?

Rendering geospatial overlays in Grafana that are too large to ship as static
GeoJSON — fiber routes, plant infrastructure, large point sets. It streams
**vector tiles** (so the browser only loads what's in view) and plots **markers**
from any datasource query.

### How is it different from the built-in Geomap panel?

Geomap loads geospatial overlays as static GeoJSON, re-fetching and re-parsing
every vertex in the browser on each refresh. Vectormap streams MVT/PBF **vector
tiles** from a tile server instead, so large datasets stay responsive. It also
adds a unified grouped layer control, marker shapes, and per-layer tooltip links.

### Does it need a backend or a separate datasource plugin?

No. The panel is frontend-only. Markers come from whatever datasource you already
use (SQL, InfluxDB, TestData, …). Vector tiles come from any MVT/PBF tile URL.

### Which datasources work for markers?

Any datasource whose query returns latitude and longitude columns — PostgreSQL,
MySQL, InfluxDB, and others. For a quick test, the built-in **TestData**
datasource with the **CSV Content** scenario works (see
[Getting Started](Getting-Started#2-add-markers-from-query-data)).

### Where do vector tiles come from?

Any server that serves MVT/PBF over an XYZ or TMS URL — GeoServer GWC, Martin,
Tegola, pg_tileserv, etc. The plugin doesn't generate tiles; it renders them. For
PostGIS data, a common setup is to serve it through GeoServer (WMS/MVT) and point
a layer at that. A public endpoint for experimenting is MapLibre's demo tiles
(`https://demotiles.maplibre.org/tiles/{z}/{x}/{y}.pbf`, source layer
`countries`, XYZ).

### XYZ or TMS — which scheme do I pick?

XYZ and TMS differ in Y-axis direction. **GeoServer GWC endpoints are TMS.** Most
web tile services (and the MapLibre demo tiles) are XYZ. If tiles render in the
wrong place or not at all, toggle the **Tile scheme** setting.

### Can I draw lines/polygons from a query (not from tiles)?

Not currently. Line/polygon geometry is rendered from **vector tiles** served by
your tile server. Markers (points) are the only geometry drawn directly from
query data today.

### Can tile URLs use dashboard variables?

Yes. Tile/basemap URLs and tile filters are interpolated with Grafana template
variables, e.g. `…/{z}/{x}/{y}.pbf?region=${region}`.

### Why does Grafana say the plugin is unsigned?

It hasn't completed Grafana's community signing yet. Until then, allow it
explicitly (see [Installation](Installation#allowing-the-unsigned-plugin)). Once
signed, it loads on any Grafana with no override.

### Which Grafana versions are supported?

Grafana **≥ 12.1**, developed and tested against Grafana 13. CI runs end-to-end
tests against multiple 12.x releases, 13.x, and nightly.

### How do I capture the starting map position?

Pan/zoom the map to where you want it and click **"Set initial view"** — it
writes the current center and zoom into the panel options.

### Where do I report bugs or request features?

<https://github.com/dander1234/vectormap-panel/issues>
