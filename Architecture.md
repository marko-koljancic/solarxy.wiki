← [Home](Home)

# Architecture

A contributor on-ramp. Closes the page knowing where each piece of Solarxy
lives in the workspace, how the desktop and web shells share one Rust core,
how the render pipeline composes, and which file to open when adding a
feature in a given area.

For the deepest patterns - GPU uniform alignment discipline, MSAA boundary
nuances, the IBL update chokepoint, dock layout serde compatibility caveats,
the web-shell mirror-and-command boundary - see the in-repo
[`CLAUDE.md`](https://github.com/marko-koljancic/solarxy/blob/main/CLAUDE.md).
This page is the structural orientation; that file is the deeper code-side
reference, maintained alongside the code.

- [The crates](#the-crates)
- [One core, two shells](#one-core-two-shells)
- [Dependency DAG](#dependency-dag)
- [The render pipeline](#the-render-pipeline)
- [State flow](#state-flow)
- [Dock layout persistence](#dock-layout-persistence)
- [The validation library boundary](#the-validation-library-boundary)
- [Where to look for X](#where-to-look-for-x)

## The crates

Solarxy is a workspace of **13 members**: the root GUI binary plus 12 crates
spanning the desktop GUI, the CLI, and the web shell. The GPU-free crates
(`solarxy-core`, `solarxy-formats`, `solarxy-kernel`, `solarxy-imaging`,
`solarxy-graph`, `solarxy-scenefile`) sit at the bottom; the GPU-bound and
UI-bound crates layer on top. This boundary lets the CLI link the analyzer
without pulling wgpu, winit, or egui, and lets the headless engine cook
geometry without a GPU.

Four crates and the `web/` frontend were added in v0.7.0 for the browser
shell; they are marked *new in v0.7.0* below.

| Crate | What it owns |
| --- | --- |
| [`solarxy`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/src/main.rs) (root) | Thin GUI entrypoint binary. Parses `GuiArgs`, sets up tracing, loads preferences, calls `solarxy_app::run_viewer`. |
| [`solarxy-core`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-core) | Pure CPU types: geometry primitives, validation logic, preferences I/O, view-config enums, JSON / report shapes, review, and the GPU-free `SceneDelta` engine/renderer contract (`core::scene`). No GPU. |
| [`solarxy-formats`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-formats) | Format loaders (OBJ, STL, PLY, glTF / GLB) returning `RawModelData`. Byte-first API (wasm-clean); path wrappers behind `std-fs`. Integration tests live alongside under `tests/loaders.rs`. |
| `solarxy-kernel` *(new in v0.7.0)* | Pure-CPU parametric geometry: `GeometrySet`, the primitive generators, transform bake, merge, and the wrangle's per-element execution *(new in v0.8.1)*. The wrangle splits deliberately: the kernel binds lanes to slots and writes results back, while the language lives in `solarxy-graph`, because an expression can read another node's parameter and this crate has no concept of a node. wasm-clean, no wgpu/fs. |
| `solarxy-imaging` *(new in v0.7.0)* | Pure-CPU image operators for the texture context: adjust, composite, generate, filter and ORM packing over raw image data. Deterministic, single-threaded, wasm-clean. |
| `solarxy-graph` *(new in v0.7.0)* | The headless studio core: node-graph document, topology, cook engine, node registry (77 node types + typed-port coercion), undo, review, the expression language with its parameter dependency graph and the wrangle's statement layer, the scene clock *(all new in v0.8.1)*, and the `Engine` facade (Command in, EventBatch out). No wgpu, no winit. |
| `solarxy-scenefile` *(new in v0.7.0)* | The `.slxy` self-contained scene file: schema-owned scene / manifest types, the ZIP container with content-addressed asset blobs, SHA-256 integrity, and the schema-version migration gate. |
| [`solarxy-renderer`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-renderer) | All wgpu state - pipelines, bind groups, shaders, IBL, SSAO, bloom, shadow, composite, camera, the multi-object `SceneObjects` path, per-frame draw orchestration. winit/egui-decoupled; compiles to wasm32. |
| `solarxy-host` *(new in v0.8.2)* | The orchestration both GPU shells drive, so it exists once: the per-pane pass chain and composite, the per-pane uniform writes and camera lifecycle, the lighting chokepoint, and the gizmo drag solver. Depends on the renderer, never on the engine, so a crate beneath both shells cannot hand one an engine. The golden-capture harness lives here and renders through the shared path. |
| [`solarxy-app`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-app) | winit + egui application shell (desktop). Owns `State`, input routing, sidebar, menu bar, dock, console, and since v0.8.2 an `Engine` for opening `.slxy` scenes. |
| `solarxy-web` *(new in v0.7.0)* | The `wasm-bindgen` boundary + WebGPU host (cdylib). Hosts the canvas, drives the frame loop, and serializes Commands and Events between the Rust core (`solarxy-graph` + `solarxy-renderer`) and the React frontend. |
| [`solarxy-cli`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-cli) | clap-driven CLI + the ratatui analyze workspace + the analyzer + the optional self-updater. |
| [`solarxy-validate`](https://github.com/marko-koljancic/solarxy/tree/v0.6.0/crates/solarxy-validate) | Batch validation orchestration + CI pipeline adapters (GitHub Actions, generic-JSON). Library API consumed by `solarxy-cli` and by external vendors. |

The `web/` frontend (Vite + React 19 + `@xyflow/react` + zustand) is a
display mirror of the Rust-owned document; see [One core, two
shells](#one-core-two-shells).

The version is single-sourced in `[workspace.package]` and inherited by
every crate via `version.workspace = true`.

## One core, two shells

The desktop GUI (`solarxy-app`) and the browser app (`solarxy-web`) are two
shells over one Rust core. Two invariants hold the design together:

- **The engine and the renderer never depend on each other.** `solarxy-graph`
  (the node engine) and `solarxy-renderer` meet only at
  `solarxy-core::scene::SceneDelta`. On the web both compile into a single
  WASM instance, so cooked geometry is an in-memory handoff and **never
  crosses into JavaScript**; only commands, event batches, snapshots, and
  asset bytes do.
- **The frontend is a display mirror.** Rust owns all document state. The
  React frontend mirrors it via event batches and mutates only by dispatching
  commands. The palette, typed handles, and parameter panel are pure
  interpreters of the node registry, so a node added in Rust needs **zero**
  frontend changes.

Since v0.8.2 the desktop shell holds an engine too, and since v0.10.0 it edits
one: it has a node canvas, a parameter panel and the panels that go with them,
so it authors a `.slxy` scene rather than only reading it. See
[Opening Scenes On The Desktop](Opening-Scenes-On-The-Desktop). What the two
shells share below the engine lives in `solarxy-host`, and how a node and its
parameters are PRESENTED lives once in `solarxy-studio`, which both shells
read so neither decides it twice.

The web shell builds by compiling `solarxy-web` to `wasm32-unknown-unknown`,
running `wasm-bindgen` and `wasm-opt`, then bundling the `web/` frontend with
Vite. WebGPU and OPFS need a served secure context (localhost qualifies). The
desktop renderer refactors that made this possible (winit decoupling,
byte-fed loading, the multi-object `SceneObjects` path, an 8-light array)
landed desktop-first and are regression-free.

## Dependency DAG

The crates form an acyclic dependency graph. No crate depends upward;
`solarxy-core`, `solarxy-formats`, and `solarxy-kernel` are pure data / algo
utilities. Note the deliberate non-edge between `solarxy-graph` and
`solarxy-renderer`: the engine and the renderer meet only through
`solarxy-core::scene`. Both GPU shells depend on both, and since v0.8.2 the
orchestration they share lives in `solarxy-host`, which sits beneath them and
deliberately does **not** depend on the engine.

```mermaid
flowchart BT
    classDef base fill:#1F2430,stroke:#5C6773,color:#CCCAC2
    classDef mid fill:#1F2430,stroke:#78A0EE,color:#78A0EE
    classDef top fill:#1F2430,stroke:#FFC44C,color:#FFC44C

    core[solarxy-core<br/>CPU types, validation, SceneDelta]:::base
    formats[solarxy-formats<br/>OBJ STL PLY glTF loaders]:::base
    kernel[solarxy-kernel<br/>parametric geometry]:::base
    scenefile[solarxy-scenefile<br/>.slxy format]:::base
    graph[solarxy-graph<br/>node engine, cook, registry]:::mid
    renderer[solarxy-renderer<br/>wgpu pipelines, shaders]:::mid
    host[solarxy-host<br/>shared pass chain, panes, gizmo]:::mid
    validate[solarxy-validate<br/>batch + CI adapters]:::mid
    app[solarxy-app<br/>winit + egui shell]:::mid
    web[solarxy-web<br/>wasm-bindgen + WebGPU host]:::top
    cli[solarxy-cli<br/>clap + workspace + updater]:::top
    root[solarxy root<br/>GUI entrypoint]:::top

    formats --> core
    kernel --> core
    graph --> core
    graph --> kernel
    graph --> scenefile
    renderer --> core
    renderer --> formats
    validate --> core
    validate --> formats
    host --> core
    host --> kernel
    host --> renderer
    app --> core
    app --> formats
    app --> graph
    app --> renderer
    app --> host
    web --> core
    web --> formats
    web --> graph
    web --> renderer
    web --> host
    cli --> core
    cli --> formats
    cli --> validate
    root --> core
    root --> app
```

*Foundation crates at the bottom, GPU- and UI-bound layers on top. The CPU-only crates carry no GPU dependencies so the CLI can link them, and the engine can cook geometry, without pulling wgpu, winit, or egui. The two GPU shells are the only crates that depend on both the engine and the renderer; `solarxy-host`, which sits beneath both and holds what they share, depends on the renderer alone.*

The acyclic shape is what lets `solarxy-cli` ship without wgpu, winit, or
egui dependencies. The CLI's `analyzer` feature gate pulls in
`solarxy-formats` and `solarxy-validate` only when analyze mode is needed.

## The render pipeline

```mermaid
flowchart LR
    classDef stage fill:#1F2430,stroke:#5C6773,color:#CCCAC2
    classDef msaa fill:#1F2430,stroke:#FFC44C,color:#FFC44C
    classDef post fill:#1F2430,stroke:#78A0EE,color:#78A0EE
    classDef ui fill:#1F2430,stroke:#7FD962,color:#7FD962
    classDef gate fill:#33415E,stroke:#FFC44C,color:#FFC44C

    s1[1. Shadow pass]:::stage --> s2[2. GBuffer<br/>if SSAO on]:::stage
    s2 --> s3[3. Background]:::msaa
    s3 --> s4[4. Main pass<br/>PBR + Inspection]:::msaa
    s4 --> s5[5. Wireframe<br/>overlays]:::msaa
    s5 --> s6[6. Visualization<br/>overlays]:::msaa
    s6 --> R{MSAA resolve}:::gate
    R --> s7[7. SSAO]:::post
    R --> s8[8. Bloom]:::post
    s7 --> s9[9. Composite<br/>exposure, LUT, tone map, LUT, grade]:::post
    s8 --> s9
    s9 --> s10[10. egui overlay<br/>+ review markers]:::ui
```

*Stages 3-6 run inside the MSAA main pass; resolve happens before SSAO and Bloom read the HDR target. Review markers draw in the egui overlay after composite, so they never z-fight with post-processing.*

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
10. **egui overlay** - menu bar, panels, **and review
    markers** (drawn as egui shapes, after composite, so they are never
    z-fought by post-processing).

UV-Map panes follow a parallel path through
[`uv_map.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/uv_map.wgsl),
[`uv_debug.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/uv_debug.wgsl),
and
[`uv_overlap.wgsl`](https://github.com/marko-koljancic/solarxy/blob/v0.6.0/crates/solarxy-renderer/src/shaders/uv_overlap.wgsl);
they skip SSAO and Bloom and do not participate in the review-marker
overlay.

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

Panels do not write state. A panel draws against a read-only view and raises
an intent; one drain applies the whole queue after the interface pass, which
is what keeps the state layer the single writer. Adding a control means adding
an intent variant and the arm that applies it, and the drain is exhaustive, so
an intent nothing applies fails the build. The `GuiSnapshot` mirror this
replaced copied the whole of the shell out every frame and wrote all of it
back whether anything had moved or not.

## Dock layout persistence

```mermaid
flowchart LR
    classDef auto fill:#1F2430,stroke:#78A0EE,color:#78A0EE
    classDef manual fill:#1F2430,stroke:#FFC44C,color:#FFC44C
    classDef def fill:#1F2430,stroke:#5C6773,color:#CCCAC2
    classDef active fill:#33415E,stroke:#FFC44C,color:#FFC44C

    DEF[default_dock_state]:::def
    LAST[last_layout_json<br/>auto, on quit]:::auto
    SAVED[saved_layout_json<br/>manual, Save Layout]:::manual
    ACTIVE[Active layout<br/>in memory]:::active

    DEF -->|first launch| ACTIVE
    LAST -->|next launch restore| ACTIVE
    ACTIVE -->|on quit| LAST
    ACTIVE -->|Save Layout| SAVED
    SAVED -->|Restore Saved Layout| ACTIVE
    ACTIVE -->|Reset Layout to Default| DEF
```

*Three persisted layout states and the three menu actions that move between them. Reset Layout never overwrites a saved blob.*

The viewport and the nine other panels (Nodes, Properties, Tree, Review,
Assets, Preview, Texture, Attributes, Text) live as tabs in a single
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

**See also:** [Contributing](Contributing) · [Release Notes](Release-Notes) · [Configuration](Configuration) · [Validation Reference](Validation-Reference)
