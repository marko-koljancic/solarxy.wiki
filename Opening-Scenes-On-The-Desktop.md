← [Home](Home)

# Scenes on the desktop

Since v0.8.2 the desktop application opens `.slxy` scene files. Since v0.10.0
it authors them too: it has a node canvas, a parameter panel and the panels
that go with them, and it saves. A scene crosses between the desktop and
[Solarxy Web](Solarxy-Web) in either direction and is the same document on
both, with the same geometry, materials, lighting and validation.

## Table of contents

- [Opening one](#opening-one)
- [What you get](#what-you-get)
- [Saving](#saving)
- [What comes back with the scene](#what-comes-back-with-the-scene)
- [Models are scenes too](#models-are-scenes-too)

## Opening one

**File > Open Scene...** (`Ctrl/⌘+O`), or drag the file onto the window. The
Open dialog's first filter lists scenes and models together, because when you
press Open you know what you have; there is no separate command for each.
`File > Sample Scenes` opens nine worked examples whose note nodes explain
each workflow in place.

A scene is loaded into a fresh engine rather than into the live one. If the
file fails the schema gate or the integrity check, whatever you already had
open is left untouched and you get an error toast naming the file and the
reason. A scene that opens with missing assets loads anyway, and one toast
reports how many warnings it produced.

Opening anything while you have unsaved changes asks first. That guard covers
`Open Scene`, `New Scene` and the samples, as well as quitting.

## What you get

The whole document, in the same panels the browser uses: the node canvas for
the graph, the parameter panel for whichever node you select, the scene tree
for the document as an outline, and the assets, texture, attributes and text
panels for what the scene carries. The viewport renders it with the full
desktop toolkit - the inspection modes, split viewports, per-pane look, and a
path-traced pane.

## Saving

`Ctrl/⌘+S` saves to the file the document came from; **Save Scene As...**
writes a new one. Both produce one self-contained `.slxy` carrying the scene,
its embedded assets and its review notes.

A native document knows its own path, so Save and Save As are two commands
here where the browser has one. Autosave runs in the background and offers to
restore your work if the application stops unexpectedly.

## What comes back with the scene

Everything the file carries: the graph and every parameter, the embedded
assets, the environment, the per-pane cameras and their look, the canvas
viewports, the scene's description and identifier, and the review
conversation. Save it again and all of it is still there.

Scenes written before v0.10.0 renamed the contexts are migrated on the way in,
with nothing lost and no warning.

## Models are scenes too

Opening a model file - OBJ, STL, PLY, glTF or GLB - builds a one-node document
around it, which is the same thing the command line does. So there is one kind
of open document rather than two, and a model you dropped can be wired into,
added to and saved as a scene like anything else.

`solarxy --model <path>` still opens a model directly and frames the camera on
it.

## Where to go next

- [Interface](Interface) for the panels, menus and arrangements.
- [Your first scene](Tutorial-Your-First-Scene) for building one from nothing.
- [Inspection](Inspection) for the view modes.
- [Review System](Review-System) for annotating a scene.
- [Path-traced rendering](Path-Traced-Rendering) for what a still is doing and
  which surface to reach for when the viewport is not enough.
