← [Home](Home)

# Keyboard Shortcuts

- [Cheat Sheet](#cheat-sheet)
- [Display](#display)
- [Inspection Modes](#inspection-modes)
- [Split Viewport](#split-viewport)
- [UV Map Mode](#uv-map-mode)
- [Camera](#camera)
- [Mouse](#mouse)
- [Analyze Mode TUI](#analyze-mode-tui)
- [Preferences TUI](#preferences-tui)
- [Other](#other)

---

## Cheat Sheet

A single reference table of every keyboard shortcut in view mode.

| Key | Action |
| --- | --- |
| **W** | Cycle view mode (Shaded / Shaded+Wire / Wireframe) |
| **S** | Shaded mode |
| **X** | Toggle Ghosted |
| **N** | Cycle normals (Off / Face / Vertex / Face+Vertex) |
| **U** | Cycle UV overlay (Off / Gradient / Checker); cycle UV background in UV Map |
| **B** | Cycle background (White / Gradient / Dark Gray / Black) |
| **G** | Toggle grid |
| **A** | Toggle axis gizmo |
| **V** | Toggle turntable |
| **I** | Toggle IBL |
| **P** | Perspective projection |
| **O** | Orthographic projection; toggle UV overlap (UV Map) |
| **H** | Frame model (home) |
| **T** / **F** / **L** / **R** | Top / Front / Left / Right view |
| **C** | Capture screenshot |
| **1** | Shaded inspection mode |
| **2** | Material ID inspection mode |
| **3** | Toggle UV Map / 3D view |
| **4** | Texel Density inspection mode |
| **5** | Depth inspection mode |
| **F1** | Single viewport |
| **F2** | Vertical split (left: UV Map, right: 3D) |
| **F3** | Horizontal split (top: UV Map, bottom: 3D) |
| **Tab** | Toggle sidebar panel |
| **Shift+W** | Cycle wireframe weight (Light / Medium / Bold) |
| **Shift+B** | Cycle bounds (Off / Model / Per Mesh) |
| **M** | Toggle clay material override (Textured / Clay Light) |
| **Shift+M** | Cycle material override (Textured / Clay Light / Clay Dark / Chrome / Silhouette) |
| **Shift+D** | Toggle bloom |
| **Shift+O** | Toggle SSAO |
| **Shift+A** | Toggle local axes (model/mesh centers) |
| **Shift+T** | Cycle tone mapping (None / Linear / Reinhard / ACES Filmic) |
| **Shift+I** | Cycle IBL mode (Diffuse / Full) |
| **Shift+L** | Toggle lights lock |
| **Shift+S** | Save preferences |
| **Shift+V** | Toggle validation overlay |
| **Ctrl+L** | Toggle camera linking (split mode only) |
| **E** / **Shift+E** | Increase / decrease exposure |
| **?** | Toggle keybinding hints |
| **Esc** | Exit |

---

## Display

| Key | Action |
| --- | --- |
| **W** | Cycle view mode (Shaded / Shaded+Wire / Wireframe) |
| **S** | Switch to Shaded mode |
| **X** | Toggle Ghosted mode |
| **Shift+W** | Cycle wireframe line weight (Light / Medium / Bold) |
| **N** | Cycle normals display (Off / Face / Vertex / Face+Vertex) |
| **U** | Cycle UV overlay (Off / Gradient / Checker) |
| **B** | Cycle background (White / Gradient / Dark Gray / Black) |
| **Shift+B** | Cycle bounding box display (Off / Model / Per Mesh) |
| **M** | Toggle clay material override (Textured / Clay Light) |
| **Shift+M** | Cycle material override (Textured / Clay Light / Clay Dark / Chrome / Silhouette) |
| **Shift+D** | Toggle bloom |
| **Shift+O** | Toggle SSAO |
| **Shift+A** | Toggle local axes (model/mesh centers) |
| **Shift+T** | Cycle tone mapping (None / Linear / Reinhard / ACES Filmic) |
| **E** / **Shift+E** | Increase / decrease exposure |
| **G** | Toggle grid |
| **A** | Toggle axis gizmo |
| **V** | Toggle turntable auto-rotation |
| **Shift+V** | Toggle validation overlay |
| **I** | Toggle IBL |
| **Shift+I** | Cycle IBL mode (Diffuse / Full) |

## Inspection Modes

| Key | Action |
| --- | --- |
| **1** | Shaded inspection (default PBR) |
| **2** | Material ID inspection |
| **3** | Toggle UV Map / 3D view |
| **4** | Texel Density inspection |
| **5** | Depth inspection |

## Split Viewport

| Key | Action |
| --- | --- |
| **F1** | Single viewport |
| **F2** | Vertical split (left: UV Map, right: 3D) |
| **F3** | Horizontal split (top: UV Map, bottom: 3D) |
| **Ctrl+L** | Toggle camera linking between panes |

## UV Map Mode

| Key | Action |
| --- | --- |
| **U** | Cycle UV background (Dark / Checker / Texture) |
| **O** | Toggle UV overlap display |

## Camera

| Key | Action |
| --- | --- |
| **H** | Home -- frame model in view |
| **T** | Top view |
| **F** | Front view |
| **L** | Left view |
| **R** | Right view |
| **P** | Perspective projection |
| **O** | Orthographic projection |
| Arrow keys | Camera movement |

## Mouse

| Input | Action |
| --- | --- |
| Left drag | Orbit camera |
| Middle drag | Pan camera |
| Scroll wheel | Zoom in / out |

## Analyze Mode TUI

| Key | Action |
| --- | --- |
| **Tab** / **Shift+Tab** | Next / previous tab |
| **1** **2** **3** **4** | Jump to tab (Overview, Meshes, Materials, Validation) |
| **j** / **k** | Scroll down / up |
| **Up** / **Down** arrows | Scroll up / down |
| **g** / **G** | Jump to top / bottom |
| **PgUp** / **PgDn** | Scroll up / down 20 lines |
| **e** | Export text report (prompts for filename) |
| **J** | Export JSON report (prompts for filename) |
| **q** / **Esc** | Quit |

## Preferences TUI

| Key | Action |
| --- | --- |
| **j** / **Down** | Move selection down |
| **k** / **Up** | Move selection up |
| **Enter** / **Space** / **l** / **Right** | Cycle setting value forward |
| **h** / **Left** | Cycle setting value backward |
| **s** | Save preferences to disk |
| **r** | Reset all settings to defaults (unsaved until you press **s**) |
| **q** / **Esc** | Quit |

## Other

| Key | Action |
| --- | --- |
| **Tab** | Toggle sidebar panel |
| **C** | Capture screenshot (PNG) |
| **Shift+S** | Save current settings as preferences |
| **Shift+L** | Toggle lights lock |
| **?** | Toggle keyboard hints overlay |
| **Esc** | Exit viewer |

---

**See also:** [CLI Reference](CLI-Reference) · [User Guide](User-Guide)
