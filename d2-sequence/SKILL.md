---
name: d2-sequence
description: >-
  Use when creating D2 sequence diagrams (shape: sequence_diagram) -- actors,
  spans, groups, notes, ordering, width via actor merge. Not for architecture
  boxes or ERDs.
metadata:
  pattern: pipeline
  version: "1.0.2"
---
# D2 sequence

Sequence diagrams in D2 via `shape: sequence_diagram`. Docs: https://d2lang.com/tour/sequence-diagrams/ - Entry: [D2 diagrams](../d2/SKILL.md).

## When

API flows, protocols, request/response lifelines, actor conversations.

## Rules (D2-specific)

1. **Shared scope** -- actors under a sequence diagram refer to the same participant everywhere inside it.
2. **Order matters** -- declaration order is visual order (actors and messages).
3. Declare actors at the top level of the sequence shape before using them inside groups.
4. **No `style` blocks on connections** inside sequence diagrams (render fails). Style actors instead; lifelines inherit actor `stroke` / `stroke-dash`.

## Steps

1. Collect the actors and messages, in order, from the source flow; invent none.
2. Write the `.d2` with `shape: sequence_diagram`, following the rules above. Use spans, groups, notes and self-messages only where the flow needs them ([references/syntax.md](references/syntax.md)).
3. Render with `d2 --pad=40`.
4. Check: messages follow the source order; actors used in groups are declared at the top level; no `style` block sits on a sequence connection; the width is acceptable (merge related actors if too wide); labels are readable.

## Done

The sequence diagram renders without error, and the checks in step 4 pass.

## Anti-patterns

- Styling sequence edges with `style.stroke` (unsupported)
- Forgetting to declare actors before groups
- Too many actors when a merged label would read better

## History
- 1.0.2: method-only pass: minimal example, feature samples, width example and render command moved to references/syntax.md; steps and Done added (owner card t602s2864).
