← [Home](Home)

`solarxy-cli --mode analyze -m <model>` opens a tiled terminal workspace: several panels visible
at once, arranged the way you want them, over one model's analysis. It replaces the four-tab
report that shipped through v0.8.1.

This page covers the workspace itself. For the flags, the batch validation mode and the
machine-readable output, see [CLI Reference](CLI-Reference).

## Table of contents

- [The first minute](#the-first-minute)
- [Panels](#panels)
- [Presets](#presets)
- [Arranging it yourself](#arranging-it-yourself)
- [Keys](#keys)
- [Themes](#themes)
- [What your terminal can do](#what-your-terminal-can-do)
- [Size](#size)
- [Mouse](#mouse)
- [Where your settings live](#where-your-settings-live)

## The first minute

```bash
solarxy-cli --mode analyze -m dragon.glb
```

Before you press anything you can see what the asset is, how its triangle count sits against its
budget, how many errors and of what kind, which meshes are missing UVs, and what its materials
are.

![The survey preset](img/solarxy-analyze-overview.png)

Then:

- **`1`** to **`9`** focus a panel by the small number in its top-left corner. The numbers run in
  reading order, left to right and top to bottom, so they match how your eye crosses the screen
  rather than how the panels happen to nest.
- **`↑` `↓`** or **`j` `k`** move the selection inside the focused panel.
- **`/`** filters the focused panel. Type, and the panel's border shows the query and a match
  count. `Esc` clears it.
- **`Enter`** maximizes the focused panel over the whole screen. `Esc` brings the grid back with
  your focus and selection where you left them.
- **`?`** opens the help overlay, which lists every key for wherever you currently are.
- **`q`** quits. **`Esc` does not quit** in this shell, unlike the four-tab report it replaced.

## Panels

Ten types. A layout can address nine, which no useful arrangement comes near.

| Panel | Shows |
| --- | --- |
| `geometry` | Identity and counts, plus the triangle budget and asset category resolved from your `solarxy.toml` |
| `health` | Severity counts, and a bar for each issue kind that occurred |
| `meshes` | The mesh table, with real mesh names, a selected row, a sort and a filter |
| `materials` | Every material, with the base colour drawn as a colour |
| `silhouette` | An orthographic projection of the model in braille. The axis cycles |
| `uv` | The UV layout drawn, with coverage, overlap and wasted area |
| `validation` | Issues grouped by kind, foldable, with a jump to the mesh an issue is about |
| `distributions` | Which meshes the model's weight is actually in, worst first |
| `textures` | Every texture slot every material references, with resolutions, in one place |
| `bounds` | The bounding box, plus the aspect a triple of decimals never makes obvious |

The focused panel is drawn with a double border and the others with a rounded single one, so
focus survives a monochrome terminal, a colour-blind reader and a 16-colour connection. Colour is
never the only signal for anything.

The focused panel's border also carries its own menu words on the right. Those are the actions
that belong to that panel and nothing else: `sort` and `filter` on the mesh table, `axis` and
`fit` on the silhouette, `group`, `severity` and `jump` on validation. Press the letter the help
overlay shows for the word.

## Presets

Three, and **`p`** cycles them.

| Preset | For |
| --- | --- |
| `survey` | The default. Everything at once: silhouette, geometry, health, meshes, materials and validation |
| `meshes` | The mesh table given most of the screen, with the silhouette, distributions and the UV layout beside it |
| `validation` | Health and textures beside a large validation panel |

![The validation preset](img/solarxy-analyze-validation.png)

A preset is a starting point, not a cage. The moment you split, close or resize anything the
layout is yours, and it comes back the next time you open the tool.

## Arranging it yourself

Arrange mode takes the **`Ctrl+w`** prefix. Every border tints while it is active and the key
strip at the bottom swaps to the arrangement grammar, so you can always tell you are in it.

| Key | Does |
| --- | --- |
| `h` `j` `k` `l` | Move focus |
| `s` `v` | Split horizontally, split vertically |
| `x` | Close the focused panel |
| `a` | Add a panel from the catalogue |
| `←` `→` | Resize the active divider |
| `=` | Balance every split |
| `Esc` | Leave arrange mode |

A split that would take either side below 24 by 6 cells is refused rather than drawn as a sliver,
and the reason appears in the focused panel's border. The same rule blocks a resize, so an
arrangement can never reach a state you cannot read.

**`Ctrl+s`** saves the current arrangement deliberately. That is separate from the automatic save
on quit, so there is always something to get back to after an afternoon of rearranging.

## Keys

Every single-letter key accepts either case. The one exception is `g` and `G`, where the vim
convention for first and last is older and stronger than the rule.

### Everywhere

| Key | Does |
| --- | --- |
| `1` to `9` | Focus a panel by its address |
| `p` | Cycle preset |
| `Ctrl+w` | Enter arrange mode |
| `Ctrl+s` | Save this layout |
| `?` | Help overlay |
| `q` | Quit |

### The focused panel

| Key | Does |
| --- | --- |
| `↑` `↓` `j` `k` | Move selection |
| `Enter` | Maximize, or open the row |
| `Esc` | Restore from maximized |
| `/` | Filter this panel |
| `s` | Cycle sort column |
| `g` `G` | First row, last row |
| `e` | Export |

`Esc` unwinds one layer at a time and never quits: it closes an overlay, then clears a filter,
then leaves arrange mode, then restores from maximized. With nothing left to go back to it tells
you that `q` is the key that quits.

This table is generated from the same source the in-app help and the bottom strip are generated
from, so if they ever disagree with this page, they are right and this page is stale.

## Themes

Four ship, and they are files rather than compiled-in constants.

| Theme | For |
| --- | --- |
| `solarxy-amber` | The default |
| `solarxy-cool` | A cooler palette |
| `solarxy-paper` | Light terminals |
| `solarxy-contrast` | High contrast |

Pick one for a single run:

```bash
solarxy-cli --mode analyze -m dragon.glb --tui-theme solarxy-paper
```

Or see what your build can find, with a swatch of each and the real directory your own themes are
read from:

```bash
solarxy-cli --list-tui-themes
```

Your own themes are TOML files in a `tui-themes` directory beside Solarxy's config file. **The
path is not the same on every platform**, which is why `--list-tui-themes` prints it:

| Platform | Directory |
| --- | --- |
| Linux | `~/.config/solarxy/tui-themes/` |
| macOS | `~/Library/Application Support/solarxy/tui-themes/` |
| Windows | `%APPDATA%\solarxy\tui-themes\` |

A theme file names the theme and overrides as many slots as it likes; the rest come from the
default, so overriding one colour does not make you responsible for the other twelve.

```toml
name = "my-theme"
author = "me"

[slots]
ground = "#f4f1ea"
ink = "#11110e"
accent = "#9a4a2e"
```

**A theme whose ink and ground fall below a 4.5:1 contrast ratio is refused by name**, the
offending slot pair is reported, and the default is used instead. A theme system that can render
the tool unreadable would be a defect rather than a feature.

## What your terminal can do

Two independent things are detected: how much colour, and which glyphs.

| Colour | Detected by | Result |
| --- | --- | --- |
| Monochrome | `NO_COLOR` is set, or `TERM=dumb` | No colour at all, and no painted background |
| 16 colour | The fallback | The shipped palette; theme files are not read |
| 256 colour | `TERM` contains `256color` | The theme, quantised, with panel backgrounds |
| Truecolor | `COLORTERM` is `truecolor` or `24bit` | The theme exactly as authored |

Below 256 colours your terminal owns the background, so Solarxy does not paint one: painting over
a background it cannot see is how ink becomes invisible. That is also why theme files are only
read at the top two tiers.

Glyphs are Unicode or ASCII, chosen from your locale. Box drawing, braille and the symbol set each
have an ASCII fallback, and braille degrades to block-character density at half the resolution
rather than disappearing. The rule for every fallback here is the same: lose detail, keep meaning.

Two environment variables override the detection when it gets your terminal wrong:

| Variable | Values | Does |
| --- | --- | --- |
| `SOLARXY_COLOR` | `mono`, `16`, `256`, `truecolor` | Forces the colour tier, ahead of every other signal |
| `SOLARXY_ASCII` | `0`, `1` | Forces Unicode or ASCII glyphs |

```bash
SOLARXY_COLOR=truecolor solarxy-cli --list-tui-themes
```

## Size

The workspace targets **140 by 45** and needs at least **100 by 30**.

Below 100 by 30 it does not open. Solarxy says so, names both your size and the size it needs, and
prints the plain text report instead. The decision is made before the screen is taken, so the
message lands on your own terminal rather than flashing on one that is about to disappear. You can
ask for that report directly at any size with `--format text`.

Between 100 and 120 columns some panels are dropped rather than squeezed, in this order:
silhouette, materials, textures, bounds, distributions. At that width the question is whether the
asset passes, not what it looks like. **This is a view, not a change to your layout**: what you
arranged is untouched and is what gets saved, so a narrow window can never quietly discard panels
from it.

A terminal that will not report its size at all is taken at its word and gets the workspace.

## Mouse

Off by default. `SOLARXY_MOUSE=1` turns on wheel scrolling in the focused panel.

```bash
SOLARXY_MOUSE=1 solarxy-cli --mode analyze -m dragon.glb
```

That is currently the whole of it. Every action in this workspace has a keyboard path, so a
terminal that reports no mouse loses nothing.

## Where your settings live

The workspace keeps its own file, `tui.toml`, beside Solarxy's `config.toml` (see
[Configuration](Configuration) for the directory on your platform). It holds three things: your
theme by name, the arrangement at your last quit, and the arrangement you saved with `Ctrl+s`.

It is deliberately not a section of `config.toml`. The desktop app rewrites that whole file when
it saves, so two Solarxy processes sharing it could lose each other's writes, and a malformed
blob would cost you your dock layout and window size rather than just a panel arrangement.

Delete `tui.toml` to start over. A missing file is a normal first run, and a malformed one is
noted and then ignored rather than treated as a reason not to start.

## See also

- [CLI Reference](CLI-Reference) for flags, batch validation and the JSON report
- [Validation Reference](Validation-Reference) for what each issue kind means
- [Configuration](Configuration) for `solarxy.toml`, including the triangle budget the geometry
  panel reads
