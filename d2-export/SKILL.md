---
name: d2-export
description: >-
  Use when exporting or restyling existing D2 diagrams -- themes, sketch, layout
  engines (dagre/elk/tala), pad, watch, animate, SVG/PNG. Not for authoring
  diagram content from scratch.
metadata:
  pattern: tool-wrapper
  version: "1.0.2"
---
# D2 export

CLI themes, layouts, sketch, and export flags for existing `.d2` files. Full cheat sheet: `../d2/references/D2_THEMES_AND_CLI.md`. Entry: [D2 diagrams](../d2/SKILL.md).

## When

User asks to beautify, change theme, sketch mode, pick layout engine, export PNG/SVG, watch mode, or animate composition boards -- not to invent diagram content from scratch.

## Binary

`d2` on `PATH`.

## Commands, themes and layouts

- Command list, theme picks and layout picks: [references/commands.md](references/commands.md).

## Steps

1. Confirm the request is export or restyle only; content changes go back to [D2 diagrams](../d2/SKILL.md) or the matching specialist.
2. Pick the theme and layout engine for the context ([references/commands.md](references/commands.md)).
3. Render with `--pad=40` unless asked otherwise.
4. Check the SVG width after every render, including after a theme or layout change.
5. Look at the image: labels readable, nothing clipped.

## Done

The exported file renders without error, the width check passes, and the image has been looked at.

## Defaults

- Always `--pad=40` unless asked otherwise
- Validate/compile by rendering; fix `.d2` source on error (hand authoring back to [D2 diagrams](../d2/SKILL.md) or the matching specialist)

## Anti-patterns

- Re-authoring architecture content here -- use [D2 architecture](../d2-architecture/SKILL.md)
- Skipping width check after theme/layout changes (layout can change width)

## History
- 1.0.2: method-only pass: command, theme and layout tables moved to references/commands.md; steps and Done added (owner card t602s2864).
