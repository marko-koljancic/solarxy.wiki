← [Home](Home)

A Principled surface in Solarxy is more than base colour, metallic and roughness. Since v0.8.2 it
also carries the layers that make glass glass and velvet velvet: transmission, clearcoat, sheen,
iridescence, specular and anisotropy. They import from `.glb`, they can be authored by hand, they
shade in the viewport, and they export back out.

Before v0.8.2 those properties were dropped silently on import. A car's lacquer arrived as plain
gloss, a wine glass as a tinted solid. This page is about what changed and how to use it.

For the exhaustive parameter table with every default and range, see
[Node Reference](Node-Reference#principled). This page is the narrative version.

## Table of contents

- [Where the parameters are](#where-the-parameters-are)
- [Glass and liquids](#glass-and-liquids)
- [Coated surfaces](#coated-surfaces)
- [Fabric](#fabric)
- [Iridescence](#iridescence)
- [Specular and anisotropy](#specular-and-anisotropy)
- [What the viewport approximates](#what-the-viewport-approximates)
- [Texture maps for these properties](#texture-maps-for-these-properties)
- [Round-tripping through glTF](#round-tripping-through-gltf)

## Where the parameters are

Add a **Material Network** (`matnet`) at the scene level, dive in, and add a **Principled**
surface. Its parameter panel has three tabs beyond the general ones:

- **Base** is what you already know: base colour, metallic, roughness, emissive.
- **Surface** holds the layers over that base, in four labelled groups: Clearcoat, Sheen,
  Iridescence, and Specular and anisotropy.
- **Volume** holds transmission and the absorption behind it.

Several parameters only appear once the thing they belong to is switched on. Clearcoat Roughness
appears when Clearcoat is above zero, the film parameters when Iridescence is, and the whole
absorption group when Transmission is. That is deliberate: a panel showing thirty controls, of
which twenty do nothing, is harder to read than one that shows what is live.

Every one of these is an ordinary parameter, so it takes an expression, undoes, copies, and saves
in the `.slxy` like any other.

## Glass and liquids

**Transmission** is how much light passes through the surface rather than scattering back off it.
0 is opaque, 1 is fully transmissive. This is not the same as alpha: alpha makes a surface partly
absent, while transmission keeps the surface and its reflections and lets light through it.

**IOR** is the index of refraction, and it matters whether or not the surface transmits, because
it also drives how much light reflects at a glancing angle. 1.5 is window glass and is the value
every surface used implicitly before this parameter existed. Water is about 1.33, diamond about
2.42.

Colour in glass comes from absorption, not from the surface. **Thickness** says how far light
travels through the interior in world units, and **Attenuation Colour** and **Attenuation
Distance** say what it becomes on the way. This is why a sheet of thick green glass is green at
its edge and nearly clear at its face: the colour is a property of the distance travelled.

A practical starting point for a drinking glass:

| Parameter | Value |
|---|---|
| Transmission | 1.0 |
| IOR | 1.5 |
| Roughness | 0.0 |
| Thickness | the wall thickness in scene units |
| Attenuation Distance | 0 for water-clear, a small value to tint |

Attenuation Distance defaults to 0, which disables absorption entirely. That is why a surface you
have just made transmissive starts out water-clear rather than muddy.

Thickness 0 means thin-walled: a soap bubble, or a window pane with no volume behind it.

## Coated surfaces

**Clearcoat** is a thin glossy layer over everything else, the lacquer on a car panel or the
varnish on wood. The coat adds its own reflection and dims what is under it by whatever it
reflects away, so a coated surface reads slightly darker as well as shinier.

**Clearcoat Roughness** is what makes the coat worth having as a separate layer. A rough, worn
base under a mirror-smooth lacquer is a combination one roughness value cannot express: with a
single roughness you have to choose between the scratched paint and the glossy finish over it.

## Fabric

**Sheen Colour** is the soft retroreflective rim that cloth has, brightest where the surface turns
away from you. It starts at black, which means no sheen, rather than at white. Velvet, satin and
brushed cloth are what it is for.

**Sheen Roughness** sets how wide that band is. Low keeps it a tight rim at the silhouette; high
spreads it across the whole surface for a dusty, powdery look.

## Iridescence

**Iridescence** is thin-film interference: the shifting colours of a soap bubble, an oil slick, or
anodized metal. The hue depends on viewing angle and on the film's thickness, so it moves as the
camera moves. That motion is the effect.

**Film IOR** is the index of refraction of the film itself, not of the surface under it, and it
sets how saturated the interference colours are.

**Film Thickness Min** and **Max** are in nanometres, and **Max is the dial that chooses which
colours appear**. A few hundred nanometres is where visible light interferes, and sweeping it walks
the whole rainbow. Min only comes into play when a thickness map varies the film across the
surface, which Solarxy does not shade; see below.

## Specular and anisotropy

**Specular** scales the reflectance a dielectric has when you look straight at it, the value IOR
derives. Lowering it dulls a surface's reflections without making it rougher, which roughness
alone cannot do. It has no effect on metals, whose reflectance is the base colour.

**Specular Colour** tints that same head-on reflectance. White is untinted and is what almost
every real dielectric wants. It exists for the ones that do not, and for matching a reference
authored with it.

**Anisotropy** stretches the specular highlight along one direction instead of leaving it round:
brushed metal, hair, the bottom of a saucepan. It follows the surface's tangents, so it needs UVs
to point anywhere meaningful. **Anisotropy Rotation** turns the stretch direction within the
surface, for when the brushing runs across the UVs rather than along them.

## What the viewport approximates

Solarxy's interactive viewport is a raster renderer, and three of these layers are analytic
approximations in it rather than simulated ones: clearcoat, sheen and iridescence. They read
correctly and respond to light and camera the way you expect, but they are not path-traced.

Transmission has a sharper limit worth knowing before you build a shot around it. **It refracts
the environment, not the objects behind the surface.** Glass reads correctly against an
environment and shows nothing of what is actually behind it. A bottle in front of a wall will not
show a distorted wall through itself. If your shot depends on that, the environment is what to
compose against; see [Scene Environment](Scene-Environment).

## Texture maps for these properties

Every one of the properties on this page is a **single value across the whole surface**. There is
no map slot for clearcoat, sheen, iridescence, specular, anisotropy, transmission or thickness, so
you cannot paint a coat onto part of an object and leave the rest bare.

This is a platform limit rather than a scheduling one. A material's twelve extension texture slots
need seven texture bindings and the main shading pass has six left of the sixteen that browsers
guarantee, so they do not fit without dropping something already there.

The maps still **round-trip**, which is the part that matters for delivery. A vendor `.glb` with a
clearcoat map imports with the map intact and exports with it intact; it is simply not shaded in
the viewport and not editable. Nothing is lost from the file.

The parameters that mention a map in their help behave accordingly. Film Thickness Min only
matters once a thickness map varies the film across the surface, so with no map the maximum is
used everywhere.

## Round-tripping through glTF

Nine `KHR_materials_*` extensions are read on import and written on export, so a material
authored elsewhere arrives intact and a material authored in Solarxy leaves intact:

`ior`, `transmission`, `volume`, `specular`, `clearcoat`, `sheen`, `iridescence`, `anisotropy`,
and `emissive_strength`, alongside the `unlit` extension that predates them.

A viewer that does not understand an extension falls back to the base metallic-roughness surface,
which is what the extensions are designed for. Nothing is lost from the file.

## Where to go next

- [Node Reference](Node-Reference#principled) for every parameter, default and range.
- [Scene Environment](Scene-Environment), because transmission and clearcoat both reflect the
  environment and neither reads properly without one.
- [Colour Grading](Colour-Grading) for the camera-owned look that sits over the whole image.
