← [Home](Home)

# Keyboard Shortcuts

- [The bindings](#solarxy-web)
- [The desktop](#the-desktop)
- [Analyze terminal workspace](#analyze-terminal-workspace)

This page mirrors the in-application Keyboard Shortcuts reference (`?`), which
both shells generate from the one table their dispatchers read.

`Ctrl/⌘` means **Ctrl on Windows / Linux**, **⌘ on macOS**.

> **Note:** User-remappable shortcuts are planned for a future release. Press
> `?` in either shell to open the same reference inside Solarxy.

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
| `` ` `` | Maximize / restore the panel under the cursor. `Esc` also restores |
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

Lights are drawn in the viewport and can be selected and transformed on both
shells since v0.10.0, with the same tools and the same keys.

## The desktop

**The desktop uses the table above.** Since v0.10.0 the two shells share one
set of bindings, one set of scopes and one reference: the same key does the
same thing in both, and a key bound in one is bound in the other. There is no
separate desktop list on this page any more, because there is no separate
desktop keymap.

Three things are worth saying about it.

**Scope is decided by where the pointer is**, not by what has focus. A key in
the node canvas group fires while the pointer is over the canvas; a viewport
key fires over the viewport; a global key fires anywhere outside a text field.
Six letters deliberately mean two things in two scopes, and each says so in
the reference.

**The reference in the application is generated from the binding table**, on
both shells, so it cannot drift from what the keys actually do. Press `?` to
open it. Where this page and that reference disagree, it is right.

**`Esc` means back.** It dismisses a modal, ends a guided tour, cancels a
render, leaves review mode, or restores a maximized panel, in that order. It
does not quit. Close the window or use `File > Quit`.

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
