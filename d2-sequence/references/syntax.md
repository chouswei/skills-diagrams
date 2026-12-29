# D2 sequence syntax

Reference for [SKILL.md](../SKILL.md). More: [D2 language reference](../../d2/references/D2_LANGUAGE_REFERENCE.md#sequence-diagrams).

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
