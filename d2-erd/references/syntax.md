# D2 ERD syntax and render notes

Reference for [SKILL.md](../SKILL.md). More: [D2 language reference](../../d2/references/D2_LANGUAGE_REFERENCE.md) and [D2 patterns](../../d2/references/D2_PATTERNS.md).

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

Themes apply to tables (header vs body colors). See [D2 export](../../d2-export/SKILL.md).

## Style notes

For `sql_table` / `class` shapes: `fill` styles the **header**; `stroke` fills the **body**; `font-color` is header text.
