<p align="center">
  <img src="docs/images/logo-horizontal-readme.png" alt="ROSbag Analyzer" width="440" />
</p>

# ROSbag Analyzer - Web Application

Browser-based ROSbag analyzer that runs entirely in the browser using WebAssembly. No installation, no server, no WSL required - just open in any modern browser!

## ✨ Features

- 🌐 **100% Browser-based** - No server or backend required
- 📦 **Drag & Drop** - Simply drag your .bag file to analyze
- 🔍 **Advanced Filtering** - Filter by nodes, severity, keywords, or regex patterns
- 📊 **Statistics** - Visual statistics and top node analysis
- 💾 **Export** - Export filtered results to CSV, JSON, TXT, or Parquet
- 🎨 **Modern UI** - Clean, responsive interface with dark mode support
- ⚡ **Fast** - Powered by WebAssembly for native-like performance
- 🔁 **Supported ROS versions** - ROS1 (`.bag`) and ROS2 MCAP (`.mcap`, `.mcap.zstd`). Both indexed and non-indexed (streaming) MCAP files are supported.

![Screenshot](docs/screenshot.png)

## 🚀 Quick Start

### Option 1: Live Demo

Open the live demo at: [https://rosbag-analyzer.tiryoh.com](https://rosbag-analyzer.tiryoh.com)

### Option 2: Use Pre-built

Download the latest release from [Releases](https://github.com/Tiryoh/rosbag-analyzer-web/releases), extract the zip, and open the HTML file in your browser. Works completely offline — no internet connection required.

### Option 3: Development Mode

```bash
cd rosbag-analyzer-web
npm install
npm run dev
```

Then open http://localhost:3000 in your browser.

### Option 4: Build for Production

```bash
cd rosbag-analyzer-web
npm install
npm run build
```

The built files will be in `dist/` folder. You can serve them with any static web server, or just open `dist/index.html` directly in your browser.

## 📋 How to Use

1. **Upload ROSbag File**
   - Click the upload area or drag & drop your `.bag`, `.mcap`, or `.mcap.zstd` file
   - The tool will automatically detect rosout and diagnostics topics

2. **Apply Filters**
   - Select filter mode (OR/AND)
   - Choose severity levels (DEBUG, INFO, WARN, ERROR, FATAL)
   - Select specific nodes
   - Add keywords or regex patterns
   - Click "Apply Filters"

3. **View Results**
   - Browse filtered messages in the table
   - Toggle statistics view for insights
   - Messages are color-coded by severity

4. **Export Results**
   - Choose format: CSV (Excel compatible), JSON, TXT, or Parquet
   - Parquet exports can be queried with DuckDB, pandas, Polars, or any Parquet-compatible tool
     ```bash
     duckdb -c "SELECT * FROM 'rosout_export.parquet' WHERE severity = 'ERROR';"
     ```
   - Download filtered results instantly

## 🛠️ Technology Stack

- **React + TypeScript** - Modern UI framework with type safety
- **Vite** - Lightning-fast build tool
- **@foxglove/rosbag** - ROSbag parser compiled to WebAssembly
- **@mcap/core** - MCAP file reader (indexed & streaming)
- **fzstd** - Zstandard decompression for `.mcap.zstd` files
- **Tailwind CSS** - Utility-first styling
- **Lucide Icons** - Beautiful icon set
- **sql.js** (optional) - In-browser SQLite for the opt-in SQL console when `VITE_ENABLE_LLM=1` is set at build time (see [Third-party licenses](#-third-party-licenses))

## 📜 Third-party licenses

The main app is MIT-licensed ([LICENSE](LICENSE)). The hosted web build on Cloudflare Pages
is produced with `VITE_ENABLE_LLM=1`, which bundles additional third-party components for the
SQL console:

- **[sql.js](https://github.com/sql-js/sql.js)** (MIT) — JavaScript SQLite bindings; loads a bundled `sql-wasm.wasm` asset (no CDN fetch).
- **SQLite** (public domain) — embedded inside the sql.js WebAssembly binary ([SQLite copyright](https://www.sqlite.org/copyright.html)).

Full license text for bundled components: [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
That file is also emitted as a static asset next to the wasm when the SQL console chunk is built.
Release zip downloads from GitHub are built **without** `VITE_ENABLE_LLM` and do not ship sql.js, wasm, or the SQL console.

## 🔗 Related Projects

ROS 2 workflows around `rosout` and diagnostics:

- [whill-labs/ros2-diag-monitor](https://github.com/whill-labs/ros2-diag-monitor) - Terminal UI for monitoring ROS 2 diagnostics over SSH.
- [araitaiga/rosout_mcp](https://github.com/araitaiga/rosout_mcp) - MCP server for querying `/rosout` logs from ROS 2 bag files.
- [ros-visualization/rqt_console](https://github.com/ros-visualization/rqt_console) - ROS 2 `rqt` plugin for viewing and filtering `rosout` messages.
- [ros-visualization/rqt_robot_monitor](https://github.com/ros-visualization/rqt_robot_monitor) - ROS 2 `rqt` plugin for viewing aggregated diagnostics.

## 🔧 Development

### Prerequisites

- Node.js 22+ and npm

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
- `npm run test:e2e` - Run Playwright end-to-end tests

## 📝 License

This repository is released under the MIT License, see [LICENSE](LICENSE).
Unless attributed otherwise, everything in this repository is under the MIT License.

## 🤝 Contributing

Contributions welcome! Please feel free to submit a Pull Request.
