# KiCad PCB Design (`KiCad/kicad-source-mirror`)

> **Deferred for ordering boards — 100% FREE to practice design right now!**

### Schematics = Logical Wiring, PCB = Physical Copper

First draw *what connects to what* (schematic), then route copper traces wide enough to handle **motor current** (a humanoid leg spiking 30 A needs thick copper + proper ground planes, not hair-thin signal traces!).

**Read / clone:** [KiCad Source (`KiCad/kicad-source-mirror`)](https://github.com/KiCad/kicad-source-mirror) · [Falstad Browser Circuit Simulator](https://falstad.com/)

### Daily milestones

- [ ] **Day 1 (~50 min) — Schematic Capture & ERC:** Follow [Phil's Lab — KiCad 9 Hardware Design 1/2: Schematic](https://www.youtube.com/watch?v=O-zNn5k5Bn4) end-to-end (symbol placement, power flags, net labels, footprint assignment).
	- **Learn specifically:** Why `PWR_FLAG` clears false ERC errors on power rails, how decoupling caps (`100 nF` + `10 µF`) sit close to IC supply pins, and how to attach 3D-verified footprints to every symbol.
	- **Done when:** Your **Ex 1** schematic (USB-C `5 V → 3.3 V` buck → LED + ESP32 header) passes **ERC with 0 errors and 0 warnings**.
- [ ] **Day 2 (~55 min) — 2-Layer Layout, Ground Planes & DRC:** Follow [Phil's Lab — KiCad 9 Hardware Design 2/2: PCB Layout](https://www.youtube.com/watch?v=igQWdVGZGpI) and build your board outline, stackup, copper pours, and trace routing.
	- **Learn specifically:** Tight buck-converter switching loop area, continuous bottom `GND` plane for low-EMI return paths, IPC-2221 trace widths for power vs signal, and stitching vias.
	- **Done when:** **Ex 1** passes **DRC with 0 errors** and renders cleanly in KiCad's 3D Viewer.
- [ ] **Day 3 (~45 min) — Robotics-Grade Protection & STM32 Habits:** Watch the power/decoupling/SWD/differential-pair sections of [Phil's Lab #65 — KiCad STM32 PCB Design Full Tutorial](https://www.youtube.com/watch?v=aVUqaB0IMh4), then test reverse-polarity protection in [Falstad](https://falstad.com/).
	- **Learn specifically:** Routing differential pairs (USB `D+/D-` and CAN `CAN_H/CAN_L`), keeping analog/IMU rails clean, and low-loss P-channel MOSFET reverse-polarity protection vs diodes.
	- **Done when:** You complete **Ex 2** in Falstad and can explain why a `10 mΩ` P-FET beats a Schottky diode at humanoid currents.

### Try it (₹0, Software Only)

- [ ] **Ex 1 (Blink/Power Board):** Design a tiny 2-layer PCB schematic + layout: USB-C 5V → 3.3V buck regulator → LED + ESP32 header. Pass DRC (Design Rule Check) with **0 errors**!

> [!check]- Solution — Ex 1
> **1. Block-by-block Schematic Checklist (KiCad 9):**
> - **USB-C Receptacle (power-only 5 V):** Connect `VBUS → 5V`, `GND → GND`, and **two separate `5.1 kΩ` pull-down resistors** on `CC1 → GND` and `CC2 → GND` (mandatory so USB-C PD chargers actually output `5 V`!). Place `PWR_FLAG` on `5V` and `GND` so ERC recognizes them as driven nets.
> - **Input protection:** `5 V` polyfuse (`1–2 A` hold) + `5.6 V` TVS diode (`SMBJ5.0A` or `PESD5V`) to `GND` + `10 µF` ceramic bulk cap (`X5R/X7R`, rated `≥16 V`).
> - **`5 V → 3.3 V` Buck Regulator (e.g. `AP63203` / `TPS562201` / `AMS1117` NOT recommended for efficiency):**
>   - `EN` tied to `5 V` (or `100 kΩ` pull-up), `VIN` decoupled with `10 µF` + `100 nF` within `2 mm`.
>   - Output LC filter per datasheet (`L = 2.2–4.7 µH` shielded power inductor, `C_out = 2 × 22 µF` X5R ceramic).
>   - Feedback divider sized to exact datasheet `Vref` (for fixed `3.3 V` variant, tie `FB → 3.3V`). Add `PWR_FLAG` on `+3V3` net.
> - **Status LED:** `3.3 V → R_led → LED anode → GND`. For a green/amber LED (`Vf = 2.0 V`, `I = 5 mA`):
>   $$R_{\text{led}} = \frac{3.3 - 2.0}{0.005} = 260\text{ }\Omega \implies \text{use }\mathbf{270\text{ }\Omega}\ (4.81\text{ mA})\text{ or }\mathbf{330\text{ }\Omega}\ (3.94\text{ mA})$$
> - **ESP32 Header:** `1×15` or `2×10` `2.54 mm` pin header with `+3V3`, `GND`, `EN`, `GPIO0` (boot), `TX0/RX0`, `SDA/SCL`, plus `100 nF` + `10 µF` local decoupling right at the `3V3` pin.
>
> **2. IPC-2221 Trace Widths (external layer: $I = 0.048 \cdot \Delta T^{0.44} \cdot A^{0.725}$, $1\text{ oz Cu} = 35\text{ }\mu\text{m}$):**
>
> | Rail / Current | Copper Weight | Allowed Temp Rise $\Delta T$ | Min Trace Width |
> |---|---|---|---|
> | `3.3 V` logic (`1.0 A`) | `1 oz` | `10 °C` | **`0.30 mm`** (use `0.5–0.8 mm`) |
> | USB-C `5 V` bus (`3.0 A`) | `1 oz` | `10 °C` | **`1.37 mm`** (use `1.5 mm` or pour) |
> | Sub-bus (`10 A`, context) | `2 oz` | `20 °C` | **`2.36 mm`** |
> | Humanoid leg spike (`30 A`, context) | `2 oz` | `20 °C` | **`10.75 mm`** (use polygon pour + solder mask relief / busbar!) |
> | Humanoid leg spike (`30 A`, context) | `3 oz` | `30 °C` | **`5.60 mm`** |
>
> **3. 2-Layer Layout & Zero-Error ERC/DRC Rules:**
> - **Stackup:** `F.Cu` = signals + short power polygons; `B.Cu` = solid, unbroken `GND` copper zone (avoid routing long horizontal traces that slice the return plane).
> - **Buck hot loop:** Keep `C_in → VIN → SW → L → C_out → GND` compact on `F.Cu` with wide polygons and `≥4` thermal/GND vias beside `C_in` and `C_out`.
> - **KiCad Board Setup (`Constraint` minimums for JLCPCB/PCBWay standard):** track width `≥0.15 mm` (`0.25 mm` signal default), clearance `≥0.15 mm`, via `0.6 mm` pad / `0.3 mm` drill, edge clearance `≥0.5 mm`, silkscreen height `≥0.8 mm` / width `≥0.15 mm`.
> - **Pass gate:** Run `Inspect → Electrical Rules Checker` (**0 errors**) → `Update PCB from Schematic` → fill zones (`B`) → run `Inspect → Design Rules Checker` (**0 errors, 0 unconnected items**).

- [ ] **Ex 2 (Reverse Polarity Protection):** Add a P-channel MOSFET or diode protection circuit in **Falstad** and verify plugging the battery backward doesn't fry the load!

> [!check]- Solution — Ex 2
> **Wiring in Falstad (High-Side P-Channel MOSFET — industry standard for robots):**
> - Place battery `+` → **Drain (`D`)** of the P-channel MOSFET (*intentionally backward* from normal high-side switch orientation so its intrinsic body diode points **from Drain toward Source**!).
> - Connect **Source (`S`)** → protected `+V_load` rail → load resistor (e.g., `2.4 Ω` for `10 A` at `24 V`) → `GND`.
> - **Critical for `6S` / `24 V` batteries:** Connect **Gate (`G`)** → `47 kΩ` resistor → `GND`, and place a `12 V` Zener diode with **cathode to Source (`S`)** and **anode to Gate (`G`)**. The Zener clamps $|V_{GS}| \le 12\text{ V}$ (safely below a typical `±20 V` gate rating), while the `47 kΩ` resistor limits Zener current to `~0.24 mA` (`2.7 mW`).
>
> **How both polarities behave:**
> - **Correct polarity (`+24 V` at `D`, `0 V` at `GND`):** Current starts through the body diode, lifting `S` to `~23.3 V`. Because `G` is pulled toward `GND` (clamped at `V_G = V_S - 12 V ≈ 11.3 V` by the Zener), $V_{GS} = -12\text{ V}$ turns the P-FET **fully ON**, shorting out its own body diode!
> - **Reversed polarity (`-24 V` at `D`, `0 V` at `GND`):** The body diode is **reverse-biased**, `S` sits at `0 V`, and `G` is pulled to `0 V` ($V_{GS} = 0\text{ V}$). The P-FET stays **hard OFF** → **zero current** reaches the load!
>
> **Why P-FET crushes a Schottky diode at robot currents:**
>
> | Load Current | Schottky Diode ($V_f = 0.35\text{ V}$) | P-Channel MOSFET ($R_{DS(\text{on})} = 15\text{ m}\Omega$ / $10\text{ m}\Omega$) |
> |---|---|---|
> | `10 A` (`15 mΩ`) | `V_drop = 0.35 V`, **`P_loss = 3.50 W`** (hot heatsink!) | `V_drop = 0.15 V`, **`P_loss = 1.50 W`** |
> | `30 A` (`10 mΩ`) | `V_drop = 0.35 V`, **`P_loss = 10.50 W`** (burns up!) | `V_drop = 0.30 V`, **`P_loss = 9.00 W`** (paralleling 2× FETs drops to `4.5 W`!) |
>
> *(Note: For `>30 A` continuous packs, pair an ideal-diode controller like `LM74700` with a low-$R_{DS(\text{on})}$ N-FET — e.g. `2 mΩ` → only `1.8 W` at `30 A`!)*

---

← [[Circuits & Electronics Fundamentals]]  |  **Next:** [[ESP32 & MicroPython]] — Pair custom boards with microcontrollers handling tight microsecond loops.
