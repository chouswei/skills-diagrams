---
name: pydexpi-p-id
description: >-
  Use for real P&ID via pyDEXPI (DEXPI/Proteus -> NetworkX).
  Never use D2 for P&ID (rule in diagram-routing). AGPL-3.0 -- flag before
  proprietary redistribute. Pair with SFILES2/GGILES for graph<->string.
metadata:
  pattern: pipeline
  version: "1.0.5"
---
# pyDEXPI P&ID (primary)

Real P&ID path: **DEXPI -> pyDEXPI -> NetworkX** (then optional SFILES or GGILES strings; the model lives on SysMLEdge). **Never** draw P&ID in D2 (rule in [diagram-routing](../diagram-routing/SKILL.md)).

Upstream: https://github.com/process-intelligence-research/pyDEXPI  
DEXPI **1.3**. Citation: Goldstein et al., ESCAPE-35 (2025), doi:10.69997/sct.139043.  
ChatP&ID (AIChE e70540) uses this stack for GraphRAG.

## Licence (hard gate)

**AGPL-3.0** (copyleft). OK for in-house / open collaboration.

**Before any proprietary or closed-source redistribute** (or AGPL-incompatible bundling): stop and flag the user / CEO -- commercial/custom licence may be needed from PI Research (`a.schweidtmann@tudelft.nl`). Do not silently ship pyDEXPI inside a closed product.

SFILES2 and GGILES are **MIT** and do not inherit this gate; pyDEXPI-derived code/binaries do.

## When

- Smart P&ID / Proteus `.xml` / DEXPI model / plant topology graph
- Once DEXPI data exists (first consumer for plant topology)
- Optional DEXPI SVG export (`DrawDiagram`) when graphics exist in the model

## When not

- SysML deploy interconnection in `outputs/**` -> SysML interconnection Mermaid (out-of-pack)
- Software architecture posters -> out-of-pack D2 architecture skill if installed locally
- User stop / no clear P&ID target -> do nothing
- Classic flowsheet **string** encoding only -> [SFILES 2.0](../sfiles2/SKILL.md) after you have a process graph
- Arbitrary graph<->string -> [GGILES](../ggiles/SKILL.md)

## Hard rules

1. **Graph is SSOT for P&ID reasoning** -- query the graph; never dump full XML/image into the LLM context.
2. **No invention** of equipment, tags, nozzles, or lines beyond locks / DEXPI model.
3. **Never** use D2 for P&ID. If asked for D2 P&ID, refuse/redirect here; the rule lives in [diagram-routing](../diagram-routing/SKILL.md).
4. AGPL flag before proprietary redistribute (see above).
5. Install in a **venv**: `python3 -m venv .venv && .venv/bin/pip install pydexpi`.

## Pipeline

```python
from pydexpi.loaders import ProteusSerializer, GraphLoader, GraphAbstractor, JsonSerializer

dexpi_model = ProteusSerializer().load(directory_path, filename)

# Persist model (json or pickle serializers)
JsonSerializer().save(dexpi_model, "out", "model")

plant = GraphLoader().parse_dexpi_to_graph(dexpi_model)  # MultiDiGraph, every DexpiBaseModel as node
process = GraphAbstractor.build_process_graph(plant)     # collapse piping internals
conceptual = GraphAbstractor.build_conceptual_graph(plant)
# also: GraphAbstractor.build_complete_graph(plant)
```

Optional SVG (when DEXPI graphics present): `DrawDiagram` / `DrawRepresentationGroup` from pyDEXPI SVG loader -- not hand-rolled D2 cards.

Agent path: read a **bounded** graph slice (equipment + piping edges + instruments), never a whole-file paste. Report node/edge counts; ground answers in graph ids. A model built from the graph goes on SysMLEdge (see the SysML mapping handoff below).

Downstream strings:

- Process flowsheet vocabulary -> [SFILES 2.0](../sfiles2/SKILL.md)
- Custom typed graphs -> [GGILES](../ggiles/SKILL.md)

## Features and related projects

- Capability list and related projects: [references/STACK.md](references/STACK.md).

## SysML mapping (handoff)

See shared mapping: [sysml-topology-handoff.md](references/sysml-topology-handoff.md).

SysML topology landing is owned by the SysML specialist (out-of-pack bridge skill `sfiles-pydexpi-sysml-bridge` when present locally). Diagram owns load/encode/draw; SysML owner edits `.sysml`.

## Done

The DEXPI model is loaded and parsed to a graph, answers are grounded in a bounded graph slice with node and edge counts, the hard rules hold, and the AGPL gate was checked before any redistribute.

## Hand off

- Routing -> [Diagram routing](../diagram-routing/SKILL.md)
- SFILES string -> [SFILES 2.0](../sfiles2/SKILL.md)
- General sequence -> [GGILES](../ggiles/SKILL.md)
- SysML topology mapping -> [sysml-topology-handoff.md](references/sysml-topology-handoff.md) (out-of-pack bridge skill `sfiles-pydexpi-sysml-bridge` when present locally)
- Asked for D2 P&ID -> refuse; stay on this skill (or SFILES2/GGILES for strings). Rule: [diagram-routing](../diagram-routing/SKILL.md)

## Refs

- [STACK.md](references/STACK.md)

## History
- 1.0.5: method-only pass: features checklist and related projects moved to references/STACK.md; Done section added (owner card t602s2864).
- 1.0.4 (2026-12-11): graph-store steps removed (the pin_map export, the bounded pin maps item and the mentions in the description and path line); the graph is read directly and models go on SysMLEdge (owner decision 2026-12-11).
- 1.0.3 (2026-12-11): only the graph-store pin_map export step is marked tool developers only; other bots pointed to SysMLEdge or Atelier (owner card t529s2479).
