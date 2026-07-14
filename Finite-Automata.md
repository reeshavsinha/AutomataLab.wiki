# Finite Automata (FA)

AutomataLab supports three classes of finite automata for evaluating regular languages: **DFA**, **NFA**, and **$\epsilon$-NFA**. You can select the specific type from the dropdown in the Machine Workspace toolbar.

---

## 1. Deterministic Finite Automaton (DFA)

A DFA is strictly deterministic. For every state and every symbol in the input alphabet, there must be *exactly one* outgoing transition.

### Partial DFAs & Missing Transitions
In standard formal language theory textbooks, a DFA must define a transition for every symbol in the alphabet $\Sigma$ for every state. 

However, AutomataLab allows you to draw **partial** DFAs. If the machine reads an input symbol and has no valid outgoing transition defined for that symbol, the simulation will immediately **crash and reject** the string. This matches the standard practical behavior expected by students.

If you wish to make your DFA fully strictly compliant, the **Validation** panel will flag the missing transitions as warnings. It also provides a one-click **Complete DFA** action button. Clicking this will automatically generate a Trap State (often named $q_{trap}$ or similar) and route all missing transitions to it.

---

## 2. Nondeterministic Finite Automaton (NFA)

An NFA allows multiple outgoing transitions from a single state on the *same* input symbol.

### Execution & Branching
Because an NFA can follow multiple paths simultaneously, the AutomataLab execution engine branches non-deterministically. 
During visual simulation, you will see multiple states light up at the same time. The machine **Accepts** the string if *any* active branch ends in an Accept state when the input is fully consumed.

### The Computation Trellis
Unlike Pushdown Automata (which generate massive exponentially branching trees), an NFA simulation visually merges identical states. If Path A and Path B both reach state $q_1$ at Step 3, the AutomataLab **Computation Tree** merges those paths into a **Trellis**. This keeps the tree UI extremely clean and prevents exponential visual explosion while accurately reflecting that Finite Automata compute over a *set* of active states rather than distinct structural paths.

---

## 3. $\epsilon$-NFA

An $\epsilon$-NFA is an NFA that also supports empty transitions, allowing it to jump to a new state without consuming any input from the string.

### How to Write $\epsilon$ Transitions
AutomataLab is extremely flexible in how you define empty transitions. When editing a transition edge, simply type any of the following:
- Leave the box completely **empty**.
- Type `eps`.
- Type `epsilon`.
- Type `λ` or `lambda`.
- Copy/paste `ε`.

AutomataLab will instantly auto-format your input into a clean mathematical `ε`.

### Epsilon Closures
The execution engine computes the **$\epsilon$-closure** of every active state instantly. Whenever the simulation reaches a state, it immediately traverses all outgoing $\epsilon$-edges (and their subsequent $\epsilon$-edges recursively) at the exact same step, lighting them all up simultaneously without advancing the input pointer.

---

## See Also
- [Machine Workspace Guide](Machine-Workspace-Guide)
- [Pushdown Automata](Pushdown-Automata)
