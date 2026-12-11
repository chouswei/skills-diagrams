---
name: sfiles-pydexpi-sysml-bridge
description: >-
  Use when mapping SFILES2 or pyDEXPI/NetworkX P&ID graph topology into SysML v2
  ports, items, and connections (or reviewing Diagram's SFILES/DEXPI skill
  drafts for the SysML mapping section). Topology lands in .sysml without
  inventing equipment; Diagram owns tool skills.
metadata:
  pattern: pipeline
  version: "1.0.3"
---
# SFILES2 / pyDEXPI → SysML topology bridge

## Roles
- **Diagram:** owns tool skills (pyDEXPI load/abstract, SFILES2 encode/decode, GGILES graph↔string, D2 P&ID demoted).
- **SysML owner (this skill):** owns how graph topology lands in SysML v2 — parts/ports/items/connections only. Review the **SysML mapping** section of Diagram drafts; do not invent equipment or sizes.

If the SysML task is unclear, start at [sysml-routing](sand-workflow:sysml-routing).

## Sources (evidence, not SSOT)
| Source | What it is |
|--------|------------|
| **pyDEXPI** | DEXPI / Proteus XML → Pydantic model → NetworkX MultiDiGraph; abstractions: complete / process / conceptual (`GraphAbstractor`) |
| **SFILES 2.0** | Text flowsheet string ↔ PFD/P&ID graph (Process Intelligence Research) |
| **GGILES** | Generalized graph↔sequence (MIT); decode to NetworkX before SysML map |
| ChatP&ID / GraphRAG | DEXPI → KG → RAG ask |

`.sysml` remains **structural** SSOT for the product model. pyDEXPI NetworkX is SSOT only for **P&ID graph reasoning** (query the graph, don’t dump XML) — still map into `.sysml` before claiming SoI coverage. Foreign graphs/strings are evidence to map or gap against locks.

## Mapping rules (binding)
1. **Parts first.** Every equipment/instrument node that is in scope → existing `part` / port on SoI, or **gap** (missing) — never invent a new unit op to fill a graph node.
2. **Ports / items / connections.** Piping and signal edges → `port` + `item`/`flow` + `connection`/`bind` that already match locks; unknown edge → gap or `:ISSUE`, not a new pump/valve type.
3. **Abstraction level.** Prefer conceptual/process graph for SoI wiring; complete DEXPI detail stays evidence unless a lock names the tag.
4. **No invented numbers.** No mL / λ / path / size from the graph unless the user locked a number.
5. **Locks win.** Named project locks override graph suggestions that conflict -> **contradict** if the model does the opposite, else gap. Customer lane names stay out of this generic bridge.

## Review checklist (Diagram skill draft)
When reviewing Diagram's SFILES/DEXPI skill:
- [ ] SysML mapping section cites ports/items/connections, not only drawing steps
- [ ] Explicit "no invent equipment" + gap vs invent
- [ ] Project lock list referenced or linked (lane wall: customer lane names stay out of this generic bridge)
- [ ] Clear handoff: Diagram produces graph/D2; SysML agent edits `.sysml`
- [ ] Lane wall respected (do not mix customer lanes in this generic bridge)

## Output shape
Covered / gap / contradict for topology claims; hold implement unless asked to cut `.sysml`.

## History
- 1.0.3 (2026-12-11): graph-store pointers removed (mapping rule 6 and the ChatP&ID crosswalk name); topology lands in the SysML model on SysMLEdge (owner decision 2026-12-11).
- 1.0.2 (2026-12-11): only the graph-store mapping step is marked tool developers only; other bots pointed to SysMLEdge or Atelier (owner card t529s2479).
