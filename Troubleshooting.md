← [Home](Home)

- [Common errors](#common-errors)
- [Performance tips](#performance-tips)
- [Diagnostic tools](#diagnostic-tools)
- [Config reset](#config-reset)
- [Reporting bugs](#reporting-bugs)

---

## Common errors

### CLI input validation

| Message | What it means | Fix |
| --- | --- | --- |
| `Model file does not exist: <path>` | Path doesn't resolve | Use an absolute path; check spelling |
| `Path is not a file: <path>` | You passed a directory | Specify the model file itself |
| `Invalid file extension '.<ext>', expected '.obj', '.stl', '.ply', '.gltf', or '.glb'` | Format not supported | Convert or rename to a supported format |
| `File has no extension, …` | No extension to detect format | Add the appropriate extension |
| `Error: --format json requires --mode analyze` | `-f json` only works in analyze mode | Use `-M analyze` together with `-f json` |
| `Model path is required for analyze mode (use -m <path>)` | Analyze needs a model | Pass `-m <path>` |

### Runtime errors

**Black or incorrect rendering** — your GPU drivers are likely out of date. Solarxy needs Vulkan, Metal, or DirectX 12. Run `solarxy --verbose` and check the console (`` ` ``) for backend selection messages.

**Materials or textures missing**
- **OBJ**: ensure the `.mtl` file lives next to the `.obj` and the texture paths inside the MTL resolve. Right-click → Copy in the in-app console will give you the exact path Solarxy tried.
- **glTF**: external texture files must be present relative to the `.gltf`. Prefer `.glb` (everything embedded) for portability.

**`Warning: invalid msaa_sample_count <N> in config`** — only `1`, `2`, and `4` are valid. Solarxy falls back to `4` and continues. Fix the value via **Edit → Preferences… → Startup**.

**`Warning: failed to parse config.toml`** — invalid TOML syntax. Solarxy uses defaults when the file can't be parsed. Either fix the file (open it from **Edit → Preferences… → Startup → Open config file**) or [reset](#config-reset) it.

**HDRI errors** — the dropped `.hdr` / `.exr` couldn't be parsed. Verify the file is a valid HDR image (Solarxy uses the `image` crate; some unusual sub-formats aren't supported).

**`Unsupported format: .<ext>`** — drag-and-drop accepts model files (`.obj`, `.stl`, `.ply`, `.gltf`, `.glb`) and HDRI files (`.hdr`, `.exr`) only.

**Esc closes a modal but doesn't quit the app** — that's intentional since v0.5.0. Esc dismisses open modals (Preferences, Update, About, Keyboard Shortcuts, file dialogs). To quit, close the window or use **File → Quit**.

---

## Performance tips

If frame rate is poor or input feels laggy:

| Cost (rough) | Action | Where |
| --- | --- | --- |
| **High** | Drop MSAA from 4× → 2× → 1× | **Edit → Preferences… → Startup**, MSAA selector. Takes effect on next launch. |
| **High** | Cycle IBL down to **Diffuse** or **Off** | `Shift+I`, or sidebar **Lighting** group |
| Medium | Disable bloom | `Shift+D`, or sidebar **Post-Processing** |
| Medium | Disable SSAO | `Shift+O`, or sidebar **Post-Processing** |
| Low | Drop wireframe weight to Light | `Shift+W` |

Large models (millions of triangles) take longer to load; the viewer shows a loading toast during this time. After load, frame rate is GPU-bound — open the FPS HUD (**Window → FPS HUD**) to see frametime live.

---

## Diagnostic tools

**In-app console (`` ` ``)** — toggles a tracing-backed log viewer. Filter by ERROR / WARN / INFO / DEBUG; substring search the message column; right-click any line to copy. Default capture is `solarxy=trace`.

**Verbose CLI logging:**

```bash
solarxy --verbose -m model.obj
solarxy --log-level solarxy=debug,wgpu_hal=warn -m model.obj
RUST_LOG=solarxy=debug solarxy -m model.obj
```

**Install source + version**:

```bash
solarxy-cli --about
```

This prints version, repository, license, and the detected install source — useful when reporting a bug, since update behaviour depends on it.

---

## Config reset

Preferences live in a TOML file at a platform-specific path. To reset everything to defaults, delete the file. Solarxy recreates it on next save.

| OS | Path |
| --- | --- |
| macOS | `~/Library/Application Support/solarxy/config.toml` |
| Linux | `~/.config/solarxy/config.toml` |
| Windows | `%APPDATA%\solarxy\config.toml` (typically `C:\Users\<User>\AppData\Roaming\solarxy\config.toml`) |

You can also open the config file from inside the app: **Edit → Preferences… → Startup → Open config file**.

To reset only one tab's worth of settings, open **Edit → Preferences…** and click **Reset to defaults** — it only mutates the active tab (Startup / Interface / Updater).

---

## Reporting bugs

Open an [issue](https://github.com/marko-koljancic/solarxy/issues) with:

- OS + version
- GPU + driver version
- Solarxy version (`solarxy-cli --about`)
- Steps to reproduce
- Output from `solarxy --verbose` if relevant (or right-click → Copy from the in-app console)

---

**See also:** [Installation](Installation) · [CLI Reference](CLI-Reference) · [User Guide](User-Guide)
