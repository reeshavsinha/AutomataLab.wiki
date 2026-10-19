# Machine Workspace Guide

**Machine Studio** (`#/machine`) is the interactive canvas for drawing automata, running simulations, batch tests, conversions, and **extract** operations (FA→regex, PDA→CFG). This guide reflects **AutomataLab 5.1** (feature baseline **5.0**).

---

## 1. Machine types (desktop)

| Category | Types | Notes |
|----------|--------|--------|
| Finite automata | **DFA**, **NFA**, **ε-NFA** | NFA/ε-NFA expose a **computation tree** |
| Transducers | **Mealy**, **Moore** | JSON projects only; JFLAP export has no output fields |
| Pushdown | **DPDA**, **NPDA** | JFLAP-style stack — see [Pushdown Automata](Pushdown-Automata) |
| Turing | **TM**, **MTM** (multi-track), **LBA**, **NLBA** | Multi-tape uses `reads`/`writes`/`directions` arrays; **S** = write, stay |
| Grammar-derived | From Grammar Lab | Type 3/2/1/0 recognizers with **bounded** search for unrestricted cases |

Change type from the toolbar. Switching types may invalidate transitions (e.g. PDA stack fields on a DFA).

**Hosted demo** (`?demo=true`): DFA, NFA, ε-NFA, DPDA, NPDA, TM, LBA only — no Convert/Analyze/Export modals, limited examples.

---

## 2. Editing the canvas

- **Pan:** drag empty canvas · **Zoom:** wheel or corner controls · **Layout:** auto-layout (ELK) from the toolbar  
- **States:** **`N`** or add-state tool; **`I`** / **`F`** toggle start/accept on selection; delete with **Del**  
- **Transitions:** drag from a state’s handle to another; click an edge to edit labels  
- **FA:** comma-separated symbols; ε as empty or `ε`/`eps` on ε-NFA  
- **PDA:** `read ; pop → push` (leftmost symbol in `push` becomes the new stack top)  
- **TM / LBA:** `read → write , move` with **L** / **R** / **S**; blank via configured blank symbol  
- **Hierarchical TM:** transitions may call **submachines** (embedded in `.autolab.json`); **Watch** breakpoints are per tab and not saved in project files

Side panel: **δ** (transition table), **Tree** (nondeterministic branching), stack/tape views when applicable.

---

## 3. Simulation

- **Input bar** — test string (or initial tape contents for TM/LBA)  
- **`Space` / `P`** — play/pause · **`S` / →** — step forward · **←** — step back · **`R`** — reset  
- Status: accepted / rejected / running; transducers report completion without a classical accept bit  
- **Batch runner** (desktop) — many strings without disturbing the interactive session  
- **Computation tree** — NFA, ε-NFA, NPDA, NLBA: export JSON, Markdown, or **SVG outline** from **Export**

**TM watchers** (desktop): breakpoints checked before automatic steps; manual **Step Forward** bypasses them. Removed when the tab closes.

---

## 4. Conversions (Convert dialog)

| Mode | Examples |
|------|-----------|
| **Transform** | ε-removal, NFA→DFA, minimize DFA, Mealy↔Moore |
| **Construct** | Regex→NFA (Thompson), CFG→PDA |
| **Extract** | **FA→regex** (GNFA elimination), **PDA→CFG** (normalize + triplet; CFG-origin PDAs may return stored `grammarText`) |

Regex and Type-3 grammar→machine use the regular pipeline. Type 0/1 targets use bounded compiled recognizers — not a small universal TM.

**Extract to text** can **Open in Grammar Lab** for the result.

---

## 5. Analysis (finite automata only)

**Analyze** (reachability, dead states, emptiness, **equivalence**, **inclusion**) applies to **DFA / NFA / ε-NFA** on the desktop app, not to PDAs or TMs.

---

## 6. Files

| Format | Use |
|--------|-----|
| **`.autolab.json`** | Native project (see [File Format](File-Format)) |
| **`.jff`** | JFLAP import/export (machines; not transducer outputs) |
| **Grammar/parser `.txt`** | Plain grammar text; opened in Grammar Lab or Parser Studio |

**Open Recent** (Tauri): machines and labeled grammar/parser `.txt` files.

---

## 7. Validation

The validator flags structural issues (missing start state, illegal PDA pushes, etc.) before or during simulation. Fix warnings from the banner or side diagnostics.

---

**Next:** [Grammar Lab Guide](Grammar-Lab-Guide) · [Parser Studio Guide](Parser-Studio-Guide)
