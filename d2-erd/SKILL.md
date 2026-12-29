---
name: d2-erd
description: >-
  Use when drawing D2 entity-relationship diagrams with sql_table shapes, PK/FK
  constraints, and row-accurate edges (prefer elk/tala). Not for sequence or
  general architecture boxes.
metadata:
  pattern: tool-wrapper
  version: "1.0.2"
---
# D2 ERD (`sql_table`)

Entity-relationship diagrams with D2 `sql_table`. Docs: https://d2lang.com/tour/sql-tables/ - Entry: [D2 diagrams](../d2/SKILL.md).

## When

Database schemas, entity models, FK relationships.

## Steps

1. Collect the tables, columns, keys and foreign keys from the source schema; invent none.
2. Write the `.d2` with `sql_table` shapes and row-level foreign-key edges, using [references/syntax.md](references/syntax.md) for syntax, constraints, nesting and styling.
3. Render with `d2 --pad=40 --layout=elk` (or `tala`) so edges land on the exact row.
4. Check: every table, column and foreign key comes from the source; reserved column names are quoted; labels are readable; the width is acceptable.

## Done

The ERD renders without error, and the checks in step 4 pass.

## Anti-patterns

- Inventing columns/FKs the user did not provide
- Unquoted reserved column names that collide with D2 keywords
- Using dagre when row-accurate FK routing matters (prefer elk/tala)

## History
- 1.0.2: method-only pass: syntax samples, render tips and style notes moved to references/syntax.md; steps and Done added (owner card t602s2864).
