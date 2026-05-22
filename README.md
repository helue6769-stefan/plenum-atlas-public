<p align="center">
  <img src="https://pixelplenum.com/assets/atlas/plenum_atlas_logo.png" alt="Plenum Atlas Logo" width="280">
</p>

<h1 align="center">Plenum Atlas</h1>

<p align="center">
  <strong>Interactive Map Dashboards from CSV &amp; Excel — No Code Required</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows-blue" alt="Platforms: macOS, Windows">
  <img src="https://img.shields.io/badge/license-one--time%20purchase-green" alt="One-time purchase">
  <img src="https://img.shields.io/badge/offline-100%25%20local-orange" alt="100% offline">
</p>

<p align="center">
  <a href="https://pixelplenum.com/plenum-atlas.html">Website</a> ·
  <a href="https://pixelplenum.com/atlas-demo/index.html">Online Demo</a> ·
  <a href="https://apps.apple.com/us/app/plenum-atlas/id6761413952">Mac App Store</a> ·
  <a href="https://pixelplenum.com/docs/Plenum_Atlas_Handbook_EN.pdf">Handbook (EN)</a> ·
  <a href="https://pixelplenum.com/docs/Plenum_Atlas_Handbuch_DE.pdf">Handbuch (DE)</a>
</p>

---

Plenum Atlas is a desktop application for turning CSV and Excel data into rich, interactive map dashboards. Import your data, choose a map style, add visualization layers, and export — all without writing a single line of code. Your data stays on your machine. No cloud, no accounts, no tracking.

## Screenshots

<p align="center">
  <img src="https://pixelplenum.com/assets/atlas/screenshot-choropleth.png" alt="Choropleth Map" width="800">
</p>
<p align="center"><em>Choropleth visualization with Dashboard Windows, time animation, and custom styling</em></p>

<p align="center">
  <img src="https://pixelplenum.com/assets/atlas/screenshot-bubbles.png" alt="Bubble Map" width="800">
</p>
<p align="center"><em>Bubble layer with data-driven size and color on a dark map style</em></p>

<p align="center">
  <img src="https://pixelplenum.com/assets/atlas/screenshot-connections.png" alt="Connection Lines" width="800">
</p>
<p align="center"><em>Connection Lines and Hub &amp; Spoke layers showing global trade routes</em></p>

## Features

### 8 Visualization Layers
- **Choropleth** — Color-code regions by data value
- **Points** — Place markers at coordinates with custom icons
- **Bubbles** — Data-driven sized circles at coordinates
- **Heatmap** — Density visualization with configurable gradients
- **Text Labels** — Dynamic text at coordinates
- **Connection Lines** — Draw lines between locations
- **Hub & Spoke** — Visualize connections from central hubs with curved lines
- **Dashboard Windows** — Floating charts, tables, and KPIs pinned to the map

### 10 Map Styles
Dark, Positron, Liberty, Bright, Fiord, Voyager, Dark Matter, Satellite, Satellite with Labels, Terrain

### Data & Import
- CSV and Excel drag & drop import
- Automatic column detection (ISO codes, coordinates, country names)
- Built-in geodata library (World, Europe, Germany, USA at multiple resolutions)
- Shapefile upload with automatic GeoJSON conversion
- Data aggregation with intelligent match mapping

### Interactivity
- Bidirectional data binding — click the map, charts and tables update; click a table row, the map highlights
- Time-based animation with playback controls
- Global and per-layer filtering
- Configurable tooltips per layer

### Export
- **Interactive HTML** — standalone file, fully interactive, no server needed
- **PNG / JPG** — high-resolution images
- **PDF** — print-ready A4 document
- **PowerPoint** — 16:9 slide with data table
- **Word** — document with embedded map and data

### Privacy & Compliance
- 100% offline — data never leaves your machine
- No cloud, no accounts, no telemetry
- GDPR-compliant by design
- Project files saved locally as `.patlas` JSON

## Sample Data

This repository includes ready-to-use CSV files in the [`sample-data/`](sample-data/) directory:

| File | Content | Best Layer |
|------|---------|------------|
| [`world-population-2024.csv`](sample-data/world-population-2024.csv) | 40 countries with population and continent | Choropleth |
| [`european-gdp.csv`](sample-data/european-gdp.csv) | 33 European countries with GDP and EU status | Choropleth + Filter |
| [`global-co2-emissions.csv`](sample-data/global-co2-emissions.csv) | 35 countries with CO2 emissions and per-capita | Bubbles |
| [`city-coordinates.csv`](sample-data/city-coordinates.csv) | 40 world cities with lat/lng and population | Points / Bubbles |

See the [sample-data README](sample-data/README.md) for detailed usage tips.

## Quick Start

1. Open the [Online Demo](https://pixelplenum.com/atlas-demo/index.html) or download the app
2. Drag a CSV file onto the app
3. Choose a map style
4. Add a visualization layer
5. Export your dashboard

For a detailed walkthrough, see the [Quick Start Guide](docs/QUICK-START.md).

## Who Is Plenum Atlas For?

- **Business Analysts** — Create geographic dashboards from sales, logistics, or market data
- **Journalists** — Build interactive maps for data-driven stories
- **Educators & Researchers** — Visualize demographic, economic, or environmental data
- **NGOs & Government** — Map project locations, resources, and impact metrics
- **Anyone with geographic data** — No GIS expertise or coding required

## Technology

Built with [Tauri 2](https://tauri.app/) (Rust) + React 18 + TypeScript + WebGL via MapLibre GL JS.

## Links

- [Product Page](https://pixelplenum.com/plenum-atlas.html)
- [Online Demo](https://pixelplenum.com/atlas-demo/index.html)
- [Mac App Store](https://apps.apple.com/us/app/plenum-atlas/id6761413952)
- [Handbook (English, PDF)](https://pixelplenum.com/docs/Plenum_Atlas_Handbook_EN.pdf)
- [Handbuch (Deutsch, PDF)](https://pixelplenum.com/docs/Plenum_Atlas_Handbuch_DE.pdf)

## Also by pixelplenum

<a href="https://github.com/helue6769-stefan/plenum-globe-public"><strong>Plenum Globe</strong></a> — Interactive 3D globe visualizations from CSV & Excel. Same philosophy: offline, no subscription, GDPR-compliant. Perfect companion to Plenum Atlas when you need a rotating globe instead of a flat map.

Visit [pixelplenum.com](https://pixelplenum.com) for all products.

## License

| Content | License |
|---------|---------|
| Sample data (`sample-data/`) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use, share, and adapt with attribution |
| Documentation (`docs/`, `README.md`) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Plenum Atlas software | Proprietary — [purchase on pixelplenum.com](https://pixelplenum.com/plenum-atlas.html) |

See [LICENSE](LICENSE) for details.

## Support

If you find this useful, please give the repo a star — it helps others discover Plenum Atlas.

Questions or feedback? Visit [pixelplenum.com](https://pixelplenum.com) or open an [issue](https://github.com/helue6769-stefan/plenum-atlas-public/issues).

---

<p align="center">
  Made with care by <a href="https://pixelplenum.com">pixelplenum.com</a>
</p>
