# D2 export commands, themes and layouts

Reference for [SKILL.md](../SKILL.md). The shared cheat sheet is [D2 themes and CLI](../../d2/references/D2_THEMES_AND_CLI.md).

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
