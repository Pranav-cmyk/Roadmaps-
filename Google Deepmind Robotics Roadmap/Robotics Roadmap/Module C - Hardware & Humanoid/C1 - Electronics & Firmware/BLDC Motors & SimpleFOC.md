# BLDC Motors & SimpleFOC (`simplefoc/Arduino-FOC`)

*1-Week Module · Module C1 — Electronics & Firmware · Goal: Understand Clarke/Park FOC torque math and stage a working SimpleFOC virtual spring-damper actuator sketch.*

---

## 1. Introduction

This module explains how **brushless motors (BLDC)** paired with smart **Field-Oriented Control (FOC)** math give modern humanoid robots smooth, safe, backdrivable joints — and walks you from the equations to a working torque-mode actuator sketch.

> **High Priority When Funded!** **Field-Oriented Control (FOC)** (math that aims magnetic force sideways for smooth torque) on **BLDC** (brushless DC) motors powers modern humanoids (Unitree G1, Figure, Berkeley Humanoid Lite).

- Hobby servos use stiff, high-ratio plastic gears that snap on impact.
- **FOC BLDC + low ratio (~6:1–10:1)** gives smooth **torque control** and **backdrivability** (yields cleanly on impact).

**How this builds toward Sim → Humanoid:** Simulation policies command exact joint torques (`τ`). FOC BLDC actuators are the real-world hardware that faithfully turns those policy commands into smooth, impact-tolerant forces at every hip, knee, and shoulder.

---

## 2. Quickstart — Jump Straight to What We're Building

Verify the core Clarke → Park FOC math numerically in 6 lines of Python (`I_peak = 2.0 A`, `θ_e = 30°`, 90° lead):

```python
import math
th = math.radians(30.0)
ia, ib, ic = 2*math.cos(math.radians(120)), 2*math.cos(0), 2*math.cos(math.radians(240))
i_alpha = (2/3) * (ia - 0.5*ib - 0.5*ic)
i_beta  = (2/3) * (math.sqrt(3)/2 * (ib - ic))
i_d =  math.cos(th)*i_alpha + math.sin(th)*i_beta
i_q = -math.sin(th)*i_alpha + math.cos(th)*i_beta
print(f"i_d={i_d:.3f} A (heat=0) | i_q={i_q:.3f} A (pure torque)")
```

