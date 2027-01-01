# Electrical Machinery & Power Systems (Humanoid Spec)

*1-Week Module · Module C1 — Electronics & Firmware · Goal: Size a 6S LiPo battery pack, regen spike protection, and QDD gear ratio for a 15 kg dynamic humanoid on paper.*

---

## 1. Introduction

This module teaches how to size batteries, gear ratios, and voltage-spike protection for a dynamic humanoid robot — so landing impacts never blow your motor drivers.

On landing, falling legs back-drive motors into **generators** pumping current into the battery (regen braking). Without a BMS (battery safety board), capacitor, or brake resistor, the voltage spike blows motor drivers.

**How this builds toward Sim → Humanoid:** Simulation assumes infinite battery amps and indestructible electronics. Sizing `Wh`, `C-rate`, bulk capacitors, brake choppers, and `9:1` QDD gear ratios upfront guarantees your physical humanoid actually matches the walking power budget you tested in MuJoCo.

---

## 2. Quickstart — Jump Straight to What We're Building

Size a 15 kg humanoid's `6S` LiPo pack in 4 lines of Python (`200 W` avg for `45 min` + `25%` margin):

```python
E_wh = 200.0 * (45.0 / 60.0) * 1.25
C_ah = E_wh / 22.2
I_avg = 200.0 / 22.2
print(f"Energy={E_wh:.1f} Wh | 6S pack={C_ah:.2f} Ah ({C_ah*1000:.0f} mAh) | I_avg={I_avg:.2f} A")
```

*Expected output:* `Energy=187.5 Wh | 6S pack=8.45 Ah (8446 mAh) | I_avg=9.01 A` → pick a `6S 9,000–10,000 mAh` pack (`25C+`).

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** *Electrical Machinery Fundamentals* (Stephen J. Chapman) · *Feynman Lectures Vol. 2* (EM, Inductance, Back-EMF)

#### Day 1 (~35 min) — BLDC & Back-EMF

- [ ] Watch [BLDC How It Works](https://www.youtube.com/watch?v=bCEiOnuODac) + skim back-EMF/$K_t$ (generator voltage / torque constant) in *Electrical Machinery Fundamentals* (Chapman).
- [ ] *Focus:* $K_t = K_e$ in SI, $V_{\text{bus}}/K_e$ no-load speed, impact regen.
- [ ] *Done:* sketch torque-speed curve & solve **Ex 2** with gearbox efficiency ($\eta$).

> **Why it matters:** A motor's voltage constant sets both its top walking speed and how much voltage spike hits your electronics when a leg lands hard.

**Try it:**

- [ ] **Ex 2 (Gear Ratio Math):** Given a BLDC motor with peak torque `2 Nm` and max speed `3000 RPM`, choose a reduction ratio ($N$) to hit `16 Nm` at the knee — what is the new max knee speed in rad/s (radians per second)?

> **Solution (Solution — Ex 2):** [[Electrical Machinery & Power — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~40 min) — Power Rails & Regen

- [ ] Watch [MIT 6.002 Lec 13 (Energy & Power)](https://www.youtube.com/watch?v=TXJIhDHtHSI) + [What is FOC?](https://www.youtube.com/watch?v=Nhy6g9wGHow).
- [ ] *Focus:* $\frac{1}{2}CV^2$, $\frac{1}{2}LI^2$, BMS-disconnect spikes, TVS/brake choppers (voltage-dump protectors).
- [ ] *Done:* **Ex 1** Wh/Ah/C-rate/regen spec sheet for 15 kg humanoid.

> **Why it matters:** Sizing batteries and spike clamps on paper costs ₹0 — discovering an undersized pack or unprotected regen bus in hardware burns expensive drivers.

**Try it:**

- [ ] **Ex 1 (Power Budget):** Estimate total battery Wh (watt-hours of energy) needed for a 15 kg humanoid averaging 200 W (walking) for 45 minutes, with a 25% safety margin.

> **Solution (Solution — Ex 1):** [[Electrical Machinery & Power — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `BLDC` | Brushless DC motor — efficient, high power-to-weight electronically switched motor |
| `FOC` | Field-Oriented Control — smooth, accurate torque control math for BLDC motors |
| `Back-EMF` / `K_e` | Generator voltage created by a spinning motor; `K_e` = voltage constant (`V / (rad/s)`) |
| `K_t` | Torque constant (`Nm / A`); numerically equals `K_e` in SI metric units |
| `SI` | Standard metric unit system (meters, kilograms, seconds, volts, amps) |
| `V_bus` | Main battery/supply voltage feeding all motor drivers |
| `Regen` | Regenerative braking — falling legs turn motors into generators pumping energy back in |
| `BMS` | Battery Management System — protects cells; sudden disconnect causes voltage spikes |
| `TVS` / `Brake chopper` | Fast spike-clamping diode / resistor circuit that burns off excess regen voltage as heat |
| `½CV²`, `½LI²` | Stored energy in a capacitor (`C`, farads) and inductor (`L`, henries) |
| `Wh`, `Ah`, `mAh` | Watt-hours (total energy = `W × hours`); Amp-hours / milliamp-hours (charge capacity) |
| `C-rate` | Discharge rate relative to capacity (`1C` empties in 1 hr; `25C` allows 25× capacity in amps) |
| `LiPo` (`6S`) | Lithium-Polymer battery; `6S` = 6 cells in series (`22.2 V` nominal, `25.2 V` full) |
| `I_avg` | Average continuous current draw, in amps (`A`) |
| `Low-ESR` cap | Capacitor with very low internal resistance to swallow sharp voltage spikes |
| `XT90-S` | High-current battery plug with a built-in resistor to stop sparks on plug-in |
| `τ_m`, `τ_k` (`Nm`) | Torque at the motor shaft vs knee joint (in newton-meters) |
| `ω_m`, `ω_k`, `RPM` | Rotational speed in `rad/s` (radians per second) or revolutions per minute |
| `N` | Gear reduction ratio (e.g. `9:1` = 9× more torque, 1/9th the speed) |
| `η` | Gearbox efficiency (`0.90` = 90% of power survives friction) |
| `Reflected inertia` (`N²`) | How heavy the spinning motor *feels* at the output (grows with ratio squared) |
| `QDD` | Quasi-Direct-Drive — low ratio (`~8:1–10:1`) keeping joints backdrivable on impact |
| `Harmonic drive` | High-ratio (`~100:1`) zero-play gearbox — very strong, hard to backdrive |

---

## 5. Next Module

← [[BLDC Motors & SimpleFOC]]  |  **Next:** [[Sensor Fusion & Embedded Control]] — Wire IMUs and actuators together cleanly over differential CAN bus.
