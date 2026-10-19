# Design principles (summary)

This page summarizes **product-level** decisions for AutomataLab. It is not a full engineering changelog.

For release history see **[CHANGELOG](https://github.com/reeshavsinha/AutomataLab/blob/main/CHANGELOG.md)**. For contributor architecture rules see **[Architecture](Architecture)** and **[Contributing Guide](Contributing-Guide)**.

---

## Engines

1. **Pure TypeScript engines** — no React/DOM in `src/engines/**`; same code in desktop, web demo, batch, and export.
2. **Single capability gate** — `capabilities.ts` routes machine types to workspaces and features; conversions list lives in `conversions/index.ts`.
3. **Bounded unrestricted search** — Type 0/1 derivation and recognizers report `RESOURCE_LIMIT` / limits explicitly; pruning is inconclusive, not rejection.
4. **PDA stack** — top = last element; push strings place the leftmost symbol on top (JFLAP-style).
5. **FA analysis only on FA** — graph reachability without stack/tape is misleading for PDA/TM.

---

## UX

1. **Desktop hub** — cold start at workspace hub; three workspaces + file open.
2. **Demo mode** — thin Machine Studio in browser; full app in Tauri.
3. **Computation tree** — NFA/ε-NFA trellis merge; NPDA/NLBA true branching with caps.
4. **LR graph scale** — tables always available; automaton graph uses full → compact → LOD item caps up to ~1500 states, then hides above that limit.

---

## Files

1. **`.autolab.json`** with numeric `version` (currently **2**); additive fields for compatibility.
2. **Grammar/parser `.txt`** — plain text; Open Recent records **kind** on desktop.
3. **JFLAP** interchange for classic automata; transducers stay in JSON.

---

## Contributing

Engine changes require **Vitest** coverage for behavioral fixes. Do not weaken tests to pass CI.

Questions about a specific historical commit: search issues/PRs or ask in [Discussions](https://github.com/reeshavsinha/AutomataLab/discussions).
