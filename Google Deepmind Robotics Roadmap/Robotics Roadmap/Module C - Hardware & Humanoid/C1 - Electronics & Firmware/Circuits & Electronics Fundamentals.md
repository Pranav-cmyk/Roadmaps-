# Circuits & Electronics Fundamentals

> Carried over from your existing note: *"Reference books downloaded on my phone along with David A Bell's."* Practice for ₹0 in the browser until you buy parts!

### Voltage = Pressure, Current = Flow, Resistance = Narrow Pipe

A robot actuator pulls high current when stalled. If your wire or battery is too weak ("narrow pipe"), **voltage sags** ($V = IR$), brown-outing your Raspberry Pi 5 mid-stride! Always power logic (`RPi 5`) through a regulated buck converter isolated from motor spikes.

**Read / clone:** [Falstad Circuit Simulator (Browser)](https://falstad.com/) · [Tinkercad Circuits (Free Arduino/Circuit Sim)](https://www.tinkercad.com/circuits)

### Daily milestones

- [ ] **Day 1 (~45 min) — Lumped Abstraction & KCL/KVL:** Watch [MIT 6.002 Lecture 1: Introduction & Lumped Abstraction](https://www.youtube.com/watch?v=AfQxyVuLeCs) and the first half of [Lecture 2: Basic Circuit Analysis](https://www.youtube.com/watch?v=2vHGYdepKLw) (reference the [MIT OCW 6.002](https://ocw.mit.edu/courses/6-002-circuits-and-electronics-spring-2007/) syllabus).
	- **Learn specifically:** Node method, KCL/KVL, Ohm's law ($V = IR$), voltage-divider loading, and why ground-return impedance causes motor-induced voltage sag on logic rails.
	- **Done when:** You can solve **Ex 1** in [Falstad](https://falstad.com/) and predict the loaded output voltage on paper using Thevenin resistance before running the sim.
- [ ] **Day 2 (~40 min) — Filtering & H-Bridge Switching:** Finish [Lecture 2: Basic Circuit Analysis](https://www.youtube.com/watch?v=2vHGYdepKLw) and watch [Lecture 10: Op-Amps / Filtering](https://www.youtube.com/watch?v=9RqFFlZgf60).
	- **Learn specifically:** How RC low-pass filters tame noisy sensor lines, how op-amp buffers isolate high-impedance dividers from loads, and how four switches reverse DC motor polarity safely.
	- **Done when:** Your **Ex 2** H-bridge in [Falstad](https://falstad.com/) runs forward, reverse, and brake with zero shoot-through states.
- [ ] **Day 3 (~25 min) — Hardware Bridge Prep:** Watch [Paul McWhorter — Arduino Tutorial 1 for Absolute Beginners](https://www.youtube.com/watch?v=fJWR7dBuc18) and sketch the same breadboard LED circuit inside [Tinkercad Circuits](https://www.tinkercad.com/circuits).
	- **Learn specifically:** Breadboard power-rail continuity, series current-limiting resistors for LEDs, and pin-current limits on microcontrollers (`3.3 V` RPi 5 / ESP32 vs `5 V` Uno).
	- **Done when:** You can build and explain both the unloaded divider and buffered 3.3 V interface without peeking.

### Try it — ₹0 in Browser

- [ ] **Ex 1 (Voltage Divider & Pull-up):** Build a voltage divider in Falstad stepping 5 V down to 3.3 V (safe for RPi 5 GPIO!). Test what happens when you attach a low-resistance load.

> [!check]- Solution — Ex 1
> **1. Unloaded divider design:**
> $$V_{\text{out}} = V_{\text{in}} \cdot \frac{R_2}{R_1 + R_2} \implies \frac{R_2}{R_1 + R_2} = \frac{3.3}{5.0} = 0.66 \implies \frac{R_2}{R_1} \approx 1.94$$
>
> | Option (E24 standard) | $R_1$ (top) | $R_2$ (to GND) | Unloaded $V_{\text{out}}$ | Quiescent $I_q$ | Thevenin $R_{\text{th}} = R_1 \parallel R_2$ |
> |---|---|---|---|---|---|
> | Low-impedance signal | `1.0 kΩ` | `2.0 kΩ` | `3.333 V` | `1.667 mA` | `666.7 Ω` |
> | Under 3.3 V safe margin | `1.8 kΩ` | `3.3 kΩ` | `3.235 V` | `0.980 mA` | `1,164.7 Ω` |
> | Low-power divider | `10 kΩ` | `20 kΩ` | `3.333 V` | `0.167 mA` | `6,666.7 Ω` |
>
> **Falstad build:** `Circuits → Draw → Add Voltage Source (5 V)` → `R1 = 1 kΩ` to node `Vout` → `R2 = 2 kΩ` to `GND`. Add a `10 kΩ` pull-up check later on any open-drain/button line (`RPi 5` GPIO internal pull-ups are `~50 kΩ` and strictly `3.3 V`-tolerant — never pull up to `5 V`!).
>
> **2. Effect of attaching a low-resistance load $R_L$ in parallel with $R_2$:**
> $$R_{\text{eq}} = R_2 \parallel R_L = \frac{R_2 R_L}{R_2 + R_L}, \qquad V_{\text{out,loaded}} = V_{\text{in}} \cdot \frac{R_{\text{eq}}}{R_1 + R_{\text{eq}}}$$
>
> | Divider ($R_1 / R_2$) | $R_L = 100\text{ k}\Omega$ (GPIO input) | $R_L = 1\text{ k}\Omega$ | $R_L = 100\text{ }\Omega$ (heavy load) |
> |---|---|---|---|
> | `1 kΩ / 2 kΩ` | `3.311 V` (`-0.7%`) | `2.000 V` (`-40.0%`) | `0.435 V` (`-87.0%`) |
> | `10 kΩ / 20 kΩ` | `3.125 V` (`-6.2%`) | `0.435 V` (`-87.0%`) | `0.049 V` (`-98.5%`) |
>
> **Rule of thumb:** Keep $R_L \ge 10 \cdot R_{\text{th}}$ for `<10%` sag (or $100 \cdot R_{\text{th}}$ for `<1%`). **Never power a circuit with a voltage divider** — use it only for high-impedance logic/ADC sensing, or follow it with an op-amp voltage follower / dedicated `3.3 V` buck regulator.

- [ ] **Ex 2 (H-Bridge Direction):** Build a 4-switch H-bridge in Falstad to spin a DC motor forward, reverse, and brake!

> [!check]- Solution — Ex 2
> **Topology in Falstad:** Place `Vsupply = 12 V` at top, `GND` at bottom, and four SPST switches (`S1` top-left, `S2` top-right, `S3` bottom-left, `S4` bottom-right) around a motor modeled as `R_m = 6 Ω` in series with `L_m = 5 mH` between node `A` (left) and node `B` (right). Add **4 antiparallel flyback diodes** (cathodes to `+12 V`, anodes to `GND` on each leg) to clamp inductive kickback ($V = L \cdot di/dt$) when switches open!
>
> | Mode | S1 (TL) | S2 (TR) | S3 (BL) | S4 (BR) | Motor current path | Steady-state $I$ (`12 V / 6 Ω`) |
> |---|---|---|---|---|---|---|
> | **Forward** | ON | off | off | ON | `+12 V → S1 → A → B → S4 → GND` | `+2.0 A` |
> | **Reverse** | off | ON | ON | off | `+12 V → S2 → B → A → S3 → GND` | `-2.0 A` |
> | **Brake (low-side)** | off | off | ON | ON | `A ↔ B` shorted through `S3, S4` to GND | Decays rapidly (kinetic energy → $I^2R_m$ heat) |
> | **Coast (Hi-Z)** | off | off | off | off | Open circuit (flyback diodes conduct spike) | Freewheels to 0 |
> | **SHOOT-THROUGH (FORBIDDEN!)** | ON | — | ON | — | Direct `+12 V → GND` short! | Destroys switches/PSU! |
>
> **Why low-side brake stops faster than coast:** Shorting `A` and `B` feeds the motor's back-EMF ($V_{\text{bemf}} = K_e \omega$) back across its own winding resistance ($I_{\text{brake}} = V_{\text{bemf}} / R_m$), generating opposing torque $\tau = K_t I_{\text{brake}}$ proportional to speed! In real MOSFET H-bridges, always insert **dead-time** (`~100–500 ns`) between turning off a high-side FET and turning on the low-side FET on the same leg to prevent shoot-through.

---

← [[Real-Time Telemetry & Logging]]  |  **Next:** [[KiCad PCB Design]] — Turn browser schematics into real two-layer copper layouts for free.
