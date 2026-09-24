← [Home](Home)

# Interface

The Solarxy desktop application is built from a menu bar along the top, a
dockable workspace of panels around a central viewport, and bracketed menus
floating on the viewport itself. It is the same interface [Solarxy
Web](Solarxy-Web) presents: the same menus, the same panels, the same keys.
Where one describes something the other does too, and a difference between
them is a defect rather than a detail.

This page covers every chrome region. For what you do to a model once it is
loaded - shading, UV, wireframe, lighting, post-processing - see
[Inspection](Inspection).

- [Menu bar](#menu-bar)
- [Panels](#panels)
- [Panel menu bars](#panel-menu-bars)
- [Pane menus](#pane-menus)
- [Arrangements](#arrangements)
- [Viewport layouts](#viewport-layouts)
- [Opening scenes, models and HDRIs](#opening-scenes-models-and-hdris)
- [Toasts and modals](#toasts-and-modals)
- [Preferences](#preferences)

## Menu bar

Five menus, and the bar cannot be hidden.

| Menu | Contents |
|---|---|
| **File** | New Scene, Open Scene..., Recent Files, Sample Scenes, Save Scene, Save Scene As..., Export, Quit. |
| **Edit** | Undo, Redo, Cut, Copy, Paste, Duplicate, Toggle Bypass, Set Display Flag, Delete Selection, Preferences... |
| **Desks** | The six built-in arrangements, your own saved ones, Save Current As..., Delete Desk, and a toggle per panel. |
| **Review** | Review Mode, Review Panel, Show Markers, Import Review Notes..., Export Review Notes... |
| **Help** | Keyboard Shortcuts, Take a Tour, Wiki, About Solarxy. |

Two rules govern every entry. **A shortcut shown beside an entry is read from
the binding table**, never typed beside it, so an entry cannot advertise a key
that does nothing. **An entry that cannot act is drawn greyed with its reason
on hover**, never dropped, so a menu's shape does not change as the scene
does.

`Help > Take a Tour` opens a submenu of three guided tours - Overview,
Modeling Basics, Review Workflow - each replaying from its first step. The
Overview is offered once, unasked, on a first run.

## Panels

Ten panels, all dockable: drag a tab between leaves to re-dock, or out of the
window to float it.

| Panel | What it is |
|---|---|
| **Viewport** | The 3D view. Pinned: it cannot be closed or floated, and there is no toggle for it because there is nothing to bring back. |
| **Nodes** | The node canvas. Add, wire, rename, bypass, dive into a container and come back. It can also read the same graph as a list of rows. |
| **Properties** | The parameter panel for the node you are looking at. Can be pinned to a node, and can float as a second window. |
| **Tree** | The whole document as an outline, with search, fold-all and reveal. Shares one current context with the canvas. |
| **Review** | The annotations on the open scene, in three sections, with filters and a per-note editor. |
| **Assets** | One tile per staged file, by kind, with thumbnails. |
| **Preview** | One asset, shown on its own: an image flat, a model in three dimensions. |
| **Texture** | The published output of the open image network. |
| **Attributes** | The attributes of the geometry you are watching, as a paged table. |
| **Text** | Every text snippet in the document, with an editor. |

A panel closed from its tab or from the Desks menu reopens beside the
neighbour it belongs with rather than wherever the dock happens to append.

## Panel menu bars

Four panels carry a menu bar of their own, drawn across the top of the panel
and moving with it wherever it is docked or floated.

| Panel | Menus |
|---|---|
| **Nodes** | **Add** (search, then one submenu per node category present in this context) and **View** (grid, snap, minimap, controls, connection style, auto-layout, node info, fit, maximize). |
| **Properties** | **Node** (info, copy path, bypass, display flag), **Params** (reset all, reset the current tab) and **View** (pin, float, maximize). |
| **Viewport** | **View** (fit, pane layout, gizmo orientation, playbar, environment, screenshot, turntable, maximize). |
| **Text** | **File** (new snippet, delete snippet) and **View** (language, maximize). |

Every one of them ends with `Maximize Panel`, which is a toggle; Escape also
restores.

## Pane menus

Each 3D pane carries seven bracketed labels floating directly on the scene,
each showing that pane's current value so a split view can be read at a
glance.

| Label | What it sets |
|---|---|
| **View mode** | Shaded, Shaded + Wire, Wireframe, Ghosted, and Path Traced where the device can trace. |
| **Inspect** | Shaded, Material ID, Texel Density, Depth, Overdraw, AO Preview. |
| **Override** | Textured, Clay Light, Clay Dark, Chrome, Silhouette. |
| **Persp / Ortho** | The projection. |
| **Camera** | Free view, look through a camera node, lock the camera to the view, bookmarks, create a camera from the view. |
| **Views** | Fit view and the six standard views. |
| **Display** | The per-pane look, grid, axes, light markers, validation overlay, turntable and its speed, normals, bounds, wireframe weight, background, and the UV layout. |

A UV pane collapses to two labels and a live overlap readout.

## Arrangements

The **Desks** menu carries six built-in arrangements - Default, Modeling,
Review, Technical, LookDev, UV / Texturing - and any you save yourself with
`Save Current As...`. An arrangement is interface state and nothing else:
switching one moves panels around and never touches the document.

A new installation opens in Default, which mounts three panels; every other
panel is one toggle away. The window comes back the way you left it, because
the arrangement is written when you quit.

## Viewport layouts

`F1` single, `F2` vertical split, `F3` horizontal split, `F4` quad, `F5`
three-left-big. Each pane keeps its own camera, inspection mode, display
settings and background; the active pane is the one the cursor is over.

## Opening scenes, models and HDRIs

Drop a file on the window, or use `File > Open Scene...`. A `.slxy` scene
opens as the document; a model file is opened as a one-node document, so what
you get is a scene either way. See [Opening Scenes On The
Desktop](Opening-Scenes-On-The-Desktop).

An HDRI is loaded from the viewport's `View > Environment...`, which also
carries the image-based lighting mode, the rotation and the intensity.

## Toasts and modals

Short-lived messages appear as toasts in the corner. There is no docked log
viewer; the full log goes to the terminal, where `RUST_LOG=solarxy=debug`
turns up the detail.

The modals are About, Preferences, Keyboard Shortcuts, Environment, the
screenshot and still-render dialogs, the turntable export, the per-pane look
editor, and the two that protect your work: the unsaved-changes guard and the
recovery prompt after a crash.

## Preferences

Two surfaces, each authoritative for a different slice.

### The Preferences modal - `Edit → Preferences…` (`Ctrl/⌘+,`)

Startup fields (window size, multisampling), the theme, the default
background, which parts of the interface start visible, the post-processing
defaults, the traced preview's filter, and how many recent files to keep.

Live per-pane settings are not edited here: they are the pane's own menus,
and nothing writes them back as defaults.

### Direct TOML editing

Open `config.toml` from the Startup tab's **Open config file** button and edit
it in any text editor. The full file schema, every section, and its location
on each OS are documented on the
[Configuration](Configuration#user-preferences-configtoml) page.

**See also:** [Inspection](Inspection) · [Keyboard Shortcuts](Keyboard-Shortcuts) · [Configuration](Configuration) · [Review System](Review-System) · [User Guide](User-Guide)
