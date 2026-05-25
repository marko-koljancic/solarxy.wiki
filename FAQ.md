← [Home](Home)

# FAQ

Short answers to the questions that come up most often. Each entry is one
paragraph; deeper detail lives on the linked page.

> **Phase 1 scaffold.** Question stubs land here in Phase 1; Phase 2 fills in
> the answers and links.

- ["I ran `solarxy-cli --paths "..."` and the GUI launched. Why?"](#paths-and-mode-analyze)
- ["My markers disappeared after re-exporting the model."](#markers-disappeared-after-re-export)
- ["Which `solarxy.toml` did Solarxy actually pick up?"](#which-solarxytoml-was-used)
- ["What is the difference between shading mode and inspection mode?"](#shading-vs-inspection-mode)
- ["Why is my Texel Density heatmap all red?"](#texel-density-all-red)
- ["Can I switch themes without restarting?"](#theme-hot-swap)
- ["Why are review markers invisible in the UV Map pane?"](#review-markers-uv-pane)
- ["How do I save preferences? I remember `Shift+S` used to work."](#save-preferences)
- ["Why does the menu bar say "Review" with an amber dot?"](#review-amber-dot)
- ["Where do I find the keyboard shortcuts inside the app?"](#in-app-shortcuts)

---

## I ran `solarxy-cli --paths "..."` and the GUI launched. Why? <a id="paths-and-mode-analyze"></a>

*Phase 2: `--mode analyze` is required for `--paths`. The default mode is
`view`, which launches the GUI and ignores `--paths`. See
[CLI Reference](CLI-Reference#batch-validation).*

---

## My markers disappeared after re-exporting the model. <a id="markers-disappeared-after-re-export"></a>

*Phase 2: the re-export changed the per-mesh hash; markers moved to "Needs
re-anchor" in the Review Panel. See
[Review System → Anchor stability](Review-System#anchor-stability-across-re-exports).*

---

## Which `solarxy.toml` did Solarxy actually pick up? <a id="which-solarxytoml-was-used"></a>

*Phase 2: discovery order is `--config` → `$SOLARXY_CONFIG` → start directory →
parent walk to `.git/` or root, capped at 20 levels. The resolved path is
recorded in the run report. See
[Configuration → Discovery order](Configuration#discovery-order).*

---

## What is the difference between shading mode and inspection mode? <a id="shading-vs-inspection-mode"></a>

*Phase 2: view mode (Shaded / Shaded+Wire / Wireframe / Ghosted) is the surface
representation; inspection mode (1-7) is the shader output. They compose. See
[Inspection → View modes and inspection modes](Inspection#view-modes-and-inspection-modes).*

---

## Why is my Texel Density heatmap all red? <a id="texel-density-all-red"></a>

*Phase 2: the `[display].texel_density_target` in `config.toml` is set lower
than your asset's actual density. There is no GUI control - edit the config
file. See [Inspection](Inspection).*

---

## Can I switch themes without restarting? <a id="theme-hot-swap"></a>

*Phase 2: yes. Ayu Mirage Dark and Light hot-swap from
`Edit → Preferences… → Appearance`. See
[Interface → Preferences](Interface#preferences).*

---

## Why are review markers invisible in the UV Map pane? <a id="review-markers-uv-pane"></a>

*Phase 2: UV panes are filtered out of the review overlay slice by design -
markers anchor in 3D space, not on UV islands. See
[Review System → What the Review System does not do](Review-System#what-the-review-system-does-not-do).*

---

## How do I save preferences? I remember `Shift+S` used to work. <a id="save-preferences"></a>

*Phase 2: `Shift+S` was retired in v0.6.0 RC2. Use
`Edit → Save View Settings as Default` to persist sidebar state, or
`Edit → Preferences…` for startup-only fields. Plain `S` now resets the active
pane to Shaded view mode. See [Release Notes](Release-Notes#v060).*

---

## Why does the menu bar say "Review" with an amber dot? <a id="review-amber-dot"></a>

*Phase 2: review mode is active. Press `Shift+R` again or `Esc` to leave. See
[Review System → Entering review mode](Review-System#entering-review-mode).*

---

## Where do I find the keyboard shortcuts inside the app? <a id="in-app-shortcuts"></a>

*Phase 2: press `?` for the in-app shortcuts modal, or see
[Keyboard Shortcuts](Keyboard-Shortcuts).*

---

**See also:** [Troubleshooting](Troubleshooting) · [Keyboard Shortcuts](Keyboard-Shortcuts) · [Quickstart](Quickstart) · [User Guide](User-Guide)
