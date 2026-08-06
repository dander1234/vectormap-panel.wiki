# Getting Started

This walkthrough exercises every part of the panel using **only built-in Grafana
data and a public demo tile URL** — no datasource plugin, tile server, or backend
required.

> Already installed? If not, see [Installation](Installation).

## 0. Add the panel

Create a dashboard and add a panel, or open the bundled provisioned **"Vectormap
demo"** dashboard. Set the visualization to **Vectormap**. A basemap renders
immediately — that confirms the plugin loaded.

## 1. Pick a basemap

In panel options, change **Basemap**:

- **OpenStreetMap** — standard street map
- **CARTO light / dark** — muted basemaps good for data overlays
- **Esri satellite** — aerial imagery
- **Blank** — no basemap (just your layers)
- **Custom XYZ** — paste any raster tile URL containing `{z}/{x}/{y}`

To let viewers switch basemaps themselves, use **Selectable basemaps (viewer
switcher)** under *Basemap*: add a curated list of choices (each a label + kind,
plus a URL for Custom). When it's non-empty, a **Basemap** picker appears in the
bottom-right of the map and replaces the single Basemap setting above (the first
choice is the default).

## 2. Add markers from query data

You don't need a real datasource. Add a query on the built-in **TestData**
datasource, scenario **CSV Content**, and paste:

```
lat,lng,name,status
37.7749,-122.4194,San Francisco,up
34.0522,-118.2437,Los Angeles,down
40.7128,-74.0060,New York,up
47.6062,-122.3321,Seattle,degraded
```

Note the query's **refId** (e.g. `A`). Then go to **Marker layers (from data) →
Add marker layer**:

- **Query (refId)** — bind the layer to this query. (Leave blank and the layer
  reads all queries — set it explicitly if you have more than one.)
- **Lat / Lng fields** — `lat` / `lng`, or leave blank to auto-detect common
  names (lat/latitude, lng/lon/longitude).
- **Marker icon** — click to open a searchable grid of ~36 icons; search by name or
  keyword (e.g. `vault`, `ont`, `cabinet`). Includes telecom/fiber symbols
  (handhole, vault, ONT, cabinet, splice closure, pole, splitter, …) plus general
  and geometric sets. Icons recolor by your color mode just like the shapes did.
- **Color mode**:
  - **Fixed** — one color for all markers.
  - **By field** — use a Grafana standard field color config.
  - **Thresholds** — numeric breakpoints map to colors.
  - **Regex** — match a string field to colors, e.g. on `status`:
    `down` → red, `degraded` → orange, `up` → green.
- **Size** — fixed, or scaled by a numeric field.

Click a marker to open its **tooltip**. In the tooltip settings you can
include/exclude fields by regex, hide empty values, choose a title field, and add
**templated links** like `https://status.example.com/${name}` — `${name}`
interpolates the clicked feature's value.

## 3. Add a vector tile layer (public demo endpoint)

Under **Vector tile layers → Add layer**, use MapLibre's public demo tiles — no
GeoServer needed:

| Option | Value |
| --- | --- |
| Tile URL | `https://demotiles.maplibre.org/tiles/{z}/{x}/{y}.pbf` |
| Source layer | `countries` |
| Geometry type | `fill` |
| Tile scheme | `XYZ` |

Click **"Set initial view"** while zoomed out (this endpoint serves zoom 0–6) —
country polygons render from the vector tiles. Add a second layer with source
layer `geolines` and geometry `line` to see boundary lines.

Line layers have a **Line style** (solid / dashed / dotted / dash-dot) — to show
underground vs overhead, make two layers on the same source with a **Filter** on
the attribute and a different style each. Circle (point) layers have an **Icon**
option that draws a recolorable library icon (telecom/fiber included) instead of a
plain dot.

For a real **GeoServer GWC** or other **TMS** endpoint, set **Tile scheme = TMS**
(GeoServer GWC tile URLs are TMS, where the Y axis is flipped).

Click a tile feature to open its **attribute tooltip**. This works even when the
tiles carry no per-feature id — GeoServer omits the optional MVT feature id by
default, but the tooltip still renders from the feature's properties. (The
click-highlight ring only appears when the tile provides an id.)

To get **highlighting** (and exact Select-area de-dup) on GeoServer/idless tiles,
set the layer's **ID field** to a unique feature property the tile carries — e.g.
`gid`, `fid`, or your PostGIS primary key. The panel promotes that property to the
feature id (MapLibre `promoteId`), so clicking and selecting light up the feature.
Leave it blank when your tiles already include ids.

## 4. Use the on-map layer control

Both marker and tile layers appear in the grouped **layer control** in the
top-right corner:

- Toggle each layer's **visibility**.
- Assign a **Group** name to related layers in their layer settings — layers
  sharing a group are shown together under that heading.
- Each **group heading has a checkbox** that shows/hides every layer in the group
  at once (it shows a mixed/indeterminate state when only some are visible).
- Each named group has a **chevron** to collapse/expand its layers — click the
  chevron or the group name to tidy up a busy control.
