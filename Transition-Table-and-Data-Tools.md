# Transition Table & Data Tools

While the visual canvas is excellent for understanding the flow of a machine, formal automata are defined mathematically as tuples. AutomataLab provides several tools to interact with your machine data directly.

---

## 1. The Transition Table ($\delta$)

Click the **Table** icon in the right-hand Side Panel to open the Transition Table view. 

This view represents the transition function $\delta$ of your current machine as a matrix.
- **Rows** represent the source states ($q$).
- **Columns** represent the input symbols ($\Sigma$), stack pops ($\Gamma$), or tape operations.
- **Cells** contain the target state(s) and any required write/push operations.

### Real-Time Sync
The Transition Table is fully editable and synchronized with the canvas in real-time. 
- Editing a cell in the table immediately updates or creates the corresponding transition edge on the graph.
- Dragging a new edge on the canvas immediately populates the corresponding cell in the table.

This table makes it incredibly fast to audit a machine for missing transitions (like a Trap state missing a self-loop) or to bulk-edit complex data.

---

## 2. Exporting Data

You can export your machine into various formats via the **Export...** option in the overflow `...` menu in the toolbar.

### LaTeX Export (TikZ)
Writing LaTeX for formal state machines is tedious. AutomataLab can automatically export your entire visual canvas layout into a complete `TikZ-automata` LaTeX document.
- It perfectly maps the $X, Y$ coordinates, state radii, and curved edges.
- It maps `Start` and `Accept` markings automatically.
- Simply copy the generated code, paste it into Overleaf or your local TeX editor, and compile!

### CSV Export
If you are generating documentation or need to process the transition function in Python, you can export the $\delta$ table as a standard `CSV` file.

### JSON Export
This exports the `.autolab.json` format directly.

---

## 3. The Batch Runner

Want to test 50 different strings against your machine at once to grade an assignment or verify correctness? 

Use the **Batch Runner** (located in the tools dropdown).
1. Paste a list of strings, one per line.
2. The headless engine will run the strings against your machine in parallel.
3. The results window will show a clean list of `Accepted` or `Rejected` for every string, alongside the exact number of execution steps taken to reach the halt condition.

---

## See Also
- [Machine Workspace Guide](Machine-Workspace-Guide)
- [File Format Specification](File-Format)
