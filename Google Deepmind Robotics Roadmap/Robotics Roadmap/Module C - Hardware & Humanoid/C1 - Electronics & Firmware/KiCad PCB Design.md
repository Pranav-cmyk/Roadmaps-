# KiCad PCB Design (`KiCad/kicad-source-mirror`)

> **Deferred for ordering boards — 100% FREE to practice design right now!**

### Schematics = Logical Wiring, PCB = Physical Copper

First draw *what connects to what* (schematic), then route copper traces wide enough to handle **motor current** (a humanoid leg spiking 30 A needs thick copper + proper ground planes, not hair-thin signal traces!).

**Read / clone:** [KiCad Source (`KiCad/kicad-source-mirror`)](https://github.com/KiCad/kicad-source-mirror) · [Falstad Browser Circuit Simulator](https://falstad.com/)

### Watch & learn

1. **Modern KiCad 9 Full Walkthrough (Zero Hardware Cost!):** Follow Phil's Lab's complete two-part build — [KiCad 9 Hardware Design 1/2: Schematic](https://www.youtube.com/watch?v=O-zNn5k5Bn4) and [KiCad 9 Hardware Design 2/2: PCB Layout](https://www.youtube.com/watch?v=igQWdVGZGpI).
2. **Robotics-Grade STM32 Board:** Level up with [Phil's Lab #65 — KiCad STM32 PCB Design Full Tutorial](https://www.youtube.com/watch?v=aVUqaB0IMh4) (decoupling caps, SWD, differential pairs, DRC).

### Try it (₹0, Software Only)

- [ ] **Ex 1 (Blink/Power Board):** Design a tiny 2-layer PCB schematic + layout: USB-C 5V → 3.3V buck regulator → LED + ESP32 header. Pass DRC (Design Rule Check) with **0 errors**!
- [ ] **Ex 2 (Reverse Polarity Protection):** Add a P-channel MOSFET or diode protection circuit in **Falstad** and verify plugging the battery backward doesn't fry the load!

---

← [[Circuits & Electronics Fundamentals]]  |  **Next:** [[ESP32 & MicroPython]] — Pair custom boards with microcontrollers handling tight microsecond loops.
