← [Home](Home)

Since v0.8.2 the desktop application opens `.slxy` scene files. A scene authored in Solarxy Web
opens on the desktop and renders identically: the same geometry, the same materials, the same
lighting.

This is **viewing and inspection, not editing**. The desktop has no node canvas. What it gains is
the ability to be handed a scene by somebody else and to look at it properly, with the full desktop
toolkit of inspection modes, split viewports and review.

## Table of contents

- [Opening one](#opening-one)
- [What you get](#what-you-get)
- [The Node Tree](#the-node-tree)
- [What comes back with the scene](#what-comes-back-with-the-scene)
- [What the desktop cannot do](#what-the-desktop-cannot-do)
- [Scenes and models are mutually exclusive](#scenes-and-models-are-mutually-exclusive)

## Opening one

**File > Open...** (`Ctrl/⌘+O`), or drag the file onto the window. The Open dialog's first filter
lists scenes and models together, because when you press Open you know what you have; there is no
separate command for each.

A scene is loaded into a fresh engine rather than into the live one. If the file fails the schema
gate or the integrity check, whatever you already had open is left untouched and you get an error
toast naming the file and the reason. A scene that opens with missing assets loads anyway, and one
toast reports how many warnings it produced.

## What you get

Once a scene is open, the desktop renders it through the same renderer the web shell uses, and
these panels are sourced from it:

| Panel | With a scene open |
|---|---|
| **Viewport** | The cooked scene, with every node type, material and light |
| **Node Tree** | A read-only outline of the document's graph |
| **Outliner** | The scene's objects |
| **Properties** | Object, mesh, material and instance counts, and bounds |
| **Material Inspector** | An empty state, since it reads a loaded file model |

The viewport tools all work as they always have: the inspection modes, wireframe and normals,
UV layout, split viewports, and the camera controls. See [Inspection](Inspection) and
[Interface](Interface).

Properties shows an **Instances** row when something in the scene is placed more than once, which
is how you tell an instanced scatter from a baked one at a glance. See
[Bake Versus Instance](Bake-Versus-Instance).

## The Node Tree

The desktop has no node canvas, so the Node Tree panel is the only place you can see what produced
the geometry in the viewport. It lists every context from the root down, with node names, type ids,
the display flag and the bypass state.

Two ways to move through it, both the same gestures the web shell uses:

- A **twisty** expands a container's children in place.
- **Double-clicking** a container dives into it, so the panel shows that context alone with a
  breadcrumb back out.

It is a viewer, not an editor: no creation, no rewiring, no renaming, no parameter edits. The one
thing it writes is the selection, and selecting a node there selects it everywhere.

## What comes back with the scene

A `.slxy` carries more than its graph, and the desktop restores what it can:

- **The cameras** the scene was saved with, adopted into the panes.
- **Per-pane display settings**, with two deliberate exceptions. A material override and an active
  turntable are session state, so a reopened scene starts Textured and still whatever it was saved
  mid-inspection as. The web shell applies the same rule.
- **The environment.** If the scene has an [Environment](Scene-Environment) node, that node is the
  environment and the sidecar's HDRI is ignored. If it does not, the sidecar's HDRI is loaded, so
  scenes authored before the Environment node existed still light correctly.

## What the desktop cannot do

Stated plainly, because the boundary matters more than the feature list:

- **No editing.** No node canvas, no parameter panel for graph nodes, no adding or wiring nodes.
- **No saving a scene.** The desktop opens `.slxy` files; it does not write them. Author on the
  web, review on the desktop.
- **No review annotations on a scene.** In-scene review is a web-shell feature. The desktop's
  Review panel is for the file-model workflow described in [Review System](Review-System).
- **No float rendering.** The desktop's **Render → Render Still…** saves eight-bit only. EXR is
  the browser's and the command line's; see [Rendering a still](Rendering-A-Still).
- **No authoring, though the shot is authored.** The still renders the scene you opened, taking
  its size, engine, samples, bounces, denoise setting and camera from that scene's `render`
  node, so the materials, lights and camera you authored are all honoured. What is missing is
  the node canvas to author or change them here: the menu item is greyed out until a `.slxy`
  scene is open, and a loaded model on its own cannot be rendered from the desktop at all.

The desktop node canvas is a later release. This one gives the desktop the engine, not an editor.

## Scenes and models are mutually exclusive

The desktop holds either a scene or a loaded file model, never both. Opening a scene closes any
open model first, which also flushes unsaved review notes on that model, and opening a model closes
any open scene.

That is why the Material Inspector shows an empty state with a scene open: it is keyed to a file
model's material list, and a scene does not have one.

## Where to go next

- [Solarxy Web](Solarxy-Web) for authoring the scenes this page opens.
- [Interface](Interface) for the desktop shell's panels, docking and preferences.
- [Inspection](Inspection) for the view modes that work on an open scene.
- [Path-traced rendering](Path-Traced-Rendering) for what the desktop's still render is doing, and
  which surface to reach for when it is not enough.
