# KiCad PCB Design (`KiCad/kicad-source-mirror`)

This note guides you from drawing a clean logical schematic to laying out a real, noise-free two-layer copper circuit board in KiCad — including trace sizing for heavy robot currents and reverse-battery protection.

> **Deferred for ordering boards — 100% free to practice design now.**

### Terms used here

| Term / Symbol | Plain-English meaning |
|---|---|
| `PCB` | Printed Circuit Board — fiberglass board with etched copper wiring layers |
| `Schematic` | Logical wiring diagram showing electrical connections before physical layout |
| `ERC` | Electrical Rules Check — catches missing power flags, shorts, or open pins on schematic |
| `DRC` | Design Rules Check — catches traces too thin, too close, or unconnected on the PCB |
| `PWR_FLAG` | KiCad marker confirming a power net really receives electricity from outside |
| `Decoupling` | Small capacitors (`100 nF`, `10 µF`) right beside chips to soak up fast noise spikes |
| `Footprint` | Exact physical copper pad layout where a real part solders onto the board |
| `F.Cu` / `B.Cu` | Front (top) and Back (bottom) copper layers of a 2-layer PCB |
| `GND plane` | Solid bottom sheet of `0 V` copper keeping signals quiet and return current easy |
| `Via` / `Stitching vias` | Tiny plated holes linking top & bottom layers; stitching vias tie ground sheets together |
| `IPC-2221` | Standard formula linking current (`I`), copper thickness (`1 oz = 35 µm`), width, & heat rise (`ΔT`) |
| `A` (IPC-2221) | Copper trace cross-sectional area (`width × thickness`) |
| `Pour` / `Polygon` / `Busbar` | Wide copper fill area (or bolted metal strip) carrying heavy motor currents |
| `Buck regulator` | Efficient switching chip stepping voltage down (`5 V → 3.3 V`) with little heat |
| `Hot loop` | Tightest switching loop (`C_in→VIN→SW→L→C_out→GND`); keep tiny to cut radio noise |
| `AMS1117` | Older linear regulator wasting extra voltage as heat (avoid for modern boards) |
| `USB-C CC1/CC2` / `PD` | Config pins needing `5.1 kΩ` pull-downs for Power Delivery chargers to send `5 V` |
| `Polyfuse` | Self-resetting fuse that trips on overload and recovers after cooling down |
| `TVS` | Transient Voltage Suppressor diode clamping sudden voltage spikes |
| `X5R / X7R` | Dependable ceramic capacitor grades that keep capacitance stable |
| `SWD` | Serial Wire Debug — 2-wire programming/debugging port for STM32 chips |
| `Diff pair` (USB/CAN) | Two equal-length traces routed side-by-side so outside noise cancels out |
| `IMU` | Inertial Measurement Unit — motion sensor needing clean, quiet power rails |
| `Silkscreen` | Printed text labels and outlines on the outside of a PCB |
| `JLCPCB / PCBWay` | Low-cost online factories that manufacture custom PCBs |
| `P-FET` / `N-FET` / `MOSFET` | Electronic transistor switches (P-channel / N-channel) |
| `D`, `S`, `G` / `V_GS` | Drain, Source, Gate pins; control voltage between Gate and Source |
| `R_DS(on)` | Internal ON-resistance of a MOSFET (lower = less wasted heat) |
| `Body diode` | Built-in one-way diode inside every MOSFET between Drain and Source |
| `Zener diode` | Diode clamping voltage at a fixed limit (`12 V`) to protect the MOSFET gate |
| `Schottky diode` (`V_f`) | Fast low-drop diode (`V_f ≈ 0.35 V`, still turns `I × V_f` into heat) |
| `Ideal-diode controller` | Smart chip (`LM74700`) driving a tiny-loss N-FET for high-current reverse protection |
| `V_f` (LED) | Forward voltage drop an LED needs to light up |

### Schematics = Logical Wiring, PCB = Physical Copper

Draw the schematic (logical diagram) first, then route copper wide enough for real **motor current** (a 30 A humanoid leg needs thick copper + solid ground planes, not hair-thin signal traces).

