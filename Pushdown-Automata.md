# Pushdown Automata (PDA)

AutomataLab supports both Deterministic (**DPDA**) and Nondeterministic (**NPDA**) Pushdown Automata for parsing Context-Free Languages. Unlike finite automata, PDAs incorporate a LIFO **Stack** into their execution.

---

## 1. Defining PDA Transitions

When you connect two states in a PDA, the Transition Editor asks for three fields:
1. **Read:** The input symbol to consume (e.g., `a`).
2. **Pop:** The symbol to pop from the top of the stack (e.g., `Z`).
3. **Push:** The symbol(s) to push onto the stack (e.g., `XZ`).

On the canvas, this transition will render mathematically as `a ; Z → XZ`.

### Epsilon / Empty Operations
Just like $\epsilon$-NFAs, you can perform empty operations on the PDA.
- **Empty Read:** If you leave `Read` empty, the transition will fire without consuming any input (an $\epsilon$-transition).
- **Empty Pop:** If you leave `Pop` empty, the transition does not require or remove anything from the stack.
- **Empty Push:** If you leave `Push` empty, the transition does not push anything new (effectively just popping).

### Stack Top vs Bottom Conventions
By convention in AutomataLab:
- The **Top** of the stack is visually represented at the top of the UI Stack panel.
- When you define a `Push` string of multiple characters (e.g., `XZ`), the **first character** in the string (`X`) ends up at the **top** of the stack. This aligns with standard push operations where the sequence is pushed in reverse order so the leftmost symbol is at the top.

---

## 2. Multi-Character Tokens

A major feature of AutomataLab's PDA engine is intelligent tokenization of the Stack. You are not restricted to single-character characters like `A`, `B`, or `Z`.

### The Stack Alphabet ($\Gamma$)
In the toolbar, you can define the explicit Stack Alphabet ($\Gamma$). For example: `["id", "+", "*", "E"]`.

If your Push string is `E+id`, the engine does **not** push `E`, `+`, `i`, and `d`. Instead, it intelligently tokenizes the string against your declared $\Gamma$ alphabet and pushes the tokens `E`, `+`, and `id`. 

If the user has not defined $\Gamma$, the engine falls back to treating every individual char as a single token.

---

## 3. Visual Execution & Debugging

### The Stack Visualizer
When running a PDA, the right-hand Side Panel automatically switches to the **Stack View**. 
As the machine consumes input, you can watch tokens physically push onto and pop off the graphical stack in real time. 

### Exponential Branching (NPDA)
Unlike NFAs, an NPDA computation path cannot be merged into a trellis because two identical states might have completely different stack contents! 

Because NPDAs truly branch exponentially, AutomataLab uses an infinite-loop guard (`stepLimit`) to prevent browser freezes on deeply recursive empty transitions. The **Computation Tree Panel** is critical here: click on the Tree icon in the sidebar to view the full branching hierarchy and click any node to instantly jump to that parallel timeline, loading its specific stack state.

---

## 4. Determinism Rules (DPDA)

AutomataLab strictly validates DPDA constraints before running:
- You cannot have two transitions from the same state that read the same input and pop the same symbol.
- If an $\epsilon$-read transition exists that pops `Z`, no other transition (even those reading input) can pop `Z` from that state. 

Violations will be highlighted in the **Validation Warning** banner at the top of the canvas.

## See Also
- [Machine Workspace Guide](Machine-Workspace-Guide)
- [Grammar Lab Guide](Grammar-Lab-Guide) (For converting CFGs to NPDAs)
