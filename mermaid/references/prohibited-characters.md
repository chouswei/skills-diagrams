# Prohibited and problematic characters in Mermaid

Progressive disclosure from the mermaid cluster entry. Load when fixing parse errors or authoring edge labels.

Also see [edge-label-parser-safety.md](edge-label-parser-safety.md).

**NEVER use in edge labels without quoting:**

| Symbol | Issue | Replacement | Example |
|--------|-------|-------------|---------|
| `(` `)` | Lexical parse error | Remove or quote label | BAD `\|data (v1)\|` -> OK `\|data v1\|` |
| `,` | Parser confusion in labels | Use `.` or remove | BAD `\|spot metrics, commands\|` -> OK `\|spot metrics.commands\|` |
| `--` (en-dash) | Unicode parse error | Use `-` (hyphen) | BAD `\|SPI1--4\|` -> OK `\|SPI1-4\|` |
| `--` (em-dash) | Unicode parse error | Use `-` (hyphen) | BAD `\|input--output\|` -> OK `\|input-output\|` |
| `->` | Unicode parse error | Use `->` (ASCII) | BAD `\|arrow ->\|` -> OK `\|arrow ->\|` |
| `<->` | Unicode parse error | Use `<->` (ASCII) | BAD `\|bidirectional <->\|` -> OK `\|bidirectional <->\|` |
| `x` | Unicode parse error | Use `x` | BAD `\|4xSPI\|` -> OK `\|4x SPI\|` |
| `s.` | Unicode parse error | Use `s.` | BAD `\|section s.2\|` -> OK `\|section s.2\|` |
| `/` | Parser quirk | Quote label or use `-` | WARN `\|SPI/I2C\|` (risky) -> OK `"SPI/I2C"` or `\|SPI-I2C\|` |
| `\` | Parser quirk | Quote label or avoid | WARN Use quotes: `"path\file"` |
| `:` | Parser quirk (time context) | Quote label or avoid | WARN `"key: value"` or use `-` -> `key-value` |
| `\|` (pipe) | Syntax conflict | Quote label | WARN `"A \| B"` (needs escaping) |
| `!` | Syntax conflict | Quote label or avoid | WARN `"important!"` (risky) -> OK Avoid or quote |
| `#` | Hex color or comment | Quote or avoid | WARN `"color #fff"` (risky) -> OK Quote if needed |
| `&` | HTML entity risk | Quote or use word | WARN `"A & B"` -> OK `"A and B"` |
| `<` `>` | Arrow/syntax conflict | Use quotes or ASCII | WARN `"A < B"` (risky) -> OK `"A less than B"` |
| `{}` | Mermaid styling | Quote label or avoid | WARN `"{styled}"` (risky) -> Avoid |
| `[]` | Context-dependent | Quote if in label | WARN Risky in some contexts |
| `"` | String quote conflict | Escape or use single quotes | WARN `"He said "hello""` -> Use `'single quotes'` or escape |

**Safe alternatives:**
- Use **hyphens** `-` for ranges and separators
- Use **dots** `.` for lists or chains
- Use **words** instead of symbols: `and` instead of `&`, `or` instead of `\|`
- **Quote complex labels**: `"label with spaces"`
- **Move detail to legend** instead of cramming into edge labels

### Examples of Fixed Labels

BAD **Bad (causes parse errors):**
```mermaid
flowchart LR
  A -->|commands (UART)| B
  C -->|telemetry, data (UART)| D
  E -->|4xSPI, SAI1--2| F
```

OK **Good (parser-safe):**
```mermaid
flowchart LR
  A -->|commands UART| B
  C -->|telemetry.data UART| D
  E -->|4x SPI.SAI1-2| F
```

**Legend for detailed mapping (in caption or table):**
- UART: commands (v1)
- telemetry: 32-bit fields
- 4x SPI: channels 1-4
- SAI1-2: high-speed ADC interface
