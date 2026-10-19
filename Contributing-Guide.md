# Contributing Guide

Thanks for contributing to **AutomataLab**. The project spans three workspaces and pure TypeScript engines — tests and engine purity matter.

---

## 1. Setup

**Prerequisites:** Node.js (LTS), npm, Rust (for `tauri:dev` / `tauri:build`).

```bash
git clone https://github.com/reeshavsinha/AutomataLab.git
cd AutomataLab
npm install
npm run tauri:dev   # desktop
npm run dev         # web-only UI
```

**Verify (required before PRs):**

```bash
npx tsc --noEmit
npm test
npm run build
```

Do not commit `internal-ref-files/`, secrets, or generated `dist/` / `src-tauri/target/`.

---

## 2. Engine purity

> Do **not** import React, Zustand, Tauri, or DOM APIs inside `src/engines/**`.

Engines must run headlessly in Vitest and in workers. UI bridges live in `src/components`, `src/hooks`, and `src/store`.

**Capability routing:** extend `src/engines/machine/core/capabilities.ts` before exposing new machine types in the UI or file loader.

**Conversions:** register in `src/engines/machine/conversions/index.ts`.

---

## 3. Tests

- **Vitest:** `npm test` (all), `npm test -- path/to/file.test.ts` (one file)  
- Add or update tests for engine and conversion changes — do not weaken tests to pass CI  
- Manual scratch scripts live under `tests/manual/` (not CI)

---

## 4. Pull requests

1. Branch from `main` (e.g. `feat/…`, `fix/…`, `wip/…`).  
2. Imperative commit subject; optional body with **why**.  
3. Describe behavior change; attach screenshots for UI/canvas/table changes.  
4. Ensure verify commands pass.

Use GitHub Issues for bugs — include repro steps and a minimal `.autolab.json` or grammar snippet when possible.

---

## 5. Documentation

- User-facing wiki: this repository’s **[GitHub Wiki](https://github.com/reeshavsinha/AutomataLab/wiki)**  
- Release history: **`CHANGELOG.md`**  
- In-app F1/F2: `src/content/` and modals in `src/components/layout/`

When you change behavior, update the relevant wiki page or in-app help in the same PR when practical.

---

## 6. Landing page

Static site under `page/`. Preview: `npm run build` then `npx vite preview` → `/page/`.
