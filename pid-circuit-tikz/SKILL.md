---
name: pid-circuit-tikz
description: >-
  Use when drawing ISO 14617 P and ID symbols in LaTeX with PIDcircuitTikZ (TikZ
  circuits.pid). Prefer pyDEXPI for topology SSOT; never D2 for P and ID. MIT.
metadata:
  version: "1.0.0"
---
# PIDcircuitTikZ

Draw **ISO 14617** P and ID symbols in LaTeX via TikZ `circuits.pid` / `circuits.pid.ISO14617`.

Upstream: https://github.com/jellespijker/PIDcircuitTikZ  
License: **MIT**.

## Role vs other P and ID tools

| Need | Skill |
|------|--------|
| Topology SSOT / Proteus / GraphRAG | [pyDEXPI P and ID](../pydexpi-p-id/SKILL.md) (**primary**) |
| Flowsheet ↔ string | [SFILES 2.0](../sfiles2/SKILL.md) / [GGILES](../ggiles/SKILL.md) |
| LaTeX / PDF drawing with ISO 14617 glyphs | **This skill** |
| D2 plant sketch | **Refuse** (rule in [diagram-routing](../diagram-routing/SKILL.md)) |

Prefer **DEXPI graph** for reasoning; use this when the user wants a **TeX/PDF symbol drawing**. Do not invent tags beyond locks / graph.

## When

- TikZ P and ID, ISO 14617 symbols, or PIDcircuitTikZ by name
- Deliverable is `.tex` + PDF with standard process glyphs
- Annotating known topology (locks or pyDEXPI graph) as a publication figure

## When not

- No clear target / halt redraw spam → stop
- Machine-readable plant graph → pyDEXPI first
- Architecture posters → D2; SysML report → Mermaid

## Install, example and coverage

- Library files, a minimal example and symbol coverage: [references/usage.md](references/usage.md).

## Hard rules

1. Locks / pyDEXPI graph are SSOT — TikZ is a **drawing**.
2. No invented equipment, tags, or setpoints.
3. Name components (`name=...`) so instruments/actuators can attach.
4. One clear figure pass; no redraw spam without a named delta.
5. If `pdflatex` missing, deliver `.tex` + library file list.

## Compile

```bash
pdflatex -interaction=nonstopmode figure.tex
```

## Steps

1. Take the topology from the locks or the pyDEXPI graph; invent no equipment, tags or setpoints.
2. Copy the library files next to the `.tex` and write the figure from the example ([references/usage.md](references/usage.md)), naming components so instruments and actuators can attach.
3. Compile with `pdflatex`; if it is missing, deliver the `.tex` and the library file list.
4. Check the compiled figure: standard ISO 14617 glyphs, labels readable, nothing clipped, and every tag from the source.

## Done

The figure compiles (or the `.tex` and library list are delivered), and the checks in step 4 and the hard rules pass.

## Hand off

- Routing → [Diagram routing](../diagram-routing/SKILL.md)
- General TikZ → [TikZ](../tikz/SKILL.md)
- DEXPI → [pyDEXPI P and ID](../pydexpi-p-id/SKILL.md)
- SysML from graph → [sfiles-pydexpi-sysml-bridge](../sfiles-pydexpi-sysml-bridge/SKILL.md)

## Refs

- `lib/` (vendored PIDcircuitTikZ libraries)
- `references/STACK.md`

## History
- 1.0.0: first versioned release; install, minimal example and coverage moved to references/usage.md; steps and Done added (owner card t602s2864).
