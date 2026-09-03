← [Home](Home)

# FAQ

Short answers to the questions that come up most often. Each entry is one
short paragraph; the linked page carries the full detail. Ordered roughly
by guessed frequency, hottest first.

- [I ran `solarxy-cli --paths "..."` and the GUI launched. Why?](#paths-and-mode-analyze)
- [My markers disappeared after re-exporting the model.](#markers-disappeared-after-re-export)
- [Which `solarxy.toml` did Solarxy actually pick up?](#which-solarxytoml-was-used)
- [What is the difference between shading mode and inspection mode?](#shading-vs-inspection-mode)
- [How do I save preferences? I remember `Shift+S` used to work.](#save-preferences)
- [Why does the menu bar say "Review" with an amber dot?](#review-amber-dot)
- [Where do I find the keyboard shortcuts inside the app?](#in-app-shortcuts)
- [Can I switch themes without restarting?](#theme-hot-swap)
- [Why is my Texel Density heatmap all red?](#texel-density-all-red)
- [Why are review markers invisible in the UV Map pane?](#review-markers-uv-pane)
- [Why doesn't the F4 Quad layout populate split panes with UV Map automatically?](#f4-quad-uv-map)
- [Why is there no CLI MSI on Windows?](#cli-msi-windows)
- [Does Solarxy ship a Linux aarch64 AppImage?](#linux-aarch64-appimage)
- [Why are my annotations anonymous?](#annotations-anonymous)
- [My rect-area light barely lights anything.](#area-light-dim)
- [I turned Show Helper off and the light is still showing.](#helper-versus-marker)
- [Why does my expression say the input is not connected?](#expression-not-connected)
- [Playback is really slow. Is something broken?](#slow-playback)
- [Why does my exported bundle show a blank page?](#bundle-blank)
- [My wrangle says an attribute is not on the incoming geometry.](#wrangle-missing-attr)
- [What license is Solarxy under, and what changed at 0.9.0?](#what-license)

## I ran `solarxy-cli --paths "..."` and the GUI launched. Why? <a id="paths-and-mode-analyze"></a>

`solarxy-cli` defaults to `view` mode, which launches the GUI and ignores
`--paths`. Batch validation requires the explicit `--mode analyze`, so any
invocation that uses `--paths` must also include it. The combination is
what flips dispatch from "open the GUI" to "run the batch validator." See
[CLI Reference → solarxy-cli: terminal companion](CLI-Reference#solarxy-cli-terminal-companion).

## My markers disappeared after re-exporting the model. <a id="markers-disappeared-after-re-export"></a>

They are not gone - they moved. Solarxy compared the model's current
per-mesh SHA-256 hashes against the hashes recorded in the sidecar; one
or more changed. The affected markers moved to the **Needs re-anchor**
section of the Review Panel and now render dimmed at their world-space
fallback position. Click **Re-place** on the panel row, then click the
corrected spot on the geometry. See
[Review System → Anchor stability](Review-System#anchor-stability-across-re-exports).

## Which `solarxy.toml` did Solarxy actually pick up? <a id="which-solarxytoml-was-used"></a>

Discovery walks four steps in order: explicit `--config <PATH>` if
passed, then the `$SOLARXY_CONFIG` env var, then `solarxy.toml` in the
start directory, then a parent walk up to a `.git/` directory or the
filesystem root (capped at 20 levels). For `--paths` runs the start
directory is the **current working directory**, not each asset's
directory - run CI from the repo root or pass `--config` explicitly. The
resolved config path is recorded in the batch validation run report. See
[Configuration → Discovery order](Configuration#discovery-order).

## What is the difference between shading mode and inspection mode? <a id="shading-vs-inspection-mode"></a>

View mode (`Shaded` / `ShadedWireframe` / `WireframeOnly` / `Ghosted`,
cycled with `W` and `X`) is the surface representation - shaded geometry,
edges only, semi-transparent. Inspection mode (`Shaded` / `Material ID` /
`Texel Density` / `Depth` / `Overdraw` / `AO Preview`, on keys 1, 2, 4,
5, 6, 7) is the shader output. They compose - you can run Texel Density
in Wireframe view. See
[Inspection → View modes and inspection modes](Inspection#view-modes-and-inspection-modes).

## How do I save preferences? I remember `Shift+S` used to work. <a id="save-preferences"></a>

`Shift+S` was retired in v0.6.0 RC2. The replacement is
`Edit → Save View Settings as Default` for live display / rendering /
lighting state, and the Preferences modal (`Cmd/⌘+,`) for startup-only
fields like window size and MSAA. Plain `S` now resets the active pane to
the default Shaded view mode. See
[Release Notes](Release-Notes).

## Why does the menu bar say "Review" with an amber dot? <a id="review-amber-dot"></a>

Review mode is active. While review mode is on, the `Review` label gains
an amber dot (`● Review`) and the Review Panel opens automatically. Click
on the model to place a marker; press `Shift+R` again or `Esc` to leave
review mode. See
[Review System → Entering review mode](Review-System#entering-review-mode).

## Where do I find the keyboard shortcuts inside the app? <a id="in-app-shortcuts"></a>

Press `?` while the GUI is focused to open the in-app shortcuts modal.
It is a read-only reference grouped by category (File / Window & Layout /
Navigation / Shading & Inspection / Show / Overlays / Mesh Visibility /
Review / Lighting & Post-Processing). Dismiss with `Esc`. The full
reference also lives at [Keyboard Shortcuts](Keyboard-Shortcuts).

## Can I switch themes without restarting? <a id="theme-hot-swap"></a>

Yes. Open `Edit → Preferences… → Appearance`, switch between Ayu Mirage
Dark and Ayu Mirage Light, click OK. The theme applies immediately - no
restart. The pane toolbars, sidebar, dock, status bar, and review markers
all reconfigure their palette in place. See
[Interface → Preferences](Interface#preferences).

## Why is my Texel Density heatmap all red? <a id="texel-density-all-red"></a>

The heatmap colour reflects the asset's pixel density relative to
`[display].texel_density_target` in `config.toml` (default `1.0`). All
red means the asset is densely textured compared to the target; raise the
target value in `config.toml` to match your asset class. There is no GUI
control for the target value - edit the config file from the Preferences
modal's Startup tab. See
[Inspection → View modes and inspection modes](Inspection#view-modes-and-inspection-modes).

## Why are review markers invisible in the UV Map pane? <a id="review-markers-uv-pane"></a>

Review markers anchor in 3D space, not on UV islands - they have no
meaningful position in a 2D UV-space view. Solarxy filters UV-Map panes
out of the review-overlay slice by design. If you want to see markers,
use a Scene3D pane (press `3` to switch back); for UV inspection, use a
separate pane in split-view mode. See
[Review System → What the Review System does not do](Review-System#what-the-review-system-does-not-do).

## Why doesn't the F4 Quad layout populate split panes with UV Map automatically? <a id="f4-quad-uv-map"></a>

Split layouts (F2 SplitVertical, F3 SplitHorizontal, F4 Quad, F5
ThreeLeftBig) default every pane to Scene3D - they do not auto-populate a
UV Map pane. To compare 3D and UV side by side, switch one pane to UV
Map mode by clicking inside it and pressing `3` (or use its
`[ Scene 3D ]` toolbar label and pick UV Map). Each pane carries its own
pane-mode setting. See
[Interface → Viewport layouts](Interface#viewport-layouts-split-view).

## Why is there no CLI MSI on Windows? <a id="cli-msi-windows"></a>

Deliberate. Rust CLI tools by convention distribute on Windows through
the shell / PowerShell installer + a portable `.zip` + winget, not MSI -
matching `ripgrep`, `fd`, `zoxide`, `eza`, `bat`, `delta`, and cargo-dist
itself. The GUI binary (`solarxy`) does ship as an MSI for users who
expect that on Windows; `solarxy-cli` follows the CLI convention. See
[Installation](Installation).

## Does Solarxy ship a Linux aarch64 AppImage? <a id="linux-aarch64-appimage"></a>

Not in v0.6.0. The native bundle pipeline ships x86_64 AppImages because
the upstream `appimagetool` arm64 binary is not yet stable for the
toolchain. aarch64 support is on the roadmap for v0.7.0+. For Linux arm64
today, build from source. See [Installation](Installation).

## Why are my annotations anonymous? <a id="annotations-anonymous"></a>

Author attribution is opt-in. Solarxy deliberately does not auto-derive
the author from `git config` or your operating-system username - attaching
an identity to a review is always an explicit choice. Set your display
name in **Edit → Preferences… → Interface → Reviewer name**, or add
`[review].author = "Your Name"` to your `config.toml`. See
[Review System → Author attribution](Review-System#author-attribution).

## My rect-area light barely lights anything. <a id="area-light-dim"></a>

Almost always the panel is small, far away, or both. An area light is not
a point light with a size attached: how bright it is at a surface depends
on how much of that surface's sky the rectangle covers. A 0.3 m panel three
metres away covers well under one percent of it, so it is genuinely,
correctly dim.

Make the panel bigger, move it closer, or raise Intensity a long way. A
softbox one to four metres across, placed within a few metres of the
subject, behaves the way you would expect. Intensity values that looked
right on a `point_light` will look far too low here.

Also worth checking: a rect-area light emits from **one face only** unless
you turn on Two Sided. Unrotated it faces straight down, so anything above
it is unlit. Turn on Show Helper and the stub on the rectangle points the
way it emits.

## I turned Show Helper off and the light is still showing. <a id="helper-versus-marker"></a>

Those are two different things, and only one of them is Show Helper.

The **helper** describes a light's extent: the rectangle of an area light,
the cone of a spot, the dome of a hemisphere. It is drawn in world space, so
it grows and shrinks as the camera moves, because the size it is drawing is
real. `Show Helper` on the light node is what switches it.

The **marker** only says that a light is here. It is drawn at a constant size
on screen, so a light across the scene is no harder to click than one in front
of you, and its shape tells you which of the six kinds it is. It is what you
click to select a light in the viewport, and it is not a parameter of the light
at all: switch it per pane under **Display → Light markers**.

A rendered still carries neither, along with no transform gizmo. A saved
screenshot drops the marker and the gizmo but keeps the helper, which behaves
like the grid: it is switched on deliberately, so a screenshot photographs what
the viewport was actually showing.

## Why does my expression say the input is not connected? <a id="expression-not-connected"></a>

`npoints()`, `bbox()`, `centroid()` and the other geometry queries read the
node's **own default geometry input**. On a node with nothing plugged in -
a `box`, or an unwired modifier - there is no geometry to measure, so the
expression fails and the node badges rather than quietly answering `0`.

That is deliberate: `0` is a plausible-looking number that would flow on
into a clamp and produce an object you cannot see, with nothing on screen
saying why. Wire the node up, or use `ch()` to read a parameter instead,
which does not need geometry. See [Expressions](Expressions).

## Playback is really slow. Is something broken? <a id="slow-playback"></a>

Probably not. Solarxy advances **one frame per tick** rather than skipping
to keep up with the wall clock, so a scene that is expensive to cook plays
slowly instead of dropping frames. You see every frame; it just takes as
long as the cooking takes.

That is a deliberate trade for a modeling tool: you are watching the
geometry, not hitting a broadcast deadline, and it is also what makes frame
90 look identical every time you visit it.

If it is too slow to work with, the fix is upstream of the clock. A wrangle
warns once it is running over about 50,000 elements, which is usually the
culprit; fewer scattered points or a lighter program will do it. See
[Runtime and playback](Runtime-And-Playback).

## Why does my exported bundle show a blank page? <a id="bundle-blank"></a>

The most common cause by far is opening `index.html` straight from your
file manager. The address bar will say `file://`, and browsers refuse to
load an ES module or fetch wasm from there. It is a browser security rule,
not something the bundle can work around.

Serve the folder over HTTP instead. From inside it:

```
python3 -m http.server 8000
```

then open `http://localhost:8000`.

If it is served over HTTP and still blank, check the browser: the bundle
needs WebGPU, so current Chrome or Edge, or Safari 26 and later. The page
says so when WebGPU is missing rather than showing nothing. See
[Publishing a scene](Publishing-A-Scene).

## My wrangle says an attribute is not on the incoming geometry. <a id="wrangle-missing-attr"></a>

Reading `@something` that the input does not carry is an error, on purpose,
for the same reason the geometry queries do not answer `0`: a silent
default would flow downstream and produce a wrong result with nothing on
screen explaining it.

Writing is different. Assigning to a lane that does not exist **creates**
it, at the width of whatever you assigned. So `@heat = 1;` is fine on any
geometry, while `@heat = @heat + 1;` needs a `@heat` to already be there.

Check the spelling against the **Attributes** pane, which lists exactly
what is on the geometry at that point in the graph. See
[Attribute Wrangle](Attribute-Wrangle).

## What license is Solarxy under, and what changed at 0.9.0? <a id="what-license"></a>

Solarxy is free software under the **GNU General Public License, version 3 or
later**, starting with 0.9.0. You can use it for anything, including
commercially, study how it works, share it, and change it. The one substantial
condition is reciprocal: if you distribute a modified version, you pass the
same freedoms on and make your source available.

Releases up to and including 0.8.2 were published under the MIT license. That
permission cannot be withdrawn, so if you hold one of those versions it stays
MIT for you. The change applies going forward, not backwards.

Two smaller things worth knowing:

- **An additional permission applies**, under section 7 of the GPL. It
  authorizes shipping Solarxy alongside a graph-layout library under the
  Eclipse Public License and the typefaces the interface uses, both of which
  are free software under licenses that the GPL would otherwise refuse to
  combine with. Without it, the browser app's second auto-layout algorithm and
  the interface fonts could not be distributed. The full wording is in
  `THIRD-PARTY-NOTICES.md`, which ships inside every download.
- **The reusable CI validation action is MIT, deliberately.** It runs inside
  other people's pipelines, where copyleft would be an obstacle rather than a
  protection.

If you are looking for the source that corresponds to a specific build, use the
release tag rather than the default branch: the browser app's About dialog links
it directly.

**See also:** [Troubleshooting](Troubleshooting) · [Keyboard Shortcuts](Keyboard-Shortcuts) · [Quickstart](Quickstart) · [User Guide](User-Guide)
