# PROMPTS.md

Every prompt I gave the AI assistant for the DC Circuit Simulator, what came back, and whether it worked.

> Course note: this file must be named exactly `PROMPTS.md` (not `prompt.md`). Commit something every week.

## Starter prompt from the project brief

**Prompt 0:** *"Build a single-page web app in plain HTML, CSS and JavaScript. Show a grid where I can place a DC voltage
source, resistors, a ground and wires, connect them, and set their values. Add a Run button that solves the circuit with
nodal analysis and prints every node voltage and branch current. Start with the simplest version that works for one source
and two resistors in series, and explain the code structure before writing it."*

**First test:** 12 V source + two 1 kΩ resistors in series must give **6 mA**.
Result: library circuit 1 gives 6 mA, 6 V per resistor.

## Prompt log

| # | Prompt (short) | What the AI did | Worked? |
|---|---|---|---|
| 1 | "Check is this code correct" (my simulator file) | Reviewed it: solver was right on the divider (12 V, 8 V, 4 mA) but found bugs: battery current and dots ran backwards, SNAP button did nothing, rotate disconnected parts, wires only connected at endpoints, scope clipped negative voltages. | Yes, review was useful |
| 2 | "Correct the bugs and give me new code for GitHub" | Fixed all of the above, sharper canvas on phones, fixed stuck touch drag. | Yes |
| 3 | "Give me a running single page web of this code" | Published a hosted preview page. Download buttons are blocked there, so Export showed text instead. | Partly (downloads only work on GitHub Pages) |
| 4 | "Give me the HTML code to copy-paste / as a file / an index file" (several short prompts) | Gave the full code, then `index.html` and a `.txt` copy. Needed repeating because the first file card was not clear to me. | Yes, after 3 tries |
| 5 | "Make it solve circuits like this uploaded one, and give the analysis result" | Switched to the reference solver style: nodes only from component terminals (a dangling wire no longer breaks it), Gauss-Jordan, same error messages, new *Analysis Results* panel. | Yes |
| 6 | "Instead of Run MNA there should be Solve, and results only when I press Solve" | Renamed the button; edits now clear old results until I press SOLVE. | Yes |
| 7 | "Cover everything in the semester project PDF" | Added switch, undo/redo, save/load, current dots on wires, floating-node and shorted-source errors, power table, 10-circuit library with a hand-check test, PNG export. Test run: 10/10 circuits match hand calculations. | Yes |
| 8 | "Add the undo button and the 'out of +' label; give PROMPTS.md and README" | Added "out of +" next to battery current (reads negative when supplying), kept undo/redo, wrote this file and the README. | Yes |
| 9 | "Make the circuits from my teacher's Part 1 checklist and let me open them by typing their names" | Added the 5 checklist circuits (series-parallel, two sources, bridge, clear errors, edit and delete) as clickable library entries with a type-to-search box, plus an "Unconnected end" error. Test run: 17/17 library circuits pass; numbers match the checklist (8 mA / 4 mA / 4 V; 8.33 V, 1.67 mA, 6.67 mA; 6.86 V, 5.14 V, 1.71 mA, 8.57 mA). | Yes |
