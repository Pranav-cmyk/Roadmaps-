# Circuits & Electronics Fundamentals — Solutions
*Back to note: [[Circuits & Electronics Fundamentals]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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

