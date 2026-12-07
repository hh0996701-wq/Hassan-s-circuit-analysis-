# ⚡ Circuit Sim v4.3 — Interactive DC Circuit Simulator (MNA Solver)

A zero-dependency, single-file web-based **DC Circuit Simulator** powered by **Modified Nodal Analysis (MNA)**. Designed with a sleek, cyber-HUD interface, it allows students, hobbyists, and engineers to build circuits on an interactive grid, edit component values in real time, and inspect node voltages, branch currents, power dissipation, and the underlying $A \cdot x = b$ system matrix.

---

## ✨ Features

* **Interactive Schematic Editor:**
  * Snap-to-grid placement (`8 × 5` grid) with responsive viewport scaling and zoom controls (`80%` – `125%`).
  * Supports **Resistors** ($\Omega, \text{k}\Omega, \text{M}\Omega$), **DC Voltage Sources / Batteries** ($\text{V}$), **Wire Traces**, and **Ground** ($0\text{ V}$).
  * **Full-Length Wire Connectivity:** Components automatically connect if their terminals touch any grid point along the length of a wire, not just its endpoints.
  * **Quick Editing:** Click any component to rotate ($90^\circ$) or delete it via a contextual floating toolbar, keyboard shortcuts (`R` to rotate, `Delete`/`Backspace` to remove), or the sidebar inspector. Click any value badge directly on the canvas to open an inline value editor with quick presets.
* **Modified Nodal Analysis (MNA) Engine:**
  * Uses **Union-Find** (Disjoint Set) data structures to dynamically resolve electrical nodes across multi-segment wires and multiple ground symbols.
  * Solves the linear system $A \cdot x = b$ via **Gauss-Jordan elimination with partial pivoting**.
  * Built-in fault detection for missing grounds, short circuits, zero/negative resistances, and singular matrices (floating nodes or conflicting parallel voltage sources).
* **Live Telemetry & Analytics:**
  * **Animated Current Flow:** Visualizes electron/conventional current direction and relative magnitude with animated particles along solved branches.
  * **SVG Arc Gauges:** Displays total DC power dissipation ($\text{W}$) and peak branch current ($\text{A}$).
  * **Potential Telemetry Scope:** Real-time mini-oscilloscope plotting node voltage telemetry.
  * **Detailed Readouts:** Complete breakdown of Node Voltages, Branch Currents/Powers, passive-sign analysis reports, and the raw formatted MNA matrix.
* **Netlist Export & Presets:**
  * One-click **Voltage Divider** preset to test immediately.
  * **JSON Export** (`circuit-mna-netlist.json`) containing component definitions and solved nodal/branch data.

---

## 🚀 Getting Started

Because **Circuit Sim v4.3** is built as a self-contained, single-file HTML5 application with zero external build tools or dependencies, running it is effortless:

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/your-username/circuit-sim-v4.git
   cd circuit-sim-v4
   ```
2. **Open in any modern browser:**
   * Double-click `index.html` (or your HTML filename) to launch it directly in Chrome, Firefox, Edge, or Safari.
   * Alternatively, serve it locally using VS Code Live Server or Python:
     ```bash
     python -m http.server 8000
     ```
     Then visit `http://localhost:8000`.

---

## 🛠️ How to Use

1. **Select a Tool** from the left **Component Library** (`Select / Tap`, `Resistor`, `DC Battery`, `Wire Trace`, or `Ground (0V)`).
2. **Draw on the Grid:** Click and drag between grid dots to place two-terminal components, or click a single grid dot to place a Ground symbol.
3. **Edit Values:** Click any component's value pill on the canvas (e.g., `R1 | 1 kΩ`) or edit directly in the **Active Parts** sidebar list.
4. **Solve:** Click **▶ SOLVE** in the top header to run the MNA solver, animate current flow, and populate the analytics panels.
5. **Inspect:** View node voltages overlaid directly on the schematic vertices and inspect the $A \cdot x = b$ matrix on the right panel.

---

## 🧮 Mathematical Model (MNA)

The simulator formulates a system of linear equations of size $(N + M) \times (N + M)$, where $N$ is the number of non-ground nodes and $M$ is the number of independent DC voltage sources:

$$\begin{bmatrix} G & B \\ C & D \end{bmatrix} \begin{bmatrix} v \\ j \end{bmatrix} = \begin{bmatrix} i \\ e \end{bmatrix}$$

* **$G$ ($N \times N$):** Conductance matrix formed by stamping $g = \frac{1}{R}$ for every resistor connected between nodes.
* **$B$ ($N \times M$) & $C$ ($M \times N$):** Incidence matrices mapping positive ($+1$) and negative ($-1$) terminals of independent voltage sources ($C = B^T$).
* **$D$ ($M \times M$):** Zero matrix for ideal independent voltage sources.
* **$v$:** Unknown node voltages relative to `GND` ($0\text{ V}$).
* **$j$:** Unknown currents flowing through each voltage source.

---

## 📂 Project Structure

```text
├── index.html      # Complete self-contained application (HTML5, CSS3 HUD, Canvas Renderer & MNA Engine)
├── README.md       # Project documentation
└── prompt.md       # AI system prompt used to specify and reproduce the simulator architecture
```

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).