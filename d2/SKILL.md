---
name: d2
description: >-
  Use when authoring or routing D2 diagrams (.d2): cluster entry for
  architecture, sequence, ERD, and export. P&ID is never D2; it goes to pyDEXPI. In-repo SysML stays Mermaid.
metadata:
  pattern: pipeline
  version: 1.0.2
---
# D2 diagrams (cluster entry)

Author and validate D2 here; open specialists when the goal matches. Docs: https://d2lang.com/

| Goal | Skill |
|------|--------|
| Create / edit / fix general `.d2`; pick specialist | **This skill** |
| Stakeholder system / network architecture SVG | [D2 architecture](../d2-architecture/SKILL.md) |
| Real P&ID / DEXPI / process graph | **Not D2** — [pyDEXPI P&ID](../pydexpi-p-id/SKILL.md) |
| Any P&ID in D2 (even on request) | **Refuse** and redirect to pyDEXPI; strings to sfiles2 / ggiles (user rule 2026-09-10: D2 is not for P&ID) |
| Sequence diagrams | [D2 sequence](../d2-sequence/SKILL.md) |
| ERD / `sql_table` | [D2 ERD](../d2-erd/SKILL.md) |
| Themes, sketch, layouts, CLI export | [D2 export](../d2-export/SKILL.md) |
| SysML in-repo / report figures | Mermaid — [Diagram routing](../diagram-routing/SKILL.md) |
| Unclear format | [Diagram routing](../diagram-routing/SKILL.md) |

Shared refs:

- [references/D2_LANGUAGE_REFERENCE.md](references/D2_LANGUAGE_REFERENCE.md)
- [references/D2_PATTERNS.md](references/D2_PATTERNS.md)
- [references/D2_THEMES_AND_CLI.md](references/D2_THEMES_AND_CLI.md)

## Defaults (project policy)

- **In-repo SysML / report → Mermaid** (primary).
- **Stakeholder architecture SVG → D2**.
- **P&ID → pyDEXPI**, never D2. Old D2 P&ID symbol assets are retired.
- CLI: `d2` (on `PATH`, e.g. `$HOME/go/bin/d2`).

## Pipeline

1. Understand type, entities, audience.
2. If figure belongs in `outputs/**` or SysML report → Mermaid.
3. If P&ID / DEXPI → [pyDEXPI P&ID](../pydexpi-p-id/SKILL.md).
4. Else hand off to architecture / sequence / ERD / export.
5. Write `.d2`, render with `d2 --pad=40`, keep viewBox width `<1400`.

## Gotchas

- `@` in labels is import syntax — quote it
- Sequence: no `style` on connections
- Prefer ASCII-safe short edge labels

## Install (if missing)

```bash
go install github.com/d2lang/d2@latest
d2 version
```
