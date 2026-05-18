# vibe drafting

> **Vibe Drafting** — designers describe, AI drafts.
> The design counterpart to Vibe Coding (Karpathy, 2025).

**Status:** Building in private. First public release planned for late 2026.

---

## The thesis — the 10 / 90 split

In any visual, spatial, or structural design domain, the time split between
**intent** and **production** is roughly 10 / 90:

- **10%** — the designer thinks. What should the room feel like? Where does the
  player enter the level? Which fixture goes on which circuit?
- **90%** — the designer produces. Finding the right family, setting parameters,
  positioning, aligning, snapping, refreshing views, re-exporting...

Vibe Coding showed that AI can absorb the 90% production-overhead in software
authoring. We're betting the same model collapses across drafting:

> Anywhere a domain expert spends most of their time pushing pixels, parts, or
> family parameters — rather than thinking about the design itself — Vibe
> Drafting applies.

A deliberately non-adjacent sample of where this shape shows up:

- **Game level layouts** — designers think in flow & encounter, author in tiles & nav-meshes
- **UI wireframes** — designers think in user-journey, author in pixel-perfect alignment
- **Theatrical / event lighting plans** — designers think in mood & cue, author in fixture-by-fixture rigging
- **Mechanical drawings** — engineers think in tolerance & function, author in dimensions & projections
- **Electrical schematics** — engineers think in circuit logic, author in symbol placement & routing
- **Spatial layouts** (rooms, public spaces, retail floors) — designers think in experience, author in furniture, fixtures, and alignment

The structural commonality: **intent compresses to a few sentences; production
expands to thousands of clicks**.

---

## How we get there

A language-driven design runtime, split cleanly into two layers:

- **A universal core.** AI agent runtime, file-driven project state, MCP-based
  tool protocol, constraint validation, Git-native versioning. Domain-agnostic.
- **Domain plugins.** Independently authored and distributed, each one carrying
  the system prompt, sub-agents, design rules, asset library, and tool surface
  for a specific drafting discipline. One discipline, one plugin, one GitHub
  repository.

The bet: **we don't ship every domain — we ship the runtime, and the runtime
lets each domain's experts ship the rest.**

---

## Repositories

| Repo | Status | Role in the thesis |
|---|---|---|
| [`bimcanvas`](https://github.com/vibedrafting/bimcanvas) | private alpha | Flagship runtime — our first take at the universal core |
| [`create-bimcanvas-plugin`](https://github.com/vibedrafting/create-bimcanvas-plugin) | public template | Scaffold for authoring your own domain plugin |
| [`bimcanvas-plugin-indoor-layout`](https://github.com/vibedrafting/bimcanvas-plugin-indoor-layout) | private | First reference plugin — proves the plugin model end-to-end |

---

## Roadmap

- **Phase 1** (now → late 2026) — Open the runtime and the first reference plugin to the public.
- **Phase 2** — Adjacent plugins in the same discipline family. Same project state, different professional roles.
- **Phase 3+** — Drafting beyond. Disciplines that share the 10 / 90 shape but a different visual or geometric register.

---

## Follow

Watch [`bimcanvas`](https://github.com/vibedrafting/bimcanvas) for release news.
GitHub Issues and Discussions open with the public release.
