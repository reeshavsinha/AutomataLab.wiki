# Pushdown Automata (PDA)

**DPDA** and **NPDA** extend finite automata with a stack. Edit transitions as **`read ; pop → push`** on the canvas (e.g. `a ; Z → XZ`).

---

## Stack convention

- **Stack top** = last element in the internal stack array (shown at the top of the Stack panel).
- **Push** applies the push string so the **leftmost symbol in the string becomes the new top** (JFLAP-style: pushing `XZ` places `X` above `Z`).

Empty read, pop, or push denote ε in that component.

---

## Stack alphabet (Γ)

Declare **STACK (Γ)** in the toolbar when you want validation warnings for undeclared pop/push symbols. The engine still runs if Γ is empty; multi-character tokens in Γ are matched greedily when parsing push strings (e.g. `id` as one symbol).

---

## Acceptance

AutomataLab accepts by **final state** after the input is consumed (not empty-stack acceptance). JFLAP `.jff` PDAs without accept states may need an ε-transition to an accept state after import.

---

## NPDA branching

NPDAs branch on distinct stack configurations. The **computation tree** shows true branching; use it to jump between timelines. Guards cap frontier width and step count to avoid browser freezes on pathological ε-loops.

---

## Conversions

- **CFG → PDA** (construct): standard one-state NPDA; may store `grammarText` on the machine.
- **PDA → CFG** (extract): normalization + triplet construction; CFG-origin PDAs may return embedded grammar text (round-trip).

---

**See also:** [Grammar Lab Guide](Grammar-Lab-Guide) · [Machine Workspace Guide](Machine-Workspace-Guide)
