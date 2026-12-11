---
name: diagram-routing
description: >-
  Use first when diagram format is unclear, including Mermaid vs D2 for SysML views. Mermaid for SysML; D2 for
  architecture posters only (never P and ID); pyDEXPI for real P and ID;
  SFILES2/GGILES for strings; PIDcircuitTikZ for LaTeX ISO 14617 drawings; TikZ
  for general LaTeX figures.
metadata:
  pattern: pipeline
  version: 1.0.4
---
# Diagram routing

Pick one path, then open that skill. Do not invent a third text-to-diagram language unless the user named it.

## Project policy (locked)

| Lane | Tool | When |
|------|------|------|
| In-repo SysML figures | Mermaid | outputs report fences, IBD/state/activity |
| Stakeholder architecture SVG | D2 | slides/posters only; never P and ID |
| Real P and ID / DEXPI topology | pyDEXPI | Proteus/DEXPI to NetworkX (AGPL — flag before proprietary redistribute) |
| Flowsheet to SFILES string | SFILES2 | PFD/P and ID unit strings (MIT) |
| General graph to string | GGILES | typed NetworkX sequences (MIT) |
| LaTeX ISO 14617 P and ID drawing | PIDcircuitTikZ | publication TeX/PDF glyphs (MIT); topology SSOT stays pyDEXPI. Folder: pid-circuit-tikz |
| General TikZ figure | TikZ | non-P and ID LaTeX graphics. Folder: tikz |
| Do not: D2 for P and ID | refuse | use pyDEXPI or PIDcircuitTikZ (user rule 2026-09-10) |
| Data charts | Python | matplotlib/plotly |

## SysML views (Mermaid vs D2)

Neither language is SysML; both draw the textual model, which stays SSOT. Never invent `part` / `connection link*` in either.

| View | Primary (report) | Alternate |
|------|------------------|-----------|
| IBD / interconnection / wiring | sysml-interconnection-mermaid | D2 SVG only if asked for external share |
| BDD / block taxonomy | mermaid | d2-architecture for a poster |
| Sequence / state / activity | mermaid (behaviour refs) | d2-sequence only for a standalone SVG |
| Requirements | Mermaid `requirementDiagram` or Markdown tables | D2 tables for a slide export |
| Parametric / package / formal SysML | stay in the SysML tool/MCP; do not fake rigor in D2/Mermaid | — |

Report path: model → placement (Markdown DiagramPlan) → fenced Mermaid in `outputs/**` → `mmdc`.

## Choose

| Signal | Skill |
|--------|--------|
| P and ID / DEXPI / Proteus / plant graph | pydexpi-p-id |
| SFILES / flowsheet string | sfiles2 |
| GGILES / graph sequence | ggiles |
| TikZ P and ID / ISO 14617 / PIDcircuitTikZ | pid-circuit-tikz |
| TikZ / PGF / Overleaf (non-P and ID) | tikz |
| User asks for D2 P and ID | refuse; redirect to pyDEXPI |
| SysML interconnection in report | sysml-interconnection-mermaid |
| SysML behaviour in report | mermaid |
| Architecture SVG | d2-architecture |
| SysML from P and ID graph | sfiles-pydexpi-sysml-bridge |

## Defaults

1. SysML / report → Mermaid.
2. Architecture poster → D2 (never P and ID).
3. P and ID topology → pyDEXPI; LaTeX ISO drawing → PIDcircuitTikZ; strings → SFILES2/GGILES; never D2 for P and ID.
4. Never invent parts / instrument tags.

## CLI / install

- D2 on PATH — architecture only
- Mermaid: mmdc or npx mermaid-cli
- pyDEXPI / SFILES2 / GGILES: venv + pip
- PIDcircuitTikZ / TikZ: TeX live + libs under pid-circuit-tikz/lib/

## History
- 1.0.4 (2026-12-11): graph-store mention in the report path removed (owner decision 2026-12-11).
