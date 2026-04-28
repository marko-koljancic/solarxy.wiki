← [Home](Home)

- [Two binaries](#two-binaries)
- [`solarxy` — GUI viewer](#solarxy--gui-viewer)
- [`solarxy-cli` — terminal companion](#solarxy-cli--terminal-companion)
- [Usage examples](#usage-examples)
- [Input validation](#input-validation)

---

## Two binaries

Solarxy ships as two independent binaries since v0.5.0:

| Binary | Role | Window? |
| --- | --- | --- |
| `solarxy` | GUI viewer (PBR rendering, inspection, split viewport) | Yes — opens a wgpu window |
| `solarxy-cli` | Terminal companion: model analysis (TUI / JSON), update orchestration, view-mode launcher | No (TUI in `--mode analyze`) |

`solarxy-cli --mode view` execs the sibling `solarxy` binary if it lives in the same directory (the MSI, Cask, and Flathub bundles install both side-by-side). On a CLI-only Homebrew install, it prints platform-specific GUI install hints.

---

## `solarxy` — GUI viewer

```
solarxy [OPTIONS]
```

| Flag | Description | Default |
| --- | --- | --- |
| `-m, --model <PATH>` | Open a model at launch (drag-and-drop also works) | -- |
| `--verbose` | Equivalent to `--log-level solarxy=debug` | off |
| `--log-level <DIRECTIVE>` | `tracing` filter (e.g. `solarxy=debug,wgpu_hal=warn`); inherits `RUST_LOG` if unset | inherit `RUST_LOG` |
| `--help` | Print help | -- |
| `--version` | Print version | -- |

The GUI ignores `-M / -f / -o / --about / --update` — those live on the CLI binary.

---

## `solarxy-cli` — terminal companion

```
solarxy-cli [OPTIONS]
```

| Flag | Description | Default | Applies to |
| --- | --- | --- | --- |
| `-m, --model <PATH>` | Path to a model file | -- | required for `analyze`; optional for `view` |
| `-M, --mode <MODE>` | Operation mode: `view` or `analyze` | `view` | -- |
| `-f, --format <FORMAT>` | Output format: `text` or `json` | `text` | `analyze` only |
| `-o, --output <PATH>` | Write report to file | -- | `analyze` only |
| `--about` | Print version, repository, license | -- | -- |
| `--update` | Self-update (shell installer); package-manager installs print the right `brew upgrade` / `flatpak update` command instead | -- | -- |
| `--help` | Print help | -- | -- |
| `--version` | Print version | -- | -- |

> **Removed in v0.5.0**: `--mode preferences` and `--mode docs`. Preferences moved to the GUI **Edit → Preferences…** dialog (`Ctrl/⌘+,`); documentation moved to this wiki.

Update behaviour by install source:

| Installed via | `solarxy-cli --update` does |
| --- | --- |
| Shell installer (`solarxy-cli-installer.sh`) / PowerShell installer / portable `.zip` | Self-update via `axoupdater` |
| Homebrew formula (`koljam/solarxy/solarxy-cli`) | Print `brew upgrade koljam/solarxy/solarxy-cli` |
| Flatpak (CLI bundled with `dev.koljam.solarxy`) | Print `flatpak update dev.koljam.solarxy` |

Source detection is the responsibility of `solarxy_core::install_source::detect`.

---

## Usage examples

```bash
# Open the GUI on an empty viewport
solarxy

# Open the GUI with a model at launch
solarxy -m model.obj

# Analyze a model in the interactive terminal report
solarxy-cli --mode analyze -m dragon.glb

# Export a text report to disk
solarxy-cli --mode analyze -m dragon.glb -o report.txt

# Export a JSON report (auto-named to <model>.json)
solarxy-cli --mode analyze -m dragon.glb -f json

# Pipe JSON to jq
solarxy-cli --mode analyze -m dragon.glb -f json | jq .meshes

# CLI launcher → GUI (execs sibling solarxy binary)
solarxy-cli --mode view -m dragon.glb

# Self-update (or print the right package-manager command)
solarxy-cli --update

# Print version, repository, license
solarxy-cli --about

# GUI verbose logging
solarxy --verbose -m model.obj

# GUI custom tracing filter
solarxy --log-level solarxy=debug,wgpu_hal=warn
```

---

## Input validation

Both binaries validate `-m / --model` before proceeding:

| Condition | Message |
| --- | --- |
| File does not exist | `Model file does not exist: <path>` |
| Path is a directory | `Path is not a file: <path>` |
| Unsupported extension | `Invalid file extension '.<ext>', expected '.obj', '.stl', '.ply', '.gltf', or '.glb'` |
| No file extension | `File has no extension, expected '.obj', '.stl', '.ply', '.gltf', or '.glb'` |
| `--format json` outside analyze mode | `Error: --format json requires --mode analyze` |
| Analyze mode without `-m` | `Model path is required for analyze mode (use -m <path>)` |

---

**See also:** [Installation](Installation) · [Keyboard Shortcuts](Keyboard-Shortcuts) · [Troubleshooting](Troubleshooting) · [User Guide](User-Guide)
