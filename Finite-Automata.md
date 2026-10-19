# Finite Automata (FA)

Machine Studio supports **DFA**, **NFA**, and **ε-NFA** for regular languages. Transducers (**Mealy**, **Moore**) share the canvas but use output on transitions or states — see the [Machine Workspace Guide](Machine-Workspace-Guide).

---

## DFA

A DFA has at most one outgoing transition per `(state, symbol)`. AutomataLab allows **partial** DFAs: if no transition exists for the current symbol, the run **rejects** immediately (implicit trap).

The **Validate** panel warns about missing moves. Use **Complete DFA** to add an explicit **trap** state and route every missing `(state, symbol)` pair to it (total DFA).

---

## NFA

Multiple transitions on the same symbol from one state are allowed. The engine tracks a **set of active states**. The string is **accepted** if any branch ends in an accept state with input fully consumed.

### Computation trellis

NFA and ε-NFA use a **trellis** viewer (not a full binary tree): branches that reach the same state at the same step are merged. This matches FA semantics (active-state sets) and keeps the UI bounded. **NPDA** trees do not merge, because identical states with different stacks are different configurations.

---

## ε-NFA

Empty moves consume no input. In the transition editor, use an empty label, `eps`, `epsilon`, `λ`, `lambda`, or `ε` — the UI normalizes to **ε**.

The engine applies **ε-closure** before each input symbol: all ε-reachable states activate in the same step without advancing the head.

---

## Analysis (desktop)

**Reachability**, **dead states**, **emptiness**, **equivalence**, and **inclusion** (Analyze modal) apply to **DFA / NFA / ε-NFA** only — not to PDAs or TMs.

---

## Conversions

From the **Convert** dialog (desktop): ε-removal, subset construction, DFA minimization, **regex → NFA**, **FA → regex** (extract). Regex and Type-3 grammar paths are documented in the Machine guide.

---

**See also:** [Machine Workspace Guide](Machine-Workspace-Guide) · [Pushdown Automata](Pushdown-Automata)
