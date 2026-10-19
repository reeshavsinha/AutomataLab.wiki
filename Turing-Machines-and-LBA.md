# Turing Machines, MTM, and LBA

Machine Studio supports **TM** (single- or multi-tape), **MTM** (multi-track), **LBA**, and **NLBA** (nondeterministic LBA with computation tree).

---

## Transitions

Single-tape: **`read → write , move`** with **L**, **R**, or **S** (stay). Blank matches the machine’s configured blank symbol.

**Multi-tape / MTM:** parallel arrays `reads`, `writes`, `directions` — one triple per track. Set **tape count** in the toolbar (TM types).

**Hierarchical TM:** transitions may call **submachines** embedded in `.autolab.json` under `submachines` (deterministic child TMs only).

---

## Tape and bounds

- **TM:** sparse infinite tape; the UI shows a sliding window around the head.
- **LBA / NLBA:** head is confined to the input region (with standard end-of-input blank). Moves past bounds **reject**.
- **Step limit** (default 10,000, configurable) stops infinite loops with status **stuck** — not a proof of non-acceptance.

**TM watchers** (desktop debugger): optional breakpoints evaluated before automatic steps; manual step forward skips them. Not saved in project files.

---

## Acceptance and reject

- Entering an **accept** state halts as accepted (input need not be fully “consumed” in the FA sense).
- **Reject** states (red double ring) halt as rejected.
- No applicable transition from a non-accept state → **rejected** (trap).

---

## NLBA

Like NFA for tapes: multiple heads/configurations; **computation tree** and exports include tape snapshots in labels where applicable.

---

## Grammar-derived recognizers

Type **0** and **1** grammars from Grammar Lab can be compiled to bounded recognizers in Machine Studio (not a universal small TM). Search outcomes follow grammar derivation limits (`RESOURCE_LIMIT`, etc.).

---

**See also:** [Transition Table & Data Tools](Transition-Table-and-Data-Tools) · [Machine Workspace Guide](Machine-Workspace-Guide)
