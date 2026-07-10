# FAQ

### What is Vectormap for?

Rendering geospatial overlays in Grafana that are too large to ship as static
GeoJSON — fiber routes, plant infrastructure, large point sets. It streams
**vector tiles** (so the browser only loads what's in view) and plots **markers**
from any datasource query.

### How is it different from the built-in Geomap panel?

Geomap loads geospatial overlays as static GeoJSON, re-fetching and re-parsing
every vertex in the browser on each refresh. Vectormap streams MVT/PBF **vector
tiles** from a tile server instead, so large datasets stay responsive. It's also
built for field/plant work: an organizable grouped layer control, a searchable
telecom/fiber icon library, switchable point label views, area/line/click selection
with table export, a distance ruler, and session-only temp markers.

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

### How do I get a list of all features in an area (affected customers / plant)?

Use the **Select** tool (top-left). Pick **Box**, **Lasso**, **Line**/**Trace** (a
line that selects what it crosses), or **Pick** (click features one at a time — good
for cherry-picking, e.g. offline units interspersed with others). A results window
lists every selected feature, grouped by layer, with **Copy** (a formatted table for
email/chat) and **CSV** export. Each layer has a **Selectable** toggle, so you can
include some layers (e.g. Plant + Points) and exclude others (e.g. ONTs). See
[Getting Started](Getting-Started#6-select-features-list-affected-features).

### Does the area selection capture lines, or only points?

Both. Points are selected when inside the shape; lines (plant/fiber segments) and
polygons are selected when any vertex is inside **or** the geometry crosses the
shape — so a plant run passing through your lasso is included even if no vertex
sits inside it. Note that selection only sees features **rendered at the current
zoom/viewport**, so zoom to the area first for completeness.

### How does the address search box work? Does it use Google?

Type in the **search box** (top-center). It matches your **query data first** —
any marker layer with an **Address field** set — and shows those instantly. Press
**Enter** or **Search web** to look the address up with an external **geocoder**.
The default geocoder is **Nominatim (OpenStreetMap)** — free, no key, but
rate-limited (~1 req/sec) and asks you to keep OSM attribution. You can switch to
a **custom** endpoint (your own / a commercial geocoder) or **None** (local only)
under *Address search* in panel options.

It does **not** use Google: Google's Geocoding API needs a paid key and its terms
generally forbid showing its results on a non-Google basemap (this plugin uses
MapLibre/OSM). Point the custom endpoint at Google only if your license permits.

### Can I search by account number or equipment ID, not just address?

Yes. Each marker layer has **Address field**, **Account ID field**, and
**Equipment ID field** mappings. Set any of them to the matching column and the
search box matches your typed text against all of them, tagging each result by
what matched (address / account / equipment). Account and equipment lookups are
local-only (no geocoder). Make sure the layer's query selects those columns.

### Why doesn't my search find a local ONT/customer?

Local search only looks at marker layers that have a searchable field configured
(Address / Account ID / Equipment ID in that layer's options) and that return rows
for the current query/time range. Set the relevant field to the column holding the
value, and make sure the layer's query (`refId`) actually returns those rows.

### Can I draw lines/polygons from a query (not from tiles)?

Not currently. Line/polygon geometry is rendered from **vector tiles** served by
your tile server. Markers (points) are the only geometry drawn directly from
query data today.

### Can tile URLs use dashboard variables?

Yes. Tile/basemap URLs and tile filters are interpolated with Grafana template
variables, e.g. `…/{z}/{x}/{y}.pbf?region=${region}`.

### Why does Grafana say the plugin is unsigned?

It's distributed **unsigned** for self-hosting (not through the Grafana plugin
catalog). Allow it explicitly on your Grafana — see
[Installation](Installation#allowing-the-unsigned-plugin). That's a one-line setting
and is expected for a self-hosted plugin.

### Can I measure distance or drop my own markers on the map?

Yes. **Measure** (top-left toolbar) totals a clicked path in both ft/mi and m/km,
and **Hold** pins a measurement to the map. **Add marker** drops session-only temp
markers you can name and annotate (note/color/icon). Both clear on page reload.

### Which Grafana versions are supported?

Grafana **≥ 12.1**, developed and tested against Grafana 13. CI runs end-to-end
tests against multiple 12.x releases, 13.x, and nightly.

### How do I capture the starting map position?

Pan/zoom the map to where you want it and click **"Set initial view"** — it
writes the current center and zoom into the panel options.

### Where do I report bugs or request features?

<https://github.com/dander1234/vectormap-panel/issues>