*Expected output:* `i_d=0.000 A (heat=0) | i_q=2.000 A (pure torque)`.

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [SimpleFOC (`simplefoc/Arduino-FOC`)](https://github.com/simplefoc/Arduino-FOC) · [SimpleFOC Official Docs](https://docs.simplefoc.com/)

#### Day 1 (~45 min) — FOC Math

- [ ] Watch [What is FOC?](https://www.youtube.com/watch?v=Nhy6g9wGHow) + Clarke/Park modules *(≤45 min)* of [FOC Training](https://www.youtube.com/watch?v=_6-_jvZe7iA).
- [ ] *Focus:* projecting 3-phase currents onto rotor frame `(d, q)` (rotating coordinates attached to the magnet), keeping $I_d = 0$, $\tau = K_t I_q$.
- [ ] *Done:* **Ex 1** verified numerically (`Id = 0, Iq = Ipeak`).

> **Why it matters:** Separating magnet-push current (`i_d`) from spinning force (`i_q`) lets a robot command exact joint torque instead of blindly guessing speed.

**Try it:**

- [ ] **Ex 1 (Theory Now):** Read SimpleFOC's *FOC Theory* intro (`Clarke/Park transforms`, magnetic encoder feedback, voltage vs current torque control — comparing open-loop voltage estimates against shunt-measured amps).

> [!check]- Solution — Ex 1
> **1. FOC pipeline (`abc → αβ → dq`, $\theta_e = p \cdot \theta_{\text{mech}}$, $p$ = pole pairs):**
> $$\begin{bmatrix} i_\alpha \\ i_\beta \end{bmatrix} = \frac{2}{3}\begin{bmatrix} 1 & -\frac{1}{2} & -\frac{1}{2} \\ 0 & \frac{\sqrt{3}}{2} & -\frac{\sqrt{3}}{2} \end{bmatrix}\begin{bmatrix} i_a \\ i_b \\ i_c \end{bmatrix}, \qquad \begin{bmatrix} i_d \\ i_q \end{bmatrix} = \begin{bmatrix} \cos\theta_e & \sin\theta_e \\ -\sin\theta_e & \cos\theta_e \end{bmatrix}\begin{bmatrix} i_\alpha \\ i_\beta \end{bmatrix}$$
> - **d-axis ($i_d$):** Radial flux (heat, zero torque) → target **`i_d = 0`**.
> - **q-axis ($i_q$):** 90° ahead (tangential force) → **$\tau = K_t \cdot i_q$**.
> - **Numeric check (`I_peak = 2.0 A`, `θ_e = 30°`, 90° lead):** `i_a = 2 cos(120°) = -1.000 A`, `i_b = 2 cos(0°) = +2.000 A`, `i_c = 2 cos(240°) = -1.000 A` (sum `0`) → Clarke: `i_α = -1.000 A`, `i_β = +1.732 A` → Park: `i_d = 0.000 A`, **`i_q = +2.000 A`**. Inverse Park maps `(V_d, V_q) → (V_α, V_β) →` **SVPWM** 3-phase duty cycles.
> **2. Magnetic encoder (`AS5600`):** `12-bit` = `4096` counts/rev = **`0.0879°` (`0.001534 rad`)**; diametric magnet centered `0.5–3 mm` above IC.
> **3. Torque modes:**
>
> | SimpleFOC Mode | Shunts? | Best For | Tradeoff |
> |---|---|---|---|
> | `TorqueControlType::voltage` | No | High-$R$ gimbal (`>5 Ω`), slow haptics | Ignores back-EMF & $R$ drift |
> | `TorqueControlType::dc_current` | 1 low-side | Mid-power BLDC | Assumes $i_d \approx 0$ |
> | `TorqueControlType::foc_current` | 2–3 inline/low-side | **Humanoids / QDD** (`M6C12`, `5010`) | Independent PI on `i_d = 0` & `i_q = τ/K_t` |

#### Day 2 (~45 min) — SimpleFOC Hardware

- [ ] Read [SimpleFOC Docs](https://docs.simplefoc.com/) (*FOC Theory*, *Torque Control*).
- [ ] Watch [SimpleFOC & ESP32](https://www.youtube.com/watch?v=_VDx6vjQMKs) and [Sensorless FOC](https://www.youtube.com/watch?v=WQlTYPqzlNI).
- [ ] *Focus:* `voltage`/`dc_current`/`foc_current` modes, current sensing vs voltage-only, `AS5600` (12-bit magnetic angle sensor) alignment.
- [ ] *Done:* pick driver/sensor/current-sense mode for gimbal (`>5 Ω`) vs drone (`<0.5 Ω`) motors.

> **Why it matters:** Choosing the wrong torque mode on a low-resistance (`<0.5 Ω`) drone motor can burn out your driver or windings in seconds.

#### Day 3 (~45 min) — Haptics & Drives

- [ ] Watch [Arduino FOC Haptics](https://www.youtube.com/watch?v=xTlv1rPEqv4).
- [ ] Skim [FOC on STM32](https://www.youtube.com/watch?v=AmS22zwl2EA) + [simplefoc/Arduino-FOC](https://github.com/simplefoc/Arduino-FOC) examples.
- [ ] *Focus:* virtual springs ($\tau = -k\theta$), dampers ($\tau = -b\omega$), soft end-stops.
- [ ] *Done:* **Ex 2** sketch ready to flash on ESP32 + `AS5600` + gimbal motor.

> **Why it matters:** Turning a motor into a tunable virtual spring and damper is the exact same core idea used in compliant humanoid legs and grippers.

**Try it:**

- [ ] **Ex 2 (First Funded Actuator):** Spin a single gimbal BLDC motor + magnetic encoder (`AS5600`) with SimpleFOC in **torque mode** — feel virtual springs & dampers with your bare hand!

> [!check]- Solution — Ex 2
> **Wiring:** `AS5600` (`3V3`, `GND`, `SDA=21`, `SCL=22`) → ESP32; driver (`SimpleFOCMini`/`DRV8313`) `IN1/2/3 → GPIO 25/26/27`, `EN → GPIO 14`, `12 V` PSU with `470 µF` bulk cap across `+12 V/GND`.
> ```cpp
> #include <SimpleFOC.h>
> BLDCMotor motor = BLDCMotor(7); // pole pairs = magnets / 2 (2804/2208/5010 = 7)
> BLDCDriver3PWM driver = BLDCDriver3PWM(25, 26, 27, 14);
> MagneticSensorI2C sensor = MagneticSensorI2C(AS5600_I2C);
> constexpr float TARGET_RAD = 0.0f, K_SPRING = 3.0f, B_DAMP = 0.08f, V_LIMIT = 6.0f;
> void setup() {
>   Serial.begin(115200);
>   sensor.init();
>   motor.linkSensor(&sensor);
>   driver.voltage_power_supply = 12.0f;
>   driver.voltage_limit = V_LIMIT;
>   driver.init();
>   motor.linkDriver(&driver);
>   motor.torque_controller = TorqueControlType::voltage;
>   motor.controller = MotionControlType::torque;
>   motor.voltage_limit = V_LIMIT;
>   motor.LPF_velocity.Tf = 0.01f;
>   motor.init();
>   motor.initFOC();
>   Serial.println("Ready!");
> }
> void loop() {
>   motor.loopFOC(); // run >1-5 kHz
>   float u_v = K_SPRING * (TARGET_RAD - motor.shaft_angle) - B_DAMP * motor.shaft_velocity;
>   motor.move(constrain(u_v, -V_LIMIT, V_LIMIT));
> }
> ```
> **Safety:** Ensure `V_LIMIT / R_phase < I_rated` (e.g. `10 Ω` gimbal at `6 V` ≤ `0.6 A`). Never run a `0.1 Ω` drone motor in `voltage` mode without current sensing or a `0.5–1 V` cap.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `BLDC` | Brushless DC motor — switches coils electronically instead of using wearing brushes |
| `FOC` | Field-Oriented Control — math that keeps magnetic force at 90° to the rotor for smooth torque |
| `QDD` | Quasi-Direct-Drive — low gear ratio (`~6:1–10:1`) so joints feel light and give on impact |
| `Backdrivability` | Ability to push a joint by hand and spin the motor backward without snapping gears |
| `PWM` / `3PWM` | Pulse-Width Modulation — fast on/off switching acting like smooth voltage (`3PWM` = 3 motor wires) |
| `SVPWM` | Space Vector PWM — smart 3-phase switching pattern extracting maximum voltage from the battery |
| `abc → αβ → dq` | Frame steps converting 3 wire currents (`a, b, c`) to fixed 2D (`α, β`), then spinning rotor frame (`d, q`) |
| `Clarke` / `Park` | Transforms mapping 3 phases to 2 fixed axes (Clarke), then rotating them with the magnet (Park) |
| `i_a, i_b, i_c`, `I_peak` | Phase currents in motor wires A, B, C (and peak sine-wave amplitude), measured in amps (`A`) |
| `i_d` / `I_d` | Direct-axis current — pushes straight at the magnet (makes heat, zero torque → target `0`) |
| `i_q` / `I_q` | Quadrature-axis current — pushes 90° sideways (makes all the twisting force / torque) |
| `V_d, V_q` / `V_α, V_β` | Commanded voltages in the spinning `(d, q)` and fixed `(α, β)` frames |
| `θ_e`, `θ_mech` | Electrical angle vs real mechanical shaft angle (`θ_e = p · θ_mech`) |
| `p` | Pole pairs — magnet pairs on the rotor (`magnets / 2`) |
| `τ`, `K_t` | Torque (twisting force, `Nm`) and motor torque constant linking current to torque (`τ = K_t · i_q`) |
| `k`, `b`, `ω` | Virtual spring stiffness (`k`), damping drag (`b`), and rotational speed (`ω`, in `rad/s`) |
| `AS5600` | Low-cost 12-bit magnetic angle sensor (`4,096` steps per revolution = `0.088°`) |
| `I2C` (`SDA`/`SCL`) | 2-wire digital sensor link (`SDA` = data line, `SCL` = clock line) |
| `ESP32` / `STM32` | Microcontroller chips running tight real-time motor control loops |
| `GPIO` | General-Purpose Input/Output pin on a microcontroller |
| `PSU` / `470 µF` cap | Power Supply Unit; large bulk capacitor soaking up sudden voltage dips |
| `R` / `R_phase` (`Ω`) | Resistance per motor coil in ohms (`>5 Ω` gimbal vs `<0.5 Ω` drone) |
| `I_rated` | Highest safe continuous current before the motor overheats |
| `Back-EMF` | Generator voltage created by a spinning motor pushing back against the supply |
| `Shunts` | Tiny precision resistors in motor paths so the board can measure live amps |
| `PI` | Proportional-Integral feedback controller holding measured current on target |
| `LPF` (`Tf`) | Low-Pass Filter smoothing noisy speed readings (`Tf` = smoothing time constant) |
| `Hz` / `kHz` | Loops per second (`1 kHz` = `1,000` times per second) |
| `rad` | Radians (angle unit; `2π rad = 360°`) |
| `DRV8313` / `SimpleFOCMini` | 3-phase power-stage driver chips/boards feeding the motor coils |
| `M6C12` / `5010` | Common brushless motor sizes used in open-source humanoids |

---

## 5. Next Module

← [[ESP32 & MicroPython]]  |  **Next:** [[Electrical Machinery & Power]] — Size batteries, regeneration protection, and gear ratios for humanoid loads.
