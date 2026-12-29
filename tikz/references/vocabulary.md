# TikZ skeleton and core vocabulary

Reference for [SKILL.md](../SKILL.md).

## Minimal skeleton

```latex
\documentclass{article}
\usepackage{tikz}
\usetikzlibrary{positioning}
\begin{document}
\begin{tikzpicture}[
  box/.style={draw, thick, minimum width=2cm}
]
  \node[box] (a) {A};
  \node[box, right=of a] (b) {B};
  \draw[->] (a) -- (b);
\end{tikzpicture}
\end{document}
```

## Core vocabulary

| Need | Pattern |
|------|---------|
| Line | `\draw (x,y) -- (u,v);` |
| Curve | `\draw (a) .. controls (c1) and (c2) .. (b);` |
| Circle | `\filldraw[black] (0,0) circle (2pt);` |
| Rectangle | `\draw (0,0) rectangle (3,2);` |
| Relative place | `positioning` library + `[above=of name]` |
| Arrow | `\draw[->] (a.east) -- (b.west);` |
