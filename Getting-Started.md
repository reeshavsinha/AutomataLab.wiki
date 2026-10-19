# Getting Started

Welcome to **AutomataLab 5.1** — a desktop (Tauri) and hosted **Machine Studio** demo for automata, grammars, and parsers across the Chomsky hierarchy.

---

## 1. Installation

### Desktop app (recommended)

1. Open the **[latest release](https://github.com/reeshavsinha/AutomataLab/releases/latest)**.
2. Download the installer for your platform (Windows `.msi`/`.exe`, macOS `.dmg`, Linux `.AppImage` or `.deb`).
3. Launch **AutomataLab**.

The desktop build includes **Machine Studio**, **Grammar Lab**, and **Parser Studio**, path-based **Open Recent**, and full **File → Open/Save** for machines and grammar/parser text files.

> **Updates:** Desktop builds from v5 onward use Tauri’s updater. New versions can install over the air when a release is published.

### Browser demo (Machine Studio only)

A thinner hosted simulator is available at:

**[https://automata-lab-sim.vercel.app/simulator?demo=true](https://automata-lab-sim.vercel.app/simulator?demo=true)**

It supports a subset of machine types (DFA, NFA, ε-NFA, DPDA, NPDA, TM, LBA) and four bundled examples. It does **not** include Grammar Lab, Parser Studio, Convert/Analyze/Export modals, or the full example gallery. Grammar Lab and Parser Studio require the desktop app.

### Build from source

**Prerequisites:** Node.js (LTS), npm, and the [Rust toolchain](https://www.rust-lang.org/tools/install) for desktop builds.

```bash
git clone https://github.com/reeshavsinha/AutomataLab.git
cd AutomataLab
npm install
npm run tauri:dev    # full desktop app
# npm run dev        # web UI only (localhost:5173)
```

Verify before contributing:

```bash
npx tsc --noEmit
npm test
npm run build
```

---

## 2. First launch — workspace hub

When you open the **desktop** app, you land on the **workspace hub**. Pick a card:

| Card | Route | Purpose |
|------|--------|---------|
| Finite Automata & PDA Simulator | `#/machine` | **Machine Studio** — canvas, simulation, conversions |
| Grammar Laboratory | `#/grammar` | **Grammar Lab** — regex and Types 0–3 grammars |
| Parser Studio | `#/parser` | **Parser Studio** — LL/LR/CYK/Earley on grammar text |
| Open File | — | Import `.autolab.json`, JFLAP `.jff`, or grammar/parser `.txt` |

Return to the hub anytime via **File → Go to Workspace Hub**. Hash routes (`#/machine`, `#/grammar`, `#/parser`) switch workspaces during a session; the desktop app resets to the hub on each cold start.

First-time users see a short **workspace intro** modal (replay from **Help**).

---

## 3. Your first DFA (about 60 seconds)

1. From the hub, open **Machine Studio** (or stay in the demo with `?demo=true`).
2. Ensure the machine type is **DFA** (toolbar).
3. Press **`N`** and click the canvas twice for two states.
4. Right-click a state → **Toggle Start**; right-click the other → **Toggle Accept** (or shortcuts **`I`** / **`F`** on a selected state).
5. Drag from a state’s connection handle to draw transitions labeled `a` and `b` (for example: loop `b` on the start state, use `a` to move between states for an even-length `a`/`b` string).
6. Type a test string in the input bar, then **`Space`** (play) or **`S`** / **→** (step).

---

## 4. Where to go next

- **[Machine Workspace Guide](Machine-Workspace-Guide)** — types, simulation, trees, conversions, extracts  
- **[Grammar Lab Guide](Grammar-Lab-Guide)** — Chomsky formats, FIRST/FOLLOW, derivations, CNF/GNF  
- **[Parser Studio Guide](Parser-Studio-Guide)** — parse tables, LR automaton, timeline  

In-app references: **`F1`** User Manual, **`F2`** Theory Handbook.
