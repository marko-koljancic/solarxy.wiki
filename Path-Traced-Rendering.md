← [Home](Home)

Since v0.9.0 Solarxy carries a second renderer. The viewport's rasterizer draws each pixel
once and approximates where light came from; the path tracer follows light through the scene
and lets it bounce, so colour bleeds off a red wall onto a white floor, a small light casts a
soft-edged shadow, and glass bends what is behind it.

The two are not a quality switch on one renderer. They are different machines that read the
same scene, which is why a traced still and the viewport it was framed in look related rather
than identical, and why this page spends as much time on the differences as on the controls.

## Table of contents

- [Where you can render](#where-you-can-render)
- [What the tracer does that the viewport cannot](#what-the-tracer-does-that-the-viewport-cannot)
- [Samples, bounces, and noise](#samples-bounces-and-noise)
- [Denoising](#denoising)
- [Lights](#lights)
- [The camera](#the-camera)
- [The traced viewport preview](#the-traced-viewport-preview)
- [Reproducibility](#reproducibility)
- [What it will not do](#what-it-will-not-do)

## Where you can render

Four surfaces, with genuinely different reach. This is the contract rather than an accident
of what got built first.

| | Web | Desktop | Terminal | Command line |
| --- | --- | --- | --- | --- |
| **Start it** | The `render` node's Render Still action | The same action, from the parameter panel | `solarxy-cli render --tui` | `solarxy-cli render` |
| **What it renders** | The authored node graph | The authored node graph | A `.slxy` scene or a model | A `.slxy` scene or a model |
| **While it runs** | Tiles arriving, with a count and an estimate | The same | A gauge, a tile grid and per-stage timings | One line on standard error |
| **Result** | Save PNG or EXR from the dialog | `Save As…`, PNG or EXR | The path, printed | The file, and `--json` if asked |
| **Not there** | Float stills capped at 16 MP | Nothing the browser has | No image preview | No preview unless `--watch` |

**The two graphical shells reach equally since v0.10.0.** The desktop has the node canvas, so
it authors the shot as well as rendering it, taking size, engine, samples, bounces, denoise
setting and camera from the scene's `render` node exactly as the browser does. A bare model
still renders at the defaults through the one-node document both build for it.

**Either can also trace a pane rather than a still.** Any 3D pane's view-mode menu offers
`Path Traced` where the device can build the tracer; the pane converges while it is still and
starts over when the camera moves. It is a preview, at half resolution and its own sample
budget, rather than a small still.

## What the tracer does that the viewport cannot

- **Indirect light.** Light that has bounced off something else before reaching a surface. The
  viewport approximates this with an ambient term and screen-space occlusion; the tracer
  computes it, which is what produces colour bleeding.
- **Soft shadows with the right shape.** A shadow's softness comes from the size of the light
  that cast it. The viewport has one shadow map from one light; the tracer integrates over the
  whole emitter.
- **Refraction through what is behind.** The viewport refracts the environment image only, so
  glass shows you the sky rather than the object behind it. The tracer carries light through.
- **Reflections of the scene itself.** A mirror in the viewport reflects the environment; a
  mirror in a traced render reflects the room.

Open **Cornell Box** from File → Sample Scenes to see all four in one image, with note nodes
explaining what each object is there to demonstrate.

## Samples, bounces, and noise

A path tracer works by averaging many random light paths per pixel. Fewer samples means a
noisier image, not a less accurate one, and the noise falls slowly: **four times the samples
halves the noise**, which is why the render node's Quality steps are wide rather than
incremental.

| Quality | Samples per pixel |
| --- | --- |
| Draft | 16 |
| Good | 64 |
| High | 256 |
| Reference | 1024 |

**Bounces** is how many times a path may scatter before it is given up on. An exterior on a
bright day is usually finished by four; an interior lit through a window lives on later
bounces and wants more. **Glass Bounces** is counted separately, because a single clear sphere
costs two crossings by itself and would otherwise eat the budget the rest of the scene needs.

## Denoising

The renderer ships an edge-aware filter that uses the albedo and normal it recorded while
tracing, so it smooths noise without smearing across the edge between two surfaces.

It is **on by default for the viewport preview and off by default for a still**, and that
asymmetry is deliberate. A one-sample preview frame is unusable without it. A converged still
does not need it, and a filter can only ever remove detail from one. Both are controllable:
the still's on its `render` node, the preview's in Preferences.

## Lights

Every light kind reaches a traced render, and the **rect area light** is the one worth
reaching for: it is the only kind the tracer both intersects and importance-samples, which is
what makes its shadow soft rather than noisy.

Two things to know. An area light is a light rather than geometry, so it receives no bounce
light and occludes nothing: a purist Cornell box notices. And emissive materials do not act as
lights, which has its own entry under [what it will not do](#what-it-will-not-do).

## The camera

A traced render shoots through a `camera` node when the render node names one, and through the
active pane's view when it does not. The camera's **look** travels with it, so a graded camera
produces a graded still. See [Colour grading](Colour-Grading).

**Depth of field is traced properly**, not faked from a depth buffer. Set F-Stop above zero to
open the aperture; zero is a pinhole and everything is sharp. Focus Distance of zero means the
camera focuses on whatever it is aimed at, so aiming a camera also focuses it.

A wide lens has deep focus, which is physics rather than a limitation: at a 60-degree field of
view in a small room, even f/1.4 softens the back wall gently rather than dramatically.

## The traced viewport preview

A pane can show the tracer instead of the rasterizer, from the pane's Display menu. It
converges while the pane is still and starts over when the camera moves, which is what the
word "quiescent" is doing in the interface: it is not idle, it is accumulating.

It renders at half resolution and one sample per frame, so it stays responsive. It is a
preview of the shot, not the shot.

## Reproducibility

Passing `--seed` to the command line fixes the sampling sequence, so the same scene on the
same machine produces a byte-identical file twice. That is what makes a render usable as a CI
check; see [Render Command](Render-Command).

Across different machines or GPU drivers, expect the same image rather than the same bytes.

## What it will not do

The honest list is its own page, because it is long enough to deserve one and because a
renderer's limits are more useful stated plainly than discovered: see
[Rendering limitations](Rendering-Limitations).
