← [Home](Home)

# Architecture

A contributor on-ramp. Closes the page knowing where each piece of Solarxy
lives in the seven-crate workspace, how the render pipeline composes, and which
file to open when adding a feature in a given area.

> **Phase 1 scaffold.** Section stubs land in Phase 1; Phase 2 fills in the
> crate-by-crate detail and lands the eleven Mermaid diagrams.

- [The seven crates](#the-seven-crates)
- [Dependency DAG](#dependency-dag)
- [The render pipeline](#the-render-pipeline)
- [State flow](#state-flow)
- [Dock layout persistence](#dock-layout-persistence)
- [The validation library boundary](#the-validation-library-boundary)
- [Where to look for X](#where-to-look-for-x)

---

## The seven crates

*Phase 2: one-paragraph description per crate, emphasizing the GPU-free vs
GPU-bound boundary.*

| Crate | Role (one line) |
| --- | --- |
| `solarxy` | Thin GUI entrypoint. |
| `solarxy-core` | Pure CPU types: geometry, validation, preferences, view config, review. No GPU. |
| `solarxy-formats` | Format loaders for OBJ / STL / PLY / glTF, all returning `RawModelData`. |
| `solarxy-renderer` | wgpu state - pipelines, IBL, SSAO, bloom, shadow, composite. |
| `solarxy-app` | winit + egui + State. The viewer GUI. |
| `solarxy-cli` | clap + analyze TUI + the analyzer + the optional updater. |
| `solarxy-validate` | Batch validation orchestration + CI pipeline adapters. |

---

## Dependency DAG

*Phase 2: Mermaid Diagram 11 - the acyclic dependency graph.*

```
solarxy (root) ─► solarxy-app ─► solarxy-renderer ─► solarxy-formats ─► solarxy-core
                                                                      ▲
                                       solarxy-cli ─► solarxy-validate ┘
```

---

## The render pipeline

*Phase 2: Mermaid Diagram 1 - the ten ordered render stages, with the MSAA
boundary marked.*

Ten ordered stages, per pane, every frame:

1. Shadow pass
2. GBuffer pass (only if SSAO is on)
3. Background pass (gradient or HDRI skybox)
4. Main shading pass (PBR + inspection-mode switch)
5. Wireframe overlay (inside the MSAA pass)
6. Visualization overlays (grid, normals, axes, bounds, validation overlay)
7. SSAO post-process (reads the resolved HDR)
8. Bloom post-process (reads the resolved HDR)
9. Composite (tone map + viewport scissor)
10. egui overlay (menus, panels, status bar, review markers)

Review markers render in the egui overlay layer, *after* composite - so they
sit on top of bloom and SSAO and never z-fight.

---

## State flow

*Phase 2: `State` struct, `GuiSnapshot` sidebar mirror, and the
`rebuild_light_bind_group` IBL chokepoint.*

---

## Dock layout persistence

*Phase 2: Mermaid Diagram 6 - the three states (default / last / saved) and
the three menu actions (Save / Restore / Reset).*

---

## The validation library boundary

*Phase 2: `solarxy-validate` is consumable as a library by external vendors;
the wire format is semver-stable through `ValidationRunReport`. Pointer to the
schema and how to bump it.*

---

## Where to look for X

*Phase 2:*

| I want to… | Start in |
| --- | --- |
| Add a sidebar control | `solarxy-app/src/gui/sidebar.rs` + `solarxy-app/src/gui/snapshot.rs` |
| Add a validation check | `solarxy-core/src/validation/` + `solarxy-core/src/validation/mod.rs` dispatch |
| Add an inspection / shading mode | `solarxy-core/src/preferences.rs` (the enum) + `solarxy-renderer/src/shaders/shader.wgsl` |
| Add a CLI flag | `solarxy-cli/src/parser.rs` |
| Add a dock tab | `solarxy-app/src/gui/dock.rs` (mind the `egui_dock` serde compatibility) |
| Add a CI pipeline adapter | `solarxy-validate/src/adapters.rs` |

---

**See also:** [Contributing](Contributing) · [Release Notes](Release-Notes) · [Configuration](Configuration) · [Validation Reference](Validation-Reference)