- Arrange the control with *Map view → **Organize layer menu***: drag to reorder
  the categories and the layers within each, and tick a group's **Collapsed** box to
  have it start collapsed on load. This changes the menu's display/collapse state
  only (not map draw order, and not which category a layer is in — that's the
  layer's Group field).

### Point label views

A marker layer can offer viewer-selectable **label views**. In the layer's options
add one or more **Point label views** — each a name plus a data field (e.g.
`Address → address`, `Account → account_id`). That layer then shows a small
dropdown in the layer control: pick a view to display the field's value as text
beside each point, or **Markers** to show just the colored dot (the default). The
dot and its status color are always kept, so a label view adds text on top rather
than replacing the point. (Text labels are fetched from a public font CDN, the same
kind of external dependency as the basemap tiles.)

The label text is **formattable per layer** — once you've added a label view, set
its **Font style** (Regular / Bold / Italic), **Font family**, **Label size**,
**Label color**, **Halo color**, and **Halo width** (blank colors follow the
dashboard theme). **Bold** greatly improves legibility on busy basemaps. Fonts are
limited to what the glyph server hosts (the default serves Noto Sans
Regular/Bold/Italic); to use other typefaces, point *Point labels → Glyph (font)
server URL* at a self-hosted glyph server and set the layer's font family to match.

## 5. Parameterize with template variables

Tile/basemap URLs and tile filters accept Grafana **dashboard variables**. For
example, a tile URL `https://tiles.example.com/{z}/{x}/{y}.pbf?region=${region}`
re-requests tiles when the `region` variable changes.

## 6. Select features (list affected features)

Click **Select area** (top-left), then pick a tool:

- **Box** — drag a rectangle.
- **Lasso** — hold and trace a freehand outline; release to close it.
- **Line** — drag a straight line; selects features it crosses or passes near.
- **Trace** — freehand a line along a run of plant; same selection rule.
- **Pick** — click features one at a time to toggle them in/out of the selection.
  Ideal for cherry-picking, e.g. offline ONTs interspersed with ones you don't
  want. Click a selected feature again to remove it.

Selected features are listed in a **floating results window** you can drag by its
title bar and resize from any edge/corner. Features are grouped by layer with
counts; selected features highlight on the map. **Copy** puts a formatted table on
the clipboard — a real grid when pasted into email / Slack / Teams, aligned plain
text elsewhere — and **CSV** downloads a spreadsheet file (e.g. affected customers,
or fiber/plant segments).

## Measure distance

Click **Measure**, then click points along a path. The readout shows the running
distance — in **both units** (ft/mi + m/km) or **locked to one** (e.g. always feet,
so it won't switch to miles). Set the default under *Map tools → Measurement units*,
or change it live from the dropdown in the measure toolbar. Press **Esc** or
**Clear** to reset. The measured line stays anchored to the map as you pan and zoom.
Click **Hold** to pin the current measurement to the map so it stays while you do
other things; a toolbar chip shows how many are held and clears them. (Measure and
the selection tools are mutually exclusive.)

**Tip — duplicate a layer:** in *Vector tile layers* / *Marker layers*, each layer
card has a **copy** button that clones the layer (all settings, named "… (copy)")
right after it, so you can build a similar layer without re-entering shared info.

## Temp markers

Click **Add marker**, then click the map to drop a marker. In the resizable
**Markers** panel, give it a **name**, **note**, **color**, and **icon** (from the
icon library). Markers appear as an **Annotations** entry in the layer control
(toggle it like any layer), and clicking a marker on the map shows its note. Markers
and held measurements are **session-only** — they clear when you reload the page.

Per-layer control:

- Each tile and marker layer has a **Selectable** toggle in its options (default
  on). Turn it off to keep a layer on the map but out of selections.
- A layer must also be **visible** to be selected, so the on-map layer control
  doubles as a quick include/exclude.

Lines (e.g. plant segments) are included when they **cross** the lasso, not only
when a vertex is inside it. Selection captures features **rendered at the current
zoom and position** inside the shape — zoom to the area first for completeness.

The results table also honors each layer's configured **tooltip links**: add a
link whose URL references one field (e.g. `https://system/equip/${equipment_id}`)
and that column's values become clickable in the table. Links that reference
multiple fields appear in a trailing **Links** column.

## 7. Search by address, account ID, or equipment ID

Use the search box at the **top-center**. As you type, matching rows from your
query data appear under **From data**, each tagged by what matched. A marker layer
takes part in search when you set any of these in its options to the matching
column:

- **Address field** — e.g. an ONT's `address` (text).
- **Account ID field** — e.g. a customer `account_id` (numeric).
- **Equipment ID field** — e.g. an `equipment_id` (numeric).

Pick a result and the map flies to it, drops a pin, and shows the feature's
attributes. (Make sure your layer's query actually selects those columns.)

For **addresses only**, you can also press **Enter** or **Search web** to use the
external **geocoder** (configured under *Address search* in panel options).
Account/equipment lookups are always local. The **✕** clears the result.

The box's greyed-out hint text is configurable under *Address search → Search box
placeholder* — word it for your data (e.g. "Find an ONT or account"), or leave it
blank for the default "Search address or ID…".

Geocoder options (panel options → *Address search*):

- **Nominatim (OpenStreetMap)** — default; free, no key. Rate-limited (~1 req/sec)
  and subject to the [OSM usage policy](https://operations.osmfoundation.org/policies/nominatim/) —
  keep OpenStreetMap attribution. Best for light/interactive use.
- **Custom endpoint** — a URL template containing `{query}` (and `${var}` for an
  API key from a dashboard variable). Should return a GeoJSON FeatureCollection or
  a Nominatim-style array. Use this for your own or a commercial geocoder.
- **None** — searches only your query data (no web calls).

## Next steps

- Point a vector tile layer at your own tile server — see the CORS/tile-server
  notes in [docs/DEPLOY.md](https://github.com/dander1234/vectormap-panel/blob/main/docs/DEPLOY.md#serving-vector-tiles-to-the-browser).
- Hitting a snag? See [Troubleshooting](Troubleshooting) and the [FAQ](FAQ).
