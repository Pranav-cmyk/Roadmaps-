# KiCad PCB Design (`KiCad/kicad-source-mirror`)

*1-Week Module · Module C1 — Electronics & Firmware · Goal: Draw a clean schematic, lay out a 2-layer copper PCB with IPC-2221 trace widths, and verify reverse-battery protection.*

---

## 1. Introduction

This module guides you from drawing a clean logical schematic to laying out a real, noise-free two-layer copper circuit board in KiCad — including trace sizing for heavy robot currents and reverse-battery protection.

> **Deferred for ordering boards — 100% free to practice design now.**

Draw the schematic (logical diagram) first, then route copper wide enough for real **motor current** (a 30 A humanoid leg needs thick copper + solid ground planes, not hair-thin signal traces).

**How this builds toward Sim → Humanoid:** Custom power-distribution, CAN-bus, and sensor-carrier PCBs turn a fragile breadboard prototype into a compact, vibration-proof humanoid. Learning `ERC`/`DRC` rules, unbroken ground planes, and IPC-2221 current sizing for free prepares you to order working boards on the very first spin.

---

## 2. Quickstart — Jump Straight to What We're Building

Use this 4-line IPC-2221 external trace calculator to check the minimum copper width needed for `1 oz` (`35 µm`) traces at `ΔT = 10 °C`:

```python
for label, I, oz, dT in [("3.3V logic", 1.0, 1, 10), ("USB-C 5V", 3.0, 1, 10), ("Humanoid leg", 30.0, 2, 20)]:
    A_mils2 = (I / (0.048 * (dT ** 0.44))) ** (1 / 0.725)
    width_mm = (A_mils2 / (oz * 1.378)) * 0.0254
    print(f"{label:12s} | {I:4.1f} A | {oz} oz | min width = {width_mm:.2f} mm")
```

*Expected output:* `3.3V logic   |  1.0 A | 1 oz | min width = 0.30 mm`, `USB-C 5V     |  3.0 A | 1 oz | min width = 1.37 mm`, `Humanoid leg | 30.0 A | 2 oz | min width = 10.75 mm`.

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [KiCad Source (`KiCad/kicad-source-mirror`)](https://github.com/KiCad/kicad-source-mirror) · [Falstad Browser Circuit Simulator](https://falstad.com/)

#### Day 1 (~50 min) — Schematic & ERC

- [ ] Watch [Phil's Lab KiCad 9 (1/2)](https://www.youtube.com/watch?v=O-zNn5k5Bn4).
- [ ] *Focus:* `PWR_FLAG`, decoupling (`100 nF` + `10 µF` noise-absorbing caps), 3D footprints.
- [ ] *Done:* **Ex 1** schematic passes **ERC (Electrical Rules Check: 0 errors, 0 warnings)**.

> **Why it matters:** Catching a missing power flag or wrong pinout in ERC takes seconds; catching it after ordering boards wastes weeks and money.

**Try it:**

- [ ] **Ex 1 (Blink/Power Board):** Design a tiny 2-layer PCB (printed circuit board) schematic + layout: USB-C 5V → 3.3V buck regulator → LED + ESP32 header. Pass DRC (Design Rule Check) with **0 errors**!

> **Solution (Solution — Ex 1):** [[KiCad PCB Design — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~55 min) — 2-Layer Layout & DRC

- [ ] Watch [Phil's Lab KiCad 9 (2/2)](https://www.youtube.com/watch?v=igQWdVGZGpI).
- [ ] *Focus:* tight buck loop, solid bottom `GND` plane, IPC-2221 trace widths, stitching vias.
- [ ] *Done:* **Ex 1** passes **DRC (Design Rules Check: 0 errors)** & 3D Viewer check.

> **Why it matters:** Wide traces and an unbroken ground plane keep voltage stable and stop fast switching currents from corrupting your sensors.

#### Day 3 (~45 min) — Protection & STM32

- [ ] Watch power/decoupling/SWD/diff-pair sections *(≤45 min)* of [Phil's Lab #65 STM32](https://www.youtube.com/watch?v=aVUqaB0IMh4) + test in [Falstad](https://falstad.com/).
- [ ] *Focus:* USB/CAN diff pairs (matched noisy-proof traces), clean IMU rails, P-FET vs diode reverse-polarity loss.
- [ ] *Done:* **Ex 2** verified in Falstad.

> **Why it matters:** Plugging a battery in backward once without protection destroys every board on the robot in a blink.

**Try it:**

- [ ] **Ex 2 (Reverse Polarity Protection):** Add a P-channel MOSFET (electronic transistor switch) or diode protection circuit in **Falstad** and verify plugging the battery backward doesn't fry the load!

> **Solution (Solution — Ex 2):** [[KiCad PCB Design — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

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

---

## 5. Next Module

← [[Circuits & Electronics Fundamentals]]  |  **Next:** [[ESP32 & MicroPython]] — Pair custom boards with microcontrollers handling tight microsecond loops.
