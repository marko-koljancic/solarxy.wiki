← [Home](Home)

What the path tracer does not do, stated plainly. Every entry here is a deliberate boundary
with a reason, not a defect waiting to be filed, and knowing where the edges are is worth more
than discovering them halfway through a shot.

For what it does do, see [Path-traced rendering](Path-Traced-Rendering).

## Table of contents

- [Points and poly-lines are not traced](#points-and-poly-lines-are-not-traced)
- [A caustic resolves slowly](#a-caustic-resolves-slowly)
- [Glass is an approximation](#glass-is-an-approximation)
- [Blended transparency converges rather than resolving exactly](#blended-transparency-converges-rather-than-resolving-exactly)
- [Emissive materials are not lights](#emissive-materials-are-not-lights)
- [The practical scene ceiling](#the-practical-scene-ceiling)
- [The denoiser has no depth guide](#the-denoiser-has-no-depth-guide)
- [Area lights are not geometry](#area-lights-are-not-geometry)
- [The browser's own limits](#the-browsers-own-limits)
- [A seed repeats within a surface](#a-seed-repeats-within-a-surface)
- [No animation from the command line](#no-animation-from-the-command-line)

## Points and poly-lines are not traced

The tracer intersects triangles. A scene containing point clouds or poly-lines renders its
triangles correctly and omits the rest.

**It says so rather than leaving you to notice.** A traced render tells you what it dropped, at
the moment it starts rather than when it finishes, because that is while you can still do
something about it: the browser and the desktop raise a warning, and a headless render puts it
in its warnings and in its `--json` report.

```
the path tracer skipped 2 point clouds and 1 poly-line object because it
intersects triangles only; render with the rasterizer if they are the subject
```

Rasterize the scene instead if the points are the subject. The viewport draws them properly.

## A caustic resolves slowly

The bright pool a glass object throws onto a surface beneath it is real, and the tracer finds
it, but it finds it the slow way. Light that reaches that pool has been bent on its way there,
so the technique that connects a surface point straight to a light cannot deliver it: there is
no straight path to deliver. It arrives only by rays that happen to scatter through the glass
and then happen to reach the light, which is a small fraction of them.

What that means in practice is that a caustic is the noisiest thing in a picture and the last
part of it to settle. If a shot depends on one, give it more samples than the rest of the image
appears to need, and judge it after the render rather than from a preview.

The renderer does not cheat here, and that is a deliberate choice. A surface beneath glass is
lit by the light that actually reaches it and by nothing else, so a caustic that is still noisy
is an unfinished render rather than a wrong one. Bidirectional path tracing and photon-based
methods are the established ways to resolve this transport quickly; none of them is in this
release.

## Glass is an approximation

Transmissive surfaces refract, carry light through, bend what is behind them, cast a shadow
shaped by their geometry, and reflect the share Fresnel says they should at every angle,
including total internal reflection inside a solid. The response is a real microfacet
transmittance function whose sampler and whose probability density are derived from each other,
so what glass returns is measured against theory rather than tuned to look right.

What remains approximate is narrower than it used to be, and it is worth naming exactly.
Multiple scattering between microfacets is not restored, so a very rough transmissive surface
loses a little of the light it should eventually pass, and loses more of it the rougher it gets.
Absorption inside a solid follows a single colour and distance rather than a wavelength-varying
spectrum, so coloured glass tints correctly but does not disperse: there is no rainbow at the
edge of a prism, because the index of refraction does not vary with wavelength.

**The viewport and the tracer disagree most about this material**, more than about any other.
The viewport refracts the environment image only, so glass shows you the sky; the tracer
carries light through to whatever is actually behind. Judge glass from a render.

## Blended transparency converges rather than resolving exactly

A surface authored with blended alpha, which is how older glTF assets commonly fake glass,
renders with its authored opacity in a traced still. The tracer resolves the blend
stochastically: each sample either passes through the surface or hits it, in proportion to
its opacity, and the mix converges as samples accumulate. At low sample counts a blended
surface is therefore slightly noisier than the opaque surfaces beside it; it settles with
the rest of the image. Alpha-masked cutouts are exact at every sample count.

## Emissive materials are not lights

A material with an emissive colour glows: it is visible, and a ray that happens to hit it
picks up its light. What it does not do is participate in light sampling, so the renderer
never deliberately traces toward it.

In practice a glowing surface lights its surroundings only by chance, which converges very
slowly and looks like noise concentrated near the glow. **Use a light for light.** A rect area
light is the right tool for a glowing panel, and the Cornell Box sample says so in a note node
for exactly this reason.

## The practical scene ceiling

A few million triangles. The limit is memory rather than speed: vertex attributes dominate,
and a scene beyond roughly that size will not fit in a browser tab's budget.

The command line reaches further than the browser does, having a whole machine's memory rather
than a tab's, but the same shape of limit applies.

## The denoiser has no depth guide

The filter steers by albedo and normal but not by depth, and it cannot have one: the hardware
grants four storage textures per shader stage and the accumulator's ping-ponged pairs spend
all four.

Where it shows: two surfaces that share a colour and a facing direction across a depth
discontinuity, such as a floor seen past the edge of a table above it. The filter reaches
across the edge there where a depth guide would have stopped it.

Turn denoising off and raise samples if a shot lands on that case.

## Area lights are not geometry

A rect area light emits and importance-samples beautifully, and it is invisible to everything
else: it receives no bounce light and it occludes nothing. A ray passes through the panel as
if it were not there.

For most shots this is invisible. In a closed box lit by a ceiling panel, a purist would
notice that the panel itself is not lit from below and casts no shadow of its own.

## The browser's own limits

- **Float stills are capped at 16 megapixels.** The eight-bit path keeps the full range. A
  float image is held in the tab's memory before it is encoded, at roughly ten times the cost
  per pixel, and a stated limit beats an allocation failure that takes the tab with it. Render
  larger floats from the command line, which has no such cap.
- **Auxiliary passes are a path-traced feature.** Albedo, normal and depth are produced by
  the tracer and by nothing else, so a rasterized render offers the beauty alone rather than
  three empty rows. Ask for them on the render node, or with `solarxy-cli render --aov`.

The desktop renders the same picture and writes the same two formats, but has no node graph
to author a scene in. See [Opening scenes on the desktop](Opening-Scenes-On-The-Desktop).

## A seed repeats within a surface

`--seed` makes a traced render bit-reproducible for a given scene, size, sample count and
device, on the surface that rendered it: run the same command twice and the files match byte
for byte, which is what makes a render check in CI possible.

What it does not promise is that the command line and the browser produce the same bytes from
the same seed. The two pace themselves differently, for reasons that are each sound on their
own surface: the browser accumulates one sample per animation frame so the page stays
responsive, and the terminal accumulates in chunks of eight because it has no frame to pace
against. Floating-point summation is not invariant to how the samples are grouped, so the two
images differ slightly wherever the picture is lit. Measured on the bundled Cornell box at
matched settings: background pixels are byte-identical, and the lit subject differs by a mean
of 1.37 of 255.

Compare a render against a render from the same surface. A regression check that mixes
surfaces is comparing the grouping of a floating-point sum, not the picture.

## No animation from the command line

The render command renders one frame. There is no frame range and no turntable sequence,
because that needs a time concept the command line can advance and the runtime clock has only
recently settled.

The browser can export a turntable; see [Publishing a scene](Publishing-A-Scene).
