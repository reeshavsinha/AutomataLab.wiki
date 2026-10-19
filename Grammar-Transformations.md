# Grammar Transformations

On **Type 2/3** grammars, Grammar Lab **Transformations** tab provides normal-form tools (CNF, GNF, and related CFG utilities). Regex and Type 0/1 formats gate these tools off with UI explanations.

---

## Chomsky Normal Form (CNF)

Target shapes:

- `A → BC` (two non-terminals)
- `A → a` (one terminal)
- Optional `S → ε` under standard CNF restrictions

AutomataLab runs the classic pipeline (new start symbol, terminal splitting, binarization, ε-removal, unit elimination). **CYK** in Parser Studio expects CNF — convert here first.

---

## Greibach Normal Form (GNF)

Each right-hand side begins with one terminal followed by zero or more non-terminals. Educational use; parsers in AutomataLab do not require GNF.

---

## Applying transforms

Transforms **replace** the editor text with the equivalent grammar. Undo via the grammar editor / tab history where available.

---

**See also:** [General Parsing](General-Parsing) · [Grammar Lab Guide](Grammar-Lab-Guide)
