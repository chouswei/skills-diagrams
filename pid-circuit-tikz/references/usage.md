# PIDcircuitTikZ install, minimal example and coverage

Reference for [SKILL.md](../SKILL.md).

## Install

Copy next to the main `.tex` (or into `$TEXMFHOME/tex/latex/PIDcircuitTikz/`):

- `tikzlibrarycircuits.pid.code.tex`
- `tikzlibrarycircuits.pid.ISO14617.code.tex`
- `pgflibraryshapes.gates.pid.code.tex`
- `pgflibraryshapes.gates.pid.ISO14617.code.tex`

Vendored with this skill: `lib/` (same four files).

## Minimal example

```latex
\documentclass{article}
\usepackage{tikz}
\usetikzlibrary{circuits}
\usetikzlibrary{circuits.pid.ISO14617}
\usetikzlibrary{positioning,calc}

\begin{document}
\begin{tikzpicture}[
  circuit pid ISO14617,
  every info/.style={font=\tiny}
]
  \draw (0,0)
    to [pump={name=P1,info=$P_1$}] (2,0)
    to [valve={name=V1,info'=$V_1$}] (4,0)
    to [tank={name=T1}] (5,0);
  \node[turning actuator, at={V1.center}{1}]{};
\end{tikzpicture}
\end{document}
```

Style: `circuit pid ISO14617`. Path: `\draw ... to [pump=...] ...;`. Attach actuators with `\node[turning actuator, at={V1.center}{1}]{};`.

## Coverage

ISO 14617 parts 1–15 (connections, actuators, measurement, valves, pumps, heat, separation, …). Catalog: upstream `example.tex` / `PIDcircuitTikZ.pdf`. Missing symbol → extend library; do not fake with D2 boxes.
