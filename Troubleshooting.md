← [Home](Home)

# Troubleshooting

- [Common Issues](#common-issues)
- [Performance Tips](#performance-tips)
- [Config Reset](#config-reset)

---

## Common Issues

**"Model file does not exist: \<path\>"**
Check that the file path is correct. Use an absolute path if relative paths are not resolving as expected.

**"Path is not a file: \<path\>"**
You passed a directory instead of a file. Specify the path to the model file itself.

**"Invalid file extension '.\<ext\>'"**
Solarxy supports `.obj`, `.stl`, `.ply`, `.gltf`, and `.glb`. Rename or convert your file to a supported format.

**"File has no extension"**
Solarxy requires a file extension to determine the format. Add the appropriate extension to the filename.

**"Error: --format json requires --mode analyze"**
The `-f json` flag only works with analyze mode. Use `-M analyze` together with `-f json`.

**"Model path is required for analyze mode"**
Analyze mode requires a model file. Use `-m <path>` to specify one.

**Black or incorrect rendering**
Check that your GPU drivers are up to date. Solarxy requires Vulkan (Linux/Windows), Metal (macOS), or DirectX 12 (Windows) support.

**Model loads but materials or textures are missing**
- For OBJ: ensure the `.mtl` file is in the same directory as the `.obj` file, and that texture paths inside the MTL are correct and the image files exist.
- For glTF: ensure external texture files are present relative to the `.gltf` file, or use `.glb` which embeds everything.

**"Warning: invalid msaa_sample_count \<N\> in config"**
Your config file has an unsupported MSAA value. Only 1, 2, and 4 are valid. Solarxy falls back to 4 and continues normally.

**"Warning: failed to parse config.toml"**
The config file has invalid TOML syntax. Delete or fix it; Solarxy uses defaults when the file cannot be parsed.

**"HDRI error: \<message\>"**
The dropped `.hdr` or `.exr` file could not be parsed. Verify the file is a valid HDR image.

**"Unsupported format: .\<ext\>"**
You dropped a file type that Solarxy does not support. Only model files (`.obj`, `.stl`, `.ply`, `.gltf`, `.glb`) and HDRI files (`.hdr`, `.exr`) can be dropped onto the viewer.

## Performance Tips

If you experience slow frame rates or lag:

- **Reduce MSAA** -- change `msaa_sample_count` from 4 to 2 or 1 in preferences. This is the most impactful change.
- **Disable SSAO** -- press **Shift+O** in the viewer. SSAO requires an additional rendering pass.
- **Disable Bloom** -- press **Shift+D**. Bloom requires three additional full-screen passes.
- **Disable IBL** -- press **I** to turn off image-based lighting.
- Large models (millions of polygons) take longer to load. The viewer displays a loading message during this time. Once loaded, rendering performance depends on your GPU.

## Config Reset

To reset all preferences to defaults, delete the config file:

- **macOS:** `rm ~/Library/Application\ Support/solarxy/config.toml`
- **Linux:** `rm ~/.config/solarxy/config.toml`
- **Windows:** Delete `C:\Users\<User>\AppData\Roaming\solarxy\config.toml`

Solarxy recreates the file with defaults the next time you save preferences.

---

**See also:** [Installation](Installation) · [CLI Reference](CLI-Reference) · [User Guide](User-Guide)
