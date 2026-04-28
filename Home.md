> Solarxy — a lightweight, cross-platform 3D model viewer and visual debugger built with Rust and wgpu.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/marko-koljancic/solarxy/blob/main/LICENSE)
[![Release](https://img.shields.io/github/v/release/marko-koljancic/solarxy)](https://github.com/marko-koljancic/solarxy/releases)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)
![Built with Rust](https://img.shields.io/badge/built%20with-Rust-orange)

![Solarxy demo](gif/solarxy.gif)

## What is Solarxy?

Solarxy is a fast, native 3D model viewer and validator for **OBJ, STL, PLY, and glTF/GLB** files. It renders with physically-based shading, ships a rich inspection toolkit (normals, UV checker, texel density, material ID, validation overlay), and includes a terminal-based analyze mode that produces JSON reports you can drop into CI.

It is built for **3D artists, game developers, and pipeline engineers** who need a quick, reliable way to preview assets and catch problems before they reach production.

## Two binaries

Since v0.5.0, Solarxy ships as two separate binaries:

- **`solarxy`** — the GUI viewer (window, PBR rendering, sidebar, inspection overlays).
- **`solarxy-cli`** — the terminal companion (`analyze` TUI / JSON export, `view` mode that launches the GUI, `--update`).

Native install channels (Homebrew Cask, Flathub, MSI) install **both** side-by-side; CLI-only paths exist for headless servers and CI. See [Installation](Installation).

## Key features

- **PBR rendering** via wgpu — Cook-Torrance BRDF, IBL, real-time shadow mapping, SSAO, HDR bloom, ACES tone mapping
- **Four formats** — OBJ, STL, PLY, glTF/GLB (with embedded or external textures)
- **Inspection modes** — Shaded, Material ID, UV Map (with overlap detection), Texel Density heatmap, Depth visualization
- **Material overrides** — Clay Light / Dark, Chrome (IBL-only), Silhouette
- **Split viewport** — compare 3D and UV space side-by-side, with per-pane cameras and modes
- **Validation overlay** — color-coded 3D visualization of model issues
- **Analyze mode** — interactive TUI plus text and JSON reports for automation
- **Preferences** — TOML config with an in-app dialog (Startup / Interface / Updater)
- **In-app console** — tracing-backed log viewer with filter and search
- **Cross-platform** — Flathub, Homebrew Cask, winget *(0.5.1)*, MSI, AppImage, shell + PowerShell installers

## Quick start

```bash
# 1. Install the GUI for your platform — see Installation
brew install --cask koljam/solarxy/solarxy        # macOS
flatpak install flathub dev.koljam.solarxy        # Linux
# Windows: MSI from the Releases page (winget submission deferred to 0.5.1)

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

**Shortcuts to memorize first:** **W** (cycle view mode) · **H** (frame model) · **B** (cycle background) · **Tab** (toggle sidebar) · **`** (toggle console) · **F11** (fullscreen) · **?** (show all shortcuts).

## Wiki navigation

| Page | What's inside |
| --- | --- |
| [User Guide](User-Guide) | Comprehensive reference — viewer, analyze TUI, preferences, validation |
| [Installation](Installation) | Install paths per platform, first-launch caveats, system requirements |
| [CLI Reference](CLI-Reference) | Every flag for `solarxy` and `solarxy-cli` |
| [Keyboard Shortcuts](Keyboard-Shortcuts) | Cheat sheet plus per-mode reference (or press `?` in the GUI) |
| [Troubleshooting](Troubleshooting) | Common errors, performance tips, config reset, diagnostics |
| [Release Notes](Release-Notes) | Version history (the canonical changelog lives here) |
| [Contributing](Contributing) | How to report issues and propose changes |

## Quick links

- [GitHub repository](https://github.com/marko-koljancic/solarxy)
- [Releases](https://github.com/marko-koljancic/solarxy/releases)
- [Issues](https://github.com/marko-koljancic/solarxy/issues)
- [Discussions](https://github.com/marko-koljancic/solarxy/discussions)
- [License (MIT)](https://github.com/marko-koljancic/solarxy/blob/main/LICENSE)
