← [Home](Home)

`copy_to_points` and `array` both have a **Copy Mode** parameter with two settings, Instance and
Bake. It decides whether the copies are real geometry or placements of one prototype.

This is not a fast path and a slow one. It is the difference between copying and instancing, and
the two answer different questions. This page is about which one to pick.

## Table of contents

- [The short version](#the-short-version)
- [What Instance costs you](#what-instance-costs-you)
- [Nodes that bake automatically](#nodes-that-bake-automatically)
- [Nodes that keep the instances](#nodes-that-keep-the-instances)
- [Validation and export](#validation-and-export)
- [The eight-million ceiling](#the-eight-million-ceiling)
- [Scenes made before v0.8.2](#scenes-made-before-v082)

## The short version

**Instance** keeps the input once and carries a transform per copy. Ten thousand copies of a
five-thousand-triangle rock cost five thousand triangles rather than fifty million, so the copy
count stops being the number you budget against. It is the default for a new node.

**Bake** makes every copy real. It is what you choose when the copies have to be edited
afterwards, and it is no harder to author.

| You want to | Use |
|---|---|
| Scatter thousands of anything and keep it interactive | Instance |
| Delete, move or reshape individual copies | Bake |
| Run a wrangle that varies per copy | Bake |
| Boolean one copy against something else | Bake |
| Fill a landscape with dressing you will never touch again | Instance |

## What Instance costs you

In Instance mode, downstream nodes are handed the prototype and the placements, never the
individual copies. **Those copies do not exist as geometry.** There is no attribute edit on copy
4,271, no boolean against one instance, and no deleting the third one from the left.

That is the whole trade, and it is a semantic one rather than a performance one. A node that needs
to address a copy cannot, because there is nothing there to address.

## Nodes that bake automatically

Solarxy does not leave you stuck. A node that genuinely needs real triangles bakes the instanced
input itself and posts a warning naming how many placements it baked, so the cost never arrives
without a word:

`array`, `scatter`, `transform`, `mirror`, `delete`, `displace`, `bounds`, `edges_to_geo`,
`points_from_geo`, both inputs of `copy_to_points`, and the whole attribute family
(`attribute_create`, `attribute_copy`, `attribute_promote`, `attribute_randomize`,
`attribute_wrangle`, `attribute_from_image`).

The warning is the thing to watch for. If you set Instance to keep a scatter cheap and then wire a
`transform` after it, the transform bakes it and the saving is gone. **Put the transform on the
template, before the copy, rather than on the result after it.** The same rule applies to anything
else on that list: do it upstream of the copy where it costs one prototype's worth of work.

## Nodes that keep the instances

`merge` and `subdivide` carry the placement list through, as do the pass-through nodes: `material`,
`switch`, `null`. So a scatter can be merged with other geometry, or assigned a material, without
losing its instancing.

`subdivide` is the interesting one. Subdividing the prototype subdivides every copy, and the
result is the same as subdividing after baking, so it costs one mesh instead of ten thousand.
`merge` keeps placements per mesh, which is why merging a scatter's prototype with the surface it
was scattered over leaves the prototype instanced and the surface alone.

## Validation and export

Both do the right thing, and neither changes what flows downstream.

**Validation** walks real triangles, so a `validate` node bakes an instanced input **for the
analysis only** and warns that it did. The geometry port still passes the original through, still
instanced, so validating a scatter does not silently un-instance everything after it. What you get
is an honest triangle count for the whole scatter rather than for one rock.

**Export** bakes on the way out. A file has no notion of a placement list, so writing one copy of a
ten-thousand-copy scatter and calling it a successful export is not an option. Your `.obj` or
`.glb` contains every copy.

The consequence is worth planning around: a scatter that is comfortable in the viewport at
Instance can still be too large to export or to validate. Those two operations pay the full
triangle count.

## The eight-million ceiling

Both copy operations refuse to produce more than eight million primitives, and the refusal happens
before anything is allocated rather than after you run out of memory.

In Bake mode that ceiling counts every copy. In Instance mode it counts the prototype once, which
is why a scatter that is refused in Bake often places happily as instances. The error message names
the mode you are in and the way out, so it never advises "use fewer objects" when switching modes
would solve it.

## Scenes made before v0.8.2

Instance became the default for newly placed nodes in v0.8.2. Every node in a document saved
before then is **pinned to Bake by the migration**, explicitly rather than by inheriting the new
default.

That is deliberate. Bake was not a preference those nodes expressed; it was the behaviour their
authors saw and built the rest of the graph around. Left to inherit the new default, a saved scene
would open with its copies collapsed into one prototype and every downstream node reading
something different, with nothing on screen to say why.

So an old scene opens exactly as it did. If you want the saving, switch Copy Mode on the node
yourself, and check for the bake warnings described above.

## Where to go next

- [Node Reference](Node-Reference#copy_to_points) and
  [Node Reference](Node-Reference#array) for the full parameter tables.
- [Node Reference](Node-Reference#scatter) for producing the point cloud in the first place.
- [Attribute Wrangle](Attribute-Wrangle) for the per-copy variation that needs Bake, and for
  `@pscale`, which varies instanced copy size without one.
