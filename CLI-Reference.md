← [Home](Home)

# CLI Reference

- [Two binaries](#two-binaries)
- [`solarxy`: GUI viewer](#solarxy-gui-viewer)
- [`solarxy-cli`: terminal companion](#solarxy-cli-terminal-companion)
  - [Single-file operations](#single-file-operations)
  - [Batch validation](#batch-validation)
  - [Configuration discovery](#configuration-discovery)
  - [Self-update](#self-update)
- [`solarxy-cli render`: rendering](#solarxy-cli-render-rendering)
- [Usage examples](#usage-examples)
- [Input validation](#input-validation)

## Two binaries

Solarxy ships as two independent binaries since v0.5.0:

| Binary | Role | Window? |
| --- | --- | --- |
| `solarxy` | GUI viewer - PBR rendering, inspection, split viewport | Yes - opens a wgpu window |
| `solarxy-cli` | Terminal companion - model analysis (workspace / text / JSON), batch validation, update orchestration, GUI launcher | No (a [terminal workspace](Terminal-Workspace) in `--mode analyze`) |

`solarxy-cli --mode view` execs the sibling `solarxy` binary if it lives in the
same directory (the winget and Cask bundles install both side by side). On a CLI-only install it prints platform-specific GUI install hints
instead.

## `solarxy`: GUI viewer

```
solarxy [OPTIONS]
```

| Flag | Description | Default |
| --- | --- | --- |
| `-m, --model <PATH>` | Open a model at launch (drag-and-drop also works) | - |
| `--verbose` | Verbose logging - equivalent to `--log-level solarxy=debug` | off |
| `--log-level <DIRECTIVE>` | A `tracing` filter directive (e.g. `solarxy=debug`). `RUST_LOG`, if set, overrides this. | - |
| `--help` | Print help | - |
| `--version` | Print version | - |

The GUI binary accepts only these flags - `-M`, `-f`, `-o`, `--about`, and
`--update` live on `solarxy-cli`.

## `solarxy-cli`: terminal companion

```
solarxy-cli [OPTIONS]
```

### Single-file operations

| Flag | Description | Default | Applies to |
| --- | --- | --- | --- |
| `-m, --model <PATH>` | Path to a model file | - | required for `analyze`; optional for `view` |
| `-M, --mode <MODE>` | Operation mode: `view` or `analyze` | `view` | - |
| `-f, --format <FORMAT>` | Output format: `text` or `json` | `text` | `analyze` only |
| `-o, --output <PATH>` | Write the report to a file. `-` is a stdout synonym. | - | `analyze` / batch validation |
| `--tui-theme <NAME>` | Terminal theme for the analyze workspace. Applies at 256-colour and truecolor terminals only. See [Terminal Workspace](Terminal-Workspace#themes) | (from `tui.toml`, else `solarxy-amber`) | `analyze` only |
| `--list-tui-themes` | List every terminal theme this build can find, with a swatch of each and the directory your own themes are read from | - | - |
| `--about` | Print version, repository, and license | - | - |
| `--update` | Self-update, or print the right package-manager command - see [Self-update](#self-update) | - | - |
| `--help` | Print help | - | - |
| `--version` | Print version | - | - |

> **Removed in v0.5.0:** `--mode preferences` and `--mode docs`. Preferences
> moved to the GUI `Edit → Preferences…` dialog (`Ctrl/⌘+,`); documentation
> moved to this wiki.

**`-M analyze` with no `-o` and no `-f json` opens the
[Terminal Workspace](Terminal-Workspace)** when stdout is a terminal and it is large enough.
Redirect or pipe the output, or pass `-f text`, and you get the plain text report instead.

#### The plain text report

`-f text` is append-only across releases: every line keeps its shape and position, and new facts
are added rather than interleaved, so a script matching `Total Triangles` keeps working.

```
MODEL OVERVIEW

Model Name:       frog.obj
Mesh Count:       1
Material Count:   1
Total Vertices:   179,376
Total Indices:    179,376
Total Triangles:  59,792
Source Format:    obj
File Size:        11,773,317 bytes
Asset Category:   Default
Triangle Budget:  30,000

Bounding Box:
  Min:        [-1.000, 0.000, -0.899]
  Max:        [1.000, 1.366, 0.899]
  Size:       [2.000, 1.366, 1.798]
  Center:     [0.000, 0.683, 0.000]
  Diagonal:   3.017


MESH DETAILS

Mesh [0]:
  Vertices:        179,376
  Indices:         179,376
  Triangles:       59,792
  Normals:         179,376 ✓
  Texture Coords:  179,376 ✓
  Material:        None
  Name:            unnamed_object
  Degenerate Faces: 0
```

`Source Format`, `File Size`, `Asset Category`, `Triangle Budget`, `Name` and `Degenerate Faces`
are new in v0.8.2. The analyzer computed all six before and discarded them.

> **The JSON report carries all six as of v0.9.0** (`schema_version: 2`): `source_format`,
> `file_size_bytes`, `asset_category` and `triangle_budget` at the top level, `name` and
> `degenerate_faces` per mesh, and `dimensions` (an object with `width` and `height`, `null`
> when the resolution is not knowable) per texture entry. The v0.8.2 report deliberately held
> these back at `schema_version: 1` so a parser could not change shape underneath its
> consumers; version 1's key set is a strict subset of version 2, so a tolerant parser keeps
> working and a strict one should key on `schema_version`. The key set is pinned by test at
> both versions.
>
> **Every finding also carries its `kind`**, and has since v0.6.0, so a build system can group
> or filter by the kind of problem rather than parsing the message text. The wire strings for
> all eleven kinds are pinned by test alongside the mesh and texture key sets, so a renamed or
> added kind fails the build rather than silently changing the format under a consumer.

### Batch validation

Add `--paths` to validate many models in one run. The batch validator loads each
matched model, applies the validation policy from `solarxy.toml`, and emits a
unified report through the chosen adapter.

> **`--paths` requires `-M analyze`.** With the default `-M view`, `solarxy-cli`
> launches the GUI and ignores `--paths`. Every batch-validation command must
> include `--mode analyze`.

A canonical invocation, line-by-line:

```bash
solarxy-cli --mode analyze \           # required - selects the batch validator
  --paths "assets/**/*.glb" \           # glob; quote so the shell doesn't expand **
  --config solarxy.toml \               # optional - falls back to discovery if omitted
  --adapter generic \                   # generic or github-actions
  --adapter-format json \               # format the adapter renders (see matrix below)
  --output report.json \                # file path, or - for stdout
  --fail-on error                       # error (default) / warning / never
```

| Flag | Description | Default |
| --- | --- | --- |
| `--paths <GLOB>…` | One or more glob patterns (e.g. `'assets/**/*.glb'`). Repeatable. **Quote them** so the shell doesn't pre-expand `**`. | - |
| `--config <PATH>` | Path to a `solarxy.toml`. When omitted, [discovery](#configuration-discovery) applies. | (discovered) |
| `--adapter <NAME>` | `generic` or `github-actions` | `generic` |
| `--adapter-format <FORMAT>` | `json`, `text`, `tap`, `junit-xml`, `gha-commands`, or `sarif`. Defaults to the adapter's preferred format. | (adapter default) |
| `--fail-on <POLICY>` | Exit-code policy: `error` (validation errors fail), `warning` (errors or warnings fail), `never` (always exit 0) | `error` |

**Adapter / format support** - not every adapter renders every format:

| Format | `generic` | `github-actions` |
| --- | :---: | :---: |
| `json` | Yes | Yes |
| `text` | Yes | Yes |
| `tap` | Yes | Yes |
| `junit-xml` | Yes | Yes |
| `gha-commands` | No | Yes |
| `sarif` | No | Yes |

`generic` defaults to `json`; `github-actions` defaults to `gha-commands`.
Asking `generic` for `gha-commands` or `sarif` is an error. The rendered report
is written to `--output` (or stdout); there are no separate side-artifact files.
For full pipeline recipes see [CI/CD Integration](CI-CD-Integration).

### Configuration discovery

When `--config` is not passed, `solarxy.toml` is resolved via a four-step
priority ladder: explicit `--config` -> `$SOLARXY_CONFIG` -> nearest
`solarxy.toml` in the start directory -> parent walk up to a `.git/` directory
or the filesystem root (capped at 20 levels) -> built-in defaults.

The **start directory** differs by mode:

- Single-file `-M analyze -m <model>` - the **model's parent directory**.
- Batch `--paths` - the **current working directory**. Run `solarxy-cli` from
  your repository root, or pass `--config`, so discovery resolves the file you
  expect.

The resolved config path and a SHA-256 of its bytes are embedded in the batch
run report, so you can prove which policy validated which assets.

For the full algorithm, the discovery flowchart, and `format_version`
handling, see
[Configuration -> Discovery order](Configuration#discovery-order).

### Environment variables

| Variable | Values | Does |
| --- | --- | --- |
| `SOLARXY_CONFIG` | A path | Points at a `solarxy.toml`, second in the [discovery ladder](#configuration-discovery) |
| `SOLARXY_COLOR` | `mono`, `16`, `256`, `truecolor` | Forces the analyze workspace's colour tier ahead of every other signal |
| `SOLARXY_ASCII` | `0`, `1` | Forces Unicode or ASCII glyphs in the analyze workspace |
| `SOLARXY_MOUSE` | `1`, `true`, `yes` | Enables wheel scrolling in the analyze workspace. Off by default |
| `NO_COLOR` | Any value | Honoured: the analyze workspace renders monochrome |
| `RUST_LOG` | A tracing filter, e.g. `solarxy=debug` | Log verbosity for both binaries |

`SOLARXY_COLOR` and `SOLARXY_ASCII` are escape hatches for a terminal the detection gets wrong,
not tuning knobs. `SOLARXY_COLOR` wins outright, before `NO_COLOR`, `TERM` and `COLORTERM` are
consulted at all.

```bash
# Force the full palette on a terminal that under-reports its capabilities
SOLARXY_COLOR=truecolor solarxy-cli --mode analyze -m dragon.glb

# Box drawing and braille off, for a terminal or font without them
SOLARXY_ASCII=1 solarxy-cli --mode analyze -m dragon.glb
```

See [Terminal Workspace](Terminal-Workspace#what-your-terminal-can-do) for what each tier
changes.

### Self-update

`solarxy-cli --update` behaves differently depending on how the CLI was
installed:

| Installed via | What `--update` does |
| --- | --- |
| Shell installer / PowerShell installer / portable `.zip` | Self-update via `axoupdater` |
| Homebrew formula (`solarxy-cli`) | Prints `brew upgrade solarxy-cli` |
| Flatpak (`dev.koljam.solarxy`) | Prints `flatpak update dev.koljam.solarxy` |

Running `axoupdater` against a package-managed install would corrupt it, hence
the package-manager fallback.

## `solarxy-cli render`: rendering

Since v0.9.0 the command line renders as well as analyzes. It has its own page, because the
flag set, the exit-code contract and the CI patterns are substantial enough to bury everything
above them: see **[Render Command](Render-Command)**.

The short version:

```bash
# Whatever the scene's render node says
solarxy-cli render scene.slxy --out shot.png

# Overriding it, deterministically, for a build
solarxy-cli render scene.slxy --out shot.png --res 1920x1080 --spp 256 --seed 1
```

Exit codes are meaningful (0 success, 1 usage, 2 input, 3 scene, 4 no GPU, 5 device, 6
interrupted, 7 output), progress goes to standard error, and standard output carries the
payload only.

## Usage examples

```bash
# Open the GUI on an empty viewport
solarxy

# Open the GUI with a model at launch
solarxy -m model.obj

# GUI with verbose logging / a custom tracing filter
solarxy --verbose -m model.obj
solarxy --log-level solarxy=debug,wgpu_hal=warn -m model.obj

# Analyze a model in the terminal workspace
solarxy-cli --mode analyze -m dragon.glb

# The same, in a light-terminal theme
solarxy-cli --mode analyze -m dragon.glb --tui-theme solarxy-paper

# List the terminal themes this build can find
solarxy-cli --list-tui-themes

# Export a text report to a file
solarxy-cli --mode analyze -m dragon.glb -o report.txt

# Export a JSON report and pipe it to jq
solarxy-cli --mode analyze -m dragon.glb -f json | jq .meshes

# CLI launcher → GUI (execs the sibling solarxy binary)
solarxy-cli --mode view -m dragon.glb

# Batch validation across a glob (note: --mode analyze is required)
solarxy-cli --mode analyze --paths 'assets/**/*.glb'

# Strict gate - fail on any warning
solarxy-cli --mode analyze --paths 'assets/**/*.glb' --fail-on warning

# JUnit XML for GitLab CI / Jenkins
solarxy-cli --mode analyze --paths 'assets/**/*.glb' \
  --adapter generic --adapter-format junit-xml --output report.xml

# GitHub Actions - workflow-command annotations on the PR
solarxy-cli --mode analyze --paths 'assets/**/*.glb' --adapter github-actions

# GitHub Actions - SARIF for Code Scanning
solarxy-cli --mode analyze --paths 'assets/**/*.glb' \
  --adapter github-actions --adapter-format sarif --output solarxy.sarif

# Use a specific config (overrides discovery)
solarxy-cli --mode analyze --paths 'assets/**/*.glb' --config ./ci/solarxy.toml

# Or point at it with an environment variable
SOLARXY_CONFIG=./ci/solarxy.toml solarxy-cli --mode analyze --paths 'assets/**/*.glb'

# Self-update (or print the right package-manager command)
solarxy-cli --update

# Print version, repository, license
solarxy-cli --about
```

## Input validation

`solarxy-cli` validates `-m / --model` before proceeding:

| Condition | Message |
| --- | --- |
| File does not exist | `Model file does not exist: <path>` |
| Path is a directory | `Path is not a file: <path>` |
| Unsupported extension | `Invalid file extension '.<ext>', expected '.obj', '.stl', '.ply', '.gltf', or '.glb'` |
| No file extension | `File has no extension, expected '.obj', '.stl', '.ply', '.gltf', or '.glb'` |
| `analyze` with no `-m` and no `--paths` | `Model path required for analyze mode` |

**See also:** [Installation](Installation) · [Configuration](Configuration) · [CI/CD Integration](CI-CD-Integration) · [Keyboard Shortcuts](Keyboard-Shortcuts) · [Troubleshooting](Troubleshooting) · [User Guide](User-Guide)
