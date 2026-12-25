# DC Circuit Simulator

A DC circuit simulator that runs in your web browser. Draw a circuit on a grid, press **Run**, and see every node voltage and every branch current, with moving dots that show which way the current flows and how large it is.

| | |
|---|---|
| **Student** | Syed Areel Hassan Gardazi |
| **Registration number** | 2026-EE-142 |
| **Course** | EE-100L Electric Circuits, semester project |
| **Teacher** | Habib Wajid |
| **Live website** | https://areelsyed555.github.io/DC-Circuit_Simulator/ |
| **Repository** | https://github.com/areelsyed555/DC-Circuit_Simulator |

**[▶ Open the live simulator](https://areelsyed555.github.io/DC-Circuit_Simulator/)** (nothing to install; it runs in your browser)

**Contents:** [Quick start](#quick-start) · [Features](#features) · [How to use](#how-to-use) · [Error messages](#error-messages) · [How the solver works](#how-the-solver-works) · [Tested circuits](#tested-circuits) · [Limitations](#limitations) · [Project files](#project-files) · [About](#about)

![The simulator solving a circuit: 10 V source, a 1 kΩ resistor in series with two 2 kΩ resistors in parallel](screenshot.png)

*A 10 V source feeding a 1 kΩ resistor in series with two 2 kΩ resistors in parallel: 5 mA total, 2.5 mA in each parallel branch, 5 V at the middle node.*

## Quick start

1. Open the live demo, or download `index.html` and open it in any modern browser. There is nothing to install and it works offline.
2. Choose a circuit from the **Examples** menu, or build your own (see below).
3. Press **Run**. Node voltages, branch currents and power appear on the right and on the drawing.

## Features

**Schematic editor**
- Place a DC voltage source, resistors, a switch, a DC current source, ground and wires on a grid by dragging.
- Type values with prefixes: `4.7k`, `2M`, `10m`, `100u` (units such as V, A or Ω are optional).
- Rotate (R), move, delete (Del), undo and redo, clear, and an Examples menu with 5 ready circuits.
- Rotating or moving a connected part keeps the circuit connected: short wires are added from the old end points to the new ones (see Limitations).
- Save a circuit to a `circuit.json` file and load it again. Your circuit is also kept automatically in the browser.
- Light and dark theme (a button in the toolbar; it remembers your choice).

**Solver**
- Nodal analysis (modified nodal analysis, so voltage sources and switches are included).
- Shows every node voltage and the voltage, current and power of every part, and checks that the total power is 0.
- Clear error messages instead of wrong numbers (see [Error messages](#error-messages)).

**Animation**
- Orange dots move along wires and through parts in the direction of conventional current. Speed depends on the actual current (for example 1 mA is slow, 6 mA faster, 18 mA fastest), so editing a resistor visibly changes it; larger currents also use slightly bigger dots.
- Live labels: each part shows its name, value and current; each node shows its voltage.
- A switch can be flipped **while the simulation is running**, and the results update at once.

**Extras**
- DC current source, power table, and a library of example circuits.

## How to use

| Tool | What it does |
|---|---|
| **Select** | Click a part, wire or ground to select it. Change its value, rotate or delete it in the panel on the right. While running, click a switch to flip it. |
| **Wire** | Drag along a row or a column. |
| **Source** | Drag to place a voltage source. The `+` side is at the first point you click. |
| **Resistor** | Drag to place a resistor. |
| **Switch** | Drag to place a switch (it starts closed). |
| **Current src** | Drag to place a current source. The arrow points from the first point to the second. |
| **Ground** | Click a grid point. Put it on the node that should be 0 V. |
| **Move** | Drag a part or ground to a new place. Wires that were connected to it are extended so the circuit stays the same. If they cannot be routed without touching something else, nothing changes and a message says so. |
| **Delete** | Click a part, wire or ground to remove it. |

A single click with a part tool places a part 2 cells long; drag to make it longer.

| Key | Action |
|---|---|
| `R` | Rotate the selected part by 90° (connected wires follow; if that is blocked it turns the other way) |
| `Del` or `Backspace` | Delete the selected part |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` or `Ctrl+Shift+Z` | Redo |
| `Esc` | Deselect |

**How parts connect.** Parts and wires are connected where their ends meet on the same grid point. A wire connects to anything that touches any grid point along it, so you can attach a part to the middle of a wire. Wires that cross at a grid point are connected.

**Sign convention.** The current of a part, `I (a→b)`, is the current flowing from its first end (a) to its second end (b) inside the part. A voltage source has its `+` terminal at `a`. Power greater than 0 means the part absorbs power; less than 0 means it supplies power.

## Error messages

| Message | What it means |
|---|---|
| The circuit is empty | There are no parts to solve. |
| Missing ground | Place a Ground symbol on the node that should be 0 V. |
| Unconnected end | A part has an end that touches nothing else. The end is marked with a red circle. |
| Floating node | Part of the circuit has no path to ground. |
| Shorted source | Both terminals of a voltage source are joined together by wires. |
| Invalid value | A resistance is 0 or negative, or a value is not a number. |
| Cannot solve | The equations are inconsistent, for example a loop made only of voltage sources or closed switches. |

An open switch counts as a connection, so flipping a switch does not cause an "Unconnected end" error.

## How the solver works

1. Every group of grid points joined by wires (and by ground symbols) becomes one **node**. The grounded node is 0 V.
2. For every other node the solver writes one current equation (KCL): the currents leaving the node add up to zero. A resistor of resistance R adds a conductance 1/R. A current source adds its current to the right-hand side.
3. A voltage source (and a closed switch, treated as a 0 V source) adds one extra unknown, its current, and one extra equation `V(a) − V(b) = V`. An open switch is ignored.
4. This gives a linear system `A · x = z`, where `x` holds the node voltages and the source currents. It is solved by Gaussian elimination with partial pivoting.
5. The currents and power of every part are then computed from the node voltages. The wire currents (used for the animation) follow from KCL.

Before solving, the program checks for the problems in the table above, so most mistakes are reported with a clear message instead of a wrong answer. The solver is the function `solveCircuit` in `index.html`.

## Tested circuits

The solver was checked against hand calculations:

| Circuit | Hand calculation |
|---|---|
| 12 V, 1 kΩ + 1 kΩ in series | 6 mA, nodes at 12 V and 6 V |
| 12 V, 1 kΩ ‖ 2 kΩ | 12 mA + 6 mA = 18 mA |
| 10 V, 1 kΩ + (2 kΩ ‖ 2 kΩ) | 5 mA, 2.5 mA in each parallel branch |
| 2 mA current source into 1 kΩ ‖ 2 kΩ | 1.333 V |
| 12 V, switch, 1 kΩ | 12 mA closed, 0 mA open |
| 12 V, 1 kΩ + (1 kΩ ‖ 1 kΩ) | 8 mA, 4 mA per branch, 4 V across the pair |
| 10 V and 15 V sources, 1 kΩ each, 1 kΩ from node A to ground | A = 8.33 V, 1.67 mA and 6.67 mA |
| Bridge: 12 V; 1 kΩ / 2 kΩ and 2 kΩ / 1 kΩ; 1 kΩ across | 6.86 V, 5.14 V, 1.71 mA across, 8.57 mA total |

The first five are in the **Examples** menu.

## Limitations

- DC only. There are no capacitors, inductors or AC sources.
- Ideal sources, resistors and switches only.
- Parts and wires run along grid rows and columns.
- Rotate and Move keep connections by adding extra wires, so after many moves the drawing can look untidy (the electrical result stays the same). If the extra wire would have to touch another part or wire, the move is refused.
- Wires that cross at a grid point are always connected.
- The grid is 26 × 16 cells.

## Project files

| File | Purpose |
|---|---|
| `index.html` | The whole application: HTML, CSS and JavaScript, including the solver |
| `README.md` | This file |
| `PROMPTS.md` | The log of every AI prompt used, week by week, with the AI's response and the result |
| `screenshot.png` | The picture shown above |

## About

A semester project for **EE-100L Electric Circuits**, by **Syed Areel Hassan Gardazi** (registration number **2026-EE-142**), taught by Habib Wajid. Live website: https://areelsyed555.github.io/DC-Circuit_Simulator/. Built with the help of an AI assistant (Claude); every prompt and its result is recorded in [PROMPTS.md](PROMPTS.md).
