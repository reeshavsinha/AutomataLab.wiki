# Turing Machines (TM) & LBA

AutomataLab provides a fully interactive Turing Machine simulator that supports both standard single-tape/multi-tape Turing Machines (TM) and Linear Bounded Automata (LBA).

---

## 1. Turing Machine Operations

### Defining TM Transitions
When you connect two states, the Transition Editor asks for three operations:
1. **Read:** The symbol to read from the tape under the head.
2. **Write:** The symbol to write over the current cell.
3. **Move:** The direction to move the head. Select `L` (Left), `R` (Right), or `S` (Stay/Stationary).

On the canvas, this transition will render as `0 → 1, R`.

### Multi-Tape Turing Machines
AutomataLab supports multi-tape TMs! 
1. In the toolbar, change **Tape Count** to a number greater than 1 (e.g., `3`).
2. The transition editor will now expand to require an array of reads, writes, and directions for every tape simultaneously.
3. The transition will render compactly on the canvas as: `a → b, R | _ → c, L | ...`

---

## 2. Linear Bounded Automaton (LBA)

An LBA is a restricted Turing Machine where the tape head is physically bounded to the length of the initial input string. 

### The End-Markers
In standard theory, an LBA uses left and right end-markers to prevent the head from moving infinitely. In AutomataLab, these are visually represented as `⊢` (Left Bound) and `⊣` (Right Bound).

If the LBA head attempts to move left of `⊢` or right of `⊣`, the simulation immediately **halts and rejects** the string.

---

## 3. The Tape Visualizer

When you run a TM or LBA, the bottom panel expands to show the **Infinite Tape View** (or the bounded array for an LBA).
- The tape cells animate smoothly as the read/write head moves.
- Multi-tape machines will stack $N$ separate tapes vertically, each with its own independent animated read/write head.

### Blank Symbols
By default, the blank symbol is `_`. You can customize the global blank symbol (e.g., to `B`, `␣`, or `blank`) in the machine toolbar settings. When defining transitions, if you want to explicitly check for a blank cell, type the exact character you set in the toolbar.

---

## 4. Acceptance & Rejection

Unlike Finite Automata which must consume the entire input to accept, a Turing Machine can halt at any time.

- **Acceptance:** A TM accepts instantly the moment it enters *any* Accept State, regardless of where the tape head is or what is left on the tape.
- **Rejection (Crash):** A TM rejects if it reads a symbol for which no outgoing transition is defined (it crashes).
- **Explicit Reject States:** AutomataLab introduces an explicit `Reject` toggle in the state context menu. A reject state has a distinct red double-ring. If the TM enters this state, it halts and rejects instantly.
- **Infinite Loop Guard:** Since TMs are Turing-complete, they can run forever. AutomataLab guards against freezing your browser by enforcing a `stepLimit` (default 10,000 steps). If the TM hits this limit, the execution stops with a warning. You can increase this limit in the toolbar.

## See Also
- [Machine Workspace Guide](Machine-Workspace-Guide)
- [Transition Table & Data Tools](Transition-Table-and-Data-Tools)
