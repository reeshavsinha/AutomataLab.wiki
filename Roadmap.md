# Roadmap

High-level direction for **AutomataLab**. Detailed history: **[CHANGELOG](https://github.com/reeshavsinha/AutomataLab/blob/main/CHANGELOG.md)**.

---

## Shipped — v5.0.0

- **Three workspaces:** Machine Studio, Grammar Lab, Parser Studio (`#/machine`, `#/grammar`, `#/parser`, hub at `#/`).
- **Chomsky-aware Grammar Lab:** regex + Types 0–3, gated tabs, bounded derivations, fundamentals copy.
- **Parser Studio:** LL(1), LR(0), SLR(1), LALR(1), CLR(1), CYK, Earley, backtracking; LR layout tiers; graph cap ~1500 states.
- **Machine Phase C:** MTM, NLBA, hierarchical TM, TM watchers, Mealy/Moore, grammar-derived recognizers.
- **Extract conversions:** FA→regex, PDA→CFG; CFG→PDA round-trip metadata.
- **Desktop UX:** Open Recent (machines + grammar/parser `.txt`), tabs onboarding, F1/F2 handbooks, computation-tree SVG export.
- **Hosted demo boundary** documented and enforced in `demoMode.ts`.

---

## Shipped — earlier major lines

- **v4.x:** Conversions registry, analysis on FA, JFLAP `.jff`, batch/export hardening, menu bar / frameless Tauri chrome.
- **v3.x:** TM, LBA, multi-tape, δ-table, batch runner, trellis honesty, tape UX.
- **v2.x:** PDA/NPDA, computation tree, undo, themes, ELK layout.
- **v1.x:** FA family, canvas, tabs, Tauri shell.

---

## Ongoing / community-driven

Improvements land via [GitHub Issues](https://github.com/reeshavsinha/AutomataLab/issues) and PRs. Themes that often come up:

- Stronger graph layout for very large LR automata (export-quality).
- Further teaching workflows (assignments, packaged examples).
- Wiki and in-app help staying aligned with each release.

---

## Not planned as product goals

- Cloud accounts or syncing user machines to a server.
- Committing internal reference docs to the public repo (project uses local `.ctx/` for agent context only).
