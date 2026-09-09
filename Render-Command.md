← [Home](Home) · [CLI Reference](CLI-Reference)

`solarxy-cli render` renders a scene or a model to an image file, with no window and no
browser. It exists so a render can be a step in a build rather than something a person does.

Everything a render needs is in the scene: the `render` node names the size, the engine, the
sample count and the camera. The flags below override what the node says, one value at a time,
which is what keeps the node authoritative and the flags a convenience.

For what the renderer does and does not do, see [Path-traced rendering](Path-Traced-Rendering)
and [Rendering limitations](Rendering-Limitations).

## Table of contents

- [Synopsis](#synopsis)
- [Flags](#flags)
- [Exit codes](#exit-codes)
- [Standard output is data](#standard-output-is-data)
- [Watching a render](#watching-a-render)
- [Auxiliary passes](#auxiliary-passes)
- [A render as a CI check](#a-render-as-a-ci-check)

## Synopsis

```
solarxy-cli render [OPTIONS] --out <OUT> <INPUT>
```

`<INPUT>` is a `.slxy` scene or a model file. A model has no render node, so it is framed and
rendered with defaults; a scene renders what it was authored to render.

```bash
# The scene's own settings, straight to a file
solarxy-cli render scene.slxy --out shot.png

# Override the size and the sample count
solarxy-cli render scene.slxy --out shot.png --res 1920x1080 --spp 256

# A 32-bit float image for a compositing package
solarxy-cli render scene.slxy --out shot.exr --exr-space scene-linear
```

## Flags

| Flag | What it does |
| --- | --- |
| `-o, --out <OUT>` | Where the image goes. The extension picks the format: `.png` for eight-bit, `.exr` for 32-bit float. `-` writes to standard output. **Required.** |
| `--render-node <NAME>` | Which `render` node to use, when a scene has more than one. Without it, a scene with several is an error rather than a guess. |
| `--res <WxH>` | Output size, as `1920x1080`. |
| `--spp <N>` | Samples per pixel. Path-traced renders only. |
| `--bounces <N>` | Light bounces per path. Path-traced renders only. |
| `--engine <ENGINE>` | `raster` or `path-traced`. |
| `--denoise` / `--no-denoise` | Turn the edge-aware filter on or off, overriding the scene. |
| `--seed <N>` | Fix the sampling sequence, so two runs of the same scene on the same machine produce the same image. |
| `--aov <LIST>` | Auxiliary passes written beside the image, as 32-bit float EXR: `albedo`, `normal`, `depth`. Path-traced only. When absent, the passes the render node turns on are written; a flag replaces them rather than adding to them. |
| `--exr-space <SPACE>` | Which floats a float image carries: `scene-linear` (the default) or `display`. `.exr` output only. |
| `--json` | Write a machine-readable result to standard output. |
| `--tui` | Show the render on a terminal dashboard instead of one line. Paints on standard error, so it combines with `--json`. |
| `--watch` | Show the render in a window as it converges. A build feature; a build without it says so rather than refusing the flag. |

**A flag that cannot take effect is refused, not ignored.** Asking for `--spp`, `--bounces` or
`--denoise` on a rasterized render, or `--exr-space` on a PNG, exits 1 with a message naming
the conflict, and never creates a device. Silently dropping an option is how a render farm
produces the wrong image for a week.

The check runs before anything is read when the engine came from `--engine`, and after the
document loads when it came from the scene's `render` node, since until then there is nothing
that says which engine will draw.

## Exit codes

Meaningful, so a build system can branch on them rather than parsing text.

| Code | Meaning |
| --- | --- |
| 0 | The render finished and the file was written. |
| 1 | Usage error: a flag that cannot take effect, or a malformed value. |
| 2 | The input is missing, unreadable, or not a kind this renders. |
| 3 | The scene is there but cannot be rendered: a cook failure, no render node, several with no `--render-node`, or a named node the scene lacks. |
| 4 | No GPU adapter. |
| 5 | The device failed or was lost during the render. |
| 6 | Interrupted. Nothing partial is left behind: the image is written in one call after the last tile, so a run that stops early never creates the file. |
| 7 | The image could not be encoded, or the output path could not be written. |

Codes 2 and 3 are worth telling apart in a pipeline: 2 means the file was named wrongly or is
not there, and 3 means it was found and read and the scene itself is the problem. A build
system usually retries those differently.

## Standard output is data

Progress, warnings and the dashboard all go to **standard error**. Standard output carries the
payload and nothing else, which is what makes both of these work:

```bash
# The image itself, down a pipe
solarxy-cli render scene.slxy --out - > shot.png

# The result as JSON, for a build step to read
solarxy-cli render scene.slxy --out shot.png --json | jq .
```

`--out -` and `--json` together are refused, because they would both want the same stream.

## Watching a render

`--tui` gives a terminal dashboard: a gauge, the tile grid, per-stage timings and a coarse
preview of the picture. It paints on standard error and falls back to the plain single line
when standard error is not a terminal, so a piped or logged run degrades rather than breaking.

`--watch` opens a window showing the image as it converges. It is a build feature, off in some
builds; one without it prints a note and renders anyway rather than refusing to parse.

Both are for a person watching. Neither changes the output.

## Auxiliary passes

```bash
solarxy-cli render scene.slxy --out shot.exr --aov albedo,normal,depth
```

Passes are written beside the image, named from its stem: `shot.albedo.exr`,
`shot.normal.exr`, `shot.depth.exr`. Always 32-bit float, whatever the beauty is, because an
eight-bit normal map is useless and a quantized depth is worse.

Depth is measured along the camera's axis, with a very large value where the ray hit nothing.

## A render as a CI check

A seeded render is deterministic on a given machine, which makes it a regression test for a
scene: render it, compare against a stored image, fail the job if it moved.

**A render needs a GPU, and most hosted Linux runners do not have one.** That is the first
thing to settle, before anything about flags. Solarxy's own pipeline renders on macOS runners
for exactly this reason, and the example below does the same.

```yaml
# .github/workflows/render-check.yml
name: render check
on: [push, pull_request]

jobs:
  render:
    # A GPU. Hosted Linux runners have none, and the published container image
    # carries no software rasterizer, so a Linux job needs either a self-hosted
    # runner with a GPU or Mesa's software Vulkan installed alongside.
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Solarxy
        run: brew install marko-koljancic/solarxy/solarxy-cli

      - name: Render the scene
        run: |
          solarxy-cli render scenes/hero.slxy \
            --out /tmp/hero.png \
            --res 640x360 --spp 32 --seed 1 \
            --json > /tmp/result.json

      - name: Compare against the stored frame
        run: cmp /tmp/hero.png tests/golden/hero.png
```

Three things make that a check rather than a flake. `--seed` fixes the sampling sequence. A
small `--res` and `--spp` keep it quick. And the runner image is pinned, which matters because
two GPU drivers agree about an image without agreeing about every byte of it: compare bytes on
one runner family, or compare with a tolerance across several.

**If you only want to know that the scene still renders**, and not that it renders identically,
drop the comparison and branch on the exit code. That works anywhere and survives a driver
update:

```bash
solarxy-cli render scenes/hero.slxy --out /tmp/hero.png --res 320x180 --spp 8
case $? in
  0) echo "rendered" ;;
  3) echo "the scene is broken"; exit 1 ;;
  4) echo "no GPU on this runner; skipping"; exit 0 ;;
  *) echo "render failed"; exit 1 ;;
esac
```

Exit **4** is the one to treat specially. It means the runner had no adapter, which is an
environment fact rather than anything about the scene, and letting it read as a failure trains
people to ignore the check.

See [CI/CD Integration](CI-CD-Integration) for the validation checks that sit alongside this
one, and for the published container image, which runs the analysis and validation commands
that need no GPU.
