← [Home](Home)

# Tutorial: Inspect a glTF for delivery

You're an artist who just received a glTF asset from a vendor and you need to
QA it before passing it down your real-time pipeline. This tutorial walks you
through the full inspection toolkit - every shading and inspection mode, the
wireframe overlay, hiding what you are not looking at, and the terminal
workspace for the structural validation report.

By the end you'll know which inspection mode to reach for given a specific
concern (Material ID for "did the vendor's material assignment survive
export?", Texel Density for "is the UV layout efficient?", Overdraw for "is
anything layered that shouldn't be?").

- [Goal](#goal)
- [Setup](#setup)
- [Step 1: Open the asset and frame it](#step-1-open-the-asset-and-frame-it)
- [Step 2: Cycle the inspection modes](#step-2-cycle-the-inspection-modes)
- [Step 3: Pull a wireframe pass](#step-3-pull-a-wireframe-pass)
- [Step 4: Hide what you are not looking at](#step-4-hide-what-you-are-not-looking-at)
- [Step 5: Run Analyze for the structural report](#step-5-run-analyze-for-the-structural-report)
- [Verify](#verify)
- [What you learned](#what-you-learned)
- [Where to go next](#where-to-go-next)

## Goal

Confirm a glTF asset is delivery-clean across geometry, materials, UVs, and
validation in one inspection pass.

## Setup

You need:

- Solarxy installed.
- A glTF or GLB to inspect. This tutorial uses Khronos `DamagedHelmet.glb`
  (the same asset as the [Quickstart](Quickstart)):

```bash
curl -LO https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Assets/main/Models/DamagedHelmet/glTF-Binary/DamagedHelmet.glb
solarxy -m DamagedHelmet.glb
```

For a multi-mesh asset (more interesting for the hiding step), substitute
`FlightHelmet` from the same repo.

## Step 1: Open the asset and frame it

The model auto-frames on load. If you ever lose the camera, press `H` to
re-frame. The scene tree lists the format, mesh count, and any
validation issues Solarxy raised at load time - glance at it before going
deeper.

## Step 2: Cycle the inspection modes

```mermaid
flowchart TD
    classDef key fill:#33415E,stroke:#FFC44C,color:#FFC44C
    classDef q fill:#1F2430,stroke:#5C6773,color:#CCCAC2

    Q[What do you want to inspect?]:::q
    Q --> A{Material<br/>assignments?}
    A -->|yes| A1[2: Material ID]:::key
    A -->|no| B{UV layout or<br/>texel density?}
    B -->|layout| B1[3: UV Map]:::key
    B -->|density| B2[4: Texel Density]:::key
    B -->|neither| C{Hidden layers<br/>or overlap?}
    C -->|depth issue| C1[5: Depth]:::key
    C -->|overdraw| C2[6: Overdraw]:::key
    C -->|neither| D{Lighting<br/>or AO?}
    D -->|yes| D1[7: AO Preview]:::key
    D -->|no| D2[1: Shaded<br/>default PBR]:::key
```

*A quick decision tree: pick a mode by the question you are trying to answer.*

Use the number keys to step through every inspection mode. Each one answers
a different question:

| Key | Mode | The question it answers |
| --- | --- | --- |
| `1` | Shaded | What does the asset look like with real materials? |
| `2` | Material ID | How many materials, and which faces use each? |
| `3` | UV Map | Is the UV layout sensible, with no overlaps or wasted space? |
| `4` | Texel Density | Is texture pixel density even across the surface? |
| `5` | Depth | Are there hidden geometry layers or unexpected scale jumps? |
| `6` | Overdraw | How much geometry is stacked on top of itself? |
| `7` | AO Preview | What does the raw SSAO buffer look like before tone mapping? |

![Six inspection modes side by side](img/inspection-modes-mosaic.png)

The texel density target lives in `config.toml` under
`[display].texel_density_target` (default `1.0`). If your asset class needs a
different density, set it there before you trust the heatmap colours. There
is no GUI control for the target - see
[Inspection → View modes and inspection modes](Inspection#view-modes-and-inspection-modes).

For UV Map mode, press `U` to cycle the UV background (Off / Gradient /
Checker). The Checker is the standard for spotting stretching at a glance.

![UV Map mode with the checker background](img/inspection-uv-map.png)

## Step 3: Pull a wireframe pass

The wireframe overlay surfaces the actual triangle topology - vendors
sometimes ship geometry with hidden subdivisions or odd quad / triangle mixes
that only show up as wireframe.

- Press `W` to enter **Shaded+Wire** view mode: PBR with the wireframe drawn
  on top.
- Press `Shift+W` to cycle the line weight: Light (1 px) → Medium (2 px) →
  Bold (3 px). Bold is best for catching very-small triangles; Light is
  cleanest for evaluating silhouette.
- Press `W` again to step to **Wireframe** only (no shading) for
  topology-only review.

![Light / Medium / Bold wireframe weights](img/inspection-wireframe-weights.png)

Press `S` to snap back to plain Shaded view mode.

## Step 4: Hide what you are not looking at

Complex assets carry many meshes. To check one part without the rest in the
way:

- Right-click it in the viewport and choose **Hide**; the same entry reads
  **Show** for something already hidden.
- Right-click and choose **Frame selection** to fly the camera to it.
- The **Tree** panel lists the whole document, with search, so it is the other
  way to find a part and act on it.

Hiding is a parameter on the node that produced the object rather than a
property of the view, so it survives a recook and is saved with the scene.

> The `Shift+H`, `Alt+H` and `/` gestures and the Hide Others and Show All
> entries were removed in v0.10.0 with the Outliner: they acted on a flat mesh
> list belonging to a loaded file, and a document is a graph.

![A single mesh hidden in the viewport](img/tutorial-outliner-isolate-A.png)

![A single mesh hidden in the viewport](img/tutorial-outliner-isolate-B.png)

Visibility is global across panes and passes - the
validation overlay, the wireframe, shadows, and the camera framing all
respect it.

## Step 5: Run Analyze for the structural report

The GUI surfaces validation findings in the Properties panel's Validation
section and as the in-viewport overlay (`Shift+V`). For a structured
text / JSON report, drop to `solarxy-cli`:

```bash
solarxy-cli --mode analyze -m DamagedHelmet.glb
```

This opens the [Terminal Workspace](Terminal-Workspace): several panels at once
rather than tabs read one at a time. Press `1`-`9` to focus a panel by the
address in its corner, `/` to filter the focused one, `Enter` to maximize it
and `Esc` to come back, `e` to export, `?` for the full key list, and `q` to
quit.

Two panels earn their place on a delivery check. **`validation`** groups issues
by kind rather than listing them flat, and `Enter` on a group folds it while
`j` on a row jumps the mesh table to the mesh the issue is about. **`uv`** draws
the UV layout and gives you coverage, overlap and wasted area, which are the
three numbers this check actually turns on and none of which the GUI reports as
a figure.

If your terminal is narrower than 100 columns or shorter than 30 rows, Solarxy
says so and prints the plain text report instead.

For a non-interactive run (CI or piping to `jq`):

```bash
solarxy-cli --mode analyze -m DamagedHelmet.glb -f json | jq .meshes
```

See
[CLI Reference → solarxy-cli: terminal companion](CLI-Reference#solarxy-cli-terminal-companion)
for every flag.

If any check needs interpretation, the per-check detail (what trips it,
common causes, how to fix) lives on
[Validation Reference](Validation-Reference#the-nine-checks).

## Verify

By the end of the inspection pass you should have:

- Confirmed materials map cleanly (Material ID).
- Confirmed UVs are unique and texel density is even (UV Map + Texel Density).
- Confirmed no unexpected overdraw or hidden layers (Overdraw + Depth).
- Zero or accounted-for validation findings in the terminal workspace's
  `validation` panel.

If any finding turned up, fix it in your DCC and re-export. If the asset
deliberately uses open meshes (e.g. card-based foliage), set
`allow_open_mesh = true` in your project `solarxy.toml` - see
[Tutorial: Build a custom validation policy](Tutorial-Custom-Validation-Policy).

## What you learned

- **Inspection modes compose, view modes layer.** Inspection mode picks the
  shader output (1-7); view mode picks the surface representation (W cycles
  Shaded → Shaded+Wire → Wireframe; X toggles Ghosted; S snaps back to
  Shaded). You can run Texel Density (`4`) in Wireframe view (`W`).
- **UV Map is a pane mode.** `3` flips the active pane into 2D UV space; it
  isn't an overlay on the 3D view. Use split-view (`F2`) to see both at
  once.
- **Visibility is global.** Hiding something hides it everywhere - shadows,
  wireframe, validation overlay, framing.
- **The TUI is the canonical structural report.** The GUI overlay shows you
  where issues are; the TUI tells you what they are and lets you export the
  finding list as text or JSON.

## Where to go next

- [Tutorial: First review session](Tutorial-First-Review-Session) - leave
  feedback on what you found here.
- [Tutorial: Validate in CI](Tutorial-Validate-In-CI) - make these checks
  block bad assets at PR time.
- [Inspection](Inspection) - the full reference for every mode and overlay.

**See also:** [Inspection](Inspection) · [Quickstart](Quickstart) · [Validation Reference](Validation-Reference) · [Tutorial: Validate in CI](Tutorial-Validate-In-CI)
