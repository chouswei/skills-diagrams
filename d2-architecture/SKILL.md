---
name: d2-architecture
description: >-
  Use when drawing stakeholder D2 architecture SVGs (containers, icons, width
  control, tala/elk). Not for in-repo SysML report Mermaid figures,
  sequence-only, or ERD-only.
metadata:
  pattern: pipeline
  version: "1.0.3"
---
# D2 architecture

Build **stakeholder** system, network, and microservices architecture diagrams in D2 (standalone SVG/PNG). Entry/router: [D2 diagrams](../d2/SKILL.md). Patterns: `../d2/references/D2_PATTERNS.md`.

## When

- Slides, external share, dense architecture poster, themed/sketch deploy map
- Boxes-and-arrows systems, cloud topology, service maps **as SVG assets**
- User explicitly wants D2 polish (icons, tala/elk, themes)

## When not

- In-repo SysML report figures (`outputs/**/*.md`) -- use SysML interconnection Mermaid (the `sysml-interconnection-mermaid` skill, if installed) / [Diagram routing](../diagram-routing/SKILL.md)
- Sequence-only or ERD-only -- use those D2 specialists
- Replacing the placement -> Mermaid -> `mmdc` desk path

## Pipeline

1. Inventory nodes and edges from the **same model** as Mermaid views when SysML-backed (part usages / `link*`); never invent.
2. Prefer **one diagram per intent** (overview vs detail); split if crowded.
3. Write `.d2` with `direction: down`, `classes:` for layer colors, containers for boundaries.
4. Render with pad; prefer `--layout=tala` or `--layout=elk` if dagre crossings/width hurt:

```bash
# ensure d2 is on PATH
d2 --pad=40 --layout=tala architecture.d2 architecture.svg
rg -o 'viewBox="0 0 ([0-9]+)' -r '$1' architecture.svg
```

5. If width >=1400, apply width tactics below and re-render.
6. Before handing over, run layout-review on the SVG and fix what it lists.

## Patterns

- Titled containers with a transparent markdown child, icons, and classes with globs: [D2 patterns](../d2/references/D2_PATTERNS.md) and [D2 language reference](../d2/references/D2_LANGUAGE_REFERENCE.md) (globs).

## Width tactics (mandatory for architecture)

1. Default `direction: down` (not `right`).
2. Minimize sibling peers at one depth -- chain with `a -> b -> c`.
3. Collapse many children into one md list inside a titled container.
4. Shorten labels; move detail to notes or a second diagram.
5. Verify viewBox width after every render; split the diagram if still too wide.

## Layout engine picks

| Need | Layout |
|------|--------|
| Simple hierarchy | `dagre` |
| Dense service map / fewer crossings | `elk` or `tala` |
| Architecture-native routing, position locks | `tala` |

## Anti-patterns

- Four+ sibling services side-by-side inside one container (width bomb)
- Mixing power/network/app concerns in one figure when a split is clearer
- Inventing infra / `link*` the model does not have
- Putting D2 where a report Mermaid fence is required

## Done

The SVG renders, its viewBox width is under 1400, the anti-patterns are clear, and layout-review passes.

## Hand off

- In-repo SysML interconnection -> SysML interconnection Mermaid (the `sysml-interconnection-mermaid` skill, if installed)
- Sequence of calls -> [D2 sequence](../d2-sequence/SKILL.md)
- Database schema -> [D2 ERD](../d2-erd/SKILL.md)
- Theme/sketch/export flags -> [D2 export](../d2-export/SKILL.md)

## History
- 1.0.3: method-only pass: Patterns code samples replaced by pointers to the shared D2 references, which already hold them; layout-review pointer and Done section added (owner card t602s2864).
- 1.0.2 (2026-12-11): graph-store mention removed (owner decision 2026-12-11).
