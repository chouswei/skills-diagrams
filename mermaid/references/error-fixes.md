# mmdc error fixes (moved from mermaid SKILL.md)

1. Read the error; find the line.
2. Check prohibited-characters.md for symbol issues.
3. Fix: Unicode to ASCII, quote or remove problem punctuation in labels, move detail to a legend or caption.
4. Re-validate. Tell the user only if repeated attempts fail.

Common fixes:
- `Expecting` parse error: unquoted parentheses, commas or `;` in labels.
- `Lexical error`: Unicode special characters (dashes, arrows, multiplication sign).
- `PUNCTUATION` token: `/`, `:`, `!`, `;` in unquoted labels.
- `;` inside a node label gives "Expecting 'SPACE', 'GRAPH'...": use a comma or rephrase.
- Multiplication sign in labels is rejected: use ASCII `x`.
- Line breaks: self-closing `<br/>`, not `<br>`.
- `style` is not supported inside `sequenceDiagram`: remove it.

Fix one class of error at a time (Unicode, then label punctuation, then structural keywords), re-running `mmdc -i file.mmd` after each.

## Code to diagram
- Class: classes, methods, properties, inheritance/composition/aggregation.
- Sequence: calls, async operations, API interactions; actors and activations.
- Flowchart: control flow, conditionals, loops, entry/exit.
- State: states from enums/status fields; transitions and events; layout per state-diagram-layout.md.
