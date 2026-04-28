← [Home](Home)

All releases are available on the [GitHub Releases](https://github.com/marko-koljancic/solarxy/releases) page. Pre-built artifacts cover Windows (x86_64), macOS (Apple Silicon + Intel), and Linux (x86_64). Native install channels — Flathub, Homebrew Cask, winget, MSI, AppImage, shell / PowerShell installers — are listed in [Installation](Installation).

To get notified of new releases, click **Watch → Custom → Releases** on the [repository](https://github.com/marko-koljancic/solarxy).

This page is the **single source of truth for Solarxy's changelog**. There is no in-repo `CHANGELOG.md` — release-note authoring lives here.

---

## v0.5.0 — Two binaries, native installers, GUI Preferences (April 27, 2026)

The largest release since v0.4.0. Solarxy now ships as two separate binaries with native install channels per platform; the preferences TUI was retired in favour of an in-app dialog; and a complete UI surface (menu bar, console, FPS HUD, toasts, update modal, keyboard-shortcuts overlay) landed alongside.

### Breaking changes

- **Two binaries.** The single `solarxy` command split into:
  - `solarxy` — GUI viewer (`winit` + `egui` + `wgpu`).
  - `solarxy-cli` — terminal companion: `analyze`, `view` (execs the GUI binary), and `--update`.
  Each is distributed independently; see [Installation](Installation).
- **`--mode preferences` and `--mode docs` removed.** Preferences now live in the GUI **Edit → Preferences…** dialog (`Ctrl/⌘+,`); documentation lives in this wiki. `solarxy-cli --mode <preferences|docs>` is no longer accepted.
- **`Esc` no longer quits the app.** Open modals dismiss with `Esc`; close the window or use **File → Quit** to exit.
- **Workspace refactor.** `solarxy-renderer` and `solarxy-app` were extracted from the previous monolith; the workspace is now 6 crates. Source-tree only — no end-user impact.

### GUI Preferences dialog

- New tabbed modal at **Edit → Preferences…** (`Ctrl/⌘+,`):
  - **Startup** — window size, MSAA sample count, config file path display, **Open config file** button.
  - **Interface** — default visibility of Sidebar / FPS HUD / Console docked; Recent files capacity; auto-open Model Stats on model load.
  - **Updater** — check-for-updates on launch + release channel (Stable / Prerelease).
- Staged edits with `OK` / `Cancel` / `Reset to defaults` per tab; `Esc` cancels. Window size and MSAA take effect on next launch.

### New in-app surfaces

- **Menu bar** (`F10` toggle): File / Edit / View / Window / Help. The Window menu is the single source of truth for panel visibility (Menu Bar, Sidebar, Console, Model Stats, FPS HUD). Help links directly to this wiki.
- **Console panel** (`` ` `` toggle): tracing-backed log viewer with ERROR / WARN / INFO / DEBUG filter, substring search, right-click Copy message / Copy full line. Docked or floating.
- **FPS HUD** (Window → FPS HUD): frametime + frame counter overlay.
- **Toast queue** (bottom-center, cap 5, drop oldest): status messages for screenshot saves, HDRI loads, validation results.
- **Update modal**: in-app update notification with platform-aware action (`brew upgrade`, Flathub link, or self-update via `axoupdater`).
- **Keyboard Shortcuts overlay** (`?`): read-only reference, organized by File / Window & Layout / Navigation / Shading & Inspection / Show / Lighting & Post-Processing. Source of truth for the shortcuts page on this wiki.
- **About modal**: version + project info, draggable.

### New keyboard shortcuts

| Key | Action |
| --- | --- |
| `Ctrl/⌘+,` | Open Preferences modal |
| `F10` | Toggle menu bar |
| `F11` | Toggle borderless fullscreen |
| `` ` `` | Toggle console panel |
| `?` | Open Keyboard Shortcuts overlay |
| `Shift+L` | Lock lights |
| `Shift+V` | Validation overlay |
| `Shift+T` | Cycle tone mapping |
| `Shift+D` | Toggle bloom |
| `Shift+O` | Toggle SSAO |
| `Shift+B` | Cycle bounds mode |
| `Shift+W` | Cycle wireframe weight |
| `Shift+A` | Toggle local axes |
| `E` / `Shift+E` | Exposure ± / reset |

### Distribution

Native channels per platform. cargo-dist 0.31.0 generates the CI; a custom `native-bundle` composite GitHub Action builds DMGs and AppImages in-graph (post-announce-jobs hook), avoiding the `release: published` event missing for `GITHUB_TOKEN`-created releases.

| Platform | GUI | CLI |
| --- | --- | --- |
| macOS (Apple Silicon + Intel) | Homebrew Cask `koljam/solarxy/solarxy`, DMG | Homebrew formula `koljam/solarxy/solarxy-cli`, shell installer, portable `.zip` |
| Linux (x86_64) | Flathub `dev.koljam.solarxy`, AppImage | Homebrew formula, shell installer, portable `.zip` |
| Windows | MSI (winget submission deferred to 0.5.1) | PowerShell installer, portable `.zip` |

`solarxy-cli --update` detects the install source (`solarxy_core::install_source::detect`) and either self-updates via `axoupdater` (shell / PowerShell installer) or prints the correct package-manager command (`brew upgrade …`, `flatpak update dev.koljam.solarxy`).

### Sidebar groups

Reorganized into six collapsible groups: **View** (mode / inspection / material / normals / UV / weight / background / bounds; UV Map sub-view when applicable), **Display** (grid / axes / local axes / lock lights / turntable + RPM slider), **Validation** (conditional; per-issue list with category color swatches), **Post-Processing** (bloom / SSAO / tone mapping / exposure slider), **Material** (roughness / metallic scales when no override is active), **Lighting** (IBL mode).

### Architecture

Workspace split into 6 crates: `solarxy` (GUI entrypoint), `solarxy-core`, `solarxy-formats`, `solarxy-renderer`, `solarxy-app`, `solarxy-cli`. The `solarxy-core::serialization` feature replaces the rc.10 `config` feature name (same gate, less ambiguous name).

### Release-candidate path

- **rc.7** — initial binary split + Flathub / Homebrew Cask / MSI / AppImage pipeline.
- **rc.8** — installer pipeline polish, native-bundle composite action, post-announce-jobs hook.
- **rc.10** — GUI Preferences dialog landed; Preferences TUI removed; `serialization` feature rename.
- **rc.11** — UI polish across menus / modals / toasts / console; CLI install-path polish.

---

## v0.4.2 — UI Revamp (April 13, 2026)

UI polish and refinements building on the Inspection Intelligence foundation.

### Changes

- UI revamp pass across egui panels and viewer chrome
- Visual consistency improvements across all egui windows and sidebar
- Continued refinement of the inspection workflow introduced in 0.4.0

---

## v0.4.1 — Stability & Test Coverage (April 9, 2026)

Post-0.4.0 stabilization release focused on robustness and codebase health.

### Highlights

- **Test suite expanded**: 54 → 111 tests (75 in crates, 10 integration, 26 in app)
- **Codebase**: 16,535 Rust lines + 1,525 WGSL lines across 4 workspace crates and 19 shaders
- Bug fixes and stability improvements following the 0.4.0 feature release

---

## v0.4.0 — Inspection Intelligence (April 8, 2026)

A major release that transforms Solarxy from a viewer with validation into a **visual debugger for 3D assets**. This milestone delivered 14 planned features plus 12 unplanned improvements.

### egui Integration

- Full egui integration with dark theme and semi-transparent panels
- Collapsible sidebar panel (Tab key) with inspection mode dropdown, turntable slider, IBL/SSAO/bloom toggles, tone mapping selector, and more
- All controls bidirectionally synced with keyboard shortcuts
- Model Stats floating window with vertex/triangle/polygon counts, bounding box, and validation summary
- HUD migrated from wgpu_text to egui

### Split Viewport

- Three layout modes: Single (F1), Vertical Split (F2), Horizontal Split (F3)
- Per-pane independent camera with orbit/pan/zoom
- Active pane detection by cursor position
- Camera link toggle (L key) — linked for 3D+3D, unlinked when UV Map is active

### Inspection Modes

- **Material ID**: Flat, unlit rendering with deterministic per-material colors
- **Texel Density**: Heat map visualization — blue (low) → green (target) → red (high)
- **Depth Buffer**: Linearized grayscale depth visualization
- **UV Map Mode**: 2D UV-space rendering with dark/checker/texture backgrounds
- **UV Overlap Detection**: Additive counting with percentage readback

### Validation Overlay

- Validation results rendered as visual overlays directly on the 3D model
- Non-manifold edges in red, degenerate triangles in yellow, missing UVs in pink
- Warning count in HUD, details in egui panel

### Workspace Extraction

- Single crate → 4-crate Cargo workspace:
  - **solarxy-core**: Pure data types + validation (1,913 lines)
  - **solarxy-formats**: OBJ, STL, PLY, glTF loaders (870 lines)
  - **solarxy-cli**: CLI parser, TUI apps, help content (1,808 lines)
  - **solarxy app**: Viewer + renderer (10,950 lines)

### Architecture Improvements

- State god struct decomposed into State + Renderer + ViewState + InputState
- `render()` reduced from 384 → 25 lines
- SidebarState → GuiSnapshot (snapshot-diff-writeback pattern)
- Magic byte offsets → named constants
- Self-update via axoupdater (`--update` flag)
- CI pipeline: fmt + clippy + test + 3-platform build
- Test suite: 29 → 54 tests

### Keyboard Shortcuts Added

| Key | Action |
|-----|--------|
| `1`–`5` | Inspection modes (Shaded, Material ID, UV Map, Texel Density, Depth) |
| `F1`/`F2`/`F3` | Layout modes (Single, Vertical Split, Horizontal Split) |
| `L` | Toggle camera link in split mode |
| `O` | Toggle UV overlap detection |
| `Tab` | Toggle egui sidebar |

---

## v0.3.1-alpha — Bug Fixes & Polish (April 5, 2026)

Pre-release patch addressing issues discovered after the 0.3.0 launch.

- Bug fixes and stability improvements
- Polish pass on viewer and TUI modes

---

## v0.3.0 — Full Feature Baseline (April 2, 2026)

The foundational release that established Solarxy as a complete 3D model viewer **and** validator. Introduced the four-mode architecture.

### Four Operation Modes

- **View Mode**: Real-time 3D viewer with full PBR rendering
- **Analyze Mode**: Interactive TUI with structured reports
- **Preferences Mode**: TUI-based settings editor
- **Docs Mode**: Built-in offline documentation viewer

### PBR Rendering

- Cook-Torrance BRDF with metallic-roughness workflow
- Normal mapping and real-time shadow mapping
- Image-Based Lighting (IBL) — drop custom .hdr/.exr files onto the viewer
- Screen-Space Ambient Occlusion (SSAO)
- HDR Bloom with selectable tone mapping (None, Linear, Reinhard, ACES Filmic)
- Alpha blending, 3-light system, 4x MSAA
- Shadow-catching floor, infinite grid, axis gizmo, bounding box overlays

### Visualization & Interaction

- View modes: Shaded, Shaded+Wireframe, Wireframe, Ghosted
- Normals display: Face, Vertex, Face+Vertex
- UV overlay: Gradient and Checker modes
- Background cycling, wireframe weight, exposure control
- Camera presets: Top, Front, Left, Right
- Perspective and Orthographic projection
- Turntable auto-rotation, screenshot capture
- Drag-and-drop model and HDRI loading
- Keyboard shortcut hint overlay

### Analyze Mode

- Four-tab TUI: Overview, Meshes, Materials, Validation
- Per-mesh and per-material breakdowns
- Validation checks: non-manifold edges, degenerate triangles, missing UVs/normals, invalid materials
- Export to text or JSON (pipeable to jq)

### Preferences

- Persistent TOML config at `~/.config/solarxy/config.toml`
- Three editing methods: Preferences TUI, in-viewer shortcuts (Shift+S), direct file editing
- Graceful handling of unknown fields, corrupt files, invalid values
- Recent files history (up to 20 entries)

### CLI

| Flag | Description |
|------|-------------|
| `-m, --model <PATH>` | Path to model file |
| `-M, --mode <MODE>` | view, analyze, preferences, docs |
| `-f, --format <FORMAT>` | text or json (analyze mode) |
| `-o, --output <PATH>` | Write report to file |
| `--about` | Version and project info |

---

## v0.2.1 — Hotfix (April 1, 2026)

Same-day patch release following v0.2.0.

- Bug fixes for issues discovered immediately after the 0.2.0 release

---

## v0.2.0 — Multi-Format Support & PBR (April 1, 2026)

The release that unlocked Solarxy's full potential. Added three new file formats and full PBR rendering.

### New File Formats

- **glTF 2.0 / GLB**: Full PBR metallic-roughness workflow — base color, normal maps, metallic-roughness textures, occlusion maps, emissive, alpha modes, scene hierarchy, embedded textures
- **STL**: Binary and ASCII support — geometry only, rendered with default clay material
- **PLY**: Flexible vertex attributes, optional normals/UVs, companion texture auto-detection

### Other

- PBR material pipeline fully enabled with glTF support
- Cross-platform pre-built binaries via cargo-dist (Windows, macOS ARM + x86_64, Linux)

### Format Summary

| Format | Extensions | Meshes | Materials | Textures | UVs | Normals |
|--------|-----------|--------|-----------|----------|-----|---------|
| OBJ | `.obj` | Multi | Yes (MTL) | Yes | Yes | Yes |
| STL | `.stl` | Single | No | No | No | Face only |
| PLY | `.ply` | Single | No | Auto-detected | Optional | Optional |
| glTF 2.0 | `.gltf`, `.glb` | Multi | Full PBR | Embedded/external | Yes | Yes |

---

## v0.1.0 — Initial Release (March 30, 2026)

The first public release of Solarxy.

- OBJ (Wavefront) file format support with meshes, materials (.mtl), textures, and UVs
- Real-time 3D rendering with wgpu (Vulkan, Metal, DirectX 12)
- Camera controls: orbit, pan, zoom
- Cross-platform: Windows, macOS, Linux
- MIT licensed, open source