**Read / clone:** [KiCad Source (`KiCad/kicad-source-mirror`)](https://github.com/KiCad/kicad-source-mirror) · [Falstad Browser Circuit Simulator](https://falstad.com/)

### Daily milestones

#### Day 1 (~50 min) — Schematic & ERC

- [ ] Watch [Phil's Lab KiCad 9 (1/2)](https://www.youtube.com/watch?v=O-zNn5k5Bn4).
- [ ] *Focus:* `PWR_FLAG`, decoupling (`100 nF` + `10 µF` noise-absorbing caps), 3D footprints.
- [ ] *Done:* **Ex 1** schematic passes **ERC (Electrical Rules Check: 0 errors, 0 warnings)**.

> **Why it matters:** Catching a missing power flag or wrong pinout in ERC takes seconds; catching it after ordering boards wastes weeks and money.

#### Day 2 (~55 min) — 2-Layer Layout & DRC

- [ ] Watch [Phil's Lab KiCad 9 (2/2)](https://www.youtube.com/watch?v=igQWdVGZGpI).
- [ ] *Focus:* tight buck loop, solid bottom `GND` plane, IPC-2221 trace widths, stitching vias.
- [ ] *Done:* **Ex 1** passes **DRC (Design Rules Check: 0 errors)** & 3D Viewer check.

> **Why it matters:** Wide traces and an unbroken ground plane keep voltage stable and stop fast switching currents from corrupting your sensors.

#### Day 3 (~45 min) — Protection & STM32

- [ ] Watch power/decoupling/SWD/diff-pair sections of [Phil's Lab #65 STM32](https://www.youtube.com/watch?v=aVUqaB0IMh4) + test in [Falstad](https://falstad.com/).
- [ ] *Focus:* USB/CAN diff pairs (matched noisy-proof traces), clean IMU rails, P-FET vs diode reverse-polarity loss.
- [ ] *Done:* **Ex 2** verified in Falstad.

> **Why it matters:** Plugging a battery in backward once without protection destroys every board on the robot in a blink.

### Try it (₹0, Software Only)

- [ ] **Ex 1 (Blink/Power Board):** Design a tiny 2-layer PCB (printed circuit board) schematic + layout: USB-C 5V → 3.3V buck regulator → LED + ESP32 header. Pass DRC (Design Rule Check) with **0 errors**!

> [!check]- Solution — Ex 1
> **1. Schematic checklist (KiCad 9):**
> - **USB-C (5 V):** `VBUS→5V`, `GND→GND`, **two `5.1 kΩ` pull-downs** (`CC1→GND`, `CC2→GND`) for PD negotiation; `PWR_FLAG` on `5V`/`GND`.
> - **Input protection:** `1–2 A` polyfuse + `5.6 V` TVS (`SMBJ5.0A`/`PESD5V`) + `10 µF` ceramic (`X5R/X7R`, `≥16 V`).
> - **`5 V → 3.3 V` buck (`AP63203`/`TPS562201`, skip `AMS1117`):** `EN→5V` (or `100 kΩ` pull-up), `10 µF` + `100 nF` within `2 mm` of `VIN`; shielded `2.2–4.7 µH` inductor + `2×22 µF` X5R `C_out`; `FB` per datasheet (`PWR_FLAG` on `+3V3`).
> - **LED (`Vf=2.0 V`, `I=5 mA`):** $R_{\text{led}} = \frac{3.3 - 2.0}{0.005} = 260\text{ }\Omega \implies \mathbf{270\text{ }\Omega}$ (`4.81 mA`) or **`330 Ω`** (`3.94 mA`).
> - **ESP32 header:** `1×15`/`2×10` `2.54 mm` (`+3V3`, `GND`, `EN`, `GPIO0`, `TX0/RX0`, `SDA/SCL`) + local `100 nF` + `10 µF`.
> **2. IPC-2221 external trace widths ($I = 0.048\,\Delta T^{0.44} A^{0.725}$, $1\text{ oz} = 35\text{ }\mu\text{m}$):**
>
> | Rail / Current | Copper | $\Delta T$ | Min Width |
> |---|---|---|---|
> | `3.3 V` (`1.0 A`) | `1 oz` | `10 °C` | **`0.30 mm`** (use `0.5–0.8 mm`) |
> | USB-C `5 V` (`3.0 A`) | `1 oz` | `10 °C` | **`1.37 mm`** (use `1.5 mm`/pour) |
> | Sub-bus (`10 A`) | `2 oz` | `20 °C` | **`2.36 mm`** |
> | Humanoid leg (`30 A`) | `2 oz` | `20 °C` | **`10.75 mm`** (pour + busbar) |
> | Humanoid leg (`30 A`) | `3 oz` | `30 °C` | **`5.60 mm`** |
>
> **3. Layout & DRC gate:** `F.Cu` signals + power polygons, `B.Cu` unbroken `GND` plane; tight `C_in→VIN→SW→L→C_out→GND` hot loop with `≥4` GND vias. JLCPCB/PCBWay mins: trace `≥0.15 mm` (`0.25 mm` default), clearance `≥0.15 mm`, via `0.6/0.3 mm`, edge `≥0.5 mm`, silkscreen `≥0.8/0.15 mm`. Pass **ERC (0 errors)** → fill zones (`B`) → **DRC (0 errors, 0 unconnected)**.

- [ ] **Ex 2 (Reverse Polarity Protection):** Add a P-channel MOSFET (electronic transistor switch) or diode protection circuit in **Falstad** and verify plugging the battery backward doesn't fry the load!

> [!check]- Solution — Ex 2
> **High-side P-FET wiring (`6S` / `24 V`):** Battery `+` → **Drain (`D`)** (body diode `D→S`), **Source (`S`)** → `+V_load` → load (`2.4 Ω` = `10 A`) → `GND`. **Gate (`G`)** → `47 kΩ` → `GND` + `12 V` Zener (cathode `S`, anode `G`) clamping $|V_{GS}| \le 12\text{ V}$ (below `±20 V` max; Zener current `~0.24 mA`, `2.7 mW`).
> - **Correct (`+24 V`):** Body diode lifts `S` to `~23.3 V`; `V_G ≈ 11.3 V` → $V_{GS} = -12\text{ V}$ → FET **ON**, shorting body diode.
> - **Reversed (`-24 V`):** Body diode reverse-biased; `S = G = 0 V` ($V_{GS} = 0$) → FET **OFF**, **zero load current**.
>
> | Current | Schottky ($V_f = 0.35\text{ V}$) | P-FET ($R_{DS(\text{on})} = 15 / 10\text{ m}\Omega$) |
> |---|---|---|
> | `10 A` (`15 mΩ`) | `0.35 V`, **`3.50 W`** | `0.15 V`, **`1.50 W`** |
> | `30 A` (`10 mΩ`) | `0.35 V`, **`10.50 W`** | `0.30 V`, **`9.00 W`** (`2×` FET = `4.5 W`) |
>
> *(For `>30 A` continuous, use `LM74700` ideal-diode controller + `2 mΩ` N-FET → `1.8 W` at `30 A`.)*

---

← [[Circuits & Electronics Fundamentals]]  |  **Next:** [[ESP32 & MicroPython]] — Pair custom boards with microcontrollers handling tight microsecond loops.
