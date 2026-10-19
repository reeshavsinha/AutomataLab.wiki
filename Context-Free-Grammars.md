# Context-Free Grammars & Chomsky Formats

Grammar Lab accepts **regular expressions** and grammars classified as **Type 3, 2, 1, or 0**. Only Type **2/3** (and regex-derived CFG paths) get full CFG tooling (FIRST/FOLLOW, CNF, etc.) — see [Grammar Lab Guide](Grammar-Lab-Guide).

---

## Syntax

- **Non-terminals:** typically start with uppercase (`E`, `Expr`).
- **Terminals:** tokens separated by whitespace (`id + id` is three tokens).
- **Start symbol:** first non-terminal in the editor unless overridden by classification.
- **Epsilon:** `ε`, `eps`, `epsilon`, `λ`, `lambda`.
- **Arrows:** `->`, `::=`, `→`, or `:` (not `=>` — reserved for derivation display).

### Grouped vs numbered rules

```text
E -> E + T | T
T -> id
```

Parser Studio and LR algorithms use **numbered** rules internally; the editor can flatten grouped rules for reductions.

### Regex mode

Regular expressions are a separate **REGEX** format — no production rules until you convert to Type 3 / NFA / machine targets.

---

## Type 0 / 1 grammars

**Unrestricted (Type 0)** and **context-sensitive (Type 1)** use the same text syntax with stricter classification. Derivation search is **bounded**; `RESOURCE_LIMIT` means inconclusive within budget, not a formal impossibility proof.

---

**See also:** [Mathematical Properties](Mathematical-Properties) · [Grammar Transformations](Grammar-Transformations)
