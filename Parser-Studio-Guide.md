# Parser Studio Guide

**Parser Studio** (`#/parser`) runs parsing algorithms on the **same grammar text** as Grammar Lab. Use **F1** / in-app help for syntax; the grammar editor supports accordion sections and session persistence.

---

## 1. Algorithms

| Algorithm | Class | Notes |
|-----------|--------|--------|
| **LL(1)** | Top-down | Predictive table from FIRST/FOLLOW |
| **LR(0)** | Bottom-up | Item sets, no lookahead |
| **SLR(1)** | Bottom-up | FOLLOW-assisted resolves |
| **LALR(1)** | Bottom-up | Merged LR(1) cores |
| **CLR(1)** | Bottom-up | Canonical LR(1) |
| **CYK** | Dynamic programming | Grammar should be in **CNF** (Grammar Lab) |
| **Earley** | Chart | Handles ambiguity and left recursion |
| **Backtracking** | Recursive descent | Educational brute-force trace |

Switch algorithm from the toolbar; tables and simulation reset when the grammar or algorithm changes.

---

## 2. Views

- **Parse table** — Action/GOTO (LL/LR); conflict cells highlighted  
- **LR automaton graph** — Item-set DFA; layout tiers: full detail up to ~**200** states, compact to ~**500**, then LOD (fewer items per state) up to **1500**; **hidden above 1500** (tables and stepping still work)  
- **Stack / input / tree** — Current configuration and syntax tree  
- **Timeline** — Transport controls for stepping; speed row wraps on narrow layouts  
- **Batch** — Run many inputs without mutating the interactive session  

Layout runs in a worker with routing helpers; cache invalidates when LR state count changes.

---

## 3. Conflicts and pedagogy

- **Shift/reduce** and **reduce/reduce** conflicts appear in the table (red cells).  
- Stronger LR variants or grammar refactoring may be required.  
- LL(1) conflicts when FIRST/FOLLOW predict multiple actions.

---

## 4. Workflow

1. Write or paste grammar (numbered rules help LR reductions).  
2. Pick algorithm → inspect table / automaton.  
3. Enter tokens in the input buffer (space-separated if needed).  
4. Step or play; watch tree and timeline.

Transfer from Grammar Lab via workspace switcher or hub without losing text.

---

## 5. Limits

- Very large LR grammars: rely on tables/timeline when the graph is suppressed (>1500 LR states).  
- CYK expects CNF — convert in Grammar Lab first.

---

**See also:** [Grammar Lab Guide](Grammar-Lab-Guide) · [General Parsing (CYK & Earley)](General-Parsing)
