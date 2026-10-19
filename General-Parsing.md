# General Parsing (CYK & Earley)

When LL/LR are too restrictive, Parser Studio offers **CYK** and **Earley** (plus backtracking under [Top-Down Parsing](Top-Down-Parsing)).

---

## CYK

- Dynamic programming over substrings; **O(n³)** in grammar size and input length.
- **Requires CNF** — use Grammar Lab **Transformations** first.
- Visual **CYK matrix** in Parser Studio; acceptance iff start symbol appears in the top cell.

---

## Earley

- Chart parsing with **Predict**, **Scan**, **Complete**.
- **No CNF required**; handles left recursion and ambiguity.
- Ambiguous inputs may admit multiple parses; the UI focuses on membership and trace steps.

---

## When to use which

| Goal | Algorithm |
|------|-----------|
| Fast deterministic compiler table | LL(1) or LALR(1) |
| Teaching LR conflicts | LR(0) → SLR → LALR → CLR ladder |
| Any CFG membership (small n) | Earley |
| CNF DP demo | CYK |

---

**See also:** [Grammar Transformations](Grammar-Transformations) · [Parser Studio Guide](Parser-Studio-Guide)
