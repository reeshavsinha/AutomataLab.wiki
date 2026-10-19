# Architecture Reference

For contributors and advanced users. AutomataLab **5.x** keeps **pure TypeScript engines** separate from React, Zustand, and Tauri.

---

## Tech stack

| Layer | Technology |
|--------|------------|
| Desktop shell | **Tauri 2** (Rust) — dialogs, fs, updater, log |
| UI | **React 19**, **TypeScript 7** |
| Build | **Vite 6** |
| State | **Zustand** (`machineStore`, `grammarStore`, `parserStore`, `uiStore`, …) |
| Graph | **@xyflow/react**, **ELK** (`elkjs`) |
| Motion | **Framer Motion** |
| Styling | **Tailwind CSS v4** + CSS variables (`src/index.css`) |
| Tests | **Vitest** (`npm test` — 65 test files, 724 tests at v5.1.0) |

---

## Repository layout

```text
src/
  engines/
    machine/     # Automata simulation, conversions, capabilities
    grammar/     # Parsing grammars, FIRST/FOLLOW, derivation search, fundamentals
    parser/      # LL/LR/CYK/Earley/backtracking + layout worker
  store/         # Zustand; imports engines, not vice versa
  components/    # Workspaces, canvas, modals, panels
  hooks/         # File actions, simulation bridges
  utils/         # fileManager, jflap, demoMode, exporters
  content/       # F1/F2 handbook sections, theory math
  App.tsx        # Hash routes: #/, #/machine, #/grammar, #/parser
src-tauri/       # Tauri config and Rust entry
page/            # Static landing (Vercel)
```

**Rule:** `src/engines/**` must not import React, DOM, or `@/store`. UI and stores call into engines.

**Routing:** `capabilities.ts` is the single gate for machine type → workspace features. Do not duplicate workspace routing lists.

**Conversions:** authoritative list in `src/engines/machine/conversions/index.ts` (transform / construct / extract).

---

## Runtime behavior

- **Desktop cold start:** `App.tsx` navigates to `#/` (workspace hub). Demo mode uses `demoMode.ts` (`?demo=true`, session flag; cleared in Tauri when stale).  
- **Tab sync:** active tab’s grammar/parser fields sync into `grammarStore` / `parserStore`.  
- **Workers:** grammar derivation search (`engines/grammar/…`), FA **Analyze** (`engines/machine/workers/analysis.worker.ts`), LR automaton layout (`engines/parser/layout/worker.ts`).  
- **TM watchers:** transient per tab, not serialized in project files.  
- **History:** `machineStore` undo/redo with bounded snapshots.

---

## Web vs desktop

| Capability | Desktop (Tauri) | Hosted demo |
|------------|-----------------|-------------|
| Three workspaces | ✓ | Machine only |
| Open Recent (paths) | ✓ | ✗ |
| Full Convert/Export/Analyze | ✓ | ✗ |
| Engines | Same bundle | Same subset |

Tauri plugins are loaded only in the desktop shell so the Vite bundle stays valid in the browser.

---

## CI / release

- **`.github/workflows`** — tests, Vercel deploy, tagged releases  
- Release body from top of **`CHANGELOG.md`**; `release_notes.md` is optional announcement copy  
- Desktop matrix build publishes installers + updater manifest  

---

**See also:** [File Format](File-Format) · [Contributing Guide](Contributing-Guide)
