# Grammar Lab Guide

**Grammar Lab** (`#/grammar`) edits **regular expressions** and **Chomsky Types 0–3** grammars. Tools are **gated by format** (`grammarLabCapabilities.ts`) — CFG-only features do not run on regex-only or unrestricted grammars incorrectly.

---

## 1. Formats

AutomataLab classifies input as:

| Format | Typical syntax | Machine targets (toolbar) |
|--------|----------------|---------------------------|
| **REGEX** | Regular expression | Type-3 / FA pipelines |
| **TYPE_3** | Right-linear / regular grammar | DFA-family recognizers |
| **TYPE_2** | Context-free (CFG) | CFG→PDA, Parser Studio |
| **TYPE_1** | Context-sensitive | Bounded recognizer |
| **TYPE_0** | Unrestricted | Bounded search recognizer |

Arrows: `->`, `::=`, `→`, or `:`. Epsilon: `ε` or `eps`. The editor shares syntax with Parser Studio (see **F1** User Manual → Grammar syntax table).

**Send to Parser Studio** or **build machine target** without retyping rules.

---

## 2. Tabs and availability

| Tab | REGEX | Type 3 | Type 2 | Type 1 / 0 |
|-----|-------|--------|--------|------------|
| Properties | ✓ | ✓ | ✓ | ✓ (format-specific copy) |
| Sampler | ✓ | ✓ | ✓ | ✓ (bounded) |
| Derivations | — | ✓* | ✓ | ✓ (bounded) |
| Transformations (CNF/GNF, …) | — | partial | ✓ | — |
| FIRST / FOLLOW | — | ✓ | ✓ | — |
| Ambiguity / Problems | — | ✓ | ✓ | — |

\*Type 3 uses grammar rewrite rules where applicable.

Unavailable tabs show a short reason in the UI.

---

## 3. Diagnostics and properties

- **Nullability**, **FIRST/FOLLOW** (CFG/Type 3 where enabled)  
- **Left recursion**, **left factoring**, cycle checks (CFG tools)  
- **Properties** panel — pedagogy tuned per type (`grammarFundamentals.ts`)

---

## 4. Derivations (Types 0–3)

Interactive search reports explicit outcomes:

- **FOUND** — derivation within limits  
- **NOT_FOUND_WITHIN_LIMIT** — no derivation found in the search bound (not a proof of non-membership)  
- **RESOURCE_LIMIT** — pruned by depth/length/nodes/time (inconclusive)  
- **CANCELLED** — user stopped the worker  

Type 0/1 searches are intentionally bounded; treat `RESOURCE_LIMIT` as “unknown within budget,” not rejection.

---

## 5. Transforms

On **Type 2/3** CFG input: **CNF**, **GNF**, and related normal-form tools in the **Transformations** tab. Use CNF before **CYK** in Parser Studio.

---

## 6. Conversions involving grammars

- **CFG → PDA** (Machine Studio Convert): builds an NPDA; may store source `grammarText` for round-trip **PDA → CFG** extract  
- **Regex → NFA** and Type-3 → machine: Thompson + subset + minimization path for regex; grammar targets per capabilities  
- **PDA → CFG** extract: triplet construction after `pdaNormalize`; PDAs from CFG→PDA may return embedded grammar text instead of a fresh triplet (intentional round-trip)

---

## 7. Saving

Desktop: **Save** grammar as **`.txt`** (plain grammar text). **Open Recent** labels **(Grammar)** vs **(Parser)** when saved from each workspace.

---

**Next:** [Parser Studio Guide](Parser-Studio-Guide) · [Machine Workspace Guide](Machine-Workspace-Guide)
