---
name: d2-export
description: >-
  Use when exporting or restyling existing D2 diagrams -- themes, sketch, layout
  engines (dagre/elk/tala), pad, watch, animate, SVG/PNG. Not for authoring
  diagram content from scratch.
metadata:
  pattern: tool-wrapper
  version: "1.0.1"
---
# D2 export

CLI themes, layouts, sketch, and export flags for existing `.d2` files. Full cheat sheet: `../d2/references/D2_THEMES_AND_CLI.md`. Entry: [D2 diagrams](../d2/SKILL.md).

## When

User asks to beautify, change theme, sketch mode, pick layout engine, export PNG/SVG, watch mode, or animate composition boards -- not to invent diagram content from scratch.

## Binary

`d2` on `PATH`.

## Commands

```bash
# ensure d2 is on PATH
d2 --pad=40 in.d2 out.svg
d2 --pad=40 in.d2 out.png
d2 --theme=3 --pad=40 in.d2 out.svg
d2 --theme=0 --dark-theme=200 --pad=40 in.d2 out.svg
d2 --sketch --pad=40 in.d2 out.svg
d2 --layout=elk --pad=40 in.d2 out.svg
d2 --layout=tala --pad=40 in.d2 out.svg
d2 --watch --pad=40 in.d2 out.svg
d2 --animate-interval=1200 --pad=40 in.d2 out.svg
d2 themes
d2 layout
```

Always verify SVG width after render:

```bash
rg -o 'viewBox="0 0 ([0-9]+)' -r '$1' out.svg
```

## Theme picks

| Context | Theme id |
|---------|----------|
| Clean light docs | `0` Neutral Default, `3` Flagship Terrastruct |
| Soft color | `6` Grape Soda, `100` Vanilla Nitro Cola |
| Terminal aesthetic | `300` / `301` |
| Always dark | `200` Dark Mauve as `--theme` |
| Adaptive dark | `--dark-theme=200` with a light `--theme` |

## Layout picks

| Need | `--layout` |
|------|------------|
| Fast hierarchy | `dagre` (default) |
| Complex / FK row edges | `elk` |
| Software architecture routing | `tala` |

## Defaults

- Always `--pad=40` unless asked otherwise
- Validate/compile by rendering; fix `.d2` source on error (hand authoring back to [D2 diagrams](../d2/SKILL.md) or the matching specialist)

## Anti-patterns

- Re-authoring architecture content here -- use [D2 architecture](../d2-architecture/SKILL.md)
- Skipping width check after theme/layout changes (layout can change width)
