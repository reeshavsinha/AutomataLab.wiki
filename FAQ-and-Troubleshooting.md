# FAQ & Troubleshooting

### General
**Is AutomataLab open source?**  
Yes — AutomataLab is released under the [MIT License](https://github.com/reeshavsinha/AutomataLab/blob/main/LICENSE).

**Do I have to install the desktop app?**  
No. There's a fully functional [web build](/simulator) that uses the exact same simulation engine. The desktop app simply adds native file dialogs and auto‑updates.

**Where are my machines and grammars saved?**  
Locally on your filesystem. Machines are plain `.autolab.json` files. Nothing is uploaded to any cloud server.

### Machine Workspace
**My DFA crashes immediately on a specific string?**  
That's the correct behaviour for a **partial** DFA. A DFA rejects when it has nowhere to go. AutomataLab will flag the missing transition as a *warning* in the Validation panel and offers a one‑click **Complete DFA** fix to add a trap state.

**My LBA is running off the tape and crashing?**  
An LBA's head is bounded to the input region `[0, n]`. A move past either the left or right bound **halts and rejects** the string. 

**Why does my NFA tree look like a Trellis instead of a Tree?**  
Because NFAs compute over a *set* of states, any non-deterministic branches that reach the exact same state at the exact same step are merged in the visualizer to prevent exponential UI clutter. Pushdown Automata (NPDA) do *not* merge because their distinct stack contents make identical states fundamentally different paths.

**How do I type $\epsilon$ on the canvas?**  
Just leave the transition input empty, or type `eps`, `epsilon`, or `lambda`. It auto-formats instantly.

### Grammar Lab & Parser Studio
**The CYK Parser says my grammar is invalid?**  
The CYK dynamic programming algorithm specifically requires that your grammar is in **Chomsky Normal Form (CNF)** (i.e., rules must be `A -> BC` or `A -> a`). Go back to the Grammar Lab, click Tools, and run the automated **CNF Conversion**.

**Why does the Parse Table have red cells?**  
Red cells indicate a conflict (either Shift/Reduce or Reduce/Reduce). This means the parser algorithm you selected (e.g., SLR(1)) is not powerful enough to deterministically parse your grammar. Try factoring your grammar to remove ambiguity or left-recursion, or select a stronger algorithm like **LALR(1)** or **CLR(1)**.

### Bug Reports
**I found a bug in the simulation!**  
Formal models have countless edge cases. Please open an issue on the [GitHub Tracker](https://github.com/reeshavsinha/AutomataLab/issues) and attach your `.autolab.json` file or the raw grammar string so we can reproduce it.
