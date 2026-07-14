# Architecture Reference

This page is for contributors. It explains the tech stack, how the code is organized, and the core design principles that keep AutomataLab fast, pure, and highly testable.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Desktop Shell | **[Tauri v2](https://v2.tauri.app/)** (Rust) — native windows, file dialogs, auto‑updater |
| UI | **React 19** + **TypeScript** |
| Build / Dev | **Vite 6** |
| State Management | **Zustand** stores |
| Graph Canvas | **React Flow** (`@xyflow/react`) |
| Auto‑layout | **ELK** (`elkjs`) for automatic graph arrangement |
| Animation | **Framer Motion** |
| Styling | **Tailwind CSS v4** + Custom CSS tokens |
| Testing | **Vitest** |

---

## Core Design: A Pure, Decoupled Engine

The single most important principle of AutomataLab is that the **simulation engines are pure TypeScript with no dependency on React, the DOM, or Tauri.** 

This architectural decision yields three massive benefits:
1. **Testability:** Engines are unit‑tested directly. The suite contains hundreds of automated tests for state machines, grammar derivations, and parsers.
2. **A Universal Web Build:** Because nothing in the engine needs Tauri, the exact same code ships as the web app simulator. Tauri plugins (like the native File System or Updater) are **dynamically imported**, ensuring the web bundle never breaks by pulling in native‑only code.
3. **Execution Portability:** The interactive UI, the batch runner, and headless exporters all run the *same* engine via a `runToCompletion` path. Execution results will never diverge based on where they run.

---

## Directory Map

```text
src/
  engines/
    core/            # shared types, computation‑tree builder, engineFactory
    automata/        # DFA, NFA, eNFA, DPDA, NPDA, TM, LBA logic
    grammar/         # CFG parsing, FIRST/FOLLOW, Chomsky/Greibach conversions
    parser/          # LL(1), LR(0), SLR(1), CLR(1), LALR(1), CYK, Earley
  store/             # Zustand: machineStore, grammarStore, parserStore, uiStore
  hooks/             # Bridge hooks connecting React to pure engines
  components/
    workspaces/      # MachineWorkspace, GrammarLab, ParserStudio top-level views
    canvas/          # React Flow wrappers, Nodes, Edges, TransitionEditors
    panels/          # Validation, HistoryLog, ComputationTree, ParseTables
    controls/        # Simulation controls, Input Buffers
  utils/             # formatters, exporters, fileManager
  App.tsx            # Main application router/tabs
src-tauri/           # Rust shell + tauri.conf.json
.github/workflows/   # CI/CD pipelines
```

---

## How the Pieces Fit

### The Engine Layer
- **`engines/automata`**: Implements step-by-step execution for state machines. It generates a computation tree (handling non-deterministic branches).
- **`engines/grammar`**: Parses raw text input into a formal CFG data structure, instantly computing properties like Nullability, FIRST, and FOLLOW.
- **`engines/parser`**: Takes a generated CFG object and builds Parse Tables (Action/GOTO). It runs token streams against these tables to build Syntax Trees.

### State Management (Zustand)
AutomataLab is split into modular stores:
- **`machineStore`**: Holds the graph (nodes/edges) and automaton configuration.
- **`grammarStore`**: Holds the raw grammar text and the parsed CFG object.
- **`parserStore`**: Holds the selected algorithm, the active Parse Table, and step execution state.
- **`uiStore`**: Manages which workspace is active, panel visibility, and themes.

### The React Bridge
Hooks like `useSimulation` bridge the gap. They watch a **structural signature** of the current state. If you change a transition on the canvas, the structural signature changes, and the hook immediately resets the pure simulation engine back to *Idle*. This ensures an ongoing simulation never falls out of sync with an edited machine.

---

## Continuous Integration

AutomataLab features a fully automated CI/CD pipeline defined in `.github/workflows`:

- **Web Deployment:** Merges to `main` trigger Vercel to rebuild and deploy the web simulator and landing page.
- **Release Build (`release.yml`):** Pushing a `v*` tag triggers a matrix build. It compiles signed native installers for Windows, macOS, and Linux via `tauri-action`, then publishes a GitHub Release using the top section of `CHANGELOG.md` as release notes. It also updates the `updater.json` manifest so existing users receive an OTA update prompt.
