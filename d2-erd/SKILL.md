---
name: d2-erd
description: >-
  Use when drawing D2 entity-relationship diagrams with sql_table shapes, PK/FK
  constraints, and row-accurate edges (prefer elk/tala). Not for sequence or
  general architecture boxes.
metadata:
  pattern: tool-wrapper
  version: "1.0.1"
---
# D2 ERD (`sql_table`)

Entity-relationship diagrams with D2 `sql_table`. Docs: https://d2lang.com/tour/sql-tables/ - Entry: [D2 diagrams](../d2/SKILL.md).

## When

Database schemas, entity models, FK relationships.

## Basics

```d2
users: {
  shape: sql_table
  id: int {constraint: primary_key}
  email: varchar(255) {constraint: unique}
  created_at: timestamp
}
```

Recognized constraints shorten: `primary_key`->PK, `foreign_key`->FK, `unique`->UNQ. Arrays allowed for multiple constraints. Quote reserved keywords if used as column names.

## Foreign keys

```d2
orders: {
  shape: sql_table
  id: int {constraint: primary_key}
  user_id: int {constraint: foreign_key}
}
users: {
  shape: sql_table
  id: int {constraint: primary_key}
}
orders.user_id -> users.id
```

With `--layout=tala` or `--layout=elk`, connections can point at the exact row.

## Nesting

`sql_table` shapes nest in containers and connect to other shapes like any object (e.g. cloud -> database).

## Render tips

```bash
# ensure d2 is on PATH
d2 --pad=40 --layout=elk --theme=0 erd.d2 erd.svg
```

Themes apply to tables (header vs body colors). See [D2 export](../d2-export/SKILL.md).

## Style notes

For `sql_table` / `class` shapes: `fill` styles the **header**; `stroke` fills the **body**; `font-color` is header text.

## Anti-patterns

- Inventing columns/FKs the user did not provide
- Unquoted reserved column names that collide with D2 keywords
- Using dagre when row-accurate FK routing matters (prefer elk/tala)
