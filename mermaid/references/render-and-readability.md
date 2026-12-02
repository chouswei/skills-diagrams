# Render, themed export and readability

Long-form notes behind the Render with mmdc, Themed or ASCII export and Readability pass sections in [SKILL.md](../SKILL.md). The long mmdc option table is in `references/mmdc-commands.md`.

## Validate and render with mmdc

- Validate only: `mmdc -i diagram.mmd`. Render by output extension: `-o diagram.svg` (default), `.png`, `.pdf`.
- A Markdown file works as input too: `mmdc -i doc.md` validates every fenced mermaid block.
- Themes `-t default|forest|dark|neutral`; background `-b transparent` or `-b '#ffffff'`; size `-w 1200 -H 800` for PNG.
- Install: `npm install -g @mermaid-js/mermaid-cli`, or `npx @mermaid-js/mermaid-cli` without a global install. mmdc drives Puppeteer, so a working headless browser is needed.
- Parse errors: read the line number, then follow [error-fixes.md](error-fixes.md) and [prohibited-characters.md](prohibited-characters.md). Common causes: `;` or `×` in labels, unquoted parentheses, `<br>` instead of `<br/>`, `style` inside `sequenceDiagram`.
- Remove temporary `*.svg` produced only to validate.

## Themed SVG and ASCII export

Scripts live in `pretty-mermaid/scripts` (`render.mjs`, `batch.mjs`, `themes.mjs`). Validate with mmdc first when syntax is uncertain; this export never replaces validation.

```bash
node pretty-mermaid/scripts/themes.mjs
node pretty-mermaid/scripts/render.mjs \
  --input diagram.mmd --output diagram.svg --format svg --theme github-light
node pretty-mermaid/scripts/render.mjs \
  --input diagram.mmd --format ascii --use-ascii
node pretty-mermaid/scripts/batch.mjs \
  --input-dir ./diagrams --output-dir ./output --format svg --theme tokyo-night --workers 4
```

- First run: `cd pretty-mermaid && npm install` if auto-install fails.
- Theme picks: dark docs `tokyo-night`, `github-dark`; light docs `github-light`, `zinc-light`; slides `zinc-light`, `dracula`. Detail: `pretty-mermaid/references/THEMES.md`.
- Common options: `--transparent`, `--font "JetBrains Mono"`, `--bg` / `--fg` / `--accent`, `--padding-x` / `--padding-y` (ASCII spacing).
- Starter `.mmd` files: `pretty-mermaid/assets/example_diagrams/`. Type notes: `pretty-mermaid/references/DIAGRAM_TYPES.md`.
- Troubleshooting: `Cannot find module 'beautiful-mermaid'` means run `npm install` in the pretty-mermaid folder; a parse error means validate with `mmdc -i file.mmd` first; use absolute paths when a relative path is not found.
- Bridge notes: [pretty-mermaid-bridge.md](pretty-mermaid-bridge.md).

## Readability pass

Run after a diagram exists and renders but is too small, cluttered or hard to scan.

1. Shorten labels and merge low-value nodes; move detail to a legend or table.
2. Prefer `flowchart TB` for long chains.
3. Raise legibility with an init block:

```mermaid
%%{init: {'themeVariables': {'fontSize': '20px'}, 'flowchart': {'nodeSpacing': 60, 'rankSpacing': 80}} }%%
flowchart TB
  A[Input] --> B[Process] --> C[Output]
```

4. Validate: `mmdc -i diagram.mmd`, or `mmdc -i doc.md` for the containing document.
5. Remove temporary `*.svg` validation artefacts.

Companions: parser-safe labels in [prohibited-characters.md](prohibited-characters.md); themed export after cleanup (above); split-figure and width rules in [viewport-and-layout.md](viewport-and-layout.md).
