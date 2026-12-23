# KiCad PCB Design (`KiCad/kicad-source-mirror`)

> **Deferred for ordering boards — 100% FREE to practice design right now!**

### Schematics = Logical Wiring, PCB = Physical Copper

First draw *what connects to what* (schematic), then route copper traces wide enough to handle **motor current** (a humanoid leg spiking 30 A needs thick copper + proper ground planes, not hair-thin signal traces!).

**Read / clone:** [KiCad Source (`KiCad/kicad-source-mirror`)](https://github.com/KiCad/kicad-source-mirror) · [Falstad Browser Circuit Simulator](https://falstad.com/)

### Try it (₹0, Software Only)

- [ ] **Ex 1 (Blink/Power Board):** Design a tiny 2-layer PCB schematic + layout: USB-C 5V → 3.3V buck regulator → LED + ESP32 header. Pass DRC (Design Rule Check) with **0 errors**!
- [ ] **Ex 2 (Reverse Polarity Protection):** Add a P-channel MOSFET or diode protection circuit in **Falstad** and verify plugging the battery backward doesn't fry the load!

---

← [[Circuits & Electronics Fundamentals]]  |  **Next:** [[ESP32 & MicroPython]] — Pair custom boards with microcontrollers handling tight microsecond loops.
