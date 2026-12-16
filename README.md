<p align="center">
  <img src="assets/logo.svg" alt="open-sar-triad" width="720">
</p>

<p align="center">
  <a href="https://github.com/pmuguda/open-sar-triad/actions/workflows/deploy.yml"><img alt="Deploy to GitHub Pages" src="https://github.com/pmuguda/open-sar-triad/actions/workflows/deploy.yml/badge.svg"></a>
  <a href="https://github.com/pmuguda/open-sar-triad/actions/workflows/fetch-data.yml"><img alt="Fetch SAR Catalog Data" src="https://github.com/pmuguda/open-sar-triad/actions/workflows/fetch-data.yml/badge.svg"></a>
  <a href="https://pmuguda.github.io/open-sar-triad"><img alt="GitHub Pages" src="https://img.shields.io/badge/GitHub%20Pages-live-00c9ff?logo=githubpages&logoColor=white"></a>
  <img alt="Code license: MIT" src="https://img.shields.io/badge/code-MIT-f0b94f">
  <img alt="Scene data license: CC BY 4.0" src="https://img.shields.io/badge/scene%20data-CC%20BY%204.0-49e68d">
  <img alt="Built-in UI tour" src="https://img.shields.io/badge/UI-built--in%20tour-ff7848">
</p>

An interactive, browser-based map explorer for discovering and filtering open Synthetic Aperture Radar (SAR) scene catalogs from three major commercial satellite operators: **ICEYE**, **Umbra**, and **Capella**. Every scene footprint is rendered as a polygon on a world map. Users can filter by provider, date range, sensor mode, orbit pass direction, radar look direction, and geographic area of interest, then export results in STAC format.

**Live application:** https://pmuguda.github.io/open-sar-triad

**Video walkthrough:** https://www.youtube.com/watch?v=hwu16PKBLAk

<p align="center">
  <a href="https://www.youtube.com/watch?v=hwu16PKBLAk"><img src="https://i.ytimg.com/vi/hwu16PKBLAk/maxresdefault.jpg" alt="Watch the open-sar-triad video walkthrough on YouTube" width="720"></a>
</p>

