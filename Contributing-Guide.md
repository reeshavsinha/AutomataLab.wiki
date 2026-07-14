# Contributing Guide

First off, thanks for taking the time to contribute to **AutomataLab**! 🎉 

AutomataLab is a complex educational tool with three interconnected workspaces. We rely on community contributions to fix bugs, optimize parsers, and add new machine types.

---

## 1. Development Setup

1. **Prerequisites**: Ensure you have Node.js (LTS), npm, and the Rust toolchain installed.
2. **Clone the repository**:
   ```bash
   git clone https://github.com/reeshavsinha/AutomataLab.git
   cd AutomataLab
   ```
3. **Install Dependencies**:
   ```bash
   npm install
   ```
4. **Run Development Server**:
   - To run the full desktop application wrapper with hot-reloading:
     ```bash
     npm run tauri:dev
     ```
   - To run just the web frontend (faster, great for pure UI/engine work):
     ```bash
     npm run dev
     ```

---

## 2. Core Architecture Rules

If you are modifying the simulation engines (`src/engines`), you must strictly adhere to the following rule:

> **The Engine must remain pure.** Do not import React, Zustand, Tauri, or DOM specific libraries inside `src/engines`. The engines must be capable of running headlessly in a Node.js environment.

This guarantees that our Batch Runner, Desktop App, and Web Simulator all execute mathematically identical logic.

---

## 3. Testing Requirements

Because this is a mathematically rigorous tool, **Testing is mandatory**.

AutomataLab uses **Vitest**. If you fix a bug in the LL(1) parser, or fix a transition edge-case in the Pushdown Automaton engine, you must write a unit test.

To run the test suite:
```bash
npm test
```

Please ensure that `npm test` passes before submitting any Pull Requests.

---

## 4. Pull Request Process

1. **Branch Naming**: Use descriptive branch names (e.g., `fix/ll1-epsilon-bug`, `feat/new-graph-layout`).
2. **Commit Messages**: Write clear, imperative commit messages.
3. **Description**: Fill in the provided PR template. Explain exactly what you changed and why.
4. **Visuals**: If your PR modifies the React Flow canvas, the Grammar Lab UI, or the Parser Studio tables, **please include screenshots or GIFs** demonstrating the changes.

## 5. Reporting Bugs

If you find an issue but aren't ready to submit a PR:
- Check the issue tracker to see if the bug has already been reported.
- Provide clear steps to reproduce the bug.
- If the bug occurs during simulation, provide the exact `.autolab.json` file or the exact Grammar string that caused the failure.
