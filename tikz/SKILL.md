---
name: tikz
description: >-
  Use when authoring LaTeX TikZ figures (paths, nodes, Overleaf). Not for SysML
  Mermaid, D2 architecture posters, or DEXPI graph SSOT. For ISO 14617 P and ID
  symbols use pid-circuit-tikz.
metadata:
  version: "1.0.0"
---
# TikZ (LaTeX graphics)

Author vector figures in LaTeX with **TikZ** (`tikzpicture`). Prefer this when the deliverable is a `.tex` figure or Overleaf/PDF pipeline — not as a substitute for Mermaid (SysML reports) or D2 (architecture posters).

Docs: https://www.overleaf.com/learn/latex/TikZ_package

## When

- User asks for TikZ / PGF / LaTeX drawing / Overleaf figure
- Publication-quality vector art inside a TeX document

## When not

- SysML / `outputs/**` Mermaid → Mermaid skills
- Architecture SVG posters → D2 architecture
- DEXPI / plant graph SSOT → [pyDEXPI P and ID](../pydexpi-p-id/SKILL.md)
- ISO 14617 P and ID symbols → [PIDcircuitTikZ](../pid-circuit-tikz/SKILL.md)

## Hard rules

1. Every TikZ path ends with `;`.
2. Load `\usepackage{tikz}` and only needed `\usetikzlibrary{...}`.
3. Do not invent equipment tags beyond locks / SSOT.
4. Prefer named `\node` + `positioning` when the figure will grow.
5. Compile with pdflatex/lualatex when available; else deliver `.tex` + deps.

## Steps

1. List the nodes, connections and labels from the source; invent none.
2. Write the `.tex` figure, starting from the skeleton and vocabulary in [references/vocabulary.md](references/vocabulary.md), and follow the hard rules.
3. Compile with pdflatex or lualatex when available; otherwise deliver `.tex` plus its dependencies.
4. Check the compiled figure: it compiles cleanly, labels clear lines and nodes, nothing is clipped, and every tag comes from the source.

## Done

The figure compiles (or the `.tex` and dependencies are delivered), and the checks in step 4 pass.

## Hand off

- Routing → [Diagram routing](../diagram-routing/SKILL.md)
- ISO P and ID → [PIDcircuitTikZ](../pid-circuit-tikz/SKILL.md)
- DEXPI graph → [pyDEXPI P and ID](../pydexpi-p-id/SKILL.md)

## History
- 1.0.0: first versioned release; minimal skeleton and core vocabulary moved to references/vocabulary.md; steps, a figure check and Done added (owner card t602s2864).
