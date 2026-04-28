← [Home](Home)

- [Cheat Sheet](#cheat-sheet)
- [File](#file)
- [Window & Layout](#window--layout)
- [Navigation](#navigation)
- [Shading & Inspection](#shading--inspection)
- [Show / Overlays](#show--overlays)
- [Lighting & Post-Processing](#lighting--post-processing)
- [UV Map mode](#uv-map-mode)
- [Analyze TUI](#analyze-tui)

---

This page mirrors the in-app Keyboard Shortcuts overlay (`?`). The overlay is the source of truth — if anything here drifts from what `?` shows, the overlay wins. User-remappable shortcuts land in 0.6.0.

`Ctrl/⌘` means **Ctrl on Windows / Linux**, **⌘ on macOS**.

> **Esc no longer quits.** Open modals (Preferences, Update, About, Keyboard Shortcuts, dialogs) dismiss with `Esc`. To exit the app, close the window or use **File → Quit** from the menu bar.

---

## Cheat Sheet

A single reference table covering every binding in the GUI viewer.

| Key | Action |
| --- | --- |
| `Ctrl/⌘+O` | Open model |
| `Ctrl/⌘+Shift+O` | Import HDRI |
| `Ctrl/⌘+,` | Open Preferences modal |
| `Ctrl/⌘+L` | Link cameras (split view) |
| `C` | Save screenshot (PNG) |
| `Shift+S` | Save preferences to disk |
| `F1` / `F2` / `F3` | Single / Split vertical / Split horizontal |
| `F10` | Toggle menu bar |
| `F11` | Toggle fullscreen |
| `Tab` | Toggle sidebar |
| `` ` `` | Toggle console |
| `?` | Open Keyboard Shortcuts overlay |
| `Esc` | Dismiss open modal |
| `H` | Frame model |
| `V` | Toggle turntable |
| `P` / `O` | Perspective / Orthographic projection |
| `T` / `F` / `L` / `R` | Top / Front / Left / Right preset view |
| `Arrow keys` | Camera movement |
| `W` | Cycle view mode (Shaded / Shaded+Wire / Wireframe) |
| `S` | Shaded |
| `X` | Ghosted |
| `1` / `2` / `3` / `4` / `5` | Inspection mode (Shaded / Material ID / UV Map / Texel Density / Depth) |
| `M` / `Shift+M` | Cycle material override (Textured / Clay Light / Clay Dark / Chrome / Silhouette) |
| `G` | Grid |
| `A` | Axis gizmo |
| `Shift+A` | Local axes |
| `N` | Cycle normals (Off / Face / Vertex / Face+Vertex) |
| `U` | Cycle UV overlay (Off / Gradient / Checker) |
| `B` | Cycle background (White / Gradient / Dark / Black) |
| `Shift+B` | Cycle bounds (Off / Whole Model / Per Mesh) |
| `Shift+W` | Cycle wireframe weight (Light / Medium / Bold) |
| `Shift+V` | Toggle validation overlay |
| `I` | Cycle IBL |
| `Shift+I` | Cycle IBL mode (Off / Diffuse / Full) |
| `Shift+L` | Lock lights |
| `Shift+D` | Toggle bloom |
| `Shift+O` | Toggle SSAO |
| `Shift+T` | Cycle tone mapping (None / Linear / Reinhard / ACES Filmic) |
| `E` / `Shift+E` | Exposure ± / reset |

Mouse:

| Input | Action |
| --- | --- |
| Left drag | Orbit |
| Middle drag / `Shift`+left drag | Pan |
| Scroll wheel | Zoom |

---

## File

| Key | Action |
| --- | --- |
| `Ctrl/⌘+O` | Open model (native dialog) |
| `Ctrl/⌘+Shift+O` | Import HDRI / EXR environment map |
| `C` | Save screenshot (PNG, capture queue) |
| `Shift+S` | Save current preferences to disk |
| `Ctrl/⌘+,` | Open Preferences modal |

## Window & Layout

| Key | Action |
| --- | --- |
| `F1` | Single viewport |
| `F2` | Split vertical (left: UV Map, right: 3D) |
| `F3` | Split horizontal (top: UV Map, bottom: 3D) |
| `F10` | Toggle menu bar |
| `F11` | Toggle borderless fullscreen |
| `Tab` | Toggle sidebar |
| `` ` `` | Toggle console |
| `?` | Open Keyboard Shortcuts overlay |
| `Esc` | Dismiss open modal |

Window menu (also reachable from the menu bar's `Window` entry) is the **single source of truth for panel visibility**: Menu Bar / Sidebar / Console / Model Stats / FPS HUD all toggle here.

## Navigation

| Input | Action |
| --- | --- |
| Left drag | Orbit camera |
| Middle drag / `Shift`+left drag | Pan camera |
| Scroll wheel | Zoom |
| `H` | Frame model (reset view to AABB) |
| `V` | Toggle turntable rotation |
| `Ctrl/⌘+L` | Link cameras (split view only) |
| `P` / `O` | Perspective / Orthographic projection |
| `T` / `F` / `L` / `R` | Top / Front / Left / Right preset view |
| Arrow keys | Camera movement |

In split view the active pane follows the cursor; per-pane camera, inspection mode, and display settings are independent unless cameras are linked.

## Shading & Inspection

| Key | Action |
| --- | --- |
| `W` | Cycle view mode (Shaded → Shaded+Wire → Wireframe) |
| `S` | Force Shaded |
| `X` | Toggle Ghosted view |
| `1` | Inspection: Shaded (default PBR) |
| `2` | Inspection: Material ID (flat per-slot color) |
| `3` | Inspection: UV Map (2D UV space, overlap detection) |
| `4` | Inspection: Texel Density (heat map) |
| `5` | Inspection: Depth (linearized) |
| `M` / `Shift+M` | Cycle material override (Textured → Clay Light → Clay Dark → Chrome → Silhouette) |

Material overrides are stylized, not physical: Silhouette short-circuits to flat black; Chrome routes through the IBL specular lookup only; Clay variants use the IBL irradiance L0 ambient and route direct lights through Lambert (no Cook-Torrance specular lobe).

## Show / Overlays

| Key | Action |
| --- | --- |
| `G` | Grid |
| `A` | Axis gizmo |
| `Shift+A` | Local axes (per-mesh) |
| `N` | Cycle normals (Off / Face / Vertex / Face+Vertex) |
| `U` | Cycle UV overlay (Off / Gradient / Checker) |
| `B` | Cycle background (White / Gradient / Dark / Black) |
| `Shift+B` | Cycle bounds (Off / Whole Model / Per Mesh) |
| `Shift+W` | Cycle wireframe weight (Light / Medium / Bold) |
| `Shift+V` | Validation overlay (color-coded issues on mesh) |

## Lighting & Post-Processing

| Key | Action |
| --- | --- |
| `I` | Cycle IBL on/off |
| `Shift+I` | Cycle IBL mode (Off / Diffuse / Full) |
| `Shift+L` | Lock lights (freeze rig relative to model) |
| `Shift+D` | Toggle bloom |
| `Shift+O` | Toggle SSAO |
| `Shift+T` | Cycle tone mapping (None / Linear / Reinhard / ACES Filmic) |
| `E` / `Shift+E` | Exposure ± / reset to default |

## UV Map mode

When the active pane is in UV Map mode (`3` toggles), a few keys are repurposed:

| Key | Action |
| --- | --- |
| `U` | Cycle UV background (Dark / Checker / Texture) |
| `O` | Toggle UV overlap detection |
| `3` | Return to 3D view |

`P`, `H`, mouse drag/zoom still work — the UV-space camera supports the same gestures.

## Analyze TUI

`solarxy-cli --mode analyze -m <model>` opens a four-tab terminal report.

| Key | Action |
| --- | --- |
| `Tab` / `Shift+Tab` | Next / previous tab |
| `1` / `2` / `3` / `4` | Jump to tab (Overview / Meshes / Materials / Validation) |
| `j` / `k`, ↓ / ↑ | Scroll one line |
| `g` / `G` | Top / bottom |
| `PgDn` / `PgUp` | Scroll 20 lines |
| `e` | Export text report (prompts for filename) |
| `J` | Export JSON report (prompts for filename) |
| `q` / `Esc` | Quit |

---

**See also:** [User Guide](User-Guide) · [CLI Reference](CLI-Reference)