**Author:** [Pavan Muguda Sanjeevamurthy](https://pmuguda.github.io/)

**Support this project:** https://ko-fi.com/pavan_muguda

---

## Built-in Tour

The application includes a concise interactive onboarding tour, so separate demo GIFs are no longer needed in the README. First-time desktop visitors are guided through provider toggles, collapsible sidebar trays including `03 Recent`, AOI tools, home view, MAP/SAT basemaps, the acquisition window, georeferenced preview drapes, and the `05 Scene` metadata panel directly inside the live tool.

Use the `?` button to replay the tour at any time. On mobile, the concise tour is opt-in so the first screen stays map-first and usable. Shared links skip the tour automatically so recipients land directly on the filtered map view.

---

## Desktop and Mobile

open-sar-triad works on both desktop and mobile browsers. The desktop layout provides the clearest experience for exploring dense SAR footprints, comparing coverage numbers, adjusting the acquisition window, and reviewing scene metadata. Mobile uses a compact map-first layout with a bottom sheet for filters, coverage, export, preview, and sharing; it is useful for quick checks and shared links, but desktop is recommended for the most readable analysis workflow.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Data Sources](#data-sources)
- [Upstream Data Repository](#upstream-data-repository)
- [Project Structure](#project-structure)
- [Architecture](#architecture)
- [Data Pipeline](#data-pipeline)
- [Filter Reference](#filter-reference)
- [Product families](#product-families)
- [Metadata sidecars](#metadata-sidecars)
- [Local Development](#local-development)
- [Deployment](#deployment)
- [Progressive Web App](#progressive-web-app)
- [Accessibility](#accessibility)
- [Security Notes](#security-notes)
- [Automated Data Refresh](#automated-data-refresh)
- [API and Python client](#api-and-python-client)
- [QGIS plugin](#qgis-plugin)
- [Visitor Map](#visitor-map)
- [Dependencies](#dependencies)
- [Citation](#citation)
- [License](#license)

---

## Overview

open-sar-triad is a fully static web application with no backend. All scene data is stored as a single GeoJSON file (`data/scenes.geojson`) and loaded directly in the browser. Filtering, map rendering, and export are handled entirely client-side using vanilla JavaScript and the Leaflet mapping library. The scene catalog is automatically refreshed every Monday via a GitHub Actions workflow.

The three providers represented in this tool each operate public open data programs under CC-BY 4.0 licenses:

| Provider | Brand Color |
|----------|-------------|
| ICEYE | Green (#00FF87) |
| Umbra | Blue (#00C9FF) |
| Capella | Orange (#FF6B35) |

---

## Features

**Map and visualization**
- Leaflet map with a CartoDB dark basemap
- Scene footprints rendered as colored polygons, one per acquisition
- Home button clears AOI/country filters and returns the map to the opening world view
- Clickable scenes open a detail panel with full scene metadata, STAC Browser/provider links, and a direct download action
- Where several footprints overlap the same spot, a click opens a "N scenes here" picker to choose among the stacked acquisitions instead of only the topmost

**Scene previews**
- Fullscreen preview lightbox with fit-to-screen centering, zoom (buttons, mouse wheel, pinch), drag-to-pan, and reset
- On-map preview drapes align scene imagery to the acquisition footprint and provide opacity, hide/show, fullscreen, and close controls
- Umbra and Capella previews are rendered in the browser from Cloud-Optimized GeoTIFF overviews: only the smallest overview is fetched and stretched to a grayscale image — no backend and no stored preview rasters
- ICEYE previews use provider browse imagery with the corrected ICEYE KML corner order for footprint-aligned placement
- Capella acquisitions offer a data-format selector (GEC, GEO, SLC, SICD, SIDD, CPHD, CSI) that swaps the download link

**Recent activity**
- A Recent tray lists newly-ingested scenes, grouped into "This week" and "Earlier this month" (scrollable, newest first)
- The weekly refresh stamps a `first_seen` date on new arrivals; until that history builds up the tray shows the last 30 days of acquisitions

**Filtering** — collapsible Filters tray in the sidebar
- Toggle individual providers on or off
- Filter by date range using an interactive slider
- Filter by sensor mode (Stripmap, Spotlight, ScanSAR, etc.)
- Filter by orbit pass direction (ascending / descending)
- Filter by radar look direction (left / right)
- Draw a bounding box or polygon on the map to filter by geographic area
- Click a country to filter scenes that intersect its territory
- Upload a custom GeoJSON file to use as an area of interest

**Statistics** — collapsible Stats tray in the sidebar
- Bar chart showing scene count per provider for the current filter state
- Stacked horizontal bar chart showing sensor mode breakdown per provider

**Onboarding tour**
- Step-by-step UI tour that auto-starts for first-time desktop visitors
- Mobile-specific opt-in tour that targets the compact map controls, bottom sheet, coverage, export, AOI toolbar, and acquisition window
- Skipped automatically when opening a shared link (recipient lands directly on the filtered view)
- Skip or replay via the `?` button in the bottom-right corner

**Download list** — an icon dock on the map, plus the Download list tray in the sidebar
- Four icon controls sit on the map at top-left, in their own headed pane beneath the scene-preview controls: **add by clicking** (a cursor — turns map clicks into add/remove), **show only these on map** (focus brackets), **add all filtered** (a plus), and **clear list** (a trash can). The pane header reads `DOWNLOAD LIST · N` and is a live region, so the number deciding what gets downloaded is announced when it changes
- Every icon names itself the instant you hover or keyboard-focus it, and the label describes what the next click will do rather than the current state. Nothing depends on `title`, which waits about a second, never fires for keyboard users, and never appears on touch
- **Clear list** is undoable. The confirmation offers `Undo` for seven seconds and restores the isolate state along with the scenes
- Picked footprints are drawn with a heavier dashed outline and a denser fill
- **Show only these on map** hides everything else so the map shows just your list — including picks the current filter excludes. Coverage numbers and stats keep describing the filter, and a banner says so while it is on
- The sidebar tray lists every pick with a per-row remove, plus the format control
- Hovering a row — in the list or in the "N scenes here" overlap picker — lights up that footprint on the map and lifts it above its neighbours, so picking from a deep stack of near-identical scene IDs is no longer guesswork
- Where footprints overlap, the "N scenes here" picker turns into a checklist with an `Add all N to the download list` shortcut
- Picks survive filter changes — narrow the map freely without losing your list
- With an empty list, both exports fall back to all filtered scenes
- **Data to download** sits under the list: pick one or more product families and every scene contributes its provider's equivalent (see [Product families](#product-families)). Each row shows a badge of the concrete product it will contribute — `GRD`, `GEC`, `SICD` … — and clicking that badge pins a different format for that one scene. An `Exact formats` disclosure swaps the families for the raw nine-format row when a specific product is required

**Export & Share** — collapsible Export tray in the sidebar
- Export the selected scenes — or all currently visible scenes when nothing is selected — as a STAC-compliant GeoJSON collection
- Generate a bash download script for the selected scenes (or all filtered scenes) that saves assets into `iceye/`, `umbra/`, and `capella/` subdirectories (with `--dry-run` support)
- Every data file is downloaded with the metadata sidecar the provider publishes next to it, saved into the same directory (see [Metadata sidecars](#metadata-sidecars))
- Copy a shareable link that encodes the full filter state and map view into the URL hash — recipients open the exact same view

**Progressive Web App**
- Installable from Chrome/Edge without an app store or approval process
- Opens in a standalone app window with its own dock/taskbar entry
- Service worker caches the app shell, catalog, icons, and core map dependencies for offline repeat visits

**Automation**
- Scene catalog refreshed every Monday at 03:00 UTC via GitHub Actions
- Deployed automatically to GitHub Pages on every push to `main`

---

## Data Sources

Scene metadata originates from the public STAC catalogs maintained by each provider.

| Provider | Open Data Program | STAC Catalog Endpoint | License |
|----------|-------------------|-----------------------|---------|
| ICEYE | https://www.iceye.com/open-data-initiative | `iceye-open-data-catalog.s3.amazonaws.com/collections/iceye-sar.json` | CC-BY 4.0 |
| Umbra | https://umbra.space/open-data/ | `s3.us-west-2.amazonaws.com/umbra-open-data-catalog/stac/catalog.json` | CC-BY 4.0 |
| Capella | https://www.capellaspace.com/community/capella-open-data-program/ | `capella-open-data.s3.us-west-2.amazonaws.com/stac/catalog.json` | CC-BY 4.0 |

The scene detail panel uses [Radiant Earth STAC Browser](https://radiantearth.github.io/stac-browser/) for provider/source links. ICEYE and Umbra scenes open directly to a derived STAC item page when the scene ID or asset path is available; Capella opens the live Capella STAC catalog root because its public per-product metadata files are not consistently STAC Item documents.

---

## Upstream Data Repository

The data pipeline in this project does **not** crawl the STAC catalogs directly. Instead, it consumes pre-built GeoParquet files maintained by the repository:

**https://github.com/Jack-Hayes/commerical-sar-stac**

That repository processes the three providers' STAC catalogs on a regular cadence and publishes normalized GeoParquet files under the path `parquets/viz/`. This project's fetch script downloads those files directly and converts them to GeoJSON.

The specific Parquet files consumed are:

| Provider | File(s) |
|----------|---------|
| ICEYE | `parquets/viz/iceye/iceye.parquet` |
| Umbra | `parquets/viz/umbra/umbra.parquet` |
| Capella | `parquets/viz/capella/capella_GEC.parquet` |
| | `parquets/viz/capella/capella_GEO.parquet` |
| | `parquets/viz/capella/capella_SLC.parquet` |
| | `parquets/viz/capella/capella_SICD.parquet` |
| | `parquets/viz/capella/capella_SIDD.parquet` |
| | `parquets/viz/capella/capella_CSI.parquet` |
| | `parquets/viz/capella/capella_CPHD.parquet` |

Capella publishes each acquisition in several data formats, one Parquet file per format. The fetch script **collapses these into a single scene per acquisition** carrying a `{format: download_url}` map, so an acquisition appears once on the map (with a format selector in the detail panel) rather than as 6–7 duplicate footprints. Scene counts therefore reflect distinct acquisitions.

All scene data credit goes to Jack-Hayes/commerical-sar-stac and the original providers.

---

## Project Structure

```
open-sar-triad/
├── .github/
│   └── workflows/
│       ├── deploy.yml          # GitHub Pages deployment workflow
│       └── fetch-data.yml      # Weekly data refresh workflow
├── assets/
│   ├── logo.svg                # Repository logo used by the README
│   ├── pwa-icon.svg            # Source PWA install icon
│   ├── pwa-icon-192.png        # 192px install icon
│   └── pwa-icon-512.png        # 512px install icon
├── css/
│   ├── style.css               # All application styles
│   └── tour.css                # Onboarding tour overlay and tooltip styles
├── data/
│   └── scenes.geojson          # Generated scene catalog (~17 MB, git-tracked)
├── js/
│   ├── app.js                  # Main application logic
│   └── tour.js                 # Step-by-step onboarding tour
├── python/
│   └── opensartriad/           # Python client (published to PyPI as open-sar-triad)
├── qgis/
│   └── open_sar_triad/         # QGIS plugin; vendor/ holds a synced copy of the client
├── scripts/
│   ├── fetch_catalog.py        # Data pipeline: downloads Parquet, outputs GeoJSON
│   ├── build_api.py            # Static STAC API under api/v1/ (built on deploy)
│   └── build_qgis_plugin.py    # Syncs the vendored client and zips the plugin
├── index.html                  # Application shell and UI layout
├── manifest.json               # PWA install metadata
├── sw.js                       # Service worker for offline caching
├── requirements.txt            # Python dependencies for the fetch script
└── .gitignore
```

---

## Architecture

**Frontend**

The application is a single HTML page with no build step and no framework. `index.html` defines the UI layout; `css/style.css` applies a dark theme; `js/app.js` contains all application logic.

On page load, `app.js` fetches `data/scenes.geojson` and stores the full feature array in memory. All filtering operates on this in-memory array — no server requests are made after the initial load. Leaflet GeoJSON layers are added and removed from the map on every filter change.

Key global state managed by `app.js`:

| Variable | Description |
|----------|-------------|
| `allFeatures` | Full array of GeoJSON features loaded at startup |
| `activeLayers` | Leaflet layer objects currently rendered on the map |
| `aoiBbox` | `[west, south, east, north]` from a drawn area of interest |
| `countryLayer` | TopoJSON-derived Leaflet layer for country boundaries |
| `selectedCountry` | Currently selected country `{ layer, bbox, name }` |
| `MONTHS`, `tlFrom`, `tlTo` | Timeline month list and active acquisition-window indices |
| `providerActive` | `{ iceye, umbra, capella }` boolean flags |
| `orbitFilter` | Active orbit filter: `''` (all), `'ascending'`, or `'descending'` |
| `selectedScenes` | Scene ids hand-picked for export; empty means "use the filter" |
| `selectMode` | When true, map clicks toggle selection instead of opening the detail panel |
| `isolateSelection` | When true, the map draws only the download list (counts still describe the filter) |
| `exportFamilies` | Product families the download script should fetch; empty means each scene's primary asset |
| `exportFormats` | Exact data formats, used when `formatMode` is `'exact'` |
| `formatMode` | `'family'` or `'exact'` — which control drives the export |
| `sceneFormat` | Per-scene format pins set from a download-list row badge; a pin wins over the family choice |
| `lookFilter` | Active look-direction filter: `''` (all), `'left'`, or `'right'` |

Key functions in `app.js`:

| Function | Purpose |
|----------|---------|
| `getFilters()` | Reads all UI controls and returns the current filter state |
| `render()` | Applies filters to `allFeatures`, rebuilds map layers, updates stats |
| `initCollapsibleTrays()` | Wires the numbered sidebar trays so Acquisition, Coverage, and Export can collapse independently |
| `centroid()` | Computes the centroid of a polygon for bbox intersection checks |
| `updateCoverage()` | Updates provider scene-count numbers and bars |
| `buildFormatCache()` | Resolves and caches each scene's valid per-format asset URLs once at load |
| `getExportFeatures()` | The features the exports act on: the hand-picked set, or the filtered set when nothing is picked |
| `getMapFeatures()` | The features the map draws: the download list while isolating, else the filtered set |
| `metadataUrl()` | Derives the provider's metadata sidecar URL for a data asset, or null if none is published |
| `highlightScene()` | Lights up one footprint and lifts it above its neighbours, for list hover feedback |
| `renderSelection()` | Rebuilds the Download list tray and refreshes the export format chips and download hint |
| `setSelectMode()` | Switches map clicks between opening the detail panel and toggling selection |
| `renderExportFormats()` | Rebuilds the family chips and the exact-format row with counts for the current export set |
| `resolveFamily()` | The format a scene contributes for a family: preferred product, else that provider's equivalent |
| `sceneFormats()` | Every format a scene will contribute — its pin if set, otherwise the family/exact choice |
| `collectDownloadJobs()` | Expands the visible scenes into the concrete files the download script should fetch |
| `updateModes()` | Renders the stacked sensor-mode breakdown |
| `showDetail()` | Populates the right-side `05 Scene` detail panel with scene metadata, provider/product links, and format-specific downloads |
| `bboxFromGeometry()` | Extracts a bounding box from any GeoJSON geometry |
| `unwrapAntimeridian()` | Corrects polygon coordinates that cross the ±180° meridian |
| `loadCountries()` | Fetches world-atlas TopoJSON and creates interactive country polygons |
| `startDraw()` | Activates Leaflet-Draw rectangle or polygon drawing mode |
| `buildTimelineHist()` | Builds the acquisition-window histogram from the loaded scene dates |
| `setTimelineRange()` | Updates the active acquisition-window range |
| `populateModes()` | Populates the sensor mode dropdown from the loaded feature set |

**Data file**

`data/scenes.geojson` is a standard GeoJSON FeatureCollection. Each feature represents one SAR scene acquisition. The top-level object includes:

```json
{
  "type": "FeatureCollection",
  "generated_at": "<ISO 8601 timestamp>",
  "source": "https://github.com/Jack-Hayes/commerical-sar-stac",
  "features": [...]
}
```

Each feature carries the following properties:

| Property | Type | Description |
|----------|------|-------------|
| `id` | string | Provider-assigned scene identifier |
| `provider` | string | `iceye`, `umbra`, or `capella` |
| `provider_label` | string | Display name for the provider |
| `color` | string | Hex color used on the map |
| `date` | string | Acquisition date in `YYYY-MM-DD` format |
| `year` | integer | Acquisition year |
| `sensor_mode` | string | Sensor mode in lowercase (e.g. `stripmap`, `spotlight`) |
| `resolution` | number | Ground range resolution in metres, if available |
| `polarization` | string | Polarization channels (e.g. `VV`, `HH, HV`) |
| `incidence_angle` | number | Look angle in degrees, if available |
| `off_nadir` | number | Off-nadir angle in degrees, if available |
| `thumbnail` | string | URL to a preview image |
| `download` | string | URL to the scene's primary data asset (the first entry of `products`) |
| `products` | object | `{ FORMAT: url }` map of every downloadable data format for the acquisition |
| `formats` | array | Ordered format labels for Capella scenes collapsed from several Parquet files |
| `provider_url` | string | STAC Browser URL for the provider catalog root |
| `collection` | string | Product type or collection name |
| `orbit_state` | string | Satellite pass direction: `ascending`, `descending`, or `null` |
| `look_dir` | string | Radar look direction: `left` or `right` |

---

## Data Pipeline

The script `scripts/fetch_catalog.py` is responsible for building `data/scenes.geojson`. It requires Python 3.11 or later.

**Steps:**

1. For each provider, download the corresponding Parquet file(s) from the `Jack-Hayes/commerical-sar-stac` repository on GitHub.
2. Read each Parquet file into a Pandas DataFrame using PyArrow.
3. Deduplicate rows by `id` within each provider.
4. Convert each row to a GeoJSON Feature using `normalize_row()`:
   - Parse geometry from the `geometry_geojson` column.
   - Extract acquisition date from `datetime` or `start_datetime`.
   - Normalize sensor mode to lowercase.
   - Parse asset URLs (thumbnail and data download) from the nested `assets` field.
   - Skip rows whose `id` contains `footprint` or `collection` (these are catalog metadata entries, not real acquisitions).
5. Merge all providers into a single list of features.
6. Write the merged FeatureCollection to `data/scenes.geojson` as compact JSON.

**Fallback behavior:** If a provider's Parquet files cannot be fetched (network failure, HTTP error), the script retains that provider's data from the existing `data/scenes.geojson` rather than writing an empty result.

**Python dependencies:**

```
pyarrow>=14.0
pandas>=2.0
```

---

## Filter Reference

| Filter | UI Control | Behavior |
|--------|-----------|---------|
| Provider | Pill toggles (map, top-left) | Shows or hides all scenes from a given provider |
| Date range | Dual-handle slider (bottom bar) | Inclusive filter on the `date` property |
| Sensor mode | Dropdown select in Filters tray | Exact match on the normalized `sensor_mode` value; "All modes" disables this filter |
| Orbit state | Three-way pill in Filters tray → Geometry | Filters to `ascending` or `descending` passes; "All" disables. Scenes with no recorded orbit state are excluded when a direction is selected |
| Look direction | Three-way pill in Filters tray → Geometry | Filters to `left` or `right` radar look; "All" disables |
| Bounding box | Draw rectangle or polygon on the AOI toolbar | Filters to scenes whose centroid falls within the drawn area |
| Country | Country picker on the AOI toolbar, then click a country | Filters to scenes whose centroid falls within the actual country polygon (point-in-polygon, not just the bounding box). Globe button stays amber when a country filter is active; click it again to switch countries |
| GeoJSON upload | File input on the AOI toolbar | Extracts the bounding box of the uploaded geometry and uses it as an area-of-interest filter |

All filters are combined with AND logic: a scene must pass every active filter to appear on the map and in the statistics.

### Shareable URL

Every filter change updates `window.location.hash` automatically via `history.replaceState`. The hash encodes: hidden providers, date range, sensor mode, orbit, look direction, drawn bbox or selected country name, and map centre + zoom. Example:

```
https://pmuguda.github.io/open-sar-triad#from=2024-01-01&to=2025-06-01&mode=spotlight&country=India&lat=20.59&lng=78.96&z=5
```

Clicking **Copy Share Link** in the Export panel copies the current URL to the clipboard. Opening a shared URL restores all filters immediately: bbox AOIs redraw as visible rectangles, selected countries are highlighted after country boundaries load, and date range is applied after the timeline initializes. The onboarding tour is suppressed when a shared URL is detected so the recipient lands directly on the filtered view.

---

## Product families

Each provider has its own name for the same product, so asking for `SLC` by name returns
**nothing** from Umbra — even though 11,856 of its 12,001 scenes carry complex data, labelled
`SICD`. The download control therefore groups by what the product *is* and resolves to each
provider's equivalent, preferred product first.

| Family | ICEYE | Umbra | Capella | Resolution order |
|--------|-------|-------|---------|------------------|
| Detected imagery | 728 | 12,001 | 2,358 | `GEO` → `GRD` → `GEC` → `SIDD` |
| Complex (SLC-type) | 687 | 11,856 | 2,290 | `SLC` → `SICD` |
| Phase history | 6 | 9,655 | 1,176 | `CPHD` |
| Visual extras | 431 | 6,731 | 12 | `CSI` → `VID` |

*(Scene counts from the catalog of 2026-12-11, 15,184 scenes; the live figures are in
[`api/v1/stats.json`](https://www.pmuguda.com/open-sar-triad/api/v1/stats.json). Every family covers every provider.)*

A scene contributes **one file per family** — the order picks the preferred product and falls
back rather than downloading near-duplicates. Detected prefers `GEO` (terrain corrected via
DEM); ICEYE publishes no `GEO` so it resolves to `GRD`, and Umbra to `GEC`. Complex prefers
`SLC`; Umbra publishes none, so it resolves to `SICD`.

The grouping follows the domain rather than inventing one: `SICD`, `SIDD` and `CPHD` are NGA
standards defined to be sensor-independent, and Capella documents its own catalogue as
detected versus complex. `CPHD` is kept separate from complex here because it is
pre-image-formation and far larger; `CSI`/`VID` are visualisation derivatives.

Per-scene overrides (the badge on each download-list row) and the `Exact formats` disclosure
both bypass the families when a specific product is needed.

---

## Metadata sidecars

The generated download script fetches each provider's own metadata file alongside every
data asset. The URLs are derived from the asset URL, so no extra catalog fields are needed.

| Provider | Formats | Sidecar | Derivation |
|----------|---------|---------|------------|
| ICEYE | SICD, SIDD | `.xml` (SICD/SIDD XML metadata) | `.nitf` → `.xml` |
| ICEYE | GRD, SLC, CSI, VID | `.json` | `.tif` → `.json` |
| ICEYE | CPHD | none published | — |
| Umbra | all | `<base>.stac.v2.json`, one per **acquisition** | strip the `_FORMAT` suffix |
| Capella | GEC, GEO, SLC, CSI | `_extended.json` | `.tif` → `_extended.json` |
| Capella | SICD, SIDD, CPHD | none published | — |

XML exists only for ICEYE's NITF products; everything else is JSON. Assets with no sidecar
are skipped and counted in the script header. Because Umbra publishes one STAC item per
acquisition rather than per format, that file is downloaded once even when several Umbra
formats are selected.

---

## Local Development

**Requirements:** Python 3.11+, a browser.

```bash
# Clone the repository
git clone https://github.com/pmuguda/open-sar-triad.git
cd open-sar-triad

# (Optional) Refresh the scene catalog from upstream
pip install -r requirements.txt
python3 scripts/fetch_catalog.py

# Serve the application locally
python3 -m http.server 8767
# Then open http://localhost:8767 in a browser
```

The `data/scenes.geojson` file is already committed to the repository, so you do not need to run the fetch script to get the application working locally.

---

## Deployment

The application is hosted on GitHub Pages as a static site. There is no build step.

The workflow at `.github/workflows/deploy.yml` triggers on every push to the `main` branch and on manual dispatch. It uploads the entire repository as a Pages artifact and deploys it. No compilation, bundling, or server configuration is required.

---

## Progressive Web App

open-sar-triad includes a lightweight PWA setup:

- `manifest.json` defines the installable app name, standalone display mode, theme colors, and icons.
- `sw.js` precaches the static app shell, scene catalog, PWA icons, and core CDN dependencies.
- `index.html` exposes the manifest to browsers; `js/app.js` registers the service worker.

On Chrome or Edge, users can install the live site directly from the browser address bar. The installed app opens in a standalone window without browser chrome and appears in the operating system dock or taskbar. After the first successful load, repeat visits can open the cached app shell and scene catalog even when offline. Third-party map tiles, provider thumbnails, and scene asset downloads are not cached by the service worker.

No app store, signing step, review, or approval process is required.

---

## Accessibility

Contrast figures below are computed by converting the stylesheet's oklch tokens to sRGB,
not judged by eye. Keyboard and screen-reader behaviour is verified in a real browser.

- **Contrast.** Text on an accent fill uses a per-theme `--on-accent` token (11.50:1 dark /
  5.12:1 paper); a hardcoded near-black previously measured 3.69:1 in the paper theme, below
  AA. `--ink-3` carries real body text — tray notes, each scene row's `provider · date ·
  mode`, field labels — and sits at 4.57:1 dark / 4.71:1 paper. On-map dock icons measure
  4.59:1 against a translucent pane over imagery.
- **Focus.** One `:focus-visible` ring applies to every control. Transitions name their
  properties rather than using `transition: all`, which was animating `outline-width` and
  delaying the ring.
- **Keyboard paths.** The per-scene format popover moves focus into itself, closes on
  Escape, and returns focus to the badge that opened it.
- **Icon-only controls.** Every map-dock and preview button carries an `aria-label`, plus a
  visible label that appears on hover *and* on `:focus-visible` with no delay. `title` is not
  used for any of them — it is invisible to keyboard and touch users.
- **Disabled state.** Dock buttons use `aria-disabled` rather than `disabled`, so they stay
  focusable, keep announcing their name, and can explain the empty state out loud instead of
  through a tooltip a disabled button never shows.
- **State without colour.** A pinned format badge carries a `◆` marker rather than differing
  by colour alone.
- **Live regions.** The dock header (`Download list · N`) is a polite live region, so the
  count that determines what gets downloaded is announced when it changes.
- **Targets.** Interactive controls meet the 24×24 minimum.
- **Motion.** Tooltip transitions are disabled under `prefers-reduced-motion: reduce`.

Known gaps: the sidebar download-list note and format hint are not yet live regions, and the
list caps rendering at 200 rows with no sort or search.

---

## Security Notes

open-sar-triad is a static, client-side application with no custom backend and no user accounts. The main security controls are:

- A restrictive Content Security Policy in `index.html`: scripts are limited to this site plus the pinned CDN dependencies, inline scripts are disabled, framing is blocked, and form submissions/base URL rewriting are disabled.
- CDN JavaScript and CSS dependencies are version-pinned, and Leaflet/Leaflet-Draw assets include Subresource Integrity attributes.
- Catalog text rendered into popups, preview panels, mode breakdowns, and exported HTML is escaped before insertion.
- Catalog asset links are accepted only when they use `http:` or `https:`; `javascript:`, `data:`, and other schemes are rejected by the fetch pipeline and checked again in the browser.
- Generated download scripts quote URLs and destination paths defensively before writing shell commands.
- The service worker precaches only the app shell, scene catalog, icons, and known CDN dependencies. It does not cache arbitrary third-party provider thumbnails or scene downloads.

The weekly data workflow writes only `data/scenes.geojson`, and the GitHub Pages deployment workflow uses the official Pages actions with least-privilege repository permissions.

---

## Automated Data Refresh

The workflow at `.github/workflows/fetch-data.yml` runs every Monday at 03:00 UTC (cron schedule `0 3 * * 1`) and can also be triggered manually from the Actions tab.

Steps performed by the workflow:

1. Check out the repository.
2. Set up Python 3.11.
3. Install `requirements.txt`.
4. Run `scripts/fetch_catalog.py`.
5. If `data/scenes.geojson` has changed, commit the file with the message `chore: update SAR scene data [YYYY-MM-DD]` and push to `main`.
6. Dispatch the deploy workflow, which publishes the updated catalog to GitHub Pages.

Independently of step 6, `.github/workflows/site-check.yml` asks the published site once a day which commit it was built from and compares that with the tip of `main`, reporting under the same `site-health` issue as the deploy. It is the one check that does not depend on how a commit reached `main` or on what did or did not trigger a deploy, so a repeat of the failure below is caught within a day whatever its cause.

Step 6 is explicit because the push alone does nothing: GitHub never starts push-triggered workflows for commits made with a workflow's own `GITHUB_TOKEN`. For as long as this job relied on the deploy "picking up the push", the new catalog only reached the site when a person pushed code afterwards. The week nobody did, the site kept serving the previous count while the repository, the ingest and every check on it read healthy. `workflow_dispatch` is the one event that token may raise, so both this workflow and the daily usage-stats workflow raise it after they push, and a dispatch that fails is reported as an ingest error rather than left as a red step.

### Validation gates the commit

Step 5 above runs `scripts/validate_catalog.py` **before** the commit. The catalog has been rewritten but not yet committed, so `HEAD` still holds the previous version and the validator can diff against it. If validation fails the workflow goes red and nothing is committed, so the site keeps serving the last good catalog rather than a broken one.

**Invariants** (must hold for any healthy catalog):

- scene ids unique and non-empty; provider one of the three
- dates well-formed, not in the future, not implausibly old, `year` agreeing with `date`
- geometry of the right type, rings closed, coordinates actually on Earth
- asset URLs `http(s)` and on the providers' own hosts
- Capella ids carry no per-format token, proving the collapse step ran
- every provider present with a non-zero count

**Regression checks** (against the previously committed catalog):

- total scene count must not fall more than 5%
- no provider may fall more than 15%, or disappear entirely
- an *identical* scene set raises a warning, because that is what a silent fallback looks like — the failure that once froze the catalog at 14,733 for weeks while every run reported success

**Fetch failures** (from the catalog header):

- `fetch_catalog.py` retries a dropped connection or a 5xx three times with backoff, and if a provider still cannot be fetched it serves that provider's scenes from the previous catalog and records the provider and the reason under `fetch_failures` in the header. The validator turns each entry into a warning the same day, which is what opens the health issue. Before this the fallback was a line in the fetch log, the run stayed green, and the first visible sign was the provider's `first_seen` going stale three weeks later
- a provider published as several files (Capella has seven) is fetched whole or not at all. Merging the files that did arrive produced a smaller catalog with nothing recording why: acquisitions that live only in the missing file vanished, and every other scene lost that format from its product list
- serving the cache does not fail the run, because failing would block the commit and withhold the other providers' new scenes over one provider's bad minute. Recording it is what makes exiting zero acceptable

**Acquisition recency** (per provider, from the scene dates):

- how old the newest *imagery* is, which is a different question from how recently we took a record in. They come apart on a backfill: in October 2026 ICEYE and Capella both ingested records overnight, so every ingestion check read healthy, while the newest acquisition in the catalog was 30 to 42 days old and nothing had actually been published for a month
- warns past 35 days. That figure is measured rather than guessed: over the preceding year the median gap between active acquisition days was 1 day for all three providers and the 90th percentile 3 to 6 days, while the longest genuine droughts were 47, 49 and 59 days
- a drought across all three providers is reported as one observation, not three. Three providers going quiet together is the upstream feed, and saying it three times buries that

**Freshness checks** (per provider, from `first_seen`):

- each provider's newest ingestion is dated, and a provider that has taken nothing for more than 21 days (three missed weekly runs) raises a warning
- this exists because neither set above can see a single stalled feed: the other providers keep the totals and the global ingestion date moving, and a provider that merely stops growing never falls far enough to trip a drop threshold. Capella sat at 2,464 scenes across four consecutive ingests with nothing noticing
- it warns and never fails. Nothing here can tell a quiet upstream from a broken one, and failing would withhold the other providers' new scenes over a provider that is simply having a slow month

When running under GitHub Actions the result is also written to the run summary, so a pass with a stale provider is visible on the run page rather than only inside the uploaded JSON artifact.

### The pipeline tells you, you do not check it

Every detector above writes its finding somewhere that has to be opened: stdout, a JSON artifact, a run summary. That is how the catalog stayed frozen at 14,733 for six weeks and at 14,631 for three weeks before that. `fetch_catalog.py` wrote `new_this_run: 0` into the catalog header every one of those weeks, the workflow went green every time, and the only thing that actually noticed was a human wondering why the scene count had not moved. All 19 runs of the weekly job have reported success, including all nine frozen ones.

`scripts/report_health.py` closes that loop. It runs at the end of every ingest, on success and on failure:

- **unhealthy** (any validation error or warning) — opens a `catalog-health` issue, which GitHub notifies on. Later runs with the same problems refresh the issue body in place without commenting, so a provider that stays quiet for a year does not produce a year of comments. A change in the problems adds a comment.
- **healthy** — closes the issue with a recovery note, or does nothing at all if none is open.

If `fetch_catalog.py` or the validator crashes outright there is no report to read, so the workflow synthesises one naming the step that died. Reporting is best-effort in the other direction too: a missing token, a fork, or a GitHub outage logs a warning and exits zero, because health reporting must never be the thing that breaks the ingest.

The property this buys is that **silence means working**, which the green tick never meant.

The same reporter runs at the end of `deploy.yml` under a separate `site-health` label, because the two concerns are independent: a healthy deploy must not close an open ingest issue, and a broken ingest must not be overwritten by a deploy failure. The test workflow reports under `tests-health` and the daily usage statistics under `usage-health`, for the same reason.

A green deploy only means the artifact uploaded. If Pages succeeds and the CDN keeps serving the old files, the site and the repository disagree and nothing else notices: the ingest is happy because the commit landed, the deploy is happy because it finished. `scripts/verify_deploy.py` closes that by fetching the published `api/v1/stats.json` and comparing it against what was just deployed. It compares the **build commit**, which `build_api.py` stamps into `stats.json` from `GITHUB_SHA`, falling back to the scene count when either side has no commit. The commit matters because the scene count only moves on ingest weeks: on a code-only deploy it is identical before and after, so it cannot tell a live build from a stale one still being served. The first live run of this check passed in under a second against a site that had not been redeployed, which is exactly that hole. Propagation is not instant, so a mismatch is retried for about three minutes before it is believed — reporting a site that was merely slow would be worse than not checking, because an alert that cries wolf gets muted and then the real one is missed too.

```bash
python3 scripts/report_health.py --report validation.json --dry-run
python3 scripts/verify_deploy.py --url https://example.com/open-sar-triad
```

Run it by hand any time:

```bash
python3 scripts/validate_catalog.py                    # against git HEAD
python3 scripts/validate_catalog.py --strict           # warnings become failures
python3 scripts/validate_catalog.py --json report.json
```

### What the workflows do when something goes wrong

An audit in November 2026 went through every red run the repository has had. There were ten, and they fell into four causes, each of which now has a remedy that does not involve anyone noticing.

| What went wrong | How often | What happens now |
|---|---|---|
| The test workflow failed minutes after a push that had passed locally | 5 runs | `scripts/preflight.sh` runs the suite in a virtualenv built from exactly what CI installs. Enable the hook once with `git config core.hooksPath .githooks` and a push to `main` that would turn CI red is stopped before it leaves |
| GitHub Pages timed out mid-deployment and the site stayed a day behind `main` | 1 run, plus the site check it tripped | `deploy.yml` starts itself again in a fresh run, up to three attempts, and reports only if all three fail. The daily site check starts a deploy and compares again before it reports anything |
| A push lost the race against another workflow's push | waiting to happen | Both data workflows push through `scripts/git_push_retry.sh`, which rebases onto the moved branch and retries. A real conflict is reported and never forced |
| A manual or one-off run failed (PyPI publishing, a Search Console key) | 3 runs | The usage workflow now reports its own health under a `usage-health` label, like the other three |

Two more things were wrong without ever having gone red, which is worse:

- **Tests that never ran.** Every workflow test skipped itself on every CI run, because PyYAML was not in `requirements-dev.txt` and `pytest.importorskip` treats a missing package as a reason not to test. Nine terrain tests skipped because nothing fetched their elevation tiles. The run was green both times. CI now sets `OST_STRICT_SKIPS`, under which a skip for any reason not on a four-entry allow-list in `tests/conftest.py` is a failure, including a file that skips itself whole at import. `-rs` prints every skip and its reason
- **Tests that were never triggered.** `tests.yml` only ran when a Python directory changed, but the suite also checks the stylesheet, the page and every workflow file. It now runs on every push

The classifier was also holding the whole ingest hostage to an enrichment. It fetched roughly 1,700 elevation tiles on any week with a single new scene, with no retry and no cache, and a failed download failed the run, so a week of scenes could be lost over their tags. It now works only on new scenes, retries, validates and repairs its cache, and if the map layers still cannot be fetched it publishes the new scenes untagged, records why under `classify_failures`, and picks them up on the next run.

**Upstream quiet, or pipeline broken?** This was the question behind most "did anything arrive this week" checks, and the validator could only guess at it. `fetch_catalog.py` now records, per provider, a digest of the upstream files, the rows they held, the scenes made of them, and the date since which the files have been byte-identical (`upstream` in the catalog header). When a provider brings nothing new and its files are provably unchanged, the validator says exactly that, with the date, and the issue is titled "nothing new upstream for umbra since 2026-09-27" rather than "umbra has stopped arriving". A week in which every provider's files are unchanged no longer raises the "identical scene set" warning at all. A jump in rows that did not become scenes is flagged, because new rows arriving in a shape the parser drops look, from outside, exactly like upstream publishing nothing.

### Reading the providers' own buckets

The catalog is built from one upstream aggregator, which crawls the providers once a week, on Sundays. That put a floor under how fresh the catalog could be, and in November 2026 it showed: Umbra uploaded 19 scenes on a Tuesday and Wednesday that could not reach the site before the following Monday, and 25 ICEYE scenes had been sitting in ICEYE's bucket for weeks because ICEYE had not yet added them to its own catalogue, which is all the aggregator reads.

`scripts/provider_buckets.py` removes the floor. On every run, after the aggregator's files are read, it lists each provider's public bucket, works out which scenes there the catalog does not already have, and fetches only those:

| Provider | Where a scene is found | How the catalog recognises one it already has |
|---|---|---|
| Umbra | one `*.stac.v2.json` per scene under `sar-data/`, beside the product files | by the path of its files, since its id exists only inside the item |
| ICEYE | an item under `stac-items/`, or, for scenes not yet catalogued, the product sidecar (`<id>_GRD.json`) in the scene's `data/` folder, which is itself a STAC Feature with the same footprint and time | by id |
| Capella | one item per product under `stac/capella-open-data-by-datetime/` | product by product, by the folder each file sits in, because the catalog collapses a scene's products into one record |

The aggregator stays the bulk source: it has already fetched and normalised fifteen thousand records, and re-reading them weekly would be wasteful and rude to the providers. In a normal week the supplement is a few dozen small requests on top of three listings, about a minute and a half in all.

Scenes that came this way carry `source: bucket`. When the aggregator catches up, its record replaces the bucket's. An ICEYE folder is only read once it has been quiet for six hours, so a scene still being uploaded is not published with half its products. A bucket that cannot be listed, or an item that will not download, costs the supplement and nothing else, is recorded under `direct` in the catalog header, and becomes a validator warning; bucket-sourced scenes from the previous catalog are kept through such a week, and dropped only when a clean listing shows the provider has withdrawn them.

**Dead download links.** Listing the buckets exposed a fault that had been in the catalog all along. The aggregator writes all five Umbra formats for every scene, derived from the item's name, whether or not Umbra published them. Checked against the bucket, 5,260 of 11,904 CSI links, 2,336 CPHD links and several hundred others pointed at nothing, so the site offered downloads that returned an error. Each Umbra link is now checked against the listing and dropped if the file is not there. 120 Umbra scenes have a metadata file and no product files at all; those are left as they are, since blanking a scene's downloads on the strength of one listing is the more destructive mistake.

Set `OST_DIRECT_BUCKETS=0` to run the fetch from the aggregator alone.

### Tests

```bash
scripts/preflight.sh          # what CI runs, in an environment built like CI's
```

or, in an environment you manage yourself:

```bash
pip install -r requirements-dev.txt && pip install -e python
pytest
```

About 620 tests. Beyond the validator, the API builder and the Python client, they cover the parts that used to be tested only by going wrong in production:

- **The validator tests are mutation tests**: each deliberately corrupts a healthy catalog in one specific way (duplicate ids, coordinates off the Earth, a provider vanishing, an uncollapsed Capella id, an asset URL drifting to an unexpected host) and asserts it is rejected
- **`test_workflow_lint.py` lints every workflow file.** GitHub does not check most of what goes wrong in one: a step id spelled differently where it is read evaluates to an empty string, not an error. The linter checks that every `steps.`, `needs.`, `inputs.` and output reference resolves, that every script a step runs exists, that every `gh workflow run` targets a workflow that accepts it from a job allowed to send it, that nothing uses a bare `git push`, and that no action is on a deprecated runtime
- **`test_workflow_scripts.py` runs the workflows' own shell.** It lifts each step's `run` block out of the YAML, fills in the `${{ }}` expressions, and executes it with bash against a stub `gh` and real temporary git repositories: the deploy's retry counter (including a malformed attempt number), which script a dead ingest blames, a catalog that validated but could not be pushed, the commit steps racing a moving `main`
- **`test_provider_buckets.py`** runs the bucket reader against an in-memory S3 that speaks the real list protocol (prefixes, pages, continuation tokens) and serves the three providers' real layouts
- **`test_git_push_retry.py`** races two clones against one remote
- **`test_strict_skips.py`** runs a throwaway suite through the real `conftest.py` to prove an unexpected skip fails in CI
- **`test_preflight.py`** fails if `scripts/preflight.sh` and `tests.yml` stop installing and running the same things

The new tests were themselves mutation-tested: thirty-six deliberate breakages of the workflows and scripts (a typo in a step id, the retry cap off by one, the bare push restored, the allow-list widened) each had to turn at least one test red.

CI (`.github/workflows/tests.yml`) runs the suite on Python 3.9, 3.11 and 3.12, checks the client still imports and resolves product families with **zero optional dependencies**, validates the real committed catalog and builds the API from it, and runs the QGIS plugin's tests inside QGIS 3.22, 3.44, 4.0 and 4.2.

---

## API and Python client

The catalog is published as a **static STAC API** and a **Python client**, so the same data the map shows can be queried and downloaded from a script or notebook.

```python
from opensartriad import Catalog

cat = Catalog()
scenes = cat.search(bbox=(5.9, 47.2, 10.5, 55.1), start="2025-01-01", family="complex")
scenes.download("data/", family="complex", dry_run=True)
```

```bash
pip install open-sar-triad
```

No API key, no account, no rate limits: there is no server to authenticate against. Every endpoint is a file rebuilt on each deploy and served from the CDN. The client itself has **no required dependencies**.

### Releasing the client

Publishing uses [PyPI Trusted Publishing](https://docs.pypi.org/trusted-publishers/), so there is no API token to create, store or rotate: PyPI verifies over OpenID Connect that the upload came from this repository's `publish.yml`.

One-time setup at [pypi.org/manage/account/publishing](https://pypi.org/manage/account/publishing/) — add a *pending publisher* with project `open-sar-triad`, owner `pmuguda`, repository `open-sar-triad`, workflow `publish.yml`, environment `pypi`. Repeat with environment `testpypi` at [test.pypi.org](https://test.pypi.org/manage/account/publishing/) if you want a dry run first.

The app and the client version independently: app releases are tagged `vX.Y.Z`, client releases `python-vX.Y.Z`, and only a `python-v*` release publishes to PyPI.

After that, publishing is a GitHub Release on a `python-v*` tag. The workflow runs the test suite, builds the sdist and wheel, checks the release tag matches the version in `pyproject.toml`, smoke-tests the built wheel in a clean virtualenv, and only then uploads.

### Endpoints

Base URL: `https://www.pmuguda.com/open-sar-triad/api/v1`

| Endpoint | Contents |
|----------|----------|
| `catalog.json` | STAC root catalog |
| `collections/{provider}.json` | STAC Collection per provider |
| `items/{provider}.json` | STAC ItemCollection, one Item per acquisition, assets include metadata sidecars |
| `index.json` | compact search index (~0.6 MB gzipped) for client-side filtering |
| `stats.json` | counts by provider, mode, year and format, plus temporal extent |
| `scenes/{provider}.geojson` | raw per-provider FeatureCollection |

Because it is real STAC, standard tooling works without this project's client:

```python
import pystac
root = pystac.Catalog.from_file("https://www.pmuguda.com/open-sar-triad/api/v1/catalog.json")
```

The client also plots, against a country basemap:

```python
pip install "open-sar-triad[plot]"
```
```python
scenes.plot_coverage()     # footprints on a world map, coloured by provider
scenes.plot_timeline()     # acquisitions over time
scenes.plot_providers()    # counts per provider
scene.plot_footprint()     # one scene, with surrounding geography
```

Each returns a matplotlib `Axes` and accepts `ax=`, so they compose into your own figures. The basemap reuses the same `world-atlas` geometry the web map draws, decoded in about forty lines instead of depending on cartopy or contextily, and a blocked CDN degrades to a warning rather than breaking the plot.

A SAR footprint is thinner than a pixel on a world view, so `plot_coverage` draws scenes either as geometry or as markers, never as a mix of the two in one plot. Markers merge per target and scale by how many scenes sit behind them; zoom in far enough that every scene is visible and the same call draws polygons at true scale.

### Filtering by land use

Every scene is tagged with what a map says is at its location — `airport`, `port`, `urban`, `mountain`, `desert`, `offshore` and more — and the console's **Land use** chips filter on them while showing live counts, so the control is also the legend. Tags are a list, since a footprint several kilometres across routinely spans a port, a city and water at once. In Python: `cat.search(landuse="port")`.

These describe the **place, not the imagery**. Nothing in the pipeline looks at a pixel; the tags come from intersecting footprints against Natural Earth (public domain) and, where enrichment has run, OpenStreetMap (ODbL).

### Filtering by polarization

Every scene carries its polarization, and all three surfaces filter on it: the **Polarization** select in the console, `cat.search(polarization="VV")` in the Python client, and the `pol` field in the search index. A dual-pol scene is matched by either of its channels rather than by an exact string, so `polarization="HH"` finds an `HH, HV` acquisition.

### API reference in the browser

The web tool carries its own API reference at [`api.html`](https://www.pmuguda.com/open-sar-triad/api.html), reachable from the **API** button on the map. It documents every endpoint, the search index format, STAC, the Python client, downloads and plotting, and opens with a live strip fetched from `stats.json` so the figures on the page are the figures the API is serving right now.

### Documentation and notebooks

- [`python/README.md`](python/README.md) — full client documentation: searching, product families, downloading, exports, plotting, API reference
- [`notebooks/01_quickstart.ipynb`](notebooks/01_quickstart.ipynb) — connect, explore the catalog, inspect a scene
- [`notebooks/02_search_and_download.ipynb`](notebooks/02_search_and_download.ipynb) — narrowing a search, product families, downloading with sidecars
- [`notebooks/03_stac_and_analysis.ipynb`](notebooks/03_stac_and_analysis.ipynb) — STAC interoperability, coverage analysis, and the built-in plots

### How it is built

`scripts/build_api.py` derives `api/v1/` from `data/scenes.geojson`. It runs in the **deploy** workflow rather than the data-refresh workflow, so the generated JSON (~87 MB) reaches the CDN without being committed; `api/` is gitignored for that reason. Rebuild locally with:

```bash
python3 scripts/build_api.py
python3 -m http.server 8000       # then Catalog("http://localhost:8000/api/v1")
```

Product families in the client resolve identically to the web app (`complex` gives `SLC` where published and `SICD` at Umbra), and metadata sidecar URLs use the same derivation, so the API, the download script and the map never disagree.

### Licence

Scene metadata is **CC-BY 4.0**; every generated file carries its own licence, attribution, modification and disclaimer notice, since any of them can be fetched standalone. Imagery is never redistributed here: asset links point at each provider's own storage. Credit the originating provider when publishing derived work.

---

## QGIS plugin

The same catalog inside QGIS: filter by provider, date, sensor mode, polarization, land use, orbit, look direction and the current map extent; add the matching footprints as a layer coloured by provider; select some and download the products straight from the providers' storage. No account, no key, nothing to install beyond the plugin itself, because the Python client ships inside it.

<p align="center"><img src="assets/qgis-dock.png" alt="The Open SAR Triad dock panel in QGIS" width="420"></p>

Install from a ZIP (Plugins › Manage and Install Plugins › Install from ZIP) using the `open_sar_triad-<version>.zip` attached to each `qgis-v*` release, or build one from a checkout with `python3 scripts/build_qgis_plugin.py`. Needs QGIS 3.22 or newer, including QGIS 4; CI runs the plugin's tests inside 3.22, 3.44, 4.0 and 4.2.

The plugin lives in `qgis/open_sar_triad/` and is documented in [qgis/README.md](qgis/README.md). Its `vendor/client.py` is a byte-for-byte copy of `python/opensartriad/client.py`, refreshed by the build script and checked by the test suite, so the plugin and the pip package can never disagree about what a search means. Network work runs in QGIS tasks so the window never freezes. The part that decides what the attribute table shows has no QGIS dependency and is tested on plain Python; the rest is tested headlessly inside a QGIS container in CI.

---

## Visitor Map

The globe button beside `?` opens a world map of where visitors come from — countries shaded by visitor count, with hover tooltips — plus 28-day totals. The numbers come from **Google Search Console**, so "visitors" means people who reached the site from Google Search; direct and shared-link visits are not counted.

Search Console data is private to verified owners, so it is never fetched in the browser. The workflow at `.github/workflows/fetch-usage.yml` runs daily at 04:00 UTC (and on manual dispatch), calls the Search Console API with a service-account key held as a GitHub Secret, and commits only aggregated numbers to `data/usage.json`. Country codes are resolved to ISO numeric ids server-side so the page joins them straight onto the existing world-atlas polygons.

**One-time setup** (until this is done the workflow exits green without writing, and the panel reports that data is not yet available):

1. In Google Cloud console, create a project, enable the **Google Search Console API**, create a **service account**, and download its JSON key.
2. In Search Console, add the service account's email as a user (Restricted access is enough) on **each** property the app is reachable from — **`https://www.pmuguda.com/open-sar-triad/`** (canonical) and **`https://pmuguda.github.io/open-sar-triad/`** (GitHub Pages). Do it once per property: Settings → Users and permissions → Add user. `GSC_SITE_URL` in the workflow lists these comma-separated and the results are merged; each string must match the property exactly. If the account is missing from one, the job still publishes the others and prints a warning naming it.
3. In this repository, go to Settings → Secrets and variables → Actions and add a secret named **`GSC_SERVICE_ACCOUNT_JSON`** whose value is the full contents of the JSON key.
4. Run **Fetch Search Console Usage** from the Actions tab once to publish the first `data/usage.json`.

The script (`scripts/fetch_gsc.py`) reports a 90-day window (`GSC_WINDOW_DAYS`) ending three days ago, because Search Console data lags by two to three days. It exits non-zero on a real API or auth error so a broken key is noticed rather than silently serving stale numbers.

---

## Dependencies

**JavaScript (loaded from CDN)**

| Library | Version | Purpose | License |
|---------|---------|---------|---------|
| Leaflet | 1.9.4 | Interactive map | BSD-2-Clause |
| Leaflet-Draw | 1.0.4 | Bounding box and polygon drawing tools | MIT |
| topojson-client | 3.1.0 | Decodes TopoJSON country boundaries | BSD-3-Clause |
| geotiff.js | 2.1.3 | Reads Umbra and Capella Cloud-Optimized GeoTIFF overviews for on-the-fly previews (lazy-loaded on first COG preview) | MIT |

**Fonts**

| Font | Purpose | License |
|------|---------|---------|
| IBM Plex Sans | UI text | SIL Open Font License 1.1 |
| IBM Plex Sans Condensed | Compact labels | SIL Open Font License 1.1 |
| IBM Plex Mono | Monospace text | SIL Open Font License 1.1 |

**Icons**

| Asset | Purpose | License |
|-------|---------|---------|
| Ko-fi icon (Simple Icons) | Ko-fi footer button | CC0 1.0 |

**External services and data**

| Service / Dataset | Purpose | License |
|-------------------|---------|---------|
| CartoDB (via OpenStreetMap) | Basemap tiles | © CARTO, © OSM contributors (ODbL) |
| world-atlas by Mike Bostock | Country boundary TopoJSON | ISC |
| images.weserv.nl | Image proxy for ICEYE thumbnails (CORS workaround) | Free service |
| Umbra open data S3 bucket | Direct CORS/range reads of Cloud-Optimized GeoTIFF overviews for Umbra previews | CC-BY 4.0 |
| Capella open data S3 bucket | Direct CORS/range reads of Cloud-Optimized GeoTIFF overviews and product downloads for Capella scenes | CC-BY 4.0 |

**Python (data pipeline only)**

| Package | Version | Purpose | License |
|---------|---------|---------|---------|
| pyarrow | >=14.0 | Read Parquet files | Apache 2.0 |
| pandas | >=2.0 | DataFrame operations and deduplication | BSD-3-Clause |

---

## Citation

If you use open-sar-triad in research, teaching, reports, operational analysis, or derivative tools, please cite it:

> Muguda Sanjeevamurthy, Pavan. (2026). open-sar-triad: Browser-based discovery console for commercial open SAR (Version 2.2.0). Zenodo. https://doi.org/10.5281/zenodo.20562327

BibTeX:

```bibtex
@software{muguda_sanjeevamurthy_open_sar_triad_2026,
  author = {Muguda Sanjeevamurthy, Pavan},
  title = {open-sar-triad: Browser-based discovery console for commercial open SAR},
  year = {2026},
  version = {2.2.0},
  doi = {10.5281/zenodo.20562327},
  url = {https://github.com/pmuguda/open-sar-triad},
  note = {Live application: https://pmuguda.github.io/open-sar-triad}
}
```

The DOI above resolves to the v2.1.2 deposit; Zenodo mints a new one when a release is
published, and both this section and `CITATION.cff` should be updated with it.

The repository also includes [`CITATION.cff`](CITATION.cff), which GitHub can use to generate citation formats automatically.

Scene metadata and imagery remain governed by the original provider open data terms. When publishing derived work, also credit the relevant providers and the upstream [Jack-Hayes/commerical-sar-stac](https://github.com/Jack-Hayes/commerical-sar-stac) data repository where appropriate.

---

## License

Code in this repository is released under the **MIT License**.

Scene data is licensed **CC-BY 4.0** per the open data program terms of each provider (ICEYE, Umbra, and Capella). Attribution must be given to the original provider when redistributing or publishing derived work.

The upstream Parquet files are sourced from [Jack-Hayes/commerical-sar-stac](https://github.com/Jack-Hayes/commerical-sar-stac).

## Acknowledgements
This project was developed with AI assistance (Claude by Anthropic) for code 
generation and debugging. Architecture decisions, refinements, ideations and
ongoing maintenance are made by me.
