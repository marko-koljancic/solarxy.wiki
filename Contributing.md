← [Home](Home)

Contributions to Solarxy are welcome — bug reports, feature ideas, documentation fixes, and code are all appreciated.

## How to help

- **Report a bug or request a feature:** open an [issue](https://github.com/marko-koljancic/solarxy/issues). Include your OS, GPU, Solarxy version (`solarxy-cli --about`), and steps to reproduce. Output from `solarxy --verbose` (or right-click → Copy in the in-app console) is gold for debugging.
- **Ask a question or share a use case:** head to [Discussions](https://github.com/marko-koljancic/solarxy/discussions).
- **Propose a change:** fork the [repository](https://github.com/marko-koljancic/solarxy), create a topic branch, and open a pull request against `main`. Small focused PRs with a clear description are the easiest to review.
- **Improve docs:** this wiki is open to PRs too — clone `solarxy.wiki.git`, edit the markdown, push back. Each page already has a "See also" footer; keep cross-references consistent.

## Architecture & code conventions

For contributors hacking on the codebase, the developer-facing architecture notes live in the repo's [`CLAUDE.md`](https://github.com/marko-koljancic/solarxy/blob/main/CLAUDE.md). It covers:

- The 6-crate workspace layout (`solarxy`, `solarxy-core`, `solarxy-formats`, `solarxy-renderer`, `solarxy-app`, `solarxy-cli`)
- GPU uniform layout invariants (hand-rolled `#[repr(C)]` structs with size asserts)
- The IBL chokepoint pattern (`rebuild_light_bind_group` in `solarxy-app/src/state/update.rs`)
- Sidebar ↔ state plumbing via `GuiSnapshot`
- Cross-crate type ownership rules

Keep clippy at `pedantic` with the per-crate allow lists at the top of each `lib.rs`. Run `cargo fmt`, `cargo clippy --all-targets`, and `cargo test --workspace` before opening a PR.

## Release notes

The canonical changelog lives at [Release Notes](Release-Notes) on this wiki. There is no in-repo `CHANGELOG.md` — release-note authoring happens here, and the GitHub Release body is generated from cargo-dist's manifest.

---

**See also:** [Release Notes](Release-Notes) · [User Guide](User-Guide)
