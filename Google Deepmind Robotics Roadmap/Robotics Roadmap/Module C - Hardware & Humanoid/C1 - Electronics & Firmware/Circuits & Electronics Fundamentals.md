# Circuits & Electronics Fundamentals

*1-Week Module · Module C1 — Electronics & Firmware · Goal: Master voltage dividers, RC filtering, and 4-switch H-bridges in a free browser simulator before buying a single hardware part.*

---

## 1. Introduction

This module builds intuition for voltage, current, resistance, safe logic-level dividers, filtering, and motor-reversing H-bridges — all practiced free in a browser simulator before buying a single part.

> *"Reference books downloaded on my phone along with David A Bell's."* Practice for ₹0 in the browser until you buy parts.

Stalled actuators pull high current (`I`); weak wires/batteries **sag voltage** ($V = IR$) and brown out (reset) the RPi 5 (Raspberry Pi 5). Power logic through a buck converter (efficient voltage step-down) isolated from motor spikes.

**How this builds toward Sim → Humanoid:** Every humanoid joint, sensor, and microcontroller sits on top of Ohm's Law, clean `3.3 V` logic rails, and safe motor-switching bridges. Practicing voltage sag, divider loading, and H-bridge dead-time for ₹0 in Falstad keeps you from frying your Raspberry Pi 5, ESP32, or motor drivers once you move to real hardware.

---

## 2. Quickstart — Jump Straight to What We're Building

Before wiring anything in Falstad, run this 4-line Python check to see how a `5 V → 3.3 V` resistor divider sags when you attach a low-resistance load (`R_L`):

```python
V_in, R1, R2 = 5.0, 1000.0, 2000.0
for R_L in (100_000.0, 1_000.0, 100.0):
    R_eq = (R2 * R_L) / (R2 + R_L)
    print(f"R_L={R_L:7.0f} ohm -> V_out={V_in * R_eq / (R1 + R_eq):.3f} V")
```

