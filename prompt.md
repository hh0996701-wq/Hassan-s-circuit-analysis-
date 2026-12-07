# Project Specification & Prompt — Circuit Sim v4.3 (DC Circuit Simulator)

Use the prompt below to recreate, extend, or iterate on **Circuit Sim v4.3** using an AI coding assistant.

---

## Prompt

Build a complete, single-file, zero-dependency HTML5/CSS3/JavaScript web application called **Circuit Sim v4.3 — DC Circuit Simulator (MNA Solver)**. Everything (styles, layout, HTML5 Canvas rendering, and Modified Nodal Analysis math engine) must be contained inside a single `.html` file.

### 1. Visual Aesthetic & Layout (Cyber-HUD EDA Theme)
* **Color Palette:** Deep void background (`#030711`), translucent dark navy panels (`rgba(9,19,36,.88)`), glowing cyan accents (`#00e5ff`), emerald green for active/ground/positive states (`#22e584`), amber for resistors/negative values (`#ffbe2e`), and crimson for errors/delete actions (`#ff4d6d`).
* **Typography:** Monospace (`JetBrains Mono`, `Fira Code`, `monospace`) for technical readouts, headers, badges, and matrices; clean sans-serif (`Inter`, system-ui) for UI labels.
* **3-Column Responsive Grid Layout:**
  1. **Top HUD Header:** Brand emblem and title (`CIRCUIT SIM v4.3`), central live simulation status pill (`READY`, `LIVE SIMULATION RUNNING`, `PAUSED`, or `SOLVER FAULT`) with elapsed time telemetry, and global action buttons (`PAUSE/RESUME`, `SOLVE`, `DIVIDER` preset, `EXPORT` JSON netlist, `CLEAR`).
  2. **Left Sidebar (Component Library & Inspector):**
     * Tool buttons with custom inline SVG electronic symbols: `SELECT / TAP`, `RESISTOR`, `DC BATTERY`, `WIRE TRACE`, and `GROUND (0V)`.
     * Selected component inspector with `ROTATE` ($90^\circ$) and `REMOVE` buttons.
     * Scrollable `ACTIVE PARTS` list allowing inline numeric and SI-unit (`Ω`, `kΩ`, `MΩ`, `V`) editing, rotation, and deletion.
  3. **Center Stage (Interactive Schematic Canvas):**
     * High-DPI (`devicePixelRatio`-aware) HTML5 `<canvas>` rendering an `8 × 5` snap-to-grid workspace with toggleable grid lines/dots and zoom controls (`80%` to `125%`).
     * Floating contextual **Selection Toolbar** (`EDIT`, `ROTATE`, `REMOVE`) positioned cleanly above the selected component.
     * Floating **Value Editor Popover** triggered by clicking any component's on-canvas value badge or double-clicking a part, complete with unit dropdown and quick-value preset buttons (`100Ω`, `1kΩ`, `2kΩ`, `10kΩ` for resistors; `5V`, `9V`, `12V`, `24V` for batteries).
  4. **Right Sidebar (Live Analytics):**
     * Dual SVG circular arc gauges for **Total Power Dissipation ($\text{W}$)** and **Peak Branch Current ($\text{A}$)**.
     * Real-time **Potential Telemetry** mini-oscilloscope `<canvas>` supporting positive and negative DC voltages around a center zero-volt axis.
     * **Analysis Results** report box, **Node Voltages** table, **Branch Currents & Power** table, and a formatted **MNA Matrix ($A \cdot x = b$)** viewer.

### 2. Schematic Interaction & Geometry Rules
* **Orthogonal Placement:** Dragging from `(x1, y1)` to `(x2, y2)` snaps to horizontal or vertical orientation based on dominant drag axis. Ground symbols place on a single grid vertex.
* **Rotation:** Rotating a two-terminal component pivots `90°` clockwise around `(x1, y1)`, automatically falling back to counter-clockwise or `180°` if rotating clockwise would push `(x2, y2)` outside the `8 × 5` grid bounds.
* **Keyboard Shortcuts:** `R` to rotate the selected component; `Delete` or `Backspace` to remove it; `Enter` / `Escape` inside the value popover to confirm or cancel.
* **State Invalidation:** Any schematic edit (adding, removing, rotating, or changing a component's value) immediately clears stale simulation results and resets the analytics panels until `SOLVE` is pressed again.

### 3. Modified Nodal Analysis (MNA) Solver Engine
* **Connectivity via Union-Find:**
  * Union all grid vertices touched along the entire integer length of every `wire` segment so T-junctions mid-wire connect properly.
  * Union all `ground` components into a single `0 V` reference node (`GND`).
* **Matrix Stamping ($A \cdot x = b$):**
  * Let $N$ be the count of unique non-ground nodes connected to active branches, and $M$ be the count of DC voltage sources. Build an $(N + M) \times (N + M)$ matrix $A$ and RHS vector $b$.
  * **Resistors:** Stamp conductance $g = 1/R$ into $A[i_a][i_a]$, $A[i_b][i_b]$, and $-g$ into $A[i_a][i_b]$, $A[i_b][i_a]$.
  * **Voltage Sources:** Enforce $V_+ - V_- = V_{\text{source}}$ where `(x2, y2)` is the `+` terminal and `(x1, y1)` is the `−` terminal, stamping $\pm 1$ in rows/columns $N + k$ and setting $b[N + k] = V_{\text{source}}$.
* **Linear Solver & Validation:**
  * Solve $A \cdot x = b$ using **Gauss-Jordan elimination with partial pivoting** (pivot tolerance `1e-12`).
  * Gracefully catch and display clear error banners for: missing ground, short-circuited components ($a = b$), non-positive resistor values ($R \le 0$), and singular matrices (floating subcircuits or conflicting voltage sources).
* **Visualization:**
  * Render node voltage badges (`N1: 8.00V`, `GND: 0.00V`) directly above schematic vertices.
  * Animate glowing current-flow particles along each solved branch proportional to branch current magnitude and direction.