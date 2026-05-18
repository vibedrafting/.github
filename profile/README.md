# vibe drafting

> AI-driven BIM platform. Universal runtime for plugin-based BIM domain workflows.

**Status:** Private alpha. First public release planned for late 2026.

## What we're building

A platform that connects natural-language AI agents to BIM authoring tools (Revit and beyond), so that domain experts can describe design intent and get back validated, ready-to-build BIM data.

The architecture splits into a **universal runtime** (geometry, validation, MCP protocol, file-driven persistence, AI agent runtime) and **domain plugins** (residential interior layout, electrical points, MEP routing, construction sequencing, ...). Plugins are independently distributed as GitHub repositories — install via URL, run via local Claude SDK.

## Repositories

| Repo | Status | What it is |
|---|---|---|
| [`bimcanvas`](https://github.com/vibedrafting/bimcanvas) | private alpha | Platform runtime + `core-base` default plugin |
| [`create-bimcanvas-plugin`](https://github.com/vibedrafting/create-bimcanvas-plugin) | placeholder | GitHub template for authoring your own plugin |
| `bimcanvas-plugin-indoor-layout` | private | Reference domain plugin (residential interior layout) |

## Stay in the loop

Watch [`bimcanvas`](https://github.com/vibedrafting/bimcanvas) for release announcements. Questions and ideas welcome via GitHub Issues once we open the repo.