*Expected output:* `R_L= 100000 ohm -> V_out=3.311 V`, `R_L=   1000 ohm -> V_out=2.000 V`, `R_L=    100 ohm -> V_out=0.435 V` — never power a load directly from a divider!

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [Falstad Circuit Simulator (Browser)](https://falstad.com/) · [Tinkercad Circuits (Free Arduino/Circuit Sim)](https://www.tinkercad.com/circuits)

#### Day 1 (~45 min) — Lumped Abstraction & KCL/KVL

- [ ] Watch [MIT 6.002 Lec 1](https://www.youtube.com/watch?v=AfQxyVuLeCs) and 1st half of [Lec 2](https://www.youtube.com/watch?v=2vHGYdepKLw) ([OCW 6.002](https://ocw.mit.edu/courses/6-002-circuits-and-electronics-spring-2007/)).
- [ ] *Focus:* node method, KCL/KVL (Kirchhoff's Current/Voltage Laws), $V=IR$, divider loading, ground-return sag.
- [ ] *Done:* **Ex 1** in [Falstad](https://falstad.com/) matching hand Thevenin calc.

> **Why it matters:** Knowing how resistance drops voltage under load stops mystery Raspberry Pi resets when motors stall.

**Try it:**

- [ ] **Ex 1 (Voltage Divider & Pull-up):** Build a voltage divider (two resistors stepping voltage down) in Falstad stepping 5 V down to 3.3 V (safe for RPi 5 GPIO!). Test what happens when you attach a low-resistance load (`R_L`).

> [!check]- Solution — Ex 1
> **1. Unloaded divider:** $V_{\text{out}} = V_{\text{in}}\frac{R_2}{R_1+R_2} \implies \frac{R_2}{R_1+R_2} = \frac{3.3}{5.0} = 0.66 \implies \frac{R_2}{R_1} \approx 1.94$.
>
> | Option (E24) | $R_1$ | $R_2$ | Unloaded $V_{\text{out}}$ | $I_q$ | $R_{\text{th}} = R_1 \parallel R_2$ |
> |---|---|---|---|---|---|
> | Low-Z signal | `1.0 kΩ` | `2.0 kΩ` | `3.333 V` | `1.667 mA` | `666.7 Ω` |
> | Safe `<3.3 V` | `1.8 kΩ` | `3.3 kΩ` | `3.235 V` | `0.980 mA` | `1,164.7 Ω` |
> | Low-power | `10 kΩ` | `20 kΩ` | `3.333 V` | `0.167 mA` | `6,666.7 Ω` |
>
> **Falstad:** `5 V` source → `R1 = 1 kΩ` → `Vout` → `R2 = 2 kΩ` → `GND` (`RPi 5` internal pull-ups are `~50 kΩ`, strictly `3.3 V` — never pull up to `5 V`).
> **2. Loaded divider ($R_L \parallel R_2$):** $R_{\text{eq}} = \frac{R_2 R_L}{R_2 + R_L}$, $V_{\text{out,loaded}} = V_{\text{in}}\frac{R_{\text{eq}}}{R_1 + R_{\text{eq}}}$.
>
> | Divider ($R_1 / R_2$) | $R_L = 100\text{ k}\Omega$ (GPIO) | $R_L = 1\text{ k}\Omega$ | $R_L = 100\text{ }\Omega$ |
> |---|---|---|---|
> | `1 kΩ / 2 kΩ` | `3.311 V` (`-0.7%`) | `2.000 V` (`-40.0%`) | `0.435 V` (`-87.0%`) |
> | `10 kΩ / 20 kΩ` | `3.125 V` (`-6.2%`) | `0.435 V` (`-87.0%`) | `0.049 V` (`-98.5%`) |
>
> **Rule:** Keep $R_L \ge 10 R_{\text{th}}$ (`<10%` sag) or $100 R_{\text{th}}$ (`<1%`). Never power a load from a divider — use an op-amp buffer or `3.3 V` buck.

#### Day 2 (~40 min) — Filtering & H-Bridge

- [ ] Finish [Lec 2](https://www.youtube.com/watch?v=2vHGYdepKLw), then watch [Lec 10: Op-Amps/Filtering](https://www.youtube.com/watch?v=9RqFFlZgf60).
- [ ] *Focus:* RC low-pass filters, op-amp buffers, 4-switch motor reversal.
- [ ] *Done:* **Ex 2** H-bridge in [Falstad](https://falstad.com/) runs fwd/rev/brake with zero shoot-through (shorting power straight to ground).

> **Why it matters:** Filtering tames noisy sensor lines, and understanding H-bridges prevents blowing motor drivers the first time you reverse direction.

**Try it:**

- [ ] **Ex 2 (H-Bridge Direction):** Build a 4-switch H-bridge (reversing switch matrix) in Falstad to spin a DC motor forward, reverse, and brake!

> [!check]- Solution — Ex 2
> **Topology:** `12 V` top, `GND` bottom, SPST switches `S1`(TL), `S2`(TR), `S3`(BL), `S4`(BR) around motor (`R_m = 6 Ω`, `L_m = 5 mH`) between `A` and `B`, plus **4 antiparallel flyback diodes** (cathodes to `+12 V`, anodes to `GND`) clamping $V = L\,di/dt$.
>
> | Mode | S1 | S2 | S3 | S4 | Path | Steady-state $I$ (`12 V / 6 Ω`) |
> |---|---|---|---|---|---|---|
> | **Forward** | ON | off | off | ON | `+12 V → S1 → A → B → S4 → GND` | `+2.0 A` |
> | **Reverse** | off | ON | ON | off | `+12 V → S2 → B → A → S3 → GND` | `-2.0 A` |
> | **Brake (low-side)** | off | off | ON | ON | `A ↔ B` shorted via `S3, S4` | Decays fast ($I^2R_m$ heat) |
> | **Coast (Hi-Z)** | off | off | off | off | Open (flyback diodes clamp) | Freewheels to 0 |
> | **SHOOT-THROUGH** | ON | — | ON | — | `+12 V → GND` short | **Forbidden — destroys PSU/FETs** |
>
> **Brake vs coast:** Shorting `A–B` feeds back-EMF ($V_{\text{bemf}} = K_e\omega$) across $R_m$, giving opposing torque $\tau = K_t V_{\text{bemf}} / R_m$. Real MOSFET H-bridges need **`100–500 ns` dead-time** per leg.

#### Day 3 (~25 min) — Hardware Prep

- [ ] Watch [Paul McWhorter Arduino #1](https://www.youtube.com/watch?v=fJWR7dBuc18) + sketch LED circuit in [Tinkercad Circuits](https://www.tinkercad.com/circuits).
- [ ] *Focus:* breadboard rails, LED current-limiting resistors, `3.3 V` vs `5 V` pin limits.
- [ ] *Done:* explain unloaded divider & buffered `3.3 V` interface from memory.

> **Why it matters:** Mixing up `5 V` and `3.3 V` pins is the fastest way to permanently kill a Raspberry Pi or ESP32.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `V`, `I`, `R` | Voltage (electrical pressure, volts `V`), Current (charge flow, amps `A`), Resistance (narrow pipe, ohms `Ω`) |
| `V = IR` | Ohm's Law — current through a resistor equals voltage divided by resistance |
| `I²R_m` | Heat power wasted in a motor's winding resistance (`R_m`), measured in watts (`W`) |
| `RPi 5` | Raspberry Pi 5 — small Linux computer (`GPIO` pins handle strictly `3.3 V`, never `5 V`) |
| `GPIO` | General-Purpose Input/Output pin for digital signals or sensor reading |
| `Voltage sag` / `brown out` | Drop in supply voltage under heavy load that forces computers to reboot |
| `Buck converter` | Efficient switching circuit stepping a higher voltage down to a lower one |
| `Lumped abstraction` | Treating wires as ideal and parts as neat separate boxes for easy circuit math |
| `KCL` / `KVL` | Kirchhoff's Current Law (flow in = flow out at a node) & Voltage Law (loop voltages sum to zero) |
| `Thevenin` (`R_th`) | Trick reducing a messy resistor network to one voltage source + one equivalent resistance (`R_th`) |
| `Voltage divider` | Two resistors (`R1, R2`) stepping a higher voltage down to a smaller signal voltage |
| `E24` | Standard list of commonly stocked resistor values |
| `R_L`, `R_eq`, `R1 ∥ R2` | Load resistance attached to output; combined equivalent resistance (`∥` = wired in parallel) |
| `I_q` | Quiescent current — tiny constant trickle flowing through a divider at rest |
| `Low-Z` / `Hi-Z` | Low impedance (stiff signal) vs High impedance (essentially disconnected / open) |
| `Pull-up resistor` | Resistor gently holding an idle input pin at a clean HIGH voltage (`3.3 V` on RPi 5) |
| `GND` | Ground — the common `0 V` return path for the whole circuit |
| `RC low-pass filter` | Resistor + Capacitor combo letting slow signals through while smoothing fast noise |
| `Op-amp buffer` | Amplifier wired to copy a voltage cleanly without sagging under a heavy load |
| `H-bridge` | 4-switch "H" circuit letting a DC motor run forward, reverse, brake, or coast |
| `SPST` | Single-Pole Single-Throw — simple on/off switch |
| `R_m`, `L_m`, `L di/dt` | Motor coil resistance (`Ω`), inductance (`mH`), and inductive voltage kick when current stops abruptly |
| `Flyback diode` | One-way diode giving inductive motor spikes a safe loop so switches survive |
| `Shoot-through` | Both top & bottom switches ON on one side at once — dead short that fries parts |
| `Back-EMF` (`V_bemf = K_e ω`) | Generator voltage made by a spinning motor pushing back against the battery |
| `τ = K_t V_bemf / R_m` | Braking torque opposing spin when motor terminals are shorted together |
| `MOSFET` / `FET` | Fast electronic transistor switch used inside real motor H-bridges |
| `Dead-time` | Tiny pause (`100–500 ns`) where both switches stay OFF during transitions to block shorts |
| `LED` | Light-Emitting Diode — needs a series resistor so too much current doesn't burn it out |

---

## 5. Next Module

← [[Real-Time Telemetry & Logging]]  |  **Next:** [[KiCad PCB Design]] — Turn browser schematics into real two-layer copper layouts for free.
