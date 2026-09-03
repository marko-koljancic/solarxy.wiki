← [Home](Home)

How to take a finished picture of a scene, from the browser or the desktop. This is the
workflow page; for what the renderer is doing see
[Path-traced rendering](Path-Traced-Rendering), and for the command line see
[Render Command](Render-Command).

## Table of contents

- [In the browser](#in-the-browser)
- [Choosing a format before you render](#choosing-a-format-before-you-render)
- [Rendering with nothing behind it](#transparent-background)
- [Reading the preview](#reading-the-preview)
- [On the desktop](#on-the-desktop)
- [How long it will take](#how-long-it-will-take)
- [If it goes wrong](#if-it-goes-wrong)

## In the browser

A still is asked for by naming a `render` node, so the node is where the shot is set up.

1. **Add a `render` node** in the root graph.
2. **Point it at a camera.** Set Camera to a `camera` node. Without one the shot is the active
   pane's current view, which is convenient for a quick look and not what you want for a shot
   you intend to keep.
3. **Set the size and the engine.** Width, Height, and Engine set to Path traced.
4. **Set Quality**, and Bounces if the scene is an interior or has glass.
5. **Press Render** on the node.

The dialog opens and the image arrives in tiles. It is not a preview of the render, it is the
render: tiles land in the picture as they finish.

**The panes do not move.** The job builds its own camera and leaves every viewport where it
was, so pressing Render never disturbs what you were looking at.

Cancel with the button or with Escape. Escape cancels the render rather than closing the
dialog, which is deliberate: a render that vanished with its dialog would keep going with
nothing showing it.

## Choosing a format before you render

The format selector sits in the dialog **above** the Render button, and it has to be set
first. That is not a preference about dialogs: the format decides what the renderer reads back
from the GPU, and that cannot change once tiles are arriving.

| Format | What you get |
| --- | --- |
| **PNG (8-bit)** | The finished look, quantized to eight bits per channel. What you want for a picture to look at, post, or hand to someone. |
| **EXR (32-bit float)** | Floating point, for a compositing package. |

Choosing EXR reveals a **Space** selector, with the same two choices the command line offers
and the same default:

- **Scene-linear** is light as the scene has it, with no exposure, tone map or grade applied.
  This is what a compositing package expects to be handed, because it has not decided anything
  yet and can apply a look of its own.
- **Display-referred** is the finished look, without the quantization a screen would impose.
  Reach for it when the grade is already right and you want the picture, not the latitude.

Float stills are capped at **16 megapixels**, and the dialog says so and disables Render rather
than letting you find out at the end. The eight-bit path keeps the full range. Render larger
floats from the command line, which has no such cap.

## Rendering with nothing behind it <a id="transparent-background"></a>

Turn on **Transparent Background** on the `render` node and the still arrives as an element to
composite rather than as a finished picture. The environment still lights the scene and still
appears in reflections; it is simply not photographed into the frame.

The matte is real rather than a colour key. It is opaque where the camera found a surface,
clear where it found sky, and fractional along every silhouette, so an edge antialiases
instead of staircasing. A mirror pointed at the sky comes out **opaque**, because the camera
did find a surface there and what you can see in it is that surface's reflection. Both
renderers honour the option, and the matte survives exposure, the tone map, the lookup tables
and the grade.

### The one thing to know before compositing

**The two formats carry alpha in different conventions, deliberately.**

| Format | Convention |
| --- | --- |
| **EXR (32-bit float)** | Premultiplied, also called associated. The colour has already been multiplied by the alpha. |
| **PNG (8-bit)** | Straight, also called unassociated. The colour is independent of the alpha. |

This is not an inconsistency to work around. Each format carries the convention its own
ecosystem expects, so a compositor told to read each correctly composites both identically
over the same plate. The two files therefore differ numerically at partially covered pixels,
on purpose, and comparing an EXR against a PNG pixel by pixel will show differences along
every silhouette that are not errors.

If a composite shows a dark fringe or a halo at the silhouettes, the convention is being read
the wrong way round; that is the first thing to check, before anything about the render.

Two smaller behaviours worth knowing. The render window draws a checker behind a transparent
render, in the browser and in the desktop preview, and nowhere else, so an opaque render never
implies one. And denoising a transparent render can pull covered edge pixels toward the sky
where the filter's guides fail to separate them, which the matte then amplifies; stills leave
the filter off by default for that reason.

## Reading the preview

For a PNG, the canvas is the file.

For a scene-linear EXR it is not, and the dialog says so under the image. Scene-referred light
does not fit in a canvas, so the preview is clamped and encoded to show you something: bright
areas flatten to white and the contrast is not the file's. **Judge a scene-linear render from
the file**, in whatever you opened it for.

Both saves are offered after any render. Saving a PNG from a scene-linear render gives you the
preview, which is a legitimate thing to want and not the same as a display-referred render.

## On the desktop

**Render → Render Still…**, with a scene or a model open. Set the size and the samples, run
it, and `Save As…` when it finishes.

**A `.slxy` scene renders through its own `render` node.** The size, the engine, the samples,
the bounce budgets, the denoise setting and the camera all come from that node, exactly as
they do from the command line. A scene with no render node falls back to the defaults and
says so; a scene with more than one is refused, because a still renders exactly one.

**A bare model renders too**, the same way the command line renders one: the desktop builds
the same one-node document around it, at the defaults, framed by the active pane's view. Its
companion files (an OBJ's material library and textures, a glTF's buffers and images) load
exactly as the command line loads them. The menu item is greyed out only with nothing open.

What the desktop does not have is the node canvas to **author** that scene in. That is
deliberate for this release rather than missing by accident. Author scenes in
[Solarxy Web](Solarxy-Web); render them from there, from the desktop, or from the command
line.

## How long it will take

Longer than you expect from the viewport, and the honest answer is that it depends on the
scene more than on the settings.

A rough shape, on a recent laptop: a 1920x1080 still of an ordinary exterior at 256 samples is
a few seconds. The bundled Cornell Box at 4096x2304 and 256 samples is closer to five minutes,
and that is not a contradiction: a closed room lit by one small panel gives light nowhere to
escape to, so almost every path runs its full bounce budget instead of leaving on the first or
second.

Interiors, glass and high bounce counts are what make a render slow. Size and samples scale
predictably; scenes do not.

## If it goes wrong

- **The image is noisy.** More samples. Four times the samples halves the noise, so the next
  Quality step up is the answer rather than a small nudge.
- **The image is dark, or the interior looks flat.** More bounces. An interior lives on light
  that has bounced several times.
- **Glass looks wrong.** Raise Glass Bounces; a clear sphere spends two crossings by itself.
  And note that the viewport and the tracer genuinely disagree about transmissive surfaces, so
  judge glass from a render rather than from the pane.
- **A glowing material lights nothing.** Emissive materials are not lights. Use a rect area
  light; see [Rendering limitations](Rendering-Limitations).
- **Something is missing from the image.** Points and poly-lines are not traced. The render
  reports how many primitives it skipped.
- **The tab struggles on a large render.** Lower the size, or render it from the command line.
