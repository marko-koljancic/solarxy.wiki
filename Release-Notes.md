← [Home](Home)

# Release Notes

Per-release changelogs, binaries, and source archives are published on the [GitHub Releases page](https://github.com/marko-koljancic/solarxy/releases).

To get notified of new releases, click **Watch → Custom → Releases** on the [repository](https://github.com/marko-koljancic/solarxy).

---

**See also:** [Installation](Installation) · [Contributing](Contributing)

# Release Notes

← [Home](Home)

All releases are available on the [GitHub Releases](https://github.com/marko-koljancic/solarxy/releases) page with pre-built binaries for Windows (x86_64), macOS (ARM and x86_64), and Linux (x86_64).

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
