---
name: d2-sequence
description: >-
  Use when creating D2 sequence diagrams (shape: sequence_diagram) -- actors,
  spans, groups, notes, ordering, width via actor merge. Not for architecture
  boxes or ERDs.
metadata:
  pattern: pipeline
  version: "1.0.1"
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

## Minimal

```d2
shape: sequence_diagram
alice -> bob: Hello
bob -> alice: Hi back
```

## Features

**Spans** (activation bars) -- nested object on an actor with connections:

```d2
shape: sequence_diagram
alice -> bob.work: request
bob.work -> alice: response
```

**Groups** (fragments) -- containers with messages inside; actors must exist at top level first:

```d2
shape: sequence_diagram
alice; bob
group happy path: {
  alice -> bob: ok
}
```

**Notes** -- nested object on an actor with no connections.

**Self-messages** -- `alice -> alice: think`

## Width control

Width scales with **actor count**. Merge related actors when too wide:

```d2
shape: sequence_diagram
user: User
app: iOS App + LLM
server: Server + DB
```

## Render

```bash
# ensure d2 is on PATH
d2 --pad=40 sequence.d2 sequence.svg
```

## Anti-patterns

- Styling sequence edges with `style.stroke` (unsupported)
- Forgetting to declare actors before groups
- Too many actors when a merged label would read better
