# File Format Specification

AutomataLab uses **JSON projects** (`.autolab.json`), **plain-text grammars** (`.txt`), and **JFLAP** (`.jff`) interchange for machines.

---

## 1. `.autolab.json` (machines & tab projects)

- **Extension:** `.autolab.json` (also accepted: `.json` in save dialog)  
- **Format version:** numeric `version` field (current major **2**; loader accepts legacy `"1.0.0"` strings)  
- **Metadata:** `workspaceType` derived from `type` on save  

### Top-level `type` values

`DFA` | `NFA` | `ENFA` | `MEALY` | `MOORE` | `DPDA` | `NPDA` | `TM` | `MTM` | `LBA` | `NLBA` | `CFG` | `CSG` | `UG` | `CFG_PARSER`

Graph machines require `states[]` and `transitions[]`. Grammar/parser tabs store `grammarText`, `grammarFormat`, and parser fields on the same schema where applicable.

### Common fields

```jsonc
{
  "version": 2,
  "type": "DFA",
  "name": "My Machine",
  "alphabet": ["a", "b"],
  "states": [ /* see below */ ],
  "transitions": [ /* see below */ ],
  "blankSymbol": "_",
  "tapeCount": 1,
  "stepLimit": 10000,
  "submachines": { /* TM only: nested machine objects */ },
  "grammarText": "...",      // CFG→PDA round-trip, grammar tabs
  "grammarFormat": "TYPE_2",
  "parserAlgorithm": "LL1",
  "parserInput": "id + id"
}
```

**Limits (loader):** ≤10 MB file, ≤5000 states, ≤20000 transitions, submachine nesting depth ≤16.

### States

```jsonc
{
  "id": "q0",
  "label": "q0",
  "x": 0, "y": 0,
  "isStart": true,
  "isAccept": false,
  "isReject": false,   // TM/LBA optional
  "output": "1",       // Moore optional
  "isText": false
}
```

Exactly **one** `isStart: true` when `states` is non-empty.

### Transitions

**FA:** `{ "from", "to", "symbols": ["a","b"] }` — ε: `["ε"]`, `["eps"]`, or `[""]` on ε-NFA.

**PDA:** `read`, `pop`, `push` strings (leftmost symbol in `push` becomes stack top; JFLAP-style).

**Mealy:** `output` on transition.

**TM / LBA (single tape):** `read`, `write`, `direction` (`L`|`R`|`S`).

**Multi-track (`MTM`, multi-tape `TM`):** parallel arrays `reads`, `writes`, `directions`.

**Hierarchical TM:** `submachineId` on a transition; child definitions under `submachines`.

---

## 2. Grammar and parser `.txt`

Plain **grammar source** only (no JSON wrapper). Saved from Grammar Lab or Parser Studio on desktop.

- **Grammar Lab** saves with kind **grammar** in Open Recent.  
- **Parser Studio** saves with kind **parser**.  
- Opening a legacy recent entry without `kind` may default to Grammar until re-saved.

---

## 3. JFLAP `.jff`

Import/export for classic automata types via `src/utils/jflap.ts`. **Mealy/Moore** lack portable JFLAP output fields — use `.autolab.json` for transducers.

---

## 4. Minimal DFA example

```json
{
  "version": 2,
  "type": "DFA",
  "name": "Ends with a",
  "alphabet": ["a", "b"],
  "states": [
    { "id": "q0", "label": "q0", "isStart": true, "isAccept": false, "x": 0, "y": 0 },
    { "id": "q1", "label": "q1", "isStart": false, "isAccept": true, "x": 200, "y": 0 }
  ],
  "transitions": [
    { "id": "e1", "from": "q0", "to": "q1", "symbols": ["a"] },
    { "id": "e2", "from": "q0", "to": "q0", "symbols": ["b"] },
    { "id": "e3", "from": "q1", "to": "q1", "symbols": ["a", "b"] }
  ]
}
```

---

## 5. Compatibility

v4.x machine JSON generally loads in v5. New fields are additive. Re-save to pick up `version: 2` and current metadata.
