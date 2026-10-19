# Bottom-Up Parsing (Shift-Reduce)

Parser Studio supports **LR(0)**, **SLR(1)**, **LALR(1)**, and **CLR(1)** — all shift-reduce over item sets.

---

## Item sets and automaton

LR parsers build a DFA whose states are **item sets** (rules with a dot). **View automaton** in Parser Studio shows this graph with tiered layout:

| LR states | Graph behavior |
|-----------|----------------|
| ≤ ~200 | Full item detail per state |
| ~200–500 | Compact layout (up to 8 items shown per state) |
| ~500–1500 | Compact + LOD (up to 3 items per state) |
| > ~1500 | Graph hidden; **tables and simulation still work** |

---

## Actions

- **Shift** — push token, goto state `n`
- **Reduce** — pop RHS length, apply production `n`, goto via non-terminal
- **Accept** — success
- **Conflict** — shift/reduce or reduce/reduce (highlighted in red)

---

## Algorithm comparison

| Parser | Reduce lookahead |
|--------|------------------|
| LR(0) | None — many conflicts |
| SLR(1) | FOLLOW of LHS |
| CLR(1) | LR(1) items — largest tables |
| LALR(1) | Merged CLR cores — practical default |

Try **LALR(1)** or **CLR(1)** when SLR shows conflicts; refactor grammar when conflicts remain.

---

**See also:** [Top-Down Parsing](Top-Down-Parsing) · [Parser Studio Guide](Parser-Studio-Guide)
