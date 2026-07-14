# Parser Studio Guide

The **Parser Studio** takes the context-free grammar you defined in the Grammar Lab and brings it to life. It generates formal parsing tables, exposes Shift/Reduce conflicts, and allows you to simulate parsing algorithms step-by-step to see how compilers build Syntax Trees.

---

## 1. Supported Parsing Algorithms

AutomataLab supports a comprehensive suite of Top-Down and Bottom-Up parsing algorithms. You can switch between them using the dropdown menu in the toolbar.

### Top-Down Parsers
- **LL(1):** Constructs a predictive parse table using FIRST and FOLLOW sets. It processes input from Left to right, constructs a Leftmost derivation, and looks ahead 1 token.

### Bottom-Up Parsers (Shift-Reduce)
- **LR(0):** The simplest bottom-up parser. It constructs states (Item Sets) representing the progress of recognizing productions. It does not use lookahead, making it highly susceptible to conflicts.
- **SLR(1) (Simple LR):** Enhances LR(0) by using the FOLLOW sets of non-terminals to resolve reduce actions.
- **CLR(1) (Canonical LR):** The most powerful LR parser. It integrates the lookahead directly into the LR(1) Item Sets. It creates larger state machines but can parse a wider variety of grammars.
- **LALR(1) (Look-Ahead LR):** Compresses the CLR(1) state machine by merging Item Sets with identical core items, combining the efficiency of SLR(1) with the power of CLR(1).

### General Parsers
- **CYK (Cocke-Younger-Kasami):** A dynamic programming algorithm that tests membership for any CFG. *Note: Your grammar must be converted to Chomsky Normal Form (CNF) in the Grammar Lab before the CYK parser will accept it!*
- **Earley:** A highly robust chart parser capable of parsing *any* context-free grammar, including ambiguous and left-recursive grammars.

---

## 2. Generating the Parse Table

When you select an LL or LR parser, AutomataLab automatically generates the corresponding **Action/GOTO Parse Table**.

### Reading the LR Parse Table
- **Action Columns (Terminals):** Define what the parser should do when seeing a specific token.
  - `S<n>` (Shift): Push the current input token onto the stack and transition to state `n`.
  - `R<n>` (Reduce): Pop elements off the stack according to the length of Production Rule `n`, then follow the GOTO table.
  - `Acc` (Accept): The parsing is successfully completed.
- **GOTO Columns (Non-Terminals):** Define which state to transition to after a Reduction happens.

### Detecting Conflicts
If your grammar is not suitable for the selected algorithm, the Parse Table will highlight cells in **Red**. These indicate parser conflicts:
- **Shift/Reduce Conflict:** The parser cannot decide whether to shift the next token onto the stack or reduce the current stack contents using a production rule.
- **Reduce/Reduce Conflict:** The parser has multiple valid production rules it could use to reduce the stack, but cannot definitively pick one.

When conflicts occur, the simulation engine may fail to parse inputs deterministically. You can fix conflicts by factoring your grammar or moving to a stronger algorithm (e.g., from SLR(1) to LALR(1)).

---

## 3. Simulating the Parser

Once the Parse Table is generated, you can test it against live input strings.

### Step-by-Step Execution
1. Enter a string in the **Input Buffer Panel** at the bottom of the screen.
2. Ensure your tokens match the terminals of your grammar (separated by spaces if they are multi-character tokens).
3. Press **Step** to begin.

### Execution Views
- **Input Buffer:** Shows the remaining tokens to be parsed. The current lookahead token is highlighted.
- **Parse Stack:** Shows the current contents of the stack (states and grammar symbols).
- **Action Log:** A running log detailing exactly what the parser decided to do (e.g., `Shift 3`, `Reduce E -> T`).
- **Syntax Tree:** As Reductions occur, the parser builds the abstract syntax tree from the bottom up (or top down for LL). The visual tree grows dynamically with every step!

---

## 4. Advanced: LR Automaton Visualization

For Bottom-Up algorithms (LR0, SLR, CLR, LALR), the parser operates as a Deterministic Finite Automaton (DFA) over the grammar vocabulary. 

Click the **View Automaton** button to visualize the internal states (Item Sets) and transitions (GOTO operations) of the parser. This is an incredible educational tool to understand exactly how the Parse Table was generated mathematically!
