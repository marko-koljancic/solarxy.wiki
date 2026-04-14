← [Home](Home)

# Installation

- [Pre-Built Binaries](#pre-built-binaries)
- [Building from Source](#building-from-source)
- [Verifying the Installation](#verifying-the-installation)
- [System Requirements](#system-requirements)
- [Updating](#updating)

---

## Pre-Built Binaries

Download the latest release for your platform from the [GitHub Releases](https://github.com/marko-koljancic/solarxy/releases) page. Binaries are available for:

- **Windows** (x86_64)
- **macOS** (ARM and x86_64)
- **Linux** (x86_64)

Extract the archive and run the `solarxy` binary directly. No installation step is required.

## Building from Source

If you prefer to build from source or need a platform not covered by the pre-built binaries:

1. Install the Rust toolchain from [rustup.rs](https://rustup.rs) (minimum supported Rust version: **1.92**).
2. Clone the repository:
   ```bash
   git clone https://github.com/marko-koljancic/solarxy.git
   cd solarxy
   ```
3. Build in release mode:
   ```bash
   cargo build --release
   ```
4. The binary is at `target/release/solarxy`. You can copy it anywhere on your `PATH`.

## Verifying the Installation

```bash
solarxy --version
```

For detailed version and project info:

```bash
solarxy --about
```

This prints the version, description, repository URL, license, and contact information.

## System Requirements

- A GPU with **Vulkan**, **Metal**, or **DirectX 12** support. Solarxy uses wgpu, which automatically selects the best available graphics backend for your system.
- macOS: Metal is used automatically on all supported Macs.
- Windows: DirectX 12 or Vulkan.
- Linux: Vulkan. Ensure your GPU drivers are up to date.

## Updating

If you installed Solarxy via the shell or PowerShell installer, you can update to the latest version directly from the command line:

```bash
solarxy --update
```

This checks for a newer release on GitHub and installs it automatically.

If you built from source, pull the latest changes and rebuild:

```bash
git pull
cargo build --release
```

---

**See also:** [CLI Reference](CLI-Reference) · [Troubleshooting](Troubleshooting) · [User Guide](User-Guide)
