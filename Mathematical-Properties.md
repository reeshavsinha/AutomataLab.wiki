# Mathematical Properties

Grammar Lab computes diagnostics **as you type** for supported formats (primarily **Type 2/3 CFG** and regex properties). Results feed Parser Studio tables.

---

## Nullability

Non-terminals that can derive **ε** are listed in diagnostics. Nullable symbols affect FIRST/FOLLOW and predictive parsing.

---

## FIRST and FOLLOW

- **FIRST(X)** — terminals that can begin strings derived from `X` (plus ε when nullable).
- **FOLLOW(X)** — terminals that can appear immediately to the right of `X` in a sentential form; **$** for the start symbol.

Used by **LL(1)** and **SLR(1)** (and shown in export CSV from Parser Studio).

---

## Structural flags (CFG tools)

| Property | Meaning |
|----------|---------|
| Left recursion | Direct or indirect — blocks LL(1) |
| Left factoring | Shared prefixes among alternatives — LL(1) conflict |
| Cycle-free | No useless mutual recursion loops |
| ε-free | Whether ε-productions appear |

**Ambiguity** checks use derivation search on test strings where enabled (Type 2/3).

---

## Format gates

Regex-only input does not compute FIRST/FOLLOW on the pattern itself — convert to a grammar or open Parser Studio after classification.

Type 0/1 grammars show **Properties** and **fundamentals** copy tuned to their class; CFG-only matrices may be disabled with an explanation in the UI.

---

**See also:** [Context-Free Grammars](Context-Free-Grammars) · [Top-Down Parsing](Top-Down-Parsing)
