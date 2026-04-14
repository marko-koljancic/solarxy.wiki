# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is the GitHub wiki repository for **Solarxy** (https://github.com/marko-koljancic/solarxy), a Rust/wgpu 3D model viewer and validator. It contains only Markdown documentation and supporting media — no application code, no build system, no tests.

GitHub wikis are **flat**: every `.md` at the repo root becomes a page at `/wiki/<File-Name>` (hyphens in filenames render as spaces in the page title). Subfolders are ignored by the wiki UI, so keep all pages at the root. Inter-page links use `[Text](Page-Name)` with the filename (minus `.md`) as the target.

## Page layout

Curated pages (the intended wiki surface):

- `Home.md` — landing page: hero, badges, features, quick start, nav table, quick links.
- `User-Guide.md` — the full long-form reference. Starts with `← [Home](Home)` and a pointer line to the topic pages.
- `Installation.md`, `CLI-Reference.md`, `Keyboard-Shortcuts.md`, `Troubleshooting.md` — focused topic pages extracted verbatim from the User Guide. Content is duplicated by design (topic pages and the User Guide are both first-class entry points).
- `Release-Notes.md`, `Contributing.md` — stubs pointing at GitHub Releases / Issues / Discussions.

Reserved GitHub wiki filenames (do not rename):

- `_Footer.md` — rendered at the bottom of every wiki page.
- `_Sidebar.md` — hand-curated sidebar (groups: Getting Started / Reference / Help / Project). Replaces GitHub's auto-generated page list entirely, so any new page must also be added here to appear in the sidebar.

Known issues:

- `_Footer.md` has malformed nested link syntax (`[[text](url)](url)`). Pre-existing; fix only if asked.
- `SolarxyDocumentation.md` is superseded by `User-Guide.md` and is only kept until the user verifies the new page reads correctly. Do not link to it from new pages.

Assets: `img/` (PNG screenshots) and `gif/solarxy.gif`. All page references use repo-relative paths (`img/...`, `gif/...`) so they resolve on both GitHub's wiki renderer and local preview.

## Editing conventions

- ATX headings (`#`, `##`, `###`); `---` horizontal rules between major sections.
- TOC anchors rely on GitHub's auto-slug rules (lowercase, hyphenated, punctuation stripped). When renaming a heading, update every `[...](#anchor)` that points to it.
- Each non-Home page opens with `← [Home](Home)` on line 1 and closes with a "See also" footer linking to related pages.
- Fenced code blocks with language tags (` ```bash `, ` ```toml `, ` ```json `) — preserve them.
- Prefer Markdown over HTML. The one centered `<p align="center"><img>` block from the original doc was replaced with `![alt](path)` — do not reintroduce HTML image blocks.
- No `<details>` / `<summary>` or other collapsible HTML — GitHub wiki rendering is inconsistent with them.

## Workflow

Nothing to build, lint, or test. Changes publish by committing and pushing to the wiki remote — GitHub renders the Markdown directly. Preview locally with any Markdown viewer before pushing.

When adding a new topic page, update the navigation table in `Home.md` so it is discoverable.
