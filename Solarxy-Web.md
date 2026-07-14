← [Home](Home)

# Solarxy Web

Solarxy Web is the viewer, validator and review toolset in the browser, on WebGPU, with **node-based parametric modelling** on the same Rust core as the desktop app. It runs entirely in your browser: nothing to install, nothing uploaded to a server.

**Public beta.** It is feature-complete for a first release; some things are still rough, and the `.slxy` scene format is frozen at version 1 so scenes you save now will keep opening.

## Try it

> **solarxy.koljam.com**

Nothing is installed and no account is needed. Your work is saved locally in your browser (see [Saving your work](#saving) below), never to a server.

## Browser requirements <a id="requirements"></a>

Solarxy Web renders with **WebGPU**, so it needs a browser that supports it:

- **Chrome** or **Edge** 113 or newer, on Windows, macOS, ChromeOS or Linux.
- **Safari** 26 or newer, on macOS.
- **Firefox** support is arriving and varies by platform and version.

If your browser does not support WebGPU, Solarxy Web tells you so on arrival and does not download the engine. On Linux you may need to enable WebGPU explicitly; on older hardware or inside a virtual machine the browser may disable it even where it is otherwise available.

If it will not run for you, the [desktop app](Installation) does everything the viewer and validator do, natively, with no browser requirement.

## What it does

Everything the desktop viewer does - PBR rendering, the inspection modes, UV overlap, validation overlays, HDRI/IBL, split viewports, and the [review system](Review-System) - **plus a node graph** for building and modifying geometry parametrically:

- **Parametric primitives and modifiers.** Boxes, spheres, tori and more, fed through transforms, arrays, mirrors, booleans-to-come, materials and UV projection. Every node is non-destructive; change a parameter upstream and everything downstream recooks.
- **Typed connections.** Ports are typed and colour-coded; an illegal connection is rejected with feedback, and a lossy one is ringed.
- **Subflows.** A `geo` container opens its own canvas, so a complex object is one tidy node in the scene.
- **Imports as nodes.** OBJ, STL, PLY and glTF/GLB load through import nodes and flow into the graph like any other geometry.

The full catalogue is the [Node Reference](Node-Reference), which is generated from the application itself so it never drifts.

## Saving your work <a id="saving"></a>

- **Autosave.** Your document is continuously saved to your browser's private storage (OPFS). If you close the tab or it crashes, reopening offers to recover it.
- **Scene files.** *File → Save* writes a `.slxy` file to your machine - a self-contained archive holding the document and every asset it references, so it opens later on any machine with nothing missing. *File → Open* loads one back.

`.slxy` is versioned; the format is **frozen at version 1** as of this release, so a scene saved now will keep opening in later versions.

## Known limits of the beta

- **Chrome and Edge are the tested browsers.** Safari and Firefox may work but are less exercised.
- **Very large imports** (hundreds of MB) load, but responsiveness on them has not been tuned.
- Some Tier-2 modelling nodes (extrude, boolean, scatter) are not in this release; see the roadmap in [Release Notes](Release-Notes).

## Reporting problems

If something breaks, an error report is sent automatically (no personal data - just the error and where it happened). You can also open an issue on the [repository](https://github.com/marko-koljancic/solarxy/issues).

**See also:** [Node Reference](Node-Reference) · [Review System](Review-System) · [Inspection](Inspection) · [Installation](Installation)
