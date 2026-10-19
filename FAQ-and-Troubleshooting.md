# FAQ & Troubleshooting

---

## General

**Is AutomataLab open source?**  
Yes — [MIT License](https://github.com/reeshavsinha/AutomataLab/blob/main/LICENSE).

**Do I need the desktop app?**  
**Grammar Lab** and **Parser Studio** require the Tauri desktop build. The hosted **[Machine Studio demo](https://automata-lab-sim.vercel.app/simulator?demo=true)** is a subset (no Convert/Analyze/Export, limited types and examples).

**Where is my data stored?**  
On your machine. Projects are `.autolab.json` or plain `.txt` grammar files. No cloud upload.

**Why doesn’t the landing page match what I see?**  
Hard-refresh after deploys; the demo site may cache older bundles.

---

## Machine Studio

**DFA rejects immediately on some symbols?**  
Likely a **partial DFA** (missing transition = reject). Use **Validate → Complete DFA** for an explicit trap state.

**NFA tree looks like a trellis?**  
By design for FA types — merged states at the same level. NPDA trees show distinct stacks.

**LBA moved past the input and rejected?**  
LBAs cannot move the head outside the bounded region.

**JFLAP PDA won’t accept?**  
AutomataLab uses **final-state** acceptance; add accept states or ε-moves from empty-stack configurations.

**Simulation stuck at step limit?**  
Increase **step limit** for TMs or simplify ε-loops on PDAs.

---

## Grammar Lab & Parser Studio

**CYK won’t run?**  
Convert grammar to **CNF** in Grammar Lab first.

**Red cells in LR table?**  
Shift/reduce or reduce/reduce conflict — try grammar refactor, **LALR(1)** / **CLR(1)**, or Earley.

**LR automaton missing?**  
Graph is hidden above ~**1500** LR states (with compact/LOD tiers below that); parse tables and stepping still work.

**Derivation says RESOURCE_LIMIT?**  
Bounded search stopped — not a proof that the string is impossible for Type 0/1.

**Open Recent opened grammar in wrong workspace?**  
Re-save from Grammar or Parser Studio so **kind** is stored; legacy entries may default to Grammar.

---

## Desktop

**Hub every launch?**  
Desktop resets to **workspace hub** on cold start (by design).

**Updates?**  
Use the in-app updater banner when releases are published.

---

## Bugs

Open an issue with steps, version, and attach `.autolab.json` or grammar text: [GitHub Issues](https://github.com/reeshavsinha/AutomataLab/issues).
