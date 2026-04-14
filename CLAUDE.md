# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is the GitHub wiki repository for **Solarxy** (https://github.com/marko-koljancic/solarxy), a Rust/wgpu 3D model viewer and validator. It contains only Markdown documentation and supporting media — no application code, no build system, no tests.

As a GitHub wiki, each `.md` file at the repo root becomes a wiki page named after the file (e.g. `Home.md` → the wiki landing page). There is no sidebar/nav generation step; page-to-page linking is done with plain Markdown links.

## Content structure

- `Home.md` — wiki landing page.
- `SolarxyDocumentation.md` — the single long-form reference document. Its table of contents near the top is the canonical outline for all user-facing docs (Quick Start, Installation, Supported File Formats, CLI Reference, View Mode, Analyze Mode, Preferences, Docs Mode, Tutorials, Troubleshooting, Appendix).
- `img/` — PNG screenshots referenced from the docs via relative paths (`img/...`).
- `gif/` — animated demos (e.g. `gif/solarxy.gif`) referenced the same way.

When adding new pages, create a new `*.md` file at the repo root and link to it from `Home.md` or `SolarxyDocumentation.md`. Keep image references as repo-relative paths so they resolve both on GitHub's wiki renderer and in local preview.

## Editing conventions (observed in SolarxyDocumentation.md)

- ATX headings (`#`, `##`, `###`); `---` horizontal rules between major sections.
- Anchor links in the TOC use GitHub's auto-generated slugs (lowercase, hyphenated, punctuation stripped). When renaming a heading, update every `[...](#anchor)` that points to it.
- Fenced code blocks with language tags (` ```bash `, ` ```toml `) — preserve them when editing.
- Centered images use a raw `<p align="center"><img ...></p>` block; other images use standard Markdown.

## Workflow

There is nothing to build, lint, or test. Changes are published by committing and pushing to the wiki remote — GitHub renders the Markdown directly. Preview locally with any Markdown viewer before pushing.
