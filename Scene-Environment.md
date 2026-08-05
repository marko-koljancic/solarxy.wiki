← [Home](Home)

The **Environment** node makes the lighting environment part of your scene rather than part of the
application. Point it at an HDRI, and that HDRI is saved in the `.slxy` and comes back when you
reopen it.

Before v0.8.2 the HDRI was loaded through the viewport and belonged to the session. You closed the
tab and the lighting you chose was gone, even though everything else in the scene came back. This
page is about the node that fixed that.

## Table of contents

- [Adding one](#adding-one)
- [The parameters](#the-parameters)
- [Backdrop or lighting, or both](#backdrop-or-lighting-or-both)
- [How it saves](#how-it-saves)
- [One environment per scene](#one-environment-per-scene)
- [Balancing it against your lights](#balancing-it-against-your-lights)

## Adding one

Press **Tab** in the root graph, beside your `geo` containers, and add an **Environment**. It takes
no wires and produces none: the scene builder reads it straight off the node, the same way it reads
the light and camera nodes.

Then use **Select File** on the HDRI parameter and choose a Radiance `.hdr` or an `OpenEXR` `.exr`.
Both are decoded on the CPU, so a large environment does not block the frame while it loads.

The moment it cooks, every material in the scene changes at once. That is expected: an HDRI
supplies both the ambient light and the reflections, so it is the single biggest lever on how a
scene reads.

## The parameters

| Parameter | What it does |
|---|---|
| **HDRI** | The image itself. `.hdr` or `.exr`. |
| **Rotation** | Spins the environment around the vertical axis, in degrees. |
| **Intensity** | Scales how much light the environment casts, leaving the visible sky alone. |
| **Background** | Whether the environment also claims the backdrop. Keep or HDRI Sky. |

**Rotation** moves the visible sky and the lighting it casts together, which makes it the fastest
way to place a highlight. If a reflection is falling in the wrong place on a curved surface, turn
the environment rather than moving a light.

**Intensity** at 1 is the image as it was authored. It scales the light without touching the
backdrop, which is how you keep a sky readable behind the subject while dialling the key it throws
up or down.

## Backdrop or lighting, or both

**Background** decides whether the environment is visible as well as illuminating.

- **Keep** lights from the HDRI but leaves each viewport's own background alone. This is what you
  want for a product shot on white: studio lighting from a real environment, over a clean
  backdrop.
- **HDRI Sky** draws the image itself behind the scene.

Solid and gradient backdrops stay per-viewport, set from the pane toolbar's Background control, so
this parameter never fights that one. With Keep selected, each pane keeps whatever backdrop it was
already showing.

## How it saves

The environment is identified by the SHA-256 of its bytes rather than by its path. That has one
consequence worth knowing: **a saved scene embeds a copy of the image**, so it still opens on
another machine, and still opens after you have moved or deleted the original file.

It also means two nodes pointing at the same image cost one copy in the file, not two.

An environment saved this way reloads identically, on the web shell and on the desktop. Opening a
`.slxy` on the desktop restores the environment along with everything else; see
[Opening Scenes On The Desktop](Opening-Scenes-On-The-Desktop).

## One environment per scene

There is exactly one environment. If a graph holds more than one Environment node, the first in
document order wins and the rest are ignored. Bypassing the winning node falls through to no
environment rather than to the next one.

An Environment node also takes precedence over an HDRI loaded through the viewport's own control.
That control stays available for scenes that have no Environment node, which is what makes it
possible to try an HDRI quickly before committing it to the document.

With no file staged, the node asserts no environment at all. It does not go black: the viewport
keeps whatever background and procedural sky it already had.

## Balancing it against your lights

An HDRI is a light source, and it competes with the ones you placed. Two habits help:

1. **Set the environment first, then the key.** An environment fills the whole scene, so a key
   light dialled against no environment is almost always too strong once one arrives.
2. **Use environment Intensity rather than dimming every light.** One number moves the whole
   ambient contribution, and it leaves the visible sky where it is.

Since v0.8.2 light intensity is linear and consistent rather than arbitrary, so a light and an
environment balanced by eye in one scene transfer to the next. See
[Node Reference](Node-Reference#directional_light) for what the intensity numbers mean.

## Where to go next

- [Principled Materials](Principled-Materials), because transmission and clearcoat both reflect
  the environment and neither reads properly without one.
- [Colour Grading](Colour-Grading) for the camera-owned look over the finished image.
- [Node Reference](Node-Reference#environment) for the parameter table.
