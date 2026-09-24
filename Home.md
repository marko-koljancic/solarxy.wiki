> Solarxy - a cross-platform 3D model viewer, validator, and browser-based node modeler built with Rust and wgpu.

[![License: GPL v3](https://img.shields.io/badge/license-GPLv3-blue.svg)](https://github.com/marko-koljancic/solarxy/blob/main/LICENSE)
[![Release](https://img.shields.io/github/v/release/marko-koljancic/solarxy)](https://github.com/marko-koljancic/solarxy/releases)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)
![Built with Rust](https://img.shields.io/badge/built%20with-Rust-orange)

![Solarxy demo](gif/solarxy.gif)

## What is Solarxy?

Solarxy is a fast 3D model viewer and validator for **OBJ, STL, PLY, and glTF/GLB** files. It renders with physically-based shading, ships a rich inspection toolkit (normals, UV checker, texel density, material ID, validation overlay), and includes a terminal analyze workspace that also produces JSON reports you can drop into CI.

It is built for **3D artists, game developers, and pipeline engineers** who need a quick, reliable way to preview assets and catch problems before they reach production.

## Three ways to run it

The same Rust core powers three surfaces:

- **`solarxy`** - the native desktop studio (node canvas, parameter panel, panels, PBR rendering, inspection overlays).
- **`solarxy-cli`** - the terminal companion (the `analyze` [workspace](Terminal-Workspace) plus text and JSON export, `view` mode that launches the GUI, `--update`).
- **[Solarxy Web](Solarxy-Web)** - the viewer, validator and review toolset in the browser on WebGPU, plus **node-based parametric modelling** with points, polylines and per-point attributes as of v0.8.0 (a public beta). Nothing to install; see [Solarxy Web](Solarxy-Web).

Native install channels (Homebrew Cask, winget, MSI) install the desktop binaries side-by-side; CLI-only paths exist for headless servers and CI. See [Installation](Installation).

## Key features

- **PBR rendering** via wgpu - Cook-Torrance BRDF, IBL, real-time shadow mapping, SSAO, HDR bloom, ACES tone mapping
- **Four formats** - OBJ, STL, PLY, glTF/GLB (with embedded or external textures)
- **Inspection modes** - Shaded, Material ID, UV Map (with overlap detection), Texel Density heatmap, Depth, Overdraw, AO Preview
- **Material overrides** - Clay Light / Dark, Chrome (IBL-only), Silhouette
- **Review system** - `Shift+R` to enter, click any geometry to annotate, categorized markers (Info / Warning / Question / Change); the notes live in the scene file and travel with it
- **Node canvas and parameter panel** - author a scene on the desktop, not only open one
- **Ten dockable panels** - viewport, nodes, properties, tree, review, assets, preview, texture, attributes and text, in six built-in arrangements or your own; the window comes back the way you left it
- **Split viewport** - compare 3D and UV space side-by-side, with per-pane cameras and modes
- **Validation overlay** - color-coded 3D visualization of model issues
- **CI integration** - `solarxy-cli --mode analyze --paths '**/*.glb' --adapter github-actions` for asset-gate workflows; JUnit XML, SARIF, and Code Scanning compatible
- **Analyze mode** - a [tiled terminal workspace](Terminal-Workspace) plus text and JSON reports for automation
- **Preferences** - TOML config with a five-tab in-app dialog (Startup / Appearance / View / Interface / Updater); per-project policy via `solarxy.toml`
- **In-app console** - tracing-backed log viewer with filter and search
- **Status bar** - filename, validation counts, review badge, frame time, and GPU backend at a glance
- **Dark and Light themes** - one palette across the desktop app, the web app and the terminal UI: flat neutral dark with amber accents, or the warm cream Light shared with solarxy.koljam.com, Lilex-bundled
- **Cross-platform** - Homebrew Cask, winget, MSI, AppImage, shell + PowerShell installers

## Quick start

The fastest path is the browser: open **[solarxy.koljam.com](https://solarxy.koljam.com)**, nothing to install (see [Solarxy Web](Solarxy-Web)). To run the native app:

```bash
# 1. Install the GUI for your platform - see Installation
brew install --cask koljam/solarxy/solarxy        # macOS
# Linux: download the AppImage from the releases page
winget install Koljam.Solarxy                     # Windows

# 2. Or build from source
git clone https://github.com/marko-koljancic/solarxy.git
cd solarxy
cargo build --release

# 3. Use it
solarxy -m model.obj                                  # Open the GUI on a model
solarxy                                               # Open the GUI empty (drag & drop a file)
solarxy-cli --mode analyze -m model.glb               # Analyze in the terminal
solarxy-cli --mode analyze -m model.glb -f json       # Or pipe JSON into your tooling
```

**Shortcuts to memorize first:** **Tab** (add a node) · **Z** (frame the view) · **W** / **E** / **R** (move, rotate, scale) · **Shift+R** (review mode) · **`** (maximize the panel under the cursor) · **?** (show all shortcuts).

## Wiki navigation

| Page | What's inside |
| --- | --- |
| [Solarxy Web](Solarxy-Web) | The browser app: WebGPU requirements, node modeling, saving your work |
| [Node Reference](Node-Reference) | Every node type, its ports and parameters (generated from the registry) |
| [Installation](Installation) | Install paths per platform, first-launch caveats, system requirements |
| [User Guide](User-Guide) | The complete GUI viewer reference |
| [Review System](Review-System) | Annotation workflow, the Review Panel, and the anchor-stability contract |
| [Keyboard Shortcuts](Keyboard-Shortcuts) | Cheat sheet plus per-mode reference (or press `?` in the GUI) |
| [CLI Reference](CLI-Reference) | Every flag for `solarxy` and `solarxy-cli` |
| [Configuration](Configuration) | The `solarxy.toml` and `config.toml` schemas |
| [CI/CD Integration](CI-CD-Integration) | Batch validation and pipeline recipes - GitHub Actions, GitLab, Jenkins, Perforce |
| [Troubleshooting](Troubleshooting) | Common errors, performance tips, config reset, diagnostics |
| [Release Notes](Release-Notes) | Version history (the canonical changelog lives here) |
| [Contributing](Contributing) | How to report issues and propose changes |

## Quick links

- [GitHub repository](https://github.com/marko-koljancic/solarxy)
- [Releases](https://github.com/marko-koljancic/solarxy/releases)
- [Issues](https://github.com/marko-koljancic/solarxy/issues)
- [Discussions](https://github.com/marko-koljancic/solarxy/discussions)
- [License (GPL-3.0-or-later)](https://github.com/marko-koljancic/solarxy/blob/main/LICENSE) - see the [FAQ](FAQ#what-license) for what it means and what changed at 0.9.0
