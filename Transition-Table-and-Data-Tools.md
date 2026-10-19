# Transition Table & Data Tools

Formal machines are tuples; AutomataLab exposes **δ** in the side panel, export dialogs, and batch tools.

---

## δ (delta) table

Open the **δ** tab in the side panel for a matrix-style view of transitions, editable in place for FA, PDA, and single-tape TM rows. Multi-tape TM rows open the full transition editor.

Changes sync with the canvas immediately.

---

## Export (desktop)

**Export** from the toolbar (desktop) includes:

- **δ-table** — CSV / LaTeX (FA matrix or long-form PDA/TM)
- **Trace** — CSV / JSON from the current run
- **Computation tree** — JSON, Markdown outline, **SVG outline** (NLBA/multi-tape labels where applicable)
- **Diagram** — SVG / PNG via `machineToSVG` (not a React Flow screenshot)
- Parser tables when in Parser Studio context

---

## Batch runner

**Batch…** in the input bar (desktop): paste many inputs (`accept:` / `reject:` expectations, `#` comments). Runs headlessly via the same engines as interactive simulation.

---

## Analyze (finite automata only)

**Analyze** (reachability, dead states, emptiness, equivalence on FA types) runs in a worker for large state spaces. Not available for PDA/TM — graph-only reachability would ignore stack/tape and mislead.

---

**See also:** [File Format](File-Format) · [Machine Workspace Guide](Machine-Workspace-Guide)
