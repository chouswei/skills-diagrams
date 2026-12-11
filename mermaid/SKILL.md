---
name: mermaid
description: >-
  Use when authoring, validating, rendering or decluttering Mermaid (.mmd / fenced mermaid): flowcharts, sequence, state, class, ER, C4, charts in Markdown; mmdc validation and SVG/PNG/PDF rendering; themed SVG or ASCII export; readability and declutter passes for small or cluttered charts. Not for D2 (.d2) diagrams (d2) or SysML deployment interconnection charts (sysml-interconnection-mermaid, separate and canonical).
metadata:
  pattern: pipeline
  version: "2.0.4"
---
# Mermaid

One skill for authoring, validating (mmdc), rendering, themed or ASCII export and readability passes. SysML deployment interconnection charts stay with sysml-interconnection-mermaid (the `sysml-interconnection-mermaid` skill, if installed) (canonical).

## Author and validate
1. **Understand:** diagram type, entities, relations; new, edit, or from code (see [error-fixes.md](references/error-fixes.md#code-to-diagram)).
2. **Write:** load only the needed `examples/<type>.md` (flowchart, sequence, class, state, er, gantt, journey, timeline, kanban, pie, xy-chart, quadrant, sankey, radar, treemap, git, c4, requirement, architecture, block, packet, mindmap, zenuml). Patterns: `templates/common-patterns.md`.
3. **Save:** kebab-case `.mmd` named for its purpose; keep the same name across iterations.
4. **Validate (mandatory):** `mmdc -i <file>.mmd`. Never skip; validate early and after every significant edit.
5. **Fix:** follow [error-fixes.md](references/error-fixes.md) and repeat until clean. Tell the user only if repeated attempts fail.
6. **Render only on request** (next sections). A fenced block in a report `.md` needs no export; behaviour charts follow [state-diagram-layout.md](references/state-diagram-layout.md).

## Render with mmdc
- Install: `npm install -g @mermaid-js/mermaid-cli`, or `npx @mermaid-js/mermaid-cli`.
- Validate only: `mmdc -i file.mmd`. Render by extension: `mmdc -i file.mmd -o file.svg` (default), `.png` or `.pdf`.
- Flags: `-t neutral|dark|forest|default` theme, `-b transparent|'#ffffff'` background, `-w` / `-H` page size, `-c` mermaid JSON config, `-p` puppeteer config.
- Long reference (options table, common errors): `references/mmdc-commands.md` (stays in place). More: [render-and-readability.md](references/render-and-readability.md).

## Themed or ASCII export
Only after `mmdc` passes. Scripts stay in `pretty-mermaid/scripts`:
```bash
node pretty-mermaid/scripts/themes.mjs
node pretty-mermaid/scripts/render.mjs --input file.mmd --output file.svg --format svg --theme github-light
node pretty-mermaid/scripts/render.mjs --input file.mmd --format ascii --use-ascii
node pretty-mermaid/scripts/batch.mjs --input-dir ./diagrams --output-dir ./output --format svg --theme tokyo-night --workers 4
```
First run: `npm install` in `pretty-mermaid` if auto-install fails. Themes: dark docs `tokyo-night`, `github-dark`; light docs `github-light`, `zinc-light`. Bridge and options: [pretty-mermaid-bridge.md](references/pretty-mermaid-bridge.md), [render-and-readability.md](references/render-and-readability.md).

## Readability pass
For diagrams that are too small, cluttered or hard to scan:
1. Shorten labels and merge low-value nodes.
2. Use `flowchart TB` for long chains.
3. Add an init block, for example `%%{init: {'themeVariables': {'fontSize': '20px'}, 'flowchart': {'nodeSpacing': 60, 'rankSpacing': 80}} }%%` on the first line.
4. Validate with `mmdc -i <file>.mmd` (or the containing `.md`).
5. Remove temporary `*.svg` validation artefacts.

## Rules
- Meaningful node IDs, short labels, subgraphs for groups, `classDef` for consistency, `%%` title line for identity.
- One diagram per intent; split large ones; one orientation.
- State diagrams: flat `stateDiagram-v2`, `direction TB` for recovery loops, self-loops in tables.
- SysML interconnection in `projects/<name>/outputs/`: layered layout, short edge labels plus a legend, single-direction `-->`, multi-channel links collapsed to one labelled edge. Placement: [mermaid-placement-by-degree.md](references/mermaid-placement-by-degree.md); inventory: [architecture-diagrams.md](references/architecture-diagrams.md); repo rules: [repo-mermaid-rules.md](references/repo-mermaid-rules.md).
- Label safety: [prohibited-characters.md](references/prohibited-characters.md), [edge-label-parser-safety.md](references/edge-label-parser-safety.md).
- Install mmdc: see Render with mmdc.

## Retired names

## Output
```
Created: <file>.mmd
<code block>
OK Validated with mermaid-cli
```
Add `Rendered: <file>.svg` when rendered. Present only after a clean validation.

## History
- 2.0.4 (2026-12-11): graph-store steps removed from the placement references; mermaid-placement-by-degree.md now builds a Markdown DiagramPlan with degrees from the SysMLEdge model's connections (owner decision 2026-12-11).
- 2.0.3 (2026-12-11): references/mermaid-placement-by-degree.md marked for tool developers only; other bots pointed to SysMLEdge or a Markdown DiagramPlan (owner card t529s2479).
- 2.0.2 (2026-12-09): project-specific example names in the references made generic.
