← [Home](Home)

# Keyboard Shortcuts

- [Solarxy Web](#solarxy-web)
- [Cheat Sheet](#cheat-sheet)
- [File](#file)
- [Window & Layout](#window--layout)
- [Navigation](#navigation)
- [Shading & Inspection](#shading--inspection)
- [Show / Overlays](#show--overlays)
- [Mesh Visibility](#mesh-visibility)
- [Review](#review)
- [Lighting & Post-Processing](#lighting--post-processing)
- [UV Map mode](#uv-map-mode)
- [Analyze terminal workspace](#analyze-terminal-workspace)

This page mirrors the in-app Keyboard Shortcuts overlay (`?`) and additionally
documents a few bindings the overlay doesn't list (the `W` view-mode cycle, the
`T`/`F`/`L`/`R` preset views, and arrow-key camera movement).

`Ctrl/⌘` means **Ctrl on Windows / Linux**, **⌘ on macOS**.

> **Note:** User-remappable shortcuts are planned for a future release; the
> bindings on this page are fixed in v0.6.0. Press `?` while the GUI is
> focused to open the same reference inside Solarxy.

> **`Esc` no longer quits.** Open modals (Preferences, Update, About, Keyboard
> Shortcuts, file dialogs) dismiss with `Esc`. To exit the app, close the
> window or use **File → Quit**.

## Solarxy Web

The browser app has its own keymap, shown in-app with `?` (this table mirrors
it). Context follows the pointer: viewport keys fire while the cursor is over
the 3D region, node-canvas keys while it is over the graph, and the rest work
anywhere outside a text field.

**Anywhere**

| Key | Action |
| --- | --- |
| `Ctrl/⌘+S` | Save the scene (`.slxy`) |
| `Ctrl/⌘+Z` / `Ctrl/⌘+Shift+Z` | Undo / Redo |
| `Ctrl/⌘+C` / `Ctrl/⌘+V` / `Ctrl/⌘+D` | Copy / Paste / Duplicate |
| `Ctrl/⌘+Enter` | Cook now (manual mode) |
| `Tab` | Open the node palette |
| `` ` `` | Maximize / restore the panel under the cursor (note: on desktop, backtick toggles the Console) |
| `N` | Toggle the review panel |
| `?` | Keyboard shortcuts overlay |
| `Ctrl/⌘+,` | Preferences |
| `Esc` | Cancel ladder: tooltip or dropdown → gizmo drag → note editor → re-anchor → review mode → maximized panel |

**Playback** *(new in 0.8.1 — see [Runtime and playback](Runtime-And-Playback))*

| Key | Action |
| --- | --- |
| `Space` | Play / pause the scene clock |
| `,` / `.` | Step back / forward one frame |
| `Home` | Stop and rewind to the start of the frame range |

**In a code field** *(the wrangle editor and the Text panel, new in 0.8.1)*

| Key | Action |
| --- | --- |
| `Ctrl/⌘+Enter` | Commit the edit without leaving the field |
| `Esc` | Revert to the last committed value |
| `Ctrl/⌘+F` | Find |
| `Ctrl/⌘+/` | Toggle a comment on the selection |
| `Ctrl/⌘+Z` | Undo within the field, before it is committed |

**Over the node canvas**

| Key | Action |
| --- | --- |
| `F` | Fit the node graph in the pane *(new in 0.8.0)* |
| `B` | Toggle bypass on the selection |
| `E` | Set the display flag (subflow) |
| `F2` | Rename the selected node |
| `I` | Node info |
| `G` / `M` / `C` | Canvas grid / minimap / zoom controls |
| `L` | Auto-layout the graph (cycles Dagre / ELK) |
| `S` | Cycle the connection style |

**Over the viewport**

| Key | Action |
| --- | --- |
| `T` / `F` / `L` / `B` | Top / Front / Left / Bottom view *(new in 0.8.0, 3ds Max style)* |
| `P` / `O` | Perspective / Orthographic projection *(new in 0.8.0)* |
| `Z` | Fit view to the scene *(moved from `F` in 0.8.0)* |
| `1`-`7` | Inspection: Shaded / Material ID / UV pane toggle / Texel Density / Depth / Overdraw / AO Preview |
| `F1`-`F5` | Viewport layouts (Single / Split V / Split H / Quad / Three-Left-Big) |
| `Q` / `W` / `E` / `R` | Tools: Select / Move / Rotate / Scale |
| `X` | Gizmo orientation (world / local) |
| `C` | Screenshot the active pane |
| `Shift+R` | Toggle review mode |

In a UV pane, `O` toggles the overlap display instead of orthographic.

Right-click in the viewport opens a context menu carrying the same tools, the
framing actions, and the actions that apply to whatever is selected.

**A fifth tool, Aim, has no key.** It moves the point a light points at rather
than the light itself, so arming it on a spot puts the handles out at the
target and the cone swings to follow. Pick it from the tool column. It has no
binding because every letter still free over the viewport is a poor mnemonic
for it.

**Which tools are live depends on what is selected.** Geometry offers all four.
A light offers only what its own parameters can express: a point light offers
Move, a directional and a spot offer Move and Aim, a rect-area light offers
Move, Rotate and Scale, and an ambient or hemisphere light offers none of them,
having no position to move. A tool the selection cannot use greys out and draws
nothing while staying armed, so going back to a mesh finds it as you left it.

Selecting and transforming lights is the browser app. The desktop viewer draws
no light markers and has no transform gizmo; both arrive with its node canvas.

The rest of this page documents the **desktop viewer**.

## Cheat Sheet

A single reference table covering every binding in the GUI viewer.

| Key | Action |
| --- | --- |
| `Ctrl/⌘+O` | Open model |
| `Ctrl/⌘+Shift+O` | Import HDRI |
| `Ctrl/⌘+,` | Open Preferences modal |
| `Ctrl/⌘+1` | Toggle the Viewport panel |
| `Ctrl/⌘+L` | Link cameras (split view) |
| `C` | Screenshot - opens the screenshot review modal |
| `F1` / `F2` / `F3` / `F4` / `F5` | Single / Split Vertical / Split Horizontal / Quad / Three-Left-Big |
| `F10` | Toggle menu bar |
| `F11` | Toggle fullscreen |
| `Tab` | Toggle sidebar |
| `` ` `` | Toggle console |
| `?` | Open Keyboard Shortcuts overlay |
| `Esc` | Dismiss open modal |
| Left drag | Orbit · Middle / `Shift`+left drag - Pan · Scroll wheel - Zoom |
| `H` | Frame model |
| `T` / `F` / `L` / `R` | Top / Front / Left / Right preset view |
| `Arrow keys` | Move the camera |
| `V` | Toggle turntable |
| `P` / `O` | Perspective / Orthographic projection |
| `W` | Cycle view mode (Shaded / Shaded+Wire / Wireframe) |
| `S` | Force Shaded |
| `X` | Toggle Ghosted |
| `1`-`7` | Inspection: Shaded / Material ID / UV Map / Texel Density / Depth / Overdraw / AO Preview |
| `M` | Toggle material override Textured ↔ Clay Light |
| `Shift+M` | Cycle material override (Textured → Clay Light → Clay Dark → Chrome → Silhouette) |
| `G` | Grid |
| `A` / `Shift+A` | Axis gizmo / Local axes |
| `N` | Cycle normals (Off / Face / Vertex / Face+Vertex) |
| `U` | Cycle UV overlay (Off / Gradient / Checker) |
| `B` | Cycle background |
| `Shift+B` | Cycle bounds (Off / Whole Model / Per Mesh) |
| `Shift+W` | Cycle wireframe weight (Light / Medium / Bold) |
| `Shift+V` | Toggle validation overlay |
| `Shift+H` | Hide mesh under cursor |
| `Alt+H` | Show all meshes |
| `/` | Isolate mesh under cursor |
| Right-click | Mesh context menu |
| `Shift+R` | Toggle review mode |
| `Ctrl/⌘+S` | Save review sidecar (in review mode) |
| `Ctrl/⌘+Enter` | Save the open review-annotation popup |
| `I` / `Shift+I` | Cycle IBL / cycle IBL mode (Off / Diffuse / Full) |
| `Shift+L` | Lock lights |
| `Shift+D` | Toggle bloom |
| `Shift+O` | Toggle SSAO |
| `Shift+T` | Cycle tone mapping (None / Linear / Reinhard / ACES Filmic) |
| `E` / `Shift+E` | Raise / lower exposure |

## File

| Key | Action |
| --- | --- |
| `Ctrl/⌘+O` | Open model (native dialog) |
| `Ctrl/⌘+Shift+O` | Import HDRI / EXR environment map |
| `C` | Screenshot - opens the screenshot review modal (nothing is written until you choose **Save As…**) |
| `Ctrl/⌘+,` | Open the Preferences modal |

## Window & Layout

| Key | Action |
| --- | --- |
| `F1` | Single viewport |
| `F2` | Split Vertical (two panes side by side) |
| `F3` | Split Horizontal (two panes stacked) |
| `F4` | Quad viewport (2×2) |
| `F5` | Three-Left-Big viewport |
| `F10` | Toggle menu bar |
| `F11` | Toggle borderless fullscreen |
| `Tab` | Toggle the Sidebar panel |
| `` ` `` | Toggle the Console panel |
| `Ctrl/⌘+1` | Toggle the Viewport panel |
| `?` | Open the Keyboard Shortcuts overlay |
| `Esc` | Dismiss the open modal |

The **Window** menu carries the panel-visibility toggles (Viewport, Sidebar,
Outliner, Properties, Review Panel, Material Inspector, Console, Status Bar,
Menu Bar); the **Layout** menu carries the F1-F5 layouts plus Save / Restore /
Reset Layout.

## Navigation

| Input | Action |
| --- | --- |
| Left drag | Orbit the camera |
| Middle drag / `Shift`+left drag | Pan the camera |
| Scroll wheel | Zoom |
| `H` | Frame the model (reset view to its bounding box) |
| `T` / `F` / `L` / `R` | Top / Front / Left / Right preset view |
| `Arrow keys` | Move the camera |
| `V` | Toggle turntable rotation |
| `P` / `O` | Perspective / Orthographic projection |
| `Ctrl/⌘+L` | Link cameras (split view only) |

In split view the active pane follows the cursor; each pane's camera, inspection
mode, and display settings are independent unless cameras are linked.

## Shading & Inspection

| Key | Action |
| --- | --- |
| `W` | Cycle view mode (Shaded → Shaded+Wire → Wireframe). While Ghosted, toggles the ghosted wireframe. |
| `S` | Force Shaded |
| `X` | Toggle Ghosted view |
| `1` | Inspection: Shaded (default PBR) |
| `2` | Inspection: Material ID (flat per-material colour) |
| `3` | Toggle UV Map ↔ 3D pane mode |
| `4` | Inspection: Texel Density (heat map) |
| `5` | Inspection: Depth (linearized) |
| `6` | Inspection: Overdraw (per-pixel draw count) |
| `7` | Inspection: AO Preview (raw SSAO, bypasses tone mapping) |
| `M` | Toggle material override Textured ↔ Clay Light |
| `Shift+M` | Cycle material override (Textured → Clay Light → Clay Dark → Chrome → Silhouette) |

## Show / Overlays

| Key | Action |
| --- | --- |
| `G` | Grid |
| `A` | Axis gizmo |
| `Shift+A` | Local axes (per-mesh) |
| `N` | Cycle normals (Off / Face / Vertex / Face+Vertex) |
| `U` | Cycle UV overlay (Off / Gradient / Checker) |
| `B` | Cycle background (White / Gradient / Dark / Ayu Mirage / Black / HDRI Sky, plus any custom backgrounds) |
| `Shift+B` | Cycle bounds (Off / Whole Model / Per Mesh) |
| `Shift+W` | Cycle wireframe weight (Light / Medium / Bold) |
| `Shift+V` | Toggle the validation overlay (colour-coded issues on the mesh) |

`HDRI Sky` joins the `B` cycle only once an HDRI is loaded.

## Mesh Visibility

| Key | Action |
| --- | --- |
| `Shift+H` | Hide the mesh under the cursor |
| `Alt+H` | Show all meshes |
| `/` | Isolate the mesh under the cursor (hide all others) |
| Right-click | Open the mesh context menu - Frame / Hide / Hide Others / Show All |

Mesh visibility is also controllable from the **Outliner** panel.

## Review

In-context annotation system. See [Review System](Review-System) for the full
workflow.

| Key | Action |
| --- | --- |
| `Shift+R` | Toggle review mode on / off |
| Left click | Select a marker within ~20 px, or anchor a new annotation on the surface under the cursor |
| `Ctrl/⌘+Enter` | Save the open annotation popup |
| `Ctrl/⌘+S` | Save the review sidecar (only consumes `Ctrl/⌘+S` while review mode is active) |
| `Esc` | Cancel popup → close delete-confirm → cancel re-anchor → exit review mode (priority chain) |

## Lighting & Post-Processing

| Key | Action |
| --- | --- |
| `I` | Toggle IBL on / off |
| `Shift+I` | Cycle the IBL mode (Diffuse / Full) |
| `Shift+L` | Lock lights (freeze the rig relative to the model) |
| `Shift+D` | Toggle bloom |
| `Shift+O` | Toggle SSAO |
| `Shift+T` | Cycle tone mapping (None / Linear / Reinhard / ACES Filmic) |
| `E` / `Shift+E` | Raise / lower exposure |

## UV Map mode

When the active pane is in UV Map mode (`3` toggles it), a few keys are
repurposed:

| Key | Action |
| --- | --- |
| `U` | Cycle the UV background (Dark / Charcoal / Gray / Checker / Texture) |
| `O` | Toggle UV-overlap detection |
| `3` | Return to 3D view |

Mouse drag and scroll pan and zoom the UV-space camera.

## Analyze terminal workspace

`solarxy-cli --mode analyze -m <model>` opens a tiled terminal workspace. Its keys are documented
where the panels and modes they act on are explained, on
**[Terminal Workspace](Terminal-Workspace#keys)**.

The short version:

| Key | Action |
| --- | --- |
| `1` - `9` | Focus a panel by the address in its corner |
| `↑` `↓`, `j` `k` | Move the selection in the focused panel |
| `Enter` | Maximize the focused panel, or open the row |
| `/` | Filter the focused panel |
| `p` | Cycle preset |
| `Ctrl+w` | Enter arrange mode: split, close, resize, add |
| `?` | Help overlay |
| `q` | Quit |

**`Esc` no longer quits.** It means back: it closes an overlay, clears a filter, leaves arrange
mode, then restores from maximized. `q` is the only key that quits. Through v0.8.1 the four-tab
report quit on both.

The in-app help (`?`) and the strip along the bottom are both generated from the same table the
keys are dispatched from, so they can never disagree with each other. If they disagree with this
page, they are right.

**See also:** [Terminal Workspace](Terminal-Workspace) · [User Guide](User-Guide) · [CLI Reference](CLI-Reference) · [Review System](Review-System)
