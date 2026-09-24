← [Home](Home)

All releases are available on the [GitHub Releases](https://github.com/marko-koljancic/solarxy/releases) page. Pre-built artifacts cover Windows (x86_64), macOS (Apple Silicon + Intel), and Linux (x86_64). Native install channels - Homebrew Cask, winget, MSI, AppImage, shell / PowerShell installers - are listed in [Installation](Installation).

To get notified of new releases, click **Watch → Custom → Releases** on the [repository](https://github.com/marko-koljancic/solarxy).

This page is the **single source of truth for Solarxy's changelog**. There is no in-repo `CHANGELOG.md` - release-note authoring lives here.

## v0.10.0 - The desktop studio (September 2026)

The desktop application stops being a viewer that can open a scene and becomes
the same studio the browser is. It has a node canvas, a parameter panel for
every node, and the panels that go with them; you can build a scene in it,
save it, and open it in the browser, or the other way round, and get the same
document either way.

That is the release in one line, and the rest of it follows from taking it
seriously: if the two are one product, then a menu, a key or a panel that
differs between them is a defect rather than a detail. Most of the work below
is closing those.

### The desktop becomes an authoring tool

- **A node canvas.** Add nodes, wire them through typed ports, dive into a
  container and come back, rename, bypass, set the display flag. The same
  graph, drawn the same way, with the same node art the browser draws.
- **A parameter panel** for every parameter type, with the tabs, the
  expression lane and the precision drag the browser has.
- **Five more panels**: the staged assets and a preview of one, the image
  network's output, the attributes of what you are looking at, and every text
  snippet in the document.
- **The scene tree** replaces the Outliner and the Node Tree, and shares one
  current context with the canvas, so a dive made in either is where the other
  is looking.
- **Authoring, end to end**: save and Save As, autosave with recovery after a
  crash, an unsaved-changes guard in front of everything that would lose your
  work, undo and redo, copy and paste, and nine worked sample scenes.

### Review, and looking at things

- **Review works on any scene**, not only beside a model file. The notes live
  in the document, so one `.slxy` carries the scene, its assets and the whole
  review conversation.
- **A traced viewport pane.** Any pane can show the path tracer, converging
  while the pane is still.
- **Per-pane look**: exposure, tone mapping and the grade, per pane, so a split
  view can compare two of them. The editor is modeless, one window per pane.
- **A turntable export** writes an image sequence frame by frame.
- **Seven bracketed menus per pane**, the browser's, covering view mode,
  inspection, override, projection, camera, the standard views and display.

### The two shells read the same

- **The same menus.** Five global menus with the same entries in the same
  order, four panel bars, and a viewport context menu of eleven.
- **The same keys.** One binding table, three scopes resolved by where the
  pointer is, and a shortcuts reference generated from that table on both
  shells rather than typed.
- **The same words.** Panel titles, filter labels, empty states and the
  wording of a menu entry, held together by tests that read the other shell's
  source rather than by anyone remembering.
- **Two keys that did nothing now work in the browser.** The platform open key
  was advertised in its File menu and bound to nothing. Delete and Backspace
  deleted a selection but appeared in no menu and no reference.
- **A first-run tour** on the desktop, the browser's three tours, replayable
  from the Help menu.

### Arrangements

- **Six built-in arrangements** (Default, Modeling, Review, Technical, LookDev,
  UV / Texturing) plus your own, saved by name. Switching one moves panels and
  never touches the document.
- **A new installation opens looking like the browser**: three panels, with
  every other one a toggle away.

### Behind it

- **The context vocabulary takes the field's names**: object, geometry,
  material and image networks. Scenes saved before this release open and are
  migrated on the way in, with nothing lost.
- **The interface derivation has one implementation.** How a node and its
  parameters are presented is decided once, in Rust, and read by both shells.
- **The scene file is at schema 2**, and every scene the previous releases
  wrote still opens.

### Removed

- The Sidebar, the Console, the status bar, the update dialog, fullscreen, and
  the custom-background editor. Each was a desktop surface the browser has no
  counterpart for; what they carried lives in the per-pane menus, the
  preferences modal, or the terminal log.
- `--mode preferences` and `--mode docs` were already gone; preferences are in
  the GUI dialog and the documentation is this wiki.

## v0.9.0 - Path-traced rendering (September 2026)

Solarxy grows a second renderer. The viewport draws each pixel once and
approximates where the light came from; the new one follows light through the
scene and lets it bounce. Colour bleeds off a red wall onto a white floor, a
small light casts a shadow with a soft edge, a mirror reflects the room rather
than the sky, and glass bends what is behind it.

The command line becomes a first-class render surface at the same time, with
exit codes a build system can branch on, so a render can be a step in a
pipeline rather than something a person does.

A still can also leave with nothing behind it, as an element to composite rather
than a finished picture, and lights stop being things you can only reach through
the parameter panel: they are drawn in the viewport, and you can grab them.

### A second renderer

- **Global illumination.** Light that has bounced off something else before
  reaching a surface is computed rather than approximated. This is what
  produces colour bleeding, and it is the difference the Cornell Box sample
  exists to show.
- **Soft shadows with the right shape.** A shadow's softness comes from the
  size of the light that cast it. Reach for a **rect area light**: it is the
  one kind the tracer both intersects and importance-samples, which is what
  makes its shadow soft instead of noisy.
- **Depth of field, traced rather than faked.** Set a camera's F-Stop above
  zero and the aperture is integrated over properly. A Focus Distance of zero
  means the camera focuses on whatever it is aimed at, so aiming a camera also
  focuses it.
- **An unbounded light count.** The viewport binds eight; a traced render reads
  every light in the scene.
- **An edge-aware denoiser**, steering by the albedo and normal recorded while
  tracing, so it removes noise without smearing across the edge between two
  surfaces. On by default for the viewport preview, off by default for a still.
- **A traced viewport preview.** Any pane can show the tracer from its Display
  menu. It converges while the pane is still and starts over when the camera
  moves.

### Rendering a still

- **From the browser**, press Render on a `render` node. The image arrives in
  tiles, the panes never move, and Escape cancels the render rather than
  closing the dialog.
- **The picture refines while it renders** rather than appearing at the end. A
  traced render shows something within the first few chunks and improves from
  there, so you can tell early whether the shot is the one you wanted.
- **Pan and zoom it while it converges.** Drag to move, scroll to zoom at the
  cursor, and Fit and 100% both land where they say. The tiles keep arriving in
  the right places underneath.
- **Albedo, normal and depth are selectable in the browser**, not only written
  by the command line. Switch pass while the render is still running. A pass
  nobody asked for says what would produce it, and a rasterized render offers
  the beauty alone rather than three empty rows, because it has nothing else to
  give.
- **Elapsed and remaining, reading the same way in every shell.** The estimate
  is weighted by tile area, so it does not run long at the end of a tiled render
  where the last column and the bottom row are narrower than the rest.
- **Save it as PNG or as 32-bit float EXR**, in either the scene-linear or the
  display-referred space, the same two the command line offers with the same
  default. The format is chosen before the render starts, because it decides
  what the renderer reads back.
- **From the desktop**, Render then Render Still, on a scene or on a model you
  opened, writing the same two formats.
- See [Rendering a still](Rendering-A-Still) for the workflow and
  [Path-traced rendering](Path-Traced-Rendering) for what the renderer is doing.

### Controls for the shot you are actually making

The `render` node carried four quality presets and two numbers for the size. It
now carries what a real shot needs, grouped as the four decisions rather than as
a wall of fields: Render is the shot, Quality is how long you are willing to
wait, Denoise is what happens to the grain that is left, and Output is what
leaves besides the picture.

- **Named output sizes, and an orientation that turns them.** HD, UHD 4K and 8K,
  the two DCI sizes, square and 5:4, and A4, A3 and Letter at 300 dpi. Every
  entry states its own pixel size, so nothing here depends on a dots-per-inch
  setting the renderer would ignore. Custom is still there and is still the
  default.
- **An exact sample count beside the presets**, for a scene that is not where
  the four presets are. The wide steps stay for everything else, because most
  shots want one of four answers rather than a number to pick.
- **A bright sample limit, and a seed.** The limit clamps the rare very bright
  indirect sample that arrives as a lone white speckle; the seed makes a render
  repeat exactly on the surface that produced it.
- **Six values that steer the denoiser**, plus a strength and a sample count to
  stop after, so the filter can be tuned to a scene rather than accepted as it
  comes.

### Rendering with nothing behind it

- **A render can be asked for with no background**, so a still arrives as an
  element to composite rather than as a finished picture. The environment still
  lights the scene and still appears in reflections; it is simply not
  photographed into the frame.
- **The matte is real rather than a colour key.** Opaque where the camera found
  a surface, clear where it found sky, and fractional along every silhouette, so
  an edge antialiases instead of staircasing. A mirror against the sky is
  opaque, because the camera did find a surface there. Both renderers honour it,
  and it survives exposure, the tone map, the grading slots and the grade.
- **Each format carries its own convention**, and the difference is deliberate:
  **floating-point files carry premultiplied alpha, eight-bit files carry
  straight alpha**. A compositor that honours each composites both identically
  over the same plate. A matte whose convention is unstated is one somebody
  composites wrong.
- **The render window shows a checker through it**, in the browser and in the
  desktop preview, and only there, so an opaque render still implies nothing.

### Lights in the viewport

- **Every light draws a marker**, at a constant size on screen, so one across
  the scene is no harder to find or click than one in front of you, and its
  shape says which of the six kinds it is. Click it to select it, exactly as you
  would click geometry. Markers switch off per pane and never appear in a
  rendered still.
- **Selected, a light takes the transform tools**, and the scene relights
  continuously as you drag rather than on release. A drag is one undo step, and
  Escape part way through puts the light back exactly.
- **A fifth tool, Aim**, moves the point a light points at rather than the light
  itself, so a spot swings to follow while its own position stays put.
- **Each light offers only the handles its parameters support.** A point light
  offers Move; a directional and a spot offer Move and Aim; a rect-area panel
  offers Move, Rotate and Scale, its size handles writing Width and Height in
  metres; an ambient or hemisphere light offers none, having no position to
  move. A tool that would write nowhere greys out rather than drawing a
  manipulator that does nothing.
- This is the browser app; the desktop viewer gains it with its node canvas.

### The command line renders

- **`solarxy-cli render scene.slxy --out shot.png`**, and everything the render
  needs comes from the scene's own `render` node. Flags override it one value
  at a time.
- **Exit codes are meaningful**: 0 success, 1 usage, 2 input, 3 the scene, 4 no
  GPU, 5 device, 6 interrupted, 7 output. A flag that cannot take effect is
  refused rather than ignored.
- **Standard output is data.** Progress goes to standard error, so the image
  can go down a pipe and `--json` can be read by the next step.
- **Auxiliary passes** with `--aov albedo,normal,depth`, written beside the
  image as 32-bit float EXR.
- **Watch it converge** with `--tui` for a terminal dashboard, or `--watch` for
  a window.
- Full reference: [Render Command](Render-Command).

### A licence change

**From this release Solarxy is licensed under GPL-3.0-or-later.** Releases
through v0.8.2 were published under the MIT licence and stay MIT for anyone
holding them: that grant cannot be withdrawn, so this is a boundary rather than
a retroactive change.

An additional permission under section 7 of the GPL authorises distributing the
combined work with the graph-layout library the node canvas loads and with the
fonts the desktop and web builds carry, so no feature was removed to reach
licence compatibility. The permission is stated in the README and in
`THIRD-PARTY-NOTICES.md`, which also carries the notices for the MIT-licensed
work the renderer ports.

### Also in this release

- **A Cornell Box sample**, from File then Sample Scenes, with note nodes
  explaining why the light is an area light and why the preview and the still
  differ.
- **Bloom and occlusion strength controls** on both shells, and a denoise
  control for the traced preview.
- **A render tells you what it left out.** The tracer intersects triangles, so
  points and poly-lines are skipped, and it now says so when the render starts
  rather than leaving you to notice.

### Known limits

Read [Rendering limitations](Rendering-Limitations) before a big shot. In
short: points and poly-lines are not traced, a caustic is the noisiest thing
in a picture and the last part of it to settle, glass is an approximation in
the two specific ways that page names, emissive materials do not act as
lights, float stills from the browser are capped at 16 megapixels, and the
practical scene ceiling is a few million triangles.

## v0.8.2 - Rendering foundations (August 2026)

Five things the renderer got wrong, closed together. Imported materials lost
their glass and their coatings. The HDRI you lit with did not save with your
scene. A scatter of ten thousand objects allocated ten thousand real copies.
There was no colour grading at all. And light intensity was, by its own
documentation, arbitrary.

Alongside them, the analyze surface in the terminal stops being a scrolling
document and becomes a dashboard, and the desktop application learns to open
a scene authored on the web.

### Principled surfaces keep what they carry

- **Transmission, clearcoat, sheen, iridescence, specular and anisotropy**
  are real parameters on the Principled surface now. Glass is glass, a car
  panel has lacquer over the paint, and velvet has the soft rim that makes
  it velvet.
- **They survive import.** A `.glb` authored with `KHR_materials_transmission`,
  `_clearcoat`, `_sheen`, `_iridescence` or `_anisotropy` used to arrive as a
  flat opaque surface. Nine `KHR_materials_*` extensions are now read on
  import and written on export, so a vendor file arrives intact and leaves
  intact.
- **Transmission comes with a volume.** IOR, Thickness, Attenuation Colour and
  Attenuation Distance, which is why thick green glass is green at its edge
  and clear at its face.
- **What the viewport approximates, it says so.** Clearcoat, sheen and
  iridescence are analytic approximations rather than simulated layers, and
  transmission refracts the environment rather than the objects behind the
  surface. Both are stated in the parameter help.
- **No texture map slots for these properties**, and that is a browser limit
  rather than a deferral: the twelve extension texture slots need seven
  bindings and the shading pass has six left of the sixteen browsers
  guarantee. The maps still round-trip through import and export; they are
  simply not shaded or editable.

New page: [Principled Materials](Principled-Materials).

### Your lighting environment saves with the scene

- **An `environment` node**, dropped in the root graph beside your `geo`
  containers. Point it at a `.hdr` or an `.exr` and the environment is part
  of the document rather than part of the session. Close the tab, reopen the
  `.slxy`, and the lighting is still there.
- **Rotation and Intensity.** Rotation moves the visible sky and the light it
  casts together, which is how you place a highlight without moving a light.
  Intensity scales what it casts and leaves the sky alone.
- **Backdrop is a choice.** Keep lights from the HDRI and leaves each
  viewport's own background alone, for a product shot on white. HDRI Sky
  draws the image behind the scene.
- **The image travels with the file.** Identity is the hash of the bytes, so a
  saved scene embeds a copy and still opens once the original has moved.
- `.hdr` and `.exr` decoding moved out of the renderer, so they are ordinary
  inputs now rather than something only the lighting path could read.

New page: [Scene Environment](Scene-Environment).

### Scatters stop allocating

- **Copy Mode on `copy_to_points` and `array`.** Instance keeps the input once
  and carries a transform per copy, so ten thousand copies of a
  five-thousand-triangle rock cost five thousand triangles rather than fifty
  million. The renderer has had the instancing vertex layout since the
  beginning and had never used it.
- **Instance is the new default**, and it is a semantic choice rather than a
  fast path: downstream nodes see one prototype plus N placements, so there
  is no per-copy edit, no boolean against one copy, and no deleting the third
  one from the left. Bake is not deprecated and is not harder to author; it
  is what you pick when the copies have to be edited.
- **A node that needs real triangles bakes and says so.** Seventeen of them do,
  with a warning naming how many placements they baked, so the cost never
  arrives silently. `merge` and `subdivide` carry placements through, which
  means subdividing the prototype subdivides every copy for the cost of one.
- **Validation and export both do the right thing.** Validation bakes for the
  analysis only and passes the geometry through still instanced; export bakes
  on the way out, because a file has no notion of a placement list.

New page: [Bake Versus Instance](Bake-Versus-Instance).

### A camera carries a look

- **Lift, gamma and gain**, per channel, joining the exposure and tone map
  that were already there.
- **Two LUT slots, and they are not interchangeable.** The Pre-Tonemap slot
  takes a full tone transform such as ACES or AgX, applied to log-encoded
  scene light before tone mapping; set Tone Map to None when you load one
  there. The Look slot takes the display-referred look LUTs people already
  own from a grading suite. Each has its own strength.
- **`.cube` only** this release. A `.3dl` or a PNG-strip LUT gets an error
  rather than a conversion.
- **The look belongs to the camera**, not to the viewport, so it travels with
  the shot: point another pane at the same camera and it grades the same way.
  A pane not looking through a camera keeps its own exposure and tone map from
  Display > Look... and has no LUT slots.

New page: [Colour Grading](Colour-Grading).

### Light intensity means something

- **The shader stopped multiplying every light by a hidden constant.**
  Intensity is now linear and consistent: doubling the number doubles the
  light, and two lights an octave apart in the number are an octave apart on
  screen. A glTF light imported from another tool arrives at the brightness
  it was authored at rather than three times too bright.
- **Consistent, not calibrated.** There are still no lumens or watts behind
  the number. What changed is that a value authored anywhere else means the
  same thing here, because nothing is scaled behind your back on the way to
  the shader.
- **Existing documents are migrated**, so a scene authored before this renders
  identically after it. Four light types are rescaled; ambient and hemisphere
  are not, because they fold into the ambient term and never entered the
  per-light path the multiplier lived in.

### The analyze surface is a workspace

`solarxy-cli --mode analyze` used to open four flat tabs you could read one at
a time. It now opens a tiled terminal workspace: several panels visible at
once, arranged the way you want them.

- **Ten panel types and three presets**, with free arrangement, splitting,
  resizing and maximize, and the arrangement restored on the next run.
- **Facts the analyzer used to compute and throw away** now reach both the
  workspace and the plain text report: the triangle budget and asset
  category, real mesh names instead of `Mesh [2]`, the kind behind every
  validation issue, and degenerate face counts.
- **Two braille plots**, a model silhouette and a UV occupancy map, drawn from
  data already in memory, with a block-character fallback where braille is
  not available.
- **Four colour tiers and two glyph tiers**, so the rendering degrades to
  whatever the terminal can actually do. Colour never carries meaning alone:
  every severity has a glyph and a word.
- **Themes are files.** Four ship, user themes load from a directory, and a
  theme failing the contrast floor is rejected by name.
- **A help overlay and a footer strip**, both generated from one keymap table,
  so what is documented and what is bound cannot disagree.
- Four long-standing defects went with the old shell: scroll maths that could
  not reach the bottom of a wrapped report, every label rendering green, a
  resize noticed only on the next keypress, and twelve bindings of which six
  were shown.

New page: [Terminal Workspace](Terminal-Workspace).

### Scenes open on the desktop

- **File > Open on a `.slxy`.** The desktop application opens a scene authored
  in Solarxy Web, cooks it, and renders it identically: same geometry, same
  materials, same lighting.
- **A read-only Node Tree panel**, the only place on the desktop you can see
  what produced the geometry in the viewport. Twisty to expand, double-click
  to dive, breadcrumb back out, the same gestures the web shell uses.
- **Properties and Outliner are sourced from the scene**, including an
  Instances row when something is placed more than once.
- **Viewing and inspection, not editing.** No node canvas, no parameter edits,
  and no saving a scene. Author on the web, review on the desktop. The
  desktop node canvas is a later release.

New page: [Opening Scenes On The Desktop](Opening-Scenes-On-The-Desktop).

### One scene that shows everything

- **The Orrery joins the sample scenes.** A miniature solar system composing
  the whole toolset: planets orbiting on clock expressions, one control
  number steering a planet and its guide ring together through a cross-node
  reference, an instanced asteroid belt of four hundred rocks whose copy
  seed is a geometry query, procedural bands and a generated normal map
  shading the gas giant through two texture networks and two map slots, a
  blended two-surface material on the rocky planet, an emissive sun, a
  wrangle painting the guide rings by distance, and a switch that flips the
  whole scene to a wireframe schematic mid-loop from an expression on its
  index. Ten teaching notes explain it in place: File, then Sample Scenes,
  then The Orrery.

### Smaller things

- **A geometry that produces nothing no longer stops the viewport.** Adding
  an import node before picking a file gave it no geometry to draw, and
  that empty result crashed the renderer rather than drawing nothing:
  the viewport went black and stayed there until you reloaded. Every way
  of arriving at an empty result is covered, including a copy onto a point
  cloud that came out empty. Introduced by this release's instancing work
  and fixed before it shipped, so no earlier version is affected.
- **Turning an expression off no longer throws it away.** The `=` badge
  beside a parameter now switches between the expression and the value and
  remembers the expression, so switching back brings it out exactly as you
  wrote it. Removing an expression is the field's own clear button, which
  is the only control that discards. The remembered text lasts for the
  session, not across a reload.
- **Ambient occlusion and bloom reach the browser.** The web host never
  enabled either post effect, so the AO Preview inspection mode rendered
  solid white on every model and emissive surfaces never glowed. Both now
  boot enabled, matching the desktop defaults, and Preferences, Display
  carries a toggle for each.
- **A slow first cook can no longer wedge a scene that uses texture or
  material references.** An interrupted cook pass could evaluate a
  reference before the network it points at had finished cooking, and the
  resulting error never cleared. References now wait their turn.
- **Dropdown menus escape their panels.** A dropdown near the bottom of the
  Properties panel used to clip into the panel's scroll area and force a
  scroll to reach its options; every dropdown now opens through a shared
  layer that flips upward at the window edge.
- **Parameter sliders read as sliders again.** A stylesheet accident in
  0.8.1 collapsed the slider track behind a full-width number field,
  leaving the drag thumb floating as a lone misaligned dot; the track is
  back and the thumb sits centred on it. Dragging still previews live and
  commits one undo step on release.
- **The per-pane Look dialog earned its layout**: exposure and tone mapping
  grouped, the grade as an aligned grid with labelled R, G and B columns,
  and no dead space. Its name stays Look, because the lookup-table slots
  deliberately live on the camera node, where a table saves with the scene.
- **The roadmap page's phone navigation belongs to the bar now**, speaking
  the same typographic language as the desktop links instead of sitting on
  the page as a bolted-on pill.
- **Deleting a node no longer leaks its object into the renderer.** The scene
  contract had the operations for removal from the beginning and the engine
  never emitted them, so a deleted node's GPU object stayed resident and drawn,
  invisible only because nothing referenced it.
- **The desktop renders correctly with no file loaded**, which was previously
  impossible.
- **The node canvas sits on one geometric contract.** Every node occupies the
  same layout box, so wires, handles and auto-layout align across silhouettes.
  The root-graph nodes (networks, cameras, lights) render as one rounded pill
  told apart by colour, glyph and name; glyphs draw directly on the body; and
  the visibility toggle moved from a floating corner button onto the node's
  right-hand hover wing, a hidden node dimming and keeping a hollow dot.
- **The validation report is deterministic.** The same build validating the
  same file now names the same issues in the same order.
- **The eight-million primitive ceiling names the mode you are in.** A scatter
  refused in Bake often places happily as instances, and the error now says so
  instead of advising fewer objects.

### Breaking changes

- **Escape no longer quits the analyze surface.** The old tabbed shell quit on
  Escape as well as on `q`. The workspace gives Escape a meaning of its own,
  closing an overlay, clearing a filter, leaving arrange mode, or restoring
  from maximized, and it never quits. Pressing it with nothing left to go back
  to prints a one-line hint pointing at `q`. **That hint is a bridge for
  readers arriving from v0.8.1 and will be removed in a later release.**
- **`copy_to_points` and `array` default to Instance for new nodes.** Every
  node in a document saved before this release is pinned to Bake by the
  migration, explicitly rather than by inheriting the new default, so an old
  scene opens exactly as it did. Bake was not a preference those nodes
  expressed; it was the behaviour their authors built the rest of the graph
  around.
- **Light intensity values are rescaled by migration.** Scenes saved before
  this release render identically. A value you typed by hand into a tool
  outside Solarxy, or copied from a v0.8.1 screenshot, will not: the numbers
  mean something different now.

## v0.8.1 - Expressions, wrangles, playback and publishing (July 2026)

The release where a Solarxy scene stops being a static arrangement of
settings and starts being something that computes, moves, and can leave the
editor.

Parameters learn to compute: any numeric parameter can hold a **formula**
that reads other nodes and measures its own geometry. The **attribute
wrangle** takes the same language down to the level of a single point. A
**scene clock** gives both of them something that moves. And **web export**
puts the result on a URL, so somebody who has never heard of Solarxy can
watch it in a browser tab.

Those four are one story, which is why they ship together. An expression
engine without a clock computes only static relationships; a clock with
nothing to drive is a toy; and both stay invisible to anyone but the author
until a scene can leave the editor.

Alongside them, `rect_area_light` stops pretending: it shades as a real
rectangle, so a softbox finally behaves like one.

### Expressions

- **Formulas on any numeric parameter.** Hover a parameter, click the `=`,
  and type. Arithmetic, comparisons, a ternary, vector components, and
  around thirty functions (`clamp`, `fit`, `lerp`, `noise`, `rand`,
  `normalize`, `set`, the trigonometry set, and more). The value it
  resolves to is shown live beneath the field.
- **Read other nodes** with `ch("box1/width")`, by relative, sibling,
  parent or absolute path. **Rename a referenced node and the expressions
  pointing at it are rewritten**, inside the rename's own undo step.
  Circular references are refused as you write them, not when they cook.
- **Measure your geometry** with `npoints()`, `nprims()`, `nmeshes()`,
  `centroid()` and `bbox("size" | "center" | "xmin" | ...)`, evaluated
  against whatever is plugged into the node.
- **Nodes get unique auto-numbered names** (`sphere1`, `sphere2`), because
  expressions address nodes by name. Names are unique per network; old
  scenes keep the names they had and are never silently rewritten.
- `$T`, `$F` and `$FPS` read the scene clock, so an expression can animate.

Full details in **[Expressions](Expressions)**.

### Attribute wrangle

- **A new `attribute_wrangle` node** runs a small
  program once per point or primitive. `@Cd = set(@P.x + 0.5, @P.y + 0.5,
  @P.z + 0.5);` colours geometry by position and shows immediately;
  `@P = @P * (1 + 0.1 * sin(length(@P) * 8 + $T));` ripples a surface as it
  plays.
- **The same language as expressions**, not a second one: the same
  operators, the same thirty-odd functions, `ch()` to read another node,
  and `npoints()` to measure your own geometry all work inside a program.
- **The element scope** is `@P`, `@N`, `@Cd`, `@uv`, the `@ptnum` /
  `@numpt` counters, and any attribute already on the input. A lane that
  does not exist is created at the width of its first assignment.
- **Typed locals** (`float`, `vector2`, `vector`, `vector4`) and
  statements separated by `;`. No `if` and no `for`, deliberately, so a
  program's cost cannot run away on a cook that shares a thread with the
  viewport; the `? :` conditional covers branching values.
- **A parse error names the line and column** and underlines the token it
  choked on. Arithmetic edges such as dividing by zero are *not* errors, so
  one bad point cannot blank a scene.
- **The field is a real editor**: completion for builtins, clock variables
  and the attribute lanes actually on the incoming geometry; bracket
  matching and auto-close; `Ctrl/Cmd + /` to comment; `Ctrl/Cmd + F` to
  find. Word wrap, line numbers and font size are in
  Preferences > Display.
- Two nodes now read what a wrangle can write: **`copy_to_points` takes a
  per-point `pscale`** (multiplying its own Scale, so that parameter stays
  a global dial), and **`scatter` takes a density attribute** that biases
  where its points land.

Full details in **[Attribute Wrangle](Attribute-Wrangle)**.

### Playback

- **A scene clock**, with a **playbar** under the viewport: play,
  pause, stop, step, a frame field, the frame range, fps, and Once / Loop /
  Ping-pong. `Space`, `,`, `.` and `Home` drive it.
- **One tick is one frame**, not however many seconds have passed. So `$T`
  is exactly `$F / $FPS` and **frame 90 always looks the same**, on any
  machine, however long the cook took. A heavy scene plays slowly rather
  than dropping frames, which for a modeling tool is the right way round:
  the clock will not advance while the previous frame is still cooking, so
  the frame counter never runs ahead of the picture. Scrubbing is not paced
  this way; drag the playhead and you get the frame you asked for.
- **Only what reads time recooks.** A scene with no `$T` anywhere costs
  nothing per frame.
- **The frame range, fps, loop mode and autoplay save with the scene;
  whether you were playing does not.** A file always reopens stopped at the
  start of its range, so it reloads to the same picture every time. Scenes
  from 0.8.0 and earlier open with the defaults and need no conversion.

Full details in **[Runtime and playback](Runtime-And-Playback)**.

### Publishing a scene

- **File > Export web bundle...** writes a zip that runs your scene on any
  static host. No install, no account, nothing to configure.
- **It carries the engine, not a recording**, so an expression-, wrangle-
  or clock-driven scene keeps computing in the published page.
- Options for the page: allow autoplay, show playback controls, spin a
  turntable, set the background. `solarxy-player.json` in the bundle lets
  you change any of them later without re-exporting.
- The included `scene.slxy` is an ordinary scene file, so a bundle doubles
  as a way to hand work to somebody who might want to edit it.
- About **1.6 MB** compressed. It must be served over HTTP; opening
  `index.html` from disk will not work, and the page says so.

Full details in **[Publishing a scene](Publishing-A-Scene)**.

### Physically based area lights

- **`rect_area_light` v3** shades through linearly transformed cosines
  against the rectangle's four corners, instead of approximating it as a
  point light at its centre. Width and Height now reach the shading: widen
  the panel and the specular highlight spreads and the terminator softens,
  make it long and thin for a strip light.
- **Rotate is back**, and a new **Two Sided** toggle lets the panel emit
  from both faces. Rotation was removed in v2 precisely because nothing
  read it; it returns now that something does.
- The viewport helper draws the same rectangle the shading integrates, so
  what you see is where the light is.
- **Still no shadows from area lights.** The exclusive shadow caster stays
  with the punctual lights, so a rect-area light lights through geometry.

**A note on intensity.** An area light is not a point light with a size.
Its brightness at a surface depends on how much of the sky the panel covers
from there, so a small panel far away is genuinely dim and a large one
close by is genuinely bright. Expect to use different intensity values than
you would for a `point_light`.

### A place to keep text

- **A Text panel**, from the Desks menu. Somewhere to keep a wrangle
  program you are reusing, a note to your future self, or a fragment you
  are still working out, kept inside the scene file rather than in a
  scratch buffer that closes with the tab. It lists every snippet in the document,
  whatever network each one lives in.
- **A snippet is a `text` node** (the registry goes to 76), which is why it
  saves, undoes, copies and pastes like everything else rather than
  needing its own machinery. Set a snippet's language to Wrangle for
  syntax highlighting and completion, or leave it Plain for prose.
- **Solarxy does not run snippets.** This is storage. To use one, paste it
  into an `attribute_wrangle` or an expression field.

### Smaller things

- **Point size is a preference.** Rendered points were a fixed 6 px; the
  size is now yours to set (Preferences > Display), which matters as soon
  as a scatter and a debug marker are on screen together.
- **OBJ files carry vertex colours.** The unofficial `v x y z r g b` form
  that scanners and MeshLab write is now read, decoded the same way PLY's
  colours are, so the same scan exported to either format imports
  identically. The import node gains the Vertex Colors toggle PLY has.
- **The transform gizmo dims an axis pointing at the camera**, the way 3ds
  Max does. A view-parallel arrow has almost no screen extent, so dragging
  it is guesswork; the cue says so before you try. Picking is unchanged, so
  a dimmed axis still works if you want it.
- **Every dialog is grouped into titled sections**, and every row carries a
  tooltip explaining what it does. Escape now closes an open tooltip or
  dropdown rather than the dialog holding it, so asking what a setting
  means no longer costs you the edits you were making.
- **Solarxy follows your operating system's theme** on a fresh profile.
  The choice is called **Device**, and it tracks a light/dark schedule if
  your OS has one.
- **The playback strip is called the Playbar.** It was the "Transport Bar",
  which named the mechanism rather than the thing.
- **Camera and container nodes read as what they are.** A camera node
  carries a centred viewfinder bump, a container a folder tab on its left,
  both on the same body width as the lights beside them. The dashed border
  that marked an empty container is gone; it flagged a normal state as a
  problem.

### What this release does not add to the desktop viewer

Nearly all of it is **Solarxy Web only**, and the reason is the same
throughout: the desktop viewer is not wired to the node engine, so it has
no parameters to drive, no nodes to wrangle, no clock, and no light nodes
to author. Desktop does receive the renderer work underneath (its lighting
now runs in world space), and its output is unchanged.

## v0.8.0 - The first modeling wave (July 2026)

Points become first-class. Geometry now carries **named attributes** on
points and primitives, the registry grows from 58 to **74 node types**, and
the viewport learns to draw point clouds and polylines. Scatter points over
any surface, stamp copies onto them, randomize a color per point, and watch
it all render - then inspect every value in the new **Attributes pane**.

### Points, lines, and attributes

- **Point clouds and polylines render** - camera-facing point sprites and
  hardware lines beside the triangle meshes, with per-point vertex colors
  end to end (import, cook, display, export).
- **Attribute nodes** - `attribute_create` writes a constant lane;
  `attribute_randomize` fills one with seeded uniform values (its default
  paints `color`, so any geometry wired through it displays per-point color
  immediately); `attribute_promote` moves lanes between the point and
  primitive domains; `attribute_copy` transfers a lane between geometries;
  `attribute_from_image` samples an image by UV into a lane. Attribute-name
  fields offer the lanes actually present on the upstream geometry, with
  free text still welcome.
- **The modeling wave** - `scatter`, `copy_to_points`, `points_from_geo`,
  `edges_to_geo`, `mirror`, `delete`, `line`, `circle`, and `displace` join
  the catalogue. The `line` node takes two optional geometry inputs:
  connect anything and its first point pins that end of the line.
- **Color-aware import and export** - PLY and glTF vertex colors survive
  the round trip; `geo_export` writes materials (OBJ+MTL as a zip, GLB with
  the full PBR material table and embedded textures) and point/line
  primitive modes.

### See your data

- **The Attributes pane** - a read-only spreadsheet over the selected node
  (or the display node): point and primitive tabs, every lane in columns,
  virtualized so a hundred-thousand-point scatter scrolls smoothly.
- **Attribute visualization in the viewport** - a strip on the viewport's
  right edge toggles per-point value labels, point numbers, and vector
  arrows for any attribute. **Labels draw on the GPU**: values render as
  signed-distance-field glyphs straight from the renderer, so **every
  point gets a label by default** up to a 16,384-label budget (denser
  scenes sample and say so with a quiet "N of M pts" notice), tracking
  the camera with zero per-frame CPU cost. Five curated color ramps and
  vector scale/normalize controls live in the settings popover.

### A viewport that behaves

- **View switching fixed end to end** - the Persp/Ortho label always tells
  the truth (axis presets switch to orthographic and now say so), orbiting
  right after a view preset works instead of dying, orbiting out of a Top
  view tilts smoothly instead of lurching, and the reference grid switches
  planes exactly once per view change instead of flickering mid-animation.
  Orbiting an axis view leaves you in a free orthographic user view with
  the ground grid, the 3ds Max convention; switching orthographic back to
  perspective keeps the model the same apparent size.
- **Max-style view keys** - over the viewport: **T** top, **F** front,
  **L** left, **B** bottom, **P** perspective, **O** orthographic, **Z**
  fit (formerly F). Over the nodes pane, **F** fits the graph in view.
- **Transform gizmos work in axis views** - the picking ray is now
  projection-correct, so dragging the in-plane gizmo arrows and planes
  moves objects in Front, Top, and Left views (and picking and review
  anchoring are exact under orthographic cameras everywhere).
- **Camera-correct scene files** - a scene saved in a top or bottom view
  reloads with the exact camera it was saved in.

### A workspace that fits the job

- **Three new desks** - **Technical** (compact viewport, dominant node
  canvas with the attributes spreadsheet beneath it, full-height properties
  column), **LookDev** (viewport-dominant with the texture viewer tabbed
  beside properties), and **UV / Texturing** (split viewport ready for a UV
  pane plus the texture viewer). Six presets total, and your own saved
  desks keep working.
- **A scene Tree panel** - the whole scene as a searchable, collapsible
  outline with context-colored chips; double-click to reveal or dive. It
  opens fully expanded, and two quiet header buttons expand or collapse
  everything at once.
- **Maximize any panel** - a maximize/restore toggle on every panel group,
  and backtick maximizes the panel under the cursor (Esc restores). Closed
  core panels reopen from the Desks menu, which now checkmarks all of them.
- **Display preferences** - default wireframe weight, background, and
  turntable speed live in a new Preferences tab, plus a turntable speed
  submenu in the Display menu.
- **A palette you can navigate** - fourteen curated node categories replace
  the six coarse ones, with each node's icon shown in the palette, the Add
  menu, and the list view; a polished list view; every dialog drags and
  resizes; notes resize live and carry a text-size setting; one duplicate
  header fewer in the Properties panel.

### Under the hood

- One shared attribute query serves the pane, the pickers, and the
  visualization: values page across the WASM boundary a window at a time,
  and cooked geometry still never crosses into JavaScript.
- The attribute system lands the roadmap's Enabler A, the keystone for
  curves, wrangling, and the 0.9.0 expression engine.

### Breaking changes

None that block an upgrade. `.slxy` stays at schema version 1; the nodes
whose shape changed (`bounds`, `import_ply`, `geo_export`, `note`) carry
per-node versions and load older scenes unchanged. Three web keyboard
reassignments are worth noting: `F` over the viewport is now the Front
view (Fit moved to `Z`), `O` over a 3D pane is now Orthographic (it keeps
its overlap meaning inside UV panes), and `B` toggles bypass only over the
node canvas (over the viewport it is now the Bottom view).

## v0.7.1 - Typed contexts, cameras, and one design language (July 2026)

The beta grows up. The node graph gains **typed contexts** - dedicated material and texture networks beside the geometry graph - taking the catalogue from 33 to **58 node types**, every one of them now carrying real documentation in the app and in the [Node Reference](Node-Reference). Cameras become first-class nodes you can look through, scenes export to standard formats, and a single palette now drives the desktop app, the web app, and the terminal UI, with the warm MPW light theme shared across all of them. A first-run tour introduces the app to new users.

### Typed node contexts

- **Four network kinds** - Obj (the scene root), Geo (geometry), Mat (materials), and Tex (textures). Containers declare what they open: a `geo` opens a geometry network, a `matnet` a material network, a `texnet` a texture network.
- **Texture networks** - 14 image nodes cook on the CPU at a working resolution: generators (`constant`, `ramp`, `noise`), adjustments (`levels`, `brightness_contrast`, `hue_saturation`, `invert`, `gamma`), and composites (`mix`, `blur`, `sharpen`, `pack_orm`, `height_to_normal`). A new `solarxy-imaging` crate carries the operators; the workspace is now 12 members.
- **Material networks** - `principled`, `matcap`, `toon`, `unlit`, and `mix_material` surfaces, plus `tex_ref` to pull an image out of a texture network. A geo-side `material` node assigns by reference, with per-slot mesh targeting.
- **Cross-context references** - materials and textures travel by path reference, not by wire, with cycle refusal at set time.
- **Selection outline** - selected objects draw a jump-flood rim in the viewport, replacing the legacy tint (both remain available in Preferences).

### Cameras, export, and the front door

- **Camera nodes** - perspective or orthographic, with focal length, sensor width, and clip planes; any pane can look through a camera, locked or free.
- **Turntable export** - spin the scene and export WebM, MP4, or a PNG sequence.
- **File export** - `geo_export` writes OBJ, STL, PLY, or GLB from any point in a chain; `image_export` writes PNG or JPEG from a texture network; a `render` node holds still-render settings. The writers ship geometry only today; material export is on the backlog.
- **Assets pane** - staged imports with image and model previews.
- **A landing page** at [solarxy.koljam.com](https://solarxy.koljam.com) in the koljam.com design language, with a permissive small-screen gate.

### Documentation, in the app and out of it

- **Every node, port, and parameter is documented** - 58 node overviews written against the actual cook code, plus documentation on all 342 parameters and 90 ports. Hover any parameter for its description; the [Node Reference](Node-Reference) is regenerated from the same registry, so the two cannot disagree.
- **Honest about limits** - controls that do not do anything yet (per-light shadow bias and map size, camera clip planes) say so in their descriptions rather than pretending.
- **A better node info panel** - select a node and press `I` (or use the View menu, or the hover radial) for its documentation, ports, parameters, cook status, and geometry counts in one card.
- **A first-run tour** - seven short steps through the viewport, tools, node canvas, and panels. Skippable, keyboard-driven, and replayable any time from Help.

### One design language

- **One palette, three shells** - the interface colors are now defined once, in Rust, and drive the desktop GUI, the web app (through generated CSS), and the analyze TUI. A drift test fails the build if they ever disagree.
- **The MPW light theme is the light theme** - the warm cream and terracotta look from koljam.com, on desktop and web alike. The desktop dark theme adopts the web's neutral grey; the themes are now named simply Dark and Light. Existing preference files migrate automatically.
- **The terminal UI keeps your terminal's colors** - body text uses the terminal's own foreground, with only Solarxy's accent and severity hues layered on, so the report is readable in any terminal scheme.
- **Theme fixes across the app** - the console log was unreadable on light themes (white ink on cream paper); widget hover states on the desktop were invisible (hover and rest resolved to the same color); the node radial menu ignored the theme entirely; the error screens rendered with no background; and the review "change" category was green on desktop but red on the web. All fixed, and the review pin glyphs now match across shells.

### Quality of life on the web

- **The Tab palette opens at your cursor** and the new node lands there, instead of a fixed corner and a count-based grid.
- **Native dropdowns replaced** - every picker is now a themed control with keyboard navigation and typeahead, instead of an OS-drawn popup no theme could reach.
- **Viewport polish** - the tool buttons are flat with optically centred icons and whole-button hover; the pane label menus sit on a translucent plate so they stay legible over bright scenes; wireframe thickness (Light / Medium / Bold) is settable per pane from the Display menu.
- **A favicon** - the desktop app's mark, on the landing page and the app.

### Breaking changes

None that block an upgrade. `.slxy` files from v0.7.0 load unchanged (the schema stays at version 1; new node types ride their own versioning). Desktop `config.toml` files migrate the old theme names automatically, and a web preference set to the retired separate "MPW Light" option lands on Light, which is now the same look.

## v0.7.0 - Solarxy Web: browser node modeling on WebGPU (public beta) (July 2026)

The largest release since the binary split. Solarxy gains a **third surface**: [Solarxy Web](Solarxy-Web), the viewer, validator, and review toolset running in the browser on **WebGPU**, plus **node-based parametric modeling** on the same Rust core as the desktop app. It is a **public beta** at **solarxy.koljam.com** - nothing to install, nothing uploaded to a server. The desktop GUI and CLI are unchanged in behavior; under the hood the renderer and a new headless engine were refactored to share one core across both shells.

### Solarxy Web (public beta)

- **Runs entirely in your browser** at [solarxy.koljam.com](https://solarxy.koljam.com). Your work is saved locally (see the `.slxy` and autosave notes below), never to a server.
- **WebGPU renderer** - the same wgpu-based PBR renderer as the desktop app, in the browser: PBR shading, the inspection modes, UV overlap, validation overlays, HDRI/IBL, split viewports, and the review system.
- **Browser requirements** - Chrome or Edge 113+ (Windows, macOS, ChromeOS, Linux), Safari 26+ on macOS; Firefox support is arriving. If your browser cannot run WebGPU, Solarxy Web says so on arrival and does not download the engine. The [desktop app](Installation) does everything the viewer and validator do, natively.

### Node-based parametric modeling

A non-destructive node graph for building and modifying geometry. Change a parameter upstream and everything downstream recooks.

- **33 node types across 6 categories** - containers, imports, lights, modifiers, primitives, and utilities. The full catalogue is the [Node Reference](Node-Reference), generated from the application's node registry so it never drifts.
- **Primitives** - box, sphere, cylinder, cone, plane, torus, torus knot.
- **Modifiers** - transform, array, mirror, merge, subdivide, delete, compute normals, UV project, material, validate.
- **Utilities** - null, switch, bounds, note.
- **Typed connections** - ports are typed and color-coded; an illegal connection is rejected with feedback, and a lossy one is flagged.
- **Subflows** - a `geo` container opens its own canvas, so a complex object is one tidy node in the scene.

### Materials, textures, and the Image type

- **Material node** - an inline hybrid material with five optional image-map ports (base color, normal, metallic-roughness, occlusion, emissive).
- **UV projection** - planar, box, cylindrical, and spherical projection via the `uv_project` node.
- **Textures end-to-end** - external glTF/OBJ image decode through the asset resolver, full mip chains, and a content-addressed texture cache with a material-only re-upload fast path.
- **The `Image` data type** carries decoded bitmaps through the graph; `import_image` decodes off the main thread.

### Modeling and transforms

- **Modeling wave** - `array`, `mirror`, `bounds`, and `delete` kernel operations, plus graph-only `null` and `switch`.
- **Transform gizmos** - interactive translate, rotate, and scale gizmos, with a camera-facing rotate ring, `Ctrl` snapping, world/local orientation, and a live delta readout. Drags happen Rust-side (no per-frame JS traffic) and collapse to one undo step.
- **Light helpers** - on-canvas helpers for the light nodes.

### Imports and the `.slxy` scene file

- **Imports as nodes** - OBJ, STL, PLY, and glTF/GLB load through import nodes, off the main thread in a Web Worker, and flow into the graph like any other geometry. Multi-file glTF (external `.bin` and textures) is supported with sidecar preflight and folder-select affordances. Draco-compressed glTF is not supported (re-export uncompressed; a clear error explains it).
- **`.slxy` self-contained scenes** - `File -> Save` writes a ZIP archive holding the document and every asset it references (content-addressed, SHA-256 integrity), so a scene reopens later on any machine with nothing missing. The format is **frozen at version 1**: from here on, a change to the on-disk shape needs a version bump and a migration, so scenes saved now keep opening.
- **Autosave and recovery** - the document is continuously saved to the browser's private storage (OPFS, a debounced ring of recent snapshots). If the tab closes or crashes, reopening offers to recover it.

### Docking, shell, and review

- **Dockable panes** - `dockview` owns the shell: dock, float, tab, and maximize any pane; the layout persists.
- **Blender-style chrome** - each pane owns its own menus, the global header is slim, and connection styles are switchable. A hover radial menu and a modeless node-info card speed up graph editing.
- **In-scene review** - the full review workflow (create, edit, reply, resolve, re-anchor with geometry-hash staleness) in the browser, stored in the `.slxy` document rather than a separate sidecar.

### Architecture (for integrators)

- **One Rust core, two shells.** Four new crates: `solarxy-kernel` (parametric geometry generators + `GeometrySet`), `solarxy-graph` (document, topology, cook, undo, registry, nodes), `solarxy-scenefile` (the `.slxy` format), and `solarxy-web` (the `wasm-bindgen` + WebGPU boundary). The workspace is now **11 members**. See [Architecture](Architecture).
- **Engine and renderer never depend on each other** - they meet only at `solarxy-core::scene::SceneDelta`. On web both compile into one WASM instance, so cooked geometry is an in-memory handoff and never crosses into JavaScript; only commands, event batches, and asset bytes do.
- **The frontend is a display mirror.** Rust owns all document state; the React frontend mirrors it and mutates only by dispatching commands. The palette, typed handles, and parameter panel are pure interpreters of the node registry, so a node added in Rust needs **zero** frontend changes - a contract proven, not asserted, in this release.

### Known limits of the beta

- **Chrome and Edge are the tested browsers.** Safari and Firefox may work but are less exercised.
- **Very large imports** (hundreds of MB) load, but responsiveness on them is not yet tuned.
- Some Tier-2 modeling nodes (extrude, boolean, scatter) are not in this release.

### Breaking changes

- **None for the desktop app or CLI.** Existing `config.toml` files, `.solarxy-review.json` sidecars, and validation configs are unchanged. The renderer refactor that enabled the shared core is regression-free (golden-verified).
- Minimystix `.mxscene` files are not carried forward; the browser modeler uses the new `.slxy` format.

## v0.6.0 - Review system, dockable panels, validation CI (May 22, 2026)

The headline release of 2026 H1. Solarxy gains a full **review and annotation system** for asset feedback, a **dockable panel workspace** with persistent layouts, a **Material Inspector** for texture and PBR introspection, **CLI batch validation with CI/CD adapters** for pipeline integration, and a reshaped interface. Two new inspection modes (**Overdraw**, **AO Preview**) and the **Ayu Mirage** theme round out the user-facing changes.

### Breaking changes

None that block an upgrade - `config.toml` files from v0.5.x load unchanged, with every new section (`[review]`, `[dock]`, `[view]`) defaulting via `#[serde(default)]`. Two changes are worth noting:

- The `Shift+S` shortcut (save preferences) was **retired**. View settings now persist via **Edit → Save View Settings as Default**; `Cmd/Ctrl+S` is now the review-sidecar save. Plain `S` is now a Shaded-mode reset for the active pane.
- The floating FPS HUD was removed - frame time and fps moved to the new bottom status bar (toggle it from **Window → Status Bar**).

### Review system

A complete annotation surface for in-context model feedback:

- **Enter review mode** with `Shift+R`. Click any face on the model to drop a marker. Categories: **Info** (blue `i`), **Warning** (amber `!`), **Question** (purple `?`), **Change** (green `✎`).
- **Marker hit-test** - click within ~20 px of an existing marker selects it (cyan ring) and scrolls the panel to its row. Resolved markers stay hit-testable (rendered dimmed, not hidden).
- **Re-anchor sub-mode** - when a marker goes stale (model changed under it), the panel offers **Re-place here**: click anywhere on the new geometry to re-bind the anchor. `Esc` cancels.
- **Inline editor** with Reply / Delete / Re-place buttons. Cascade-delete shows a confirmation modal when the target has replies.
- **Side panel** (docked or floating) with category filter chips, text search, and three collapsible sections: **Open**, **Needs re-anchor**, **Resolved**.
- **Sidecar persistence** to `.solarxy-review.json`. Stored next to the model by default; override via `[review].sidecar_dir` in `solarxy.toml`. SHA-256 hash of the model is recorded so stale anchors are detected automatically on reload.
- **Author attribution** is opt-in: set `[review].author = "Your Name"` in `~/.config/solarxy/config.toml`. Solarxy deliberately does *not* auto-derive from `git config` or OS username.
- **Save** the sidecar with `Cmd/Ctrl+S` while in review mode. `Cmd/Ctrl+Enter` saves the open annotation popup.
- **Markers stay readable on top of any post-processing** - they no longer z-fight with bloom, SSAO, or tone mapping.

### Dockable panels and the interface reshape

The viewport and every panel are now `egui_dock` tabs that can be repositioned, split, floated, or stacked - and the rest of the interface was reshaped around them:

- **Seven tabs:** Viewport (non-floatable, transparent so the wgpu surface shows through), Sidebar, Outliner, Properties, Review Panel, Console, Material Inspector. The live layout auto-saves to `[dock].last_layout_json` on quit and restores on next launch; **Layout → Save Layout / Restore Saved Layout / Reset Layout to Default** manage manual snapshots.
- **Eight-entry menu bar:** File / Edit / Render / Review / View / Layout / Window / Help - up from five. Render, Review, and Layout are new top-level menus.
- **Three-group sidebar** (Display / Post-Processing / Material) - scene-global settings only. Per-pane view controls moved onto floating 3ds Max-style **pane toolbars** drawn directly on each viewport.
- **New Outliner and Properties panels.** Properties (Model / HDRI / Validation sections) replaces the old Model Stats window; the Outliner lists meshes and materials with per-row visibility toggles.
- **Bottom status bar** - filename, validation counts, review badge, active pane, frame time / fps, GPU backend. It replaces the floating FPS HUD.
- **Two new viewport layouts:** Quad (`F4`) and Three-Left-Big (`F5`), joining Single / Split Vertical / Split Horizontal.
- **Screenshot capture** (`C`) now opens a review modal with a preview - nothing is written until you choose a path.

### Material Inspector

A view-only floating window for texture and PBR introspection (**Window → Material Inspector** - no global keyboard shortcut by design; `M`/`Shift+M` are reserved for the material-override cycle).

- Per-material rows in collapsing headers. Each shows base-color swatch + `Base color factor: #RRGGBB × Albedo` (or just `Base color` when no albedo texture is bound).
- Scalar PBR grid: Metallic, Roughness, Alpha mode (Opaque / Mask cutoff=X.XX / Blend), Emissive factor (only when non-zero).
- Per-texture rows for the five glTF roles: **Albedo**, **Normal**, **Metallic / Roughness**, **Occlusion**, **Emissive**. 128×128 thumbnails, decoded once per role and cached; cache flushed on model swap.
- **Open externally** opens the source texture in your OS image viewer. Disabled with hover-text for embedded glTF textures (no on-disk file to open).
- Selecting a material does **not** mutate the inspection mode - keeps the inspector orthogonal to viewing.

### New inspection modes

| Key | Mode | Purpose |
| --- | --- | --- |
| `6` | **Overdraw** | Visualize per-pixel draw count - find geometry layered on top of itself |
| `7` | **AO Preview** | Composite samples the SSAO buffer directly, bypassing scene tone mapping - shows raw cavity occlusion |

The full set is now `1`-`7` (the previous `5` modes plus these two; `3` still toggles between 3D and UV Map pane modes).

### Configurable validation + CI/CD

The CLI gains a batch-validation orchestrator and pluggable pipeline adapters for asset gates:

- **`--paths <GLOB>...`** - repeatable glob patterns (e.g. `'assets/**/*.glb'`). Presence of `--paths` switches dispatch from single-file analyze to the validate orchestrator.
- **`--config <PATH>`** - load a specific `solarxy.toml`. When omitted, discovery walks upward from the model's directory until it finds one, hits a `.git/` root, or runs out of parents (capped at 20 levels). The `$SOLARXY_CONFIG` env var takes precedence over discovery.
- **`--adapter {generic, github-actions}`** - selects the output format and exit-code shape.
- **`--adapter-format {json, text, tap, junit-xml, gha-commands, sarif}`** - adapter-specific output. Defaults to each adapter's preferred format (generic→`json`, github-actions→`gha-commands`). `junit-xml` feeds GitLab CI and Jenkins; `gha-commands` and `sarif` are GitHub-Actions-only.
- **`--fail-on {error, warning, never}`** - exit-code policy. `error` (default) fails only on validation errors; `warning` fails on either; `never` always exits 0 (useful for advisory CI jobs).
- The `-o` flag accepts `-` as a stdout synonym.

`solarxy.toml` now drives per-project validation policy. The schema (`schemas/solarxy-config.v1.json`) is published for IDE autocomplete - add `#:schema https://raw.githubusercontent.com/marko-koljancic/solarxy/main/schemas/solarxy-config.v1.json` as the first non-blank line of your config. Top-level sections:

- `[budgets]` - per-category triangle budgets (`hero`, `prop`, `environment`, `default`).
- `[validation]` - toggles for each check (`degenerate_triangles`, `flipped_normals`, `non_manifold_edges`, `triangle_budget`, `material_refs`, `uv_presence`, `index_buffer`, `normal_mismatch`, `allow_open_mesh`).
- `[thresholds]` - `triangle_budget_tolerance_percent`, `flipped_normal_dot`.
- `[filenames.rules]` - regex rules that map filename patterns to budget categories (first match wins).
- `[review]` - project-level review settings (`sidecar_dir` override).

Strict parsing: every section uses `#[serde(deny_unknown_fields)]`. Unknown-field errors include a Jaro-Winkler "did you mean?" suggestion. `format_version` mismatches log a warning rather than failing.

### New keyboard shortcuts

| Key | Action |
| --- | --- |
| `Shift+R` | Toggle review mode |
| `6` / `7` | Inspection: Overdraw / AO Preview |
| `F4` / `F5` | Quad / Three-Left-Big viewport layout |
| `Ctrl/⌘+1` | Toggle the Viewport panel |
| `Shift+H` / `Alt+H` / `/` | Hide / show-all / isolate the mesh under the cursor |
| `Cmd/⌘+S` | Save review sidecar (while review mode is active) |
| `Cmd/⌘+Enter` | Save the open review-annotation popup |

`Shift+S` (save preferences) was **removed** - use **Edit → Save View Settings as Default**.

### Ayu Mirage theme

Solarxy ships with a flat Ayu Mirage-inspired theme:

- **Two presets** - Ayu Mirage Dark (default) and Ayu Mirage Light. Hot-swappable from the Preferences modal's new **Appearance** tab with no restart.
- **Dark palette** - BG `#1F2430`, FG `#CCCAC2`, amber accent `#FFC44C`, zero corner radii. The amber accent doubles as the review-mode stripe.
- **Selectable viewport background** - `B` cycles White → Gradient → Dark → Ayu Mirage → Black → HDRI Sky, plus any custom backgrounds defined in the Preferences modal's new **View** tab.
- **Bundled Lilex font** for both proportional and monospace text.

### Distribution

- **winget** - the GUI manifest landed in 0.6.0. Install with `winget install Koljam.Solarxy`. Manifests live at `packaging/winget/manifests/k/Koljam/Solarxy/<version>/` with `{{PRODUCT_CODE}}` and `{{INSTALLER_SHA256}}` placeholders filled by `.github/workflows/winget-release.yml` on each stable tag - the workflow extracts the per-build ProductCode from the signed MSI and submits to `microsoft/winget-pkgs`. CLI winget manifest still deferred (Rust-CLI convention).
- **Linux aarch64 AppImage** - still deferred (to 0.7.0+), pending a stable upstream `appimagetool` arm64 binary.

### Architecture (for integrators)

- **New `solarxy-validate` crate** - the validation orchestrator and pipeline adapters live in their own library crate now, so external vendors can produce structured validation results without spawning the CLI as a subprocess. See [Contributing](Contributing) for the crate's layout.
- **`egui_dock` 0.18** is the dock backend (with `serde` enabled for layout persistence). Custom tab variants live in `solarxy-app::gui::dock`.

## v0.5.0 - Two binaries, native installers, GUI Preferences (April 27, 2026)

The largest release since v0.4.0. Solarxy now ships as two separate binaries with native install channels per platform; the preferences TUI was retired in favour of an in-app dialog; and a complete UI surface (menu bar, console, FPS HUD, toasts, update modal, keyboard-shortcuts overlay) landed alongside.

### Breaking changes

- **Two binaries.** The single `solarxy` command split into:
  - `solarxy` - GUI viewer (`winit` + `egui` + `wgpu`).
  - `solarxy-cli` - terminal companion: `analyze`, `view` (execs the GUI binary), and `--update`.
  Each is distributed independently; see [Installation](Installation).
- **`--mode preferences` and `--mode docs` removed.** Preferences now live in the GUI **Edit → Preferences…** dialog (`Ctrl/⌘+,`); documentation lives in this wiki. `solarxy-cli --mode <preferences|docs>` is no longer accepted.
- **`Esc` no longer quits the app.** Open modals dismiss with `Esc`; close the window or use **File → Quit** to exit.
- **Workspace refactor.** `solarxy-renderer` and `solarxy-app` were extracted from the previous monolith; the workspace is now 6 crates. Source-tree only - no end-user impact.

### GUI Preferences dialog

- New tabbed modal at **Edit → Preferences…** (`Ctrl/⌘+,`):
  - **Startup** - window size, MSAA sample count, config file path display, **Open config file** button.
  - **Interface** - default visibility of Sidebar / FPS HUD / Console docked; Recent files capacity; auto-open Model Stats on model load.
  - **Updater** - check-for-updates on launch + release channel (Stable / Prerelease).
- Staged edits with `OK` / `Cancel` / `Reset to defaults` per tab; `Esc` cancels. Window size and MSAA take effect on next launch.

### New in-app surfaces

- **Menu bar** (`F10` toggle): File / Edit / View / Window / Help. The Window menu is the single source of truth for panel visibility (Menu Bar, Sidebar, Console, Model Stats, FPS HUD). Help links directly to this wiki.
- **Console panel** (`` ` `` toggle): tracing-backed log viewer with ERROR / WARN / INFO / DEBUG filter, substring search, right-click Copy message / Copy full line. Docked or floating.
- **FPS HUD** (Window → FPS HUD): frametime + frame counter overlay.
- **Toast queue** (bottom-center, cap 5, drop oldest): status messages for screenshot saves, HDRI loads, validation results.
- **Update modal**: in-app update notification with platform-aware action (`brew upgrade`, Flathub link, or self-update via `axoupdater`).
- **Keyboard Shortcuts overlay** (`?`): read-only reference, organized by File / Window & Layout / Navigation / Shading & Inspection / Show / Lighting & Post-Processing. Source of truth for the shortcuts page on this wiki.
- **About modal**: version + project info, draggable.

### New keyboard shortcuts

| Key | Action |
| --- | --- |
| `Ctrl/⌘+,` | Open Preferences modal |
| `F10` | Toggle menu bar |
| `F11` | Toggle borderless fullscreen |
| `` ` `` | Toggle console panel |
| `?` | Open Keyboard Shortcuts overlay |
| `Shift+L` | Lock lights |
| `Shift+V` | Validation overlay |
| `Shift+T` | Cycle tone mapping |
| `Shift+D` | Toggle bloom |
| `Shift+O` | Toggle SSAO |
| `Shift+B` | Cycle bounds mode |
| `Shift+W` | Cycle wireframe weight |
| `Shift+A` | Toggle local axes |
| `E` / `Shift+E` | Exposure ± / reset |

### Distribution

Native channels per platform. cargo-dist 0.31.0 generates the CI; a custom `native-bundle` composite GitHub Action builds DMGs and AppImages in-graph (post-announce-jobs hook), avoiding the `release: published` event missing for `GITHUB_TOKEN`-created releases.

| Platform | GUI | CLI |
| --- | --- | --- |
| macOS (Apple Silicon + Intel) | Homebrew Cask `koljam/solarxy/solarxy`, DMG | Homebrew formula `koljam/solarxy/solarxy-cli`, shell installer, portable `.zip` |
| Linux (x86_64) | AppImage | Homebrew formula, shell installer, portable `.zip` |
| Windows | MSI (winget submission deferred to 0.5.1) | PowerShell installer, portable `.zip` |

`solarxy-cli --update` detects the install source (`solarxy_core::install_source::detect`) and either self-updates via `axoupdater` (shell / PowerShell installer) or prints the correct package-manager command (`brew upgrade …`, `flatpak update dev.koljam.solarxy`).

### Sidebar groups

Reorganized into six collapsible groups: **View** (mode / inspection / material / normals / UV / weight / background / bounds; UV Map sub-view when applicable), **Display** (grid / axes / local axes / lock lights / turntable + RPM slider), **Validation** (conditional; per-issue list with category color swatches), **Post-Processing** (bloom / SSAO / tone mapping / exposure slider), **Material** (roughness / metallic scales when no override is active), **Lighting** (IBL mode).

### Architecture

Workspace split into 6 crates: `solarxy` (GUI entrypoint), `solarxy-core`, `solarxy-formats`, `solarxy-renderer`, `solarxy-app`, `solarxy-cli`. The `solarxy-core::serialization` feature replaces the rc.10 `config` feature name (same gate, less ambiguous name).

### Release-candidate path

- **rc.7** - initial binary split + Flathub / Homebrew Cask / MSI / AppImage pipeline.
- **rc.8** - installer pipeline polish, native-bundle composite action, post-announce-jobs hook.
- **rc.10** - GUI Preferences dialog landed; Preferences TUI removed; `serialization` feature rename.
- **rc.11** - UI polish across menus / modals / toasts / console; CLI install-path polish.

## v0.4.2 - UI Revamp (April 13, 2026)

UI polish and refinements building on the Inspection Intelligence foundation.

### Changes

- UI revamp pass across egui panels and viewer chrome
- Visual consistency improvements across all egui windows and sidebar
- Continued refinement of the inspection workflow introduced in 0.4.0

## v0.4.1 - Stability & Test Coverage (April 9, 2026)

Post-0.4.0 stabilization release focused on robustness and codebase health.

### Highlights

- **Test suite expanded**: 54 → 111 tests (75 in crates, 10 integration, 26 in app)
- **Codebase**: 16,535 Rust lines + 1,525 WGSL lines across 4 workspace crates and 19 shaders
- Bug fixes and stability improvements following the 0.4.0 feature release

## v0.4.0 - Inspection Intelligence (April 8, 2026)

A major release that transforms Solarxy from a viewer with validation into a **visual debugger for 3D assets**. This milestone delivered 14 planned features plus 12 unplanned improvements.

### egui Integration

- Full egui integration with dark theme and semi-transparent panels
- Collapsible sidebar panel (Tab key) with inspection mode dropdown, turntable slider, IBL/SSAO/bloom toggles, tone mapping selector, and more
- All controls bidirectionally synced with keyboard shortcuts
- Model Stats floating window with vertex/triangle/polygon counts, bounding box, and validation summary
- HUD migrated from wgpu_text to egui

### Split Viewport

- Three layout modes: Single (F1), Vertical Split (F2), Horizontal Split (F3)
- Per-pane independent camera with orbit/pan/zoom
- Active pane detection by cursor position
- Camera link toggle (L key) - linked for 3D+3D, unlinked when UV Map is active

### Inspection Modes

- **Material ID**: Flat, unlit rendering with deterministic per-material colors
- **Texel Density**: Heat map visualization - blue (low) → green (target) → red (high)
- **Depth Buffer**: Linearized grayscale depth visualization
- **UV Map Mode**: 2D UV-space rendering with dark/checker/texture backgrounds
- **UV Overlap Detection**: Additive counting with percentage readback

### Validation Overlay

- Validation results rendered as visual overlays directly on the 3D model
- Non-manifold edges in red, degenerate triangles in yellow, missing UVs in pink
- Warning count in HUD, details in egui panel

### Workspace Extraction

- Single crate → 4-crate Cargo workspace:
  - **solarxy-core**: Pure data types + validation (1,913 lines)
  - **solarxy-formats**: OBJ, STL, PLY, glTF loaders (870 lines)
  - **solarxy-cli**: CLI parser, TUI apps, help content (1,808 lines)
  - **solarxy app**: Viewer + renderer (10,950 lines)

### Architecture Improvements

- State god struct decomposed into State + Renderer + ViewState + InputState
- `render()` reduced from 384 → 25 lines
- SidebarState → GuiSnapshot (snapshot-diff-writeback pattern)
- Magic byte offsets → named constants
- Self-update via axoupdater (`--update` flag)
- CI pipeline: fmt + clippy + test + 3-platform build
- Test suite: 29 → 54 tests

### Keyboard Shortcuts Added

| Key | Action |
|-----|--------|
| `1`-`5` | Inspection modes (Shaded, Material ID, UV Map, Texel Density, Depth) |
| `F1`/`F2`/`F3` | Layout modes (Single, Vertical Split, Horizontal Split) |
| `L` | Toggle camera link in split mode |
| `O` | Toggle UV overlap detection |
| `Tab` | Toggle egui sidebar |

## v0.3.1-alpha - Bug Fixes & Polish (April 5, 2026)

Pre-release patch addressing issues discovered after the 0.3.0 launch.

- Bug fixes and stability improvements
- Polish pass on viewer and TUI modes

## v0.3.0 - Full Feature Baseline (April 2, 2026)

The foundational release that established Solarxy as a complete 3D model viewer **and** validator. Introduced the four-mode architecture.

### Four Operation Modes

- **View Mode**: Real-time 3D viewer with full PBR rendering
- **Analyze Mode**: Interactive TUI with structured reports
- **Preferences Mode**: TUI-based settings editor
- **Docs Mode**: Built-in offline documentation viewer

### PBR Rendering

- Cook-Torrance BRDF with metallic-roughness workflow
- Normal mapping and real-time shadow mapping
- Image-Based Lighting (IBL) - drop custom .hdr/.exr files onto the viewer
- Screen-Space Ambient Occlusion (SSAO)
- HDR Bloom with selectable tone mapping (None, Linear, Reinhard, ACES Filmic)
- Alpha blending, 3-light system, 4x MSAA
- Shadow-catching floor, infinite grid, axis gizmo, bounding box overlays

### Visualization & Interaction

- View modes: Shaded, Shaded+Wireframe, Wireframe, Ghosted
- Normals display: Face, Vertex, Face+Vertex
- UV overlay: Gradient and Checker modes
- Background cycling, wireframe weight, exposure control
- Camera presets: Top, Front, Left, Right
- Perspective and Orthographic projection
- Turntable auto-rotation, screenshot capture
- Drag-and-drop model and HDRI loading
- Keyboard shortcut hint overlay

### Analyze Mode

- Four-tab TUI: Overview, Meshes, Materials, Validation
- Per-mesh and per-material breakdowns
- Validation checks: non-manifold edges, degenerate triangles, missing UVs/normals, invalid materials
- Export to text or JSON (pipeable to jq)

### Preferences

- Persistent TOML config at `~/.config/solarxy/config.toml`
- Three editing methods: Preferences TUI, in-viewer shortcuts (Shift+S), direct file editing
- Graceful handling of unknown fields, corrupt files, invalid values
- Recent files history (up to 20 entries)

### CLI

| Flag | Description |
|------|-------------|
| `-m, --model <PATH>` | Path to model file |
| `-M, --mode <MODE>` | view, analyze, preferences, docs |
| `-f, --format <FORMAT>` | text or json (analyze mode) |
| `-o, --output <PATH>` | Write report to file |
| `--about` | Version and project info |

## v0.2.1 - Hotfix (April 1, 2026)

Same-day patch release following v0.2.0.

- Bug fixes for issues discovered immediately after the 0.2.0 release

## v0.2.0 - Multi-Format Support & PBR (April 1, 2026)

The release that unlocked Solarxy's full potential. Added three new file formats and full PBR rendering.

### New File Formats

- **glTF 2.0 / GLB**: Full PBR metallic-roughness workflow - base color, normal maps, metallic-roughness textures, occlusion maps, emissive, alpha modes, scene hierarchy, embedded textures
- **STL**: Binary and ASCII support - geometry only, rendered with default clay material
- **PLY**: Flexible vertex attributes, optional normals/UVs, companion texture auto-detection

### Other

- PBR material pipeline fully enabled with glTF support
- Cross-platform pre-built binaries via cargo-dist (Windows, macOS ARM + x86_64, Linux)

### Format Summary

| Format | Extensions | Meshes | Materials | Textures | UVs | Normals |
|--------|-----------|--------|-----------|----------|-----|---------|
| OBJ | `.obj` | Multi | Yes (MTL) | Yes | Yes | Yes |
| STL | `.stl` | Single | No | No | No | Face only |
| PLY | `.ply` | Single | No | Auto-detected | Optional | Optional |
| glTF 2.0 | `.gltf`, `.glb` | Multi | Full PBR | Embedded/external | Yes | Yes |

## v0.1.0 - Initial Release (March 30, 2026)

The first public release of Solarxy.

- OBJ (Wavefront) file format support with meshes, materials (.mtl), textures, and UVs
- Real-time 3D rendering with wgpu (Vulkan, Metal, DirectX 12)
- Camera controls: orbit, pan, zoom
- Cross-platform: Windows, macOS, Linux
- MIT licensed, open source

**See also:** [Installation](Installation) · [User Guide](User-Guide) · [Contributing](Contributing) · [Architecture](Architecture)
