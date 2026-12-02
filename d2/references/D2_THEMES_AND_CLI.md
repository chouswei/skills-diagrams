# D2 themes, layouts, and CLI (cheat sheet)

Official docs: https://d2lang.com/tour/themes/ · https://d2lang.com/tour/layouts/

## Binary (this computer)

`d2` (on `PATH`, e.g. `$HOME/go/bin/d2`) — keep on `PATH`.

## Common render commands

```bash
export PATH="$HOME/go/bin:$PATH"
d2 --pad=40 input.d2 output.svg
d2 --pad=40 input.d2 output.png
d2 --theme=0 --pad=40 input.d2 output.svg
d2 --theme=0 --dark-theme=200 --pad=40 input.d2 output.svg
d2 --sketch --pad=40 input.d2 output.svg
d2 --layout=elk --pad=40 input.d2 output.svg
d2 --layout=tala --pad=40 input.d2 output.svg
d2 --watch --pad=40 input.d2 output.svg
d2 --animate-interval=1200 --pad=40 input.d2 output.svg   # composition boards
```

After SVG render, check width (target <1400 for laptops):

```bash
rg -o 'viewBox="0 0 ([0-9]+)' -r '$1' output.svg
```

## Themes (from `d2 themes`)

Light: 0 Neutral Default, 1 Neutral Grey, 3 Flagship Terrastruct, 4 Cool Classics, 5 Mixed Berry Blue, 6 Grape Soda, 7 Aubergine, 8 Colorblind Clear, 100 Vanilla Nitro Cola, 101 Orange Creamsicle, 102 Shirley Temple, 103 Earth Tones, 104 Everglade Green, 105 Buttered Toast, 300 Terminal, 301 Terminal Grayscale, 302 Origami, 303 C4

Dark: 200 Dark Mauve, 201 Dark Flagship Terrastruct

Special themes (e.g. Terminal) change defaults beyond color (caps, mono, fill-pattern).

## Layout engines (`d2 layout`)

| Engine | When |
|--------|------|
| `dagre` (default) | Fast hierarchical flows |
| `elk` | Complex graphs; row-accurate FK edges on sql_table |
| `tala` | Software architecture; `near` to objects; `top`/`left` locks |

Env: `D2_LAYOUT=elk` or flag `--layout=elk`.

## Defaults we use

- Always `--pad=40` unless user asks tighter
- Architecture → prefer `--layout=tala` or `elk` when dagre is too wide/crossing-heavy
- Docs/slides light → theme `0` or `3`; dark slides → `200`
