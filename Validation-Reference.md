← [Home](Home)

# Validation Reference

The nine validation checks Solarxy runs against every loaded model, the
severity each can raise, what trips it, and how to surface results in the GUI,
the analyze TUI, and CI. For the `solarxy.toml` schema that toggles and tunes
these checks, see [Configuration](Configuration). For the CI pipeline recipes
that publish findings to GitHub Actions / GitLab / Jenkins / Perforce, see
[CI/CD Integration](CI-CD-Integration).

- [The nine checks](#the-nine-checks)
- [Severity and thresholds](#severity-and-thresholds)
- [Where the results appear](#where-the-results-appear)
- [The in-viewport validation overlay](#the-in-viewport-validation-overlay)
- [The Analyze TUI's Validation tab](#the-analyze-tuis-validation-tab)

---

## The nine checks

The `[validation]` table in `solarxy.toml` toggles nine checks. The analyzer,
the batch validator (`--paths`), and the GUI's `Shift+V` overlay all share this
set. All are on by default except `allow_open_mesh`. Each row notes the issue
severity it raises - **Error** or **Warning**.

| Toggle | Default | What it flags |
| --- | --- | --- |
| `normal_mismatch` | on | **Error** - a mesh declares per-vertex normals but the normal count does not match the vertex count. |
| `flipped_normals` | on | **Warning** - a triangle's averaged vertex normal points away from its geometric (winding-derived) normal, below the `thresholds.flipped_normal_dot` cutoff. Catches reversed normals left after a mirror modifier. |
| `non_manifold_edges` | on | **Error / Warning** - edges shared by **3+ triangles** (error), and - unless `allow_open_mesh` is set - **boundary/open edges** with a single adjacent face (warning). |
| `triangle_budget` | on | **Warning / Error** - the model's total triangle count exceeds the per-category `[budgets]` value: a warning over budget, an error past the tolerance band (`thresholds.triangle_budget_tolerance_percent`). |
| `allow_open_mesh` | **off** | *Modifier (not a check)* - when `true`, suppresses the boundary/open-edge warning from `non_manifold_edges` so deliberately unsealed assets don't trip CI gates. |
| `degenerate_triangles` | on | **Warning** - triangles with near-zero area (collinear or coincident vertices). |
| `material_refs` | on | **Error** - a mesh's material index points to a slot beyond the model's material list. |
| `uv_presence` | on | **Warning** - a UV-coordinate count that doesn't match the vertex count (any format), or missing UVs entirely. The missing-UV check runs for **OBJ / glTF / GLB only** - STL and PLY are exempt. |
| `index_buffer` | on | **Error** - an empty index buffer, or an index count not divisible by three (a non-triangulated mesh). |

*Phase 2: each check gets its own subsection with "common causes" and "how to
fix in your DCC tool" guidance.*

---

## Severity and thresholds

Two numeric knobs live in `[thresholds]` of `solarxy.toml`:

| Threshold | Default | What it controls |
| --- | --- | --- |
| `triangle_budget_tolerance_percent` | `20.0` | The warning-to-error boundary for `triangle_budget`. Any triangle count over budget warns; a count above `budget × (1 + tolerance%)` is an error. |
| `flipped_normal_dot` | `-0.5` | The dot-product cutoff for `flipped_normals`. A triangle is flagged when its averaged vertex normal dots below this value against the geometric (winding-derived) normal. The default `-0.5` corresponds to roughly 120° between the two normals - a clear reversal, not a noisy small-angle case. |

*Phase 2: worked example showing an asset landing in the warning band vs the
error band.*

---

## Where the results appear

The same `ValidationReport` data drives three surfaces:

- **The GUI** - `Shift+V` paints colour-coded issue highlights on the mesh, and
  the **Properties** panel's Validation section lists each issue (click a row
  to fly the active camera to it).
- **The Analyze TUI** - the Validation tab.
- **CI** - batch validation publishes findings to PR annotations, JUnit
  reports, SARIF, or plain JSON via the `--adapter` and `--adapter-format`
  flags. See [CI/CD Integration](CI-CD-Integration).

---

## The in-viewport validation overlay

*Phase 2: how the colour coding maps to issue severity, what every check looks
like as a viewport highlight, and the limitations of the overlay (it draws
inside the MSAA main pass and follows mesh visibility).*

---

## The Analyze TUI's Validation tab

*Phase 2: screenshot, the per-row severity tag and scope, filter / sort / jump
shortcuts.*

---

**See also:** [Configuration](Configuration) · [CI/CD Integration](CI-CD-Integration) · [CLI Reference](CLI-Reference) · [User Guide](User-Guide) · [Troubleshooting](Troubleshooting)
