# Installation

Vectormap is a frontend-only panel plugin — there is no backend binary. Install
it like any panel plugin, then tell Grafana to allow it (it ships **unsigned**, for
self-hosting).

Plugin ID / folder name: **`dander1234-vectormap-panel`** (the install folder
must be named exactly this).

## Prerequisites

- **Grafana ≥ 12.1** (developed and tested against Grafana 13).
- For **vector tile layers**: any server that serves MVT/PBF tiles over an XYZ or
  TMS URL (GeoServer GWC, Martin, Tegola, pg_tileserv, …). Optional — you can use
  the panel with only data markers, or with a public tile URL.
- For **markers**: any Grafana datasource whose query returns latitude and
  longitude columns. The built-in **TestData** datasource works for trying it out
  (see [Getting Started](Getting-Started)).

## A. Install the prebuilt zip (fastest)

1. **Download** `dander1234-vectormap-panel-<version>.zip` from
   [Releases](https://github.com/dander1234/vectormap-panel/releases).

2. **Unzip into Grafana's plugins directory.** The zip contains a top-level
   `dander1234-vectormap-panel/` folder, so unzip it directly:

   ```bash
   # Default plugins dir for a package install is /var/lib/grafana/plugins
   sudo unzip dander1234-vectormap-panel-<version>.zip -d /var/lib/grafana/plugins/
   sudo chown -R grafana:grafana /var/lib/grafana/plugins/dander1234-vectormap-panel
   ```

   You should end up with
   `/var/lib/grafana/plugins/dander1234-vectormap-panel/plugin.json`.

   > Not sure where your plugins dir is? It's the `plugins` path under Grafana's
   > data directory — check `paths.plugins` in `grafana.ini`. Common values:
   > `/var/lib/grafana/plugins` (deb/rpm) or `<grafana>/data/plugins` (binary/zip).

3. **Allow the unsigned plugin** (see [below](#allowing-the-unsigned-plugin)).

4. **Restart Grafana**, then verify (see [Verifying](#verifying-the-install)).

   ```bash
   sudo systemctl restart grafana-server
   ```

## B. Build from source

Requires **Node.js ≥ 22**.

```bash
git clone https://github.com/dander1234/vectormap-panel.git
cd vectormap-panel
npm install
npm run build          # outputs the loadable plugin into ./dist
```

Then make `dist/` available to Grafana under the plugin ID — copy or symlink it:

```bash
# Copy
sudo cp -r dist /var/lib/grafana/plugins/dander1234-vectormap-panel

# …or symlink (handy during development with `npm run dev`)
sudo ln -s "$PWD/dist" /var/lib/grafana/plugins/dander1234-vectormap-panel
```

Allow the unsigned plugin and restart Grafana. During development `npm run dev`
rebuilds on save — just refresh the browser; `plugin.json` changes need a restart.

## Allowing the unsigned plugin

The plugin is distributed **unsigned** (self-hosted), so add it to `grafana.ini`
(usually `/etc/grafana/grafana.ini`) to let Grafana load it:

```ini
[plugins]
allow_loading_unsigned_plugins = dander1234-vectormap-panel
```

Or set an environment variable on the Grafana process:

```bash
GF_PLUGINS_ALLOW_LOADING_UNSIGNED_PLUGINS=dander1234-vectormap-panel
```

Docker example:

```bash
docker run -d -p 3000:3000 \
  -e GF_PLUGINS_ALLOW_LOADING_UNSIGNED_PLUGINS=dander1234-vectormap-panel \
  -v "$PWD/dander1234-vectormap-panel:/var/lib/grafana/plugins/dander1234-vectormap-panel" \
  grafana/grafana:latest
```

## Verifying the install

1. In Grafana go to **Administration → Plugins** and search for "Vectormap". It
   should appear (marked as an unsigned plugin).
2. If it's missing, check the Grafana server log for lines mentioning the plugin
   ID — the usual causes are the unsigned-plugins setting not being applied, or
   the folder not being named exactly `dander1234-vectormap-panel`.
3. Create a new panel and choose **Vectormap** as the visualization — a basemap
   should render immediately.

## Upgrading

Replace the plugin folder with the new version (or rebuild `dist/`) and restart:

```bash
sudo rm -rf /var/lib/grafana/plugins/dander1234-vectormap-panel
sudo unzip dander1234-vectormap-panel-<new-version>.zip -d /var/lib/grafana/plugins/
sudo systemctl restart grafana-server
```

## Uninstalling

```bash
sudo rm -rf /var/lib/grafana/plugins/dander1234-vectormap-panel
sudo systemctl restart grafana-server
```

---

The canonical, always-current version of these steps lives in
[docs/DEPLOY.md](https://github.com/dander1234/vectormap-panel/blob/main/docs/DEPLOY.md)
in the repository.
