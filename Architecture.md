← [Home](Home)

# Architecture

A contributor on-ramp. Closes the page knowing where each piece of Solarxy
lives in the seven-crate workspace, how the render pipeline composes, and
which file to open when adding a feature in a given area.

For the deepest patterns - GPU uniform alignment discipline, MSAA boundary
nuances, the IBL update chokepoint, dock layout serde compatibility
caveats - see the in-repo
[`CLAUDE.md`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/CLAUDE.md).
This page is the structural orientation; that file is the deeper code-side
reference, maintained alongside the code.

- [The seven crates](#the-seven-crates)
- [Dependency DAG](#dependency-dag)
- [The render pipeline](#the-render-pipeline)
- [State flow](#state-flow)
- [Dock layout persistence](#dock-layout-persistence)
- [The validation library boundary](#the-validation-library-boundary)
- [Where to look for X](#where-to-look-for-x)

---

## The seven crates

Solarxy is a workspace of seven crates. The GPU-free crates (`solarxy-core`,
`solarxy-formats`) sit at the bottom; the GPU-bound and UI-bound crates
layer on top. This boundary lets the CLI link the analyzer without pulling
wgpu, winit, or egui.

| Crate | What it owns |
| --- | --- |
| [`solarxy`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/src/main.rs) (root) | Thin GUI entrypoint binary. Parses `GuiArgs`, sets up tracing, loads preferences, calls `solarxy_app::run_viewer`. |
| [`solarxy-core`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-core) | Pure CPU types: geometry primitives, validation logic, preferences I/O, view-config enums, JSON / report shapes, review sidecar. No GPU. |
| [`solarxy-formats`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-formats) | Format loaders (OBJ, STL, PLY, glTF / GLB) returning `RawModelData`. Integration tests live alongside under `tests/loaders.rs`. |
| [`solarxy-renderer`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-renderer) | All wgpu state - pipelines, bind groups, shaders, IBL, SSAO, bloom, shadow, composite, camera, per-frame draw orchestration. |
| [`solarxy-app`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-app) | winit + egui application shell. Owns `State`, input routing, sidebar, menu bar, dock, console. |
| [`solarxy-cli`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-cli) | clap-driven CLI + ratatui Analyze TUI + the analyzer + the optional self-updater. |
| [`solarxy-validate`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-validate) | Batch validation orchestration + CI pipeline adapters (GitHub Actions, generic-JSON). Library API consumed by `solarxy-cli` and by external vendors. |

The version is single-sourced in `[workspace.package]` and inherited by
every crate via `version.workspace = true`.

---

## Dependency DAG

The seven crates form an acyclic dependency graph. No crate depends
upward; `solarxy-core` and `solarxy-formats` are pure data / algo
utilities.

```
solarxy (root)
  └─► solarxy-app
        ├─► solarxy-renderer
        │     ├─► solarxy-core
        │     └─► solarxy-formats ──► solarxy-core
        └─► solarxy-core

solarxy-cli ──► solarxy-core
            └─► solarxy-validate ──► solarxy-core
                                  └─► solarxy-formats
```

*Phase 3: Mermaid Diagram 11 replaces this ASCII version.*

The acyclic shape is what lets `solarxy-cli` ship without wgpu, winit, or
egui dependencies. The CLI's `analyzer` feature gate pulls in
`solarxy-formats` and `solarxy-validate` only when analyze mode is needed.

---

## The render pipeline

Per pane, per frame, ten ordered stages. The top-level orchestration lives
in
[`crates/solarxy-renderer/src/frame.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/frame.rs);
the per-pane app-side call sequencing lives in
[`crates/solarxy-app/src/state/render.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-app/src/state/render.rs).

1. **Shadow pass** - depth from the key light
   ([`shaders/shadow.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/shadow.wgsl)).
2. **GBuffer pass** - position + normal buffers
   ([`shaders/gbuffer.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/gbuffer.wgsl)),
   only when SSAO is on.
3. **Background** - gradient or HDRI sky
   ([`shaders/background.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/background.wgsl)
   /
   [`skybox.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/skybox.wgsl)).
4. **Main pass** - PBR with inspection-mode switch
   ([`shaders/shader.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/shader.wgsl)).
5. **Wireframe overlays** - inside the MSAA main pass
   ([`shaders/edge_wire.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/edge_wire.wgsl),
   [`ghosted.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/ghosted.wgsl)).
6. **Visualization overlays** - grid, normals, axes, bounds, validation
   highlights
   ([`grid.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/grid.wgsl),
   [`normals.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/normals.wgsl),
   [`gizmo.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/gizmo.wgsl),
   [`validation.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/validation.wgsl)).
7. **SSAO post-process** - reads the resolved HDR target
   ([`ssao.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/ssao.wgsl),
   [`ssao_blur.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/ssao_blur.wgsl)).
8. **Bloom post-process** - reads the resolved HDR target
   ([`bloom.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/bloom.wgsl)).
9. **Composite** - tone mapping + viewport scissor
   ([`composite.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/composite.wgsl)).
10. **egui overlay** - menu bar, panels, status bar, **and review
    markers** (drawn as egui shapes, after composite, so they are never
    z-fought by post-processing).

UV-Map panes follow a parallel path through
[`uv_map.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/uv_map.wgsl),
[`uv_debug.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/uv_debug.wgsl),
and
[`uv_overlap.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/uv_overlap.wgsl);
they skip SSAO and Bloom and do not participate in the review-marker
overlay.

*Phase 3: Mermaid Diagram 1 renders this as a flowchart with the MSAA
boundary marked.*

---

## State flow

The central app struct is `State`, defined in
[`crates/solarxy-app/src/state/mod.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-app/src/state/mod.rs).
It owns:

- The viewport panes (`compute_panes`, the layout math for F1-F5).
- The camera rig (one per pane, all sharing the same orbit interface).
- The loaded model's GPU scene (`ModelScene` in
  [`scene.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/scene.rs)).
- The input handler (keyboard, mouse, dialogs, menu actions; lives under
  [`state/input/`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-app/src/state/input)).
- The Review System state - the in-memory mirror of the current
  `.solarxy-review.json`
  ([`state/review.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-app/src/state/review.rs)).
- The display, rendering, and lighting view config.

Sidebar `<->` state synchronization goes through `GuiSnapshot` in
[`crates/solarxy-app/src/gui/snapshot.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-app/src/gui/snapshot.rs).
Adding a sidebar control means adding a field to `GuiSnapshot` and wiring
both `from_state` (read) and the matching `write_back_*` (write).

---

## Dock layout persistence

The viewport and all six panels (Sidebar, Review Panel, Console, Material
Inspector, Properties, Outliner) live as tabs in a single
`egui_dock::DockState<SolarxyTab>` owned by `EguiRenderer` in
[`crates/solarxy-app/src/gui/renderer.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-app/src/gui/renderer.rs).
The tab variants are defined in
[`crates/solarxy-app/src/gui/dock.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-app/src/gui/dock.rs).

Two persisted JSON blobs in `Preferences::dock`:

| Field | Written by | Read by |
| --- | --- | --- |
| `last_layout_json` | Auto, on app quit | Startup - restores the window exactly as you left it |
| `saved_layout_json` | Manual, `Layout → Save Layout` | `Layout → Restore Saved Layout` |

`Layout → Reset Layout to Default` rebuilds from `default_dock_state` in
`gui/dock.rs` without touching either persisted blob - a safe escape hatch
when a layout gets wedged.

*Phase 3: Mermaid Diagram 6 renders the state transitions.*

---

## The validation library boundary

[`solarxy-validate`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-validate)
is the validation orchestration library. It is consumable as a Rust
library by external vendors who need structured validation results
without a subprocess - DAM systems, training pipelines, asset farms.

Its public wire format is `ValidationRunReport`. The format is versioned
via a `schema_version: u32` field and is intended to remain semver-stable
across patch releases. Vendors should pin to a major version of the
crate, or consume the JSON over the CLI boundary (which is also stable).

The crate ships with two pipeline adapters
([`adapters.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-validate/src/adapters.rs)):

- `generic` - JSON / Text / TAP / JUnit XML for any CI system.
- `github-actions` - workflow commands + SARIF for GitHub-native
  annotation.

Adding a new adapter means a `PipelineAdapter` impl and a matching
`AdapterName` variant; see [Where to look for X](#where-to-look-for-x).

---

## Where to look for X

A starting-point map. Each row names the directory and one or two key
files; line numbers are deliberately omitted to keep this page
maintainable across refactors.

| I want to... | Start in |
| --- | --- |
| Add a sidebar control | [`crates/solarxy-app/src/gui/sidebar.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-app/src/gui/sidebar.rs) + [`gui/snapshot.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-app/src/gui/snapshot.rs) |
| Add a validation check | [`crates/solarxy-core/src/validation/`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-core/src/validation) (one file per check) + [`validation/mod.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-core/src/validation/mod.rs) for dispatch |
| Add an inspection / shading mode | [`crates/solarxy-core/src/preferences.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-core/src/preferences.rs) (the enum) + [`shader.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/shader.wgsl) (the shader switch) |
| Add a CLI flag | [`crates/solarxy-cli/src/parser.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-cli/src/parser.rs) |
| Add a dock tab | [`crates/solarxy-app/src/gui/dock.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-app/src/gui/dock.rs) - mind the `egui_dock` serde compatibility for users' persisted `last_layout_json` |
| Add a CI pipeline adapter | [`crates/solarxy-validate/src/adapters.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-validate/src/adapters.rs) |
| Add a file-format loader | [`crates/solarxy-formats/src/`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-formats/src) (one file per format); integration tests in [`tests/loaders.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-formats/tests/loaders.rs) |
| Add a menu entry | [`crates/solarxy-app/src/gui/menu.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-app/src/gui/menu.rs) + [`gui/actions.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-app/src/gui/actions.rs) (the action enum) |
| Change a render pipeline stage | [`crates/solarxy-renderer/src/frame.rs`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/frame.rs) (the call sequencing) + the relevant shader in [`shaders/`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-renderer/src/shaders) |

---

**See also:** [Contributing](Contributing) · [Release Notes](Release-Notes) · [Configuration](Configuration) · [Validation Reference](Validation-Reference)
