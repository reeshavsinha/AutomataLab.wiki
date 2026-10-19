# Top-Down Parsing

Parser Studio implements **LL(1)** predictive parsing plus **recursive-descent backtracking** for exploration on small inputs.

---

## LL(1)

- **L**eft-to-right scan, **L**eftmost derivation, **1** token lookahead.
- Table built from FIRST/FOLLOW (computed in Grammar Lab for CFG/Type 3).
- Rows = non-terminals; columns = terminals (+ `$`).
- **Conflicts** (red cells): two rules in one cell — grammar is not LL(1).

Common fixes: eliminate left recursion, left-factor, or choose a stronger parser family.

---

## Simulation

1. Tokenize input (space-separated if tokens are multi-character).
2. Stack holds grammar symbols / states; table drives expand vs match.
3. **Syntax tree** grows top-down in the tree panel; **timeline** shows steps.

---

## Backtracking

Educational brute-force search over productions — not linear time. Useful for tiny grammars when LL(1) is not available.

---

**See also:** [Bottom-Up Parsing](Bottom-Up-Parsing) · [Parser Studio Guide](Parser-Studio-Guide)
