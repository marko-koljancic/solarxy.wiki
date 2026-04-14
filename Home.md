# Solarxy

> Lightweight, cross-platform 3D model viewer and validator — built with Rust and wgpu.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/marko-koljancic/solarxy/blob/main/LICENSE)
[![Release](https://img.shields.io/github/v/release/marko-koljancic/solarxy)](https://github.com/marko-koljancic/solarxy/releases)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)
![Built with Rust](https://img.shields.io/badge/built%20with-Rust-orange)

![Solarxy demo](gif/solarxy.gif)

## What is Solarxy?

Solarxy is a fast, native 3D model viewer and validator for **OBJ, STL, PLY, and glTF/GLB** files. It renders with physically-based shading, ships a rich inspection toolkit (normals, UV checker, texel density, material ID), and includes a terminal-based analyze mode that produces JSON reports you can drop into CI.

It is built for **3D artists, game developers, and pipeline engineers** who need a quick, reliable way to preview assets and catch problems before they reach production.

## Key Features

- **PBR rendering** via wgpu — Cook-Torrance BRDF, IBL, shadow mapping, SSAO, HDR bloom, ACES tone mapping
- **Four formats** — OBJ, STL, PLY, glTF/GLB (with embedded or external textures)
- **Inspection modes** — shaded, wireframe, ghosted, material ID, texel density, depth, UV overlap
- **Split viewport** — compare 3D and UV space side-by-side, with per-pane cameras and modes
- **Analyze mode** — interactive TUI with text and JSON reports for automation
- **Preferences** — TOML config with a dedicated TUI editor
- **Cross-platform** — native binaries for Windows, macOS (ARM + x86_64), and Linux

## Quick Start

```bash
# 1. Download the latest binary from Releases
#    https://github.com/marko-koljancic/solarxy/releases

# 2. Or build from source
git clone https://github.com/marko-koljancic/solarxy.git
cd solarxy
cargo build --release

# 3. Use it
solarxy -m model.obj                 # view a model
solarxy -M analyze -m model.glb      # analyze in the terminal
solarxy -M preferences               # edit preferences
```

**Shortcuts to memorize first:** **W** (cycle view mode), **H** (frame model), **B** (cycle background), **N** (cycle normals), **?** (show all shortcuts).

## Wiki Navigation

| Page | What's inside |
| --- | --- |
| [User Guide](User-Guide) | Complete reference — the full documentation in one page |
| [Installation](Installation) | Pre-built binaries, build from source, system requirements |
| [CLI Reference](CLI-Reference) | Flags, options, usage examples, input validation |
| [Keyboard Shortcuts](Keyboard-Shortcuts) | Cheat sheet plus detailed per-mode reference |
| [Troubleshooting](Troubleshooting) | Common error messages, performance tips, config reset |
| [Release Notes](Release-Notes) | Changelog (pointer to GitHub Releases) |
| [Contributing](Contributing) | How to report issues and propose changes |

## Quick Links

- [GitHub repository](https://github.com/marko-koljancic/solarxy)
- [Releases](https://github.com/marko-koljancic/solarxy/releases)
- [Issues](https://github.com/marko-koljancic/solarxy/issues)
- [Discussions](https://github.com/marko-koljancic/solarxy/discussions)
- [License (MIT)](https://github.com/marko-koljancic/solarxy/blob/main/LICENSE)
