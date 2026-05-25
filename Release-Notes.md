← [Home](Home)

All releases are available on the [GitHub Releases](https://github.com/marko-koljancic/solarxy/releases) page. Pre-built artifacts cover Windows (x86_64), macOS (Apple Silicon + Intel), and Linux (x86_64). Native install channels - Flathub, Homebrew Cask, winget, MSI, AppImage, shell / PowerShell installers - are listed in [Installation](Installation).

To get notified of new releases, click **Watch → Custom → Releases** on the [repository](https://github.com/marko-koljancic/solarxy).

This page is the **single source of truth for Solarxy's changelog**. There is no in-repo `CHANGELOG.md` - release-note authoring lives here.

---

## v0.6.0 - Review system, dockable panels, validation CI (May 22, 2026)

The headline release of 2026 H1. Solarxy gains a full **review and annotation system** for asset feedback, a **dockable panel workspace** with persistent layouts, a **Material Inspector** for texture and PBR introspection, **CLI batch validation with CI/CD adapters** for pipeline integration, and a reshaped interface. Two new inspection modes (**Overdraw**, **AO Preview**) and the **Ayu Mirage** theme round out the user-facing changes.

### Breaking changes

None that block an upgrade - `config.toml` files from v0.5.x load unchanged, with every new section (`[review]`, `[dock]`, `[view]`) defaulting via `#[serde(default)]`. Two changes are worth noting:

- The `Shift+S` shortcut (save preferences) was **retired**. View settings now persist via **Edit → Save View Settings as Default**; `Cmd/Ctrl+S` is now the review-sidecar save. Plain `S` is now a Shaded-mode reset for the active pane.
- The floating FPS HUD was removed - frame time and fps moved to the new bottom status bar (toggle it from **Window → Status Bar**).

### Review system

A complete annotation surface for in-context model feedback:

- **Enter review mode** with `Shift+R`. Click any face on the model to drop a marker. Categories: **Info** (blue `i`), **Warning** (amber `!`), **Question** (purple `?`), **Change** (green `✎`).
- **Marker hit-test** - click within ~20 px of an existing marker selects it (cyan ring) and scrolls the panel to its row. Resolved markers stay hit-testable (rendered dimmed, not hidden).
- **Re-anchor sub-mode** - when a marker goes stale (model changed under it), the panel offers **Re-place here**: click anywhere on the new geometry to re-bind the anchor. `Esc` cancels.
- **Inline editor** with Reply / Delete / Re-place buttons. Cascade-delete shows a confirmation modal when the target has replies.
- **Side panel** (docked or floating) with category filter chips, text search, and three collapsible sections: **Open**, **Needs re-anchor**, **Resolved**.
- **Sidecar persistence** to `.solarxy-review.json`. Stored next to the model by default; override via `[review].sidecar_dir` in `solarxy.toml`. SHA-256 hash of the model is recorded so stale anchors are detected automatically on reload.
- **Author attribution** is opt-in: set `[review].author = "Your Name"` in `~/.config/solarxy/config.toml`. Solarxy deliberately does *not* auto-derive from `git config` or OS username.
- **Save** the sidecar with `Cmd/Ctrl+S` while in review mode. `Cmd/Ctrl+Enter` saves the open annotation popup.
- **Markers stay readable on top of any post-processing** - they no longer z-fight with bloom, SSAO, or tone mapping.

### Dockable panels and the interface reshape

The viewport and every panel are now `egui_dock` tabs that can be repositioned, split, floated, or stacked - and the rest of the interface was reshaped around them:

- **Seven tabs:** Viewport (non-floatable, transparent so the wgpu surface shows through), Sidebar, Outliner, Properties, Review Panel, Console, Material Inspector. The live layout auto-saves to `[dock].last_layout_json` on quit and restores on next launch; **Layout → Save Layout / Restore Saved Layout / Reset Layout to Default** manage manual snapshots.
- **Eight-entry menu bar:** File / Edit / Render / Review / View / Layout / Window / Help - up from five. Render, Review, and Layout are new top-level menus.
- **Three-group sidebar** (Display / Post-Processing / Material) - scene-global settings only. Per-pane view controls moved onto floating 3ds Max-style **pane toolbars** drawn directly on each viewport.
- **New Outliner and Properties panels.** Properties (Model / HDRI / Validation sections) replaces the old Model Stats window; the Outliner lists meshes and materials with per-row visibility toggles.
- **Bottom status bar** - filename, validation counts, review badge, active pane, frame time / fps, GPU backend. It replaces the floating FPS HUD.
- **Two new viewport layouts:** Quad (`F4`) and Three-Left-Big (`F5`), joining Single / Split Vertical / Split Horizontal.
- **Screenshot capture** (`C`) now opens a review modal with a preview - nothing is written until you choose a path.

### Material Inspector

A view-only floating window for texture and PBR introspection (**Window → Material Inspector** - no global keyboard shortcut by design; `M`/`Shift+M` are reserved for the material-override cycle).

- Per-material rows in collapsing headers. Each shows base-color swatch + `Base color factor: #RRGGBB × Albedo` (or just `Base color` when no albedo texture is bound).
- Scalar PBR grid: Metallic, Roughness, Alpha mode (Opaque / Mask cutoff=X.XX / Blend), Emissive factor (only when non-zero).
- Per-texture rows for the five glTF roles: **Albedo**, **Normal**, **Metallic / Roughness**, **Occlusion**, **Emissive**. 128×128 thumbnails, decoded once per role and cached; cache flushed on model swap.
- **Open externally** opens the source texture in your OS image viewer. Disabled with hover-text for embedded glTF textures (no on-disk file to open).
- Selecting a material does **not** mutate the inspection mode - keeps the inspector orthogonal to viewing.

### New inspection modes

| Key | Mode | Purpose |
| --- | --- | --- |
| `6` | **Overdraw** | Visualize per-pixel draw count - find geometry layered on top of itself |
| `7` | **AO Preview** | Composite samples the SSAO buffer directly, bypassing scene tone mapping - shows raw cavity occlusion |

The full set is now `1`-`7` (the previous `5` modes plus these two; `3` still toggles between 3D and UV Map pane modes).

### Configurable validation + CI/CD

The CLI gains a batch-validation orchestrator and pluggable pipeline adapters for asset gates:

- **`--paths <GLOB>...`** - repeatable glob patterns (e.g. `'assets/**/*.glb'`). Presence of `--paths` switches dispatch from single-file analyze to the validate orchestrator.
- **`--config <PATH>`** - load a specific `solarxy.toml`. When omitted, discovery walks upward from the model's directory until it finds one, hits a `.git/` root, or runs out of parents (capped at 20 levels). The `$SOLARXY_CONFIG` env var takes precedence over discovery.
- **`--adapter {generic, github-actions}`** - selects the output format and exit-code shape.
- **`--adapter-format {json, text, tap, junit-xml, gha-commands, sarif}`** - adapter-specific output. Defaults to each adapter's preferred format (generic→`json`, github-actions→`gha-commands`). `junit-xml` feeds GitLab CI and Jenkins; `gha-commands` and `sarif` are GitHub-Actions-only.
- **`--fail-on {error, warning, never}`** - exit-code policy. `error` (default) fails only on validation errors; `warning` fails on either; `never` always exits 0 (useful for advisory CI jobs).
- The `-o` flag accepts `-` as a stdout synonym.

`solarxy.toml` now drives per-project validation policy. The schema (`schemas/solarxy-config.v1.json`) is published for IDE autocomplete - add `#:schema https://raw.githubusercontent.com/marko-koljancic/solarxy/main/schemas/solarxy-config.v1.json` as the first non-blank line of your config. Top-level sections:

- `[budgets]` - per-category triangle budgets (`hero`, `prop`, `environment`, `default`).
- `[validation]` - toggles for each check (`degenerate_triangles`, `flipped_normals`, `non_manifold_edges`, `triangle_budget`, `material_refs`, `uv_presence`, `index_buffer`, `normal_mismatch`, `allow_open_mesh`).
- `[thresholds]` - `triangle_budget_tolerance_percent`, `flipped_normal_dot`.
- `[filenames.rules]` - regex rules that map filename patterns to budget categories (first match wins).
- `[review]` - project-level review settings (`sidecar_dir` override).

Strict parsing: every section uses `#[serde(deny_unknown_fields)]`. Unknown-field errors include a Jaro-Winkler "did you mean?" suggestion. `format_version` mismatches log a warning rather than failing.

### New keyboard shortcuts

| Key | Action |
| --- | --- |
| `Shift+R` | Toggle review mode |
| `6` / `7` | Inspection: Overdraw / AO Preview |
| `F4` / `F5` | Quad / Three-Left-Big viewport layout |
| `Ctrl/⌘+1` | Toggle the Viewport panel |
| `Shift+H` / `Alt+H` / `/` | Hide / show-all / isolate the mesh under the cursor |
| `Cmd/⌘+S` | Save review sidecar (while review mode is active) |
| `Cmd/⌘+Enter` | Save the open review-annotation popup |

`Shift+S` (save preferences) was **removed** - use **Edit → Save View Settings as Default**.

### Ayu Mirage theme

Solarxy ships with a flat Ayu Mirage-inspired theme:

- **Two presets** - Ayu Mirage Dark (default) and Ayu Mirage Light. Hot-swappable from the Preferences modal's new **Appearance** tab with no restart.
- **Dark palette** - BG `#1F2430`, FG `#CCCAC2`, amber accent `#FFC44C`, zero corner radii. The amber accent doubles as the review-mode stripe.
- **Selectable viewport background** - `B` cycles White → Gradient → Dark → Ayu Mirage → Black → HDRI Sky, plus any custom backgrounds defined in the Preferences modal's new **View** tab.
- **Bundled Lilex font** for both proportional and monospace text.

### Distribution

- **winget** - the GUI manifest landed in 0.6.0. Install with `winget install Koljam.Solarxy`. Manifests live at `packaging/winget/manifests/k/Koljam/Solarxy/<version>/` with `{{PRODUCT_CODE}}` and `{{INSTALLER_SHA256}}` placeholders filled by `.github/workflows/winget-release.yml` on each stable tag - the workflow extracts the per-build ProductCode from the signed MSI and submits to `microsoft/winget-pkgs`. CLI winget manifest still deferred (Rust-CLI convention).
- **Linux aarch64 AppImage** - still deferred (to 0.7.0+), pending a stable upstream `appimagetool` arm64 binary.

### Architecture (for integrators)

- **New `solarxy-validate` crate** - the validation orchestrator and pipeline adapters live in their own library crate now, so external vendors can produce structured validation results without spawning the CLI as a subprocess. See [Contributing](Contributing) for the crate's layout.
- **`egui_dock` 0.18** is the dock backend (with `serde` enabled for layout persistence). Custom tab variants live in `solarxy-app::gui::dock`.

---

## v0.5.0 - Two binaries, native installers, GUI Preferences (April 27, 2026)

The largest release since v0.4.0. Solarxy now ships as two separate binaries with native install channels per platform; the preferences TUI was retired in favour of an in-app dialog; and a complete UI surface (menu bar, console, FPS HUD, toasts, update modal, keyboard-shortcuts overlay) landed alongside.

### Breaking changes

- **Two binaries.** The single `solarxy` command split into:
  - `solarxy` - GUI viewer (`winit` + `egui` + `wgpu`).
  - `solarxy-cli` - terminal companion: `analyze`, `view` (execs the GUI binary), and `--update`.
  Each is distributed independently; see [Installation](Installation).
- **`--mode preferences` and `--mode docs` removed.** Preferences now live in the GUI **Edit → Preferences…** dialog (`Ctrl/⌘+,`); documentation lives in this wiki. `solarxy-cli --mode <preferences|docs>` is no longer accepted.
- **`Esc` no longer quits the app.** Open modals dismiss with `Esc`; close the window or use **File → Quit** to exit.
- **Workspace refactor.** `solarxy-renderer` and `solarxy-app` were extracted from the previous monolith; the workspace is now 6 crates. Source-tree only - no end-user impact.

### GUI Preferences dialog

- New tabbed modal at **Edit → Preferences…** (`Ctrl/⌘+,`):
  - **Startup** - window size, MSAA sample count, config file path display, **Open config file** button.
  - **Interface** - default visibility of Sidebar / FPS HUD / Console docked; Recent files capacity; auto-open Model Stats on model load.
  - **Updater** - check-for-updates on launch + release channel (Stable / Prerelease).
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

- **rc.7** - initial binary split + Flathub / Homebrew Cask / MSI / AppImage pipeline.
- **rc.8** - installer pipeline polish, native-bundle composite action, post-announce-jobs hook.
- **rc.10** - GUI Preferences dialog landed; Preferences TUI removed; `serialization` feature rename.
- **rc.11** - UI polish across menus / modals / toasts / console; CLI install-path polish.

---

## v0.4.2 - UI Revamp (April 13, 2026)

UI polish and refinements building on the Inspection Intelligence foundation.

### Changes

- UI revamp pass across egui panels and viewer chrome
- Visual consistency improvements across all egui windows and sidebar
- Continued refinement of the inspection workflow introduced in 0.4.0

---

## v0.4.1 - Stability & Test Coverage (April 9, 2026)

Post-0.4.0 stabilization release focused on robustness and codebase health.

### Highlights

- **Test suite expanded**: 54 → 111 tests (75 in crates, 10 integration, 26 in app)
- **Codebase**: 16,535 Rust lines + 1,525 WGSL lines across 4 workspace crates and 19 shaders
- Bug fixes and stability improvements following the 0.4.0 feature release

---

## v0.4.0 - Inspection Intelligence (April 8, 2026)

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
- Camera link toggle (L key) - linked for 3D+3D, unlinked when UV Map is active

### Inspection Modes

- **Material ID**: Flat, unlit rendering with deterministic per-material colors
- **Texel Density**: Heat map visualization - blue (low) → green (target) → red (high)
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
| `1`-`5` | Inspection modes (Shaded, Material ID, UV Map, Texel Density, Depth) |
| `F1`/`F2`/`F3` | Layout modes (Single, Vertical Split, Horizontal Split) |
| `L` | Toggle camera link in split mode |
| `O` | Toggle UV overlap detection |
| `Tab` | Toggle egui sidebar |

---

## v0.3.1-alpha - Bug Fixes & Polish (April 5, 2026)

Pre-release patch addressing issues discovered after the 0.3.0 launch.

- Bug fixes and stability improvements
- Polish pass on viewer and TUI modes

---

## v0.3.0 - Full Feature Baseline (April 2, 2026)

The foundational release that established Solarxy as a complete 3D model viewer **and** validator. Introduced the four-mode architecture.

### Four Operation Modes

- **View Mode**: Real-time 3D viewer with full PBR rendering
- **Analyze Mode**: Interactive TUI with structured reports
- **Preferences Mode**: TUI-based settings editor
- **Docs Mode**: Built-in offline documentation viewer

### PBR Rendering

- Cook-Torrance BRDF with metallic-roughness workflow
- Normal mapping and real-time shadow mapping
- Image-Based Lighting (IBL) - drop custom .hdr/.exr files onto the viewer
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

## v0.2.1 - Hotfix (April 1, 2026)

Same-day patch release following v0.2.0.

- Bug fixes for issues discovered immediately after the 0.2.0 release

---

## v0.2.0 - Multi-Format Support & PBR (April 1, 2026)

The release that unlocked Solarxy's full potential. Added three new file formats and full PBR rendering.

### New File Formats

- **glTF 2.0 / GLB**: Full PBR metallic-roughness workflow - base color, normal maps, metallic-roughness textures, occlusion maps, emissive, alpha modes, scene hierarchy, embedded textures
- **STL**: Binary and ASCII support - geometry only, rendered with default clay material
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

## v0.1.0 - Initial Release (March 30, 2026)

The first public release of Solarxy.

- OBJ (Wavefront) file format support with meshes, materials (.mtl), textures, and UVs
- Real-time 3D rendering with wgpu (Vulkan, Metal, DirectX 12)
- Camera controls: orbit, pan, zoom
- Cross-platform: Windows, macOS, Linux
- MIT licensed, open source

---

**See also:** [Installation](Installation) · [User Guide](User-Guide) · [Contributing](Contributing) · [Architecture](Architecture)
