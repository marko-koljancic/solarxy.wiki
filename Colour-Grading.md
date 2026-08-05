← [Home](Home)

Since v0.8.2 a camera carries a **look**: exposure, a tone map choice, lift, gamma and gain, and
two lookup table slots. The look belongs to the camera rather than to the viewport, so it travels
with the shot. Point another pane at the same camera and it grades the same way; save the scene
and the grade comes back with it.

Before this, a viewport had exposure and a tone map switch and that was the whole toolkit.

## Table of contents

- [Where the controls are](#where-the-controls-are)
- [The order things happen in](#the-order-things-happen-in)
- [Exposure](#exposure)
- [Tone map](#tone-map)
- [Lift, gamma, gain](#lift-gamma-gain)
- [The two LUT slots](#the-two-lut-slots)
- [Loading a table](#loading-a-table)
- [Panes without a camera](#panes-without-a-camera)

## Where the controls are

Select a **Camera** node and open the **Look** tab in the parameter panel. It has three subgroups:
Tone (exposure and the tone map), Grade (lift, gamma, gain), and Lookup tables (the two slots and
their strengths).

The look applies in any pane locked to that camera. A pane not looking through a camera keeps its
own exposure and tone map, set from the pane toolbar's **Display > Look...** dialog.

## The order things happen in

The composite pass runs in this order, and knowing it explains most of what follows:

```
HDR  ->  exposure  ->  [Pre-Tonemap LUT]  ->  tone map  ->  [Look LUT]  ->  lift/gamma/gain  ->  screen
```

Everything before the tone map works on scene light, which has no upper bound. Everything after it
works on a finished picture in the range a screen can show. That single boundary is why there are
two LUT slots rather than one.

## Exposure

A linear multiplier on the whole image before tone mapping, so 2 is one stop brighter and 0.5 one
stop darker.

**This is the first control to reach for when a render is broadly too dark or too bright**, ahead
of touching light intensities, because it moves the exposure of the shot rather than the lighting
of the scene. Changing every light to fix a dark render is how a lighting rig stops being portable.

## Tone map

How high dynamic range is brought down to what a screen can show. Five choices:

| Setting | What it does |
|---|---|
| **Inherit from pane** | Leaves the pane's own choice alone. The default. |
| **None (clip)** | No curve. Values above 1 are clipped. |
| **Linear** | Clipped, like None. |
| **Reinhard** | A simple compressive curve. |
| **ACES Filmic** | A film-like curve with a shoulder. |

Inherit is the default so that adding a camera to an existing scene never silently restyles it.

**Set it to None when the Pre-Tonemap LUT below carries a full tone transform**, because applying
both would tone map the image twice. This is the single most common way to get a grading setup
wrong, and it is covered in the LUT section.

## Lift, gamma, gain

The classic three-way grade, per channel, applied after tone mapping. They are named in that
reading order but evaluated as gain, then lift, then gamma: gain scales, lift raises the floor,
gamma bends what is left.

**Lift** raises or lowers the darkest part of the image by addition, so it moves the shadows far
more than the highlights. Positive values lift blacks towards grey for a faded or filmic base;
negative values crush them. This is what separates it from gain.

**Gamma** bends the midtones without moving black or white. Above 1 brightens them, below 1 darkens
them. Reach for it when an image's ends are right and its middle is not, or when a colour cast sits
in the midtones rather than across the whole frame. 1 is neutral.

**Gain** multiplies each channel, which moves the highlights most and leaves black at black. Use it
to set the white point, or to warm and cool an image by pushing the red and blue channels apart.

All three are per-channel, so each one is also a colour control, not only a brightness control.

## The two LUT slots

Both take a `.cube` file. They are not interchangeable, and a table loaded into the wrong one will
look wrong rather than subtly different.

**Pre-Tonemap LUT** is applied **before** tone mapping, on log-encoded scene light. This is the
slot for a full tone transform such as ACES or AgX, which replaces the tone mapper rather than
decorating it. Set Tone Map to None when you load one here.

**Look LUT** is applied **after** tone mapping, on the finished image. This is the slot for the
look LUTs people already own from a grading suite, which are authored against a display-referred
picture. A tone transform belongs in the slot above and will look wrong in this one.

Each slot has its own strength:

- **Pre-Tonemap Amount** is mostly useful for checking what the table is doing by sliding it off
  and on. A tone transform is usually wanted at full strength.
- **Look Amount** is routinely dialled back. A look at half strength is a common way to keep its
  character without its full contrast.

If you are unsure which slot a table belongs in, ask what it was authored against. A table built to
map camera log footage to a display goes in the first slot. A table built to restyle an image that
already looks correct goes in the second.

## Loading a table

Click **Select File** on the slot and choose a `.cube` file.

`.cube` is the only LUT format supported in this release. A `.3dl` or a PNG-strip LUT gets an error
rather than a conversion.

Like every other asset in Solarxy, a table is identified by the hash of its bytes rather than by
its path, so a saved scene embeds a copy and still opens once the original file has moved. Two
cameras using the same table cost one copy in the file.

## Panes without a camera

A pane that is not locked to a camera has a look of its own: exposure, tone map, and lift, gamma
and gain, from **Display > Look...** on the pane toolbar. It has no LUT slots, because a table is a
document asset and a free pane is not a document object.

When a pane does look through a camera, the camera's values win. The one exception is the tone map,
where Inherit means exactly that: the pane's own tone mapper is left alone and the camera supplies
everything else.

## Where to go next

- [Node Reference](Node-Reference#camera) for the parameter table, including the framing gate and
  the rest of the camera.
- [Scene Environment](Scene-Environment), because an environment is usually the thing you are
  grading against.
- [Principled Materials](Principled-Materials) for the surface side of how an image reads.
