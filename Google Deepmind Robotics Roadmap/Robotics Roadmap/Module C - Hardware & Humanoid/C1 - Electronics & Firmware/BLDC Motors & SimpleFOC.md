# BLDC Motors & SimpleFOC (`simplefoc/Arduino-FOC`)

> **High Priority When Funded!** **Field-Oriented Control (FOC)** on brushless motors powers modern humanoids (Unitree G1, Figure, Berkeley Humanoid Lite).

### Hobby Servos vs Quasi-Direct-Drive (QDD) BLDC

- Hobby servos use stiff, high-ratio plastic gears that snap on impact.
- **FOC BLDC + low ratio (~6:1–10:1)** gives smooth **torque control** and **backdrivability** (yields cleanly on impact).

**Read / clone:** [SimpleFOC (`simplefoc/Arduino-FOC`)](https://github.com/simplefoc/Arduino-FOC) · [SimpleFOC Official Docs](https://docs.simplefoc.com/)

### Daily milestones

- [ ] **Day 1 (~45 min) — FOC Math:** [What is FOC?](https://www.youtube.com/watch?v=Nhy6g9wGHow) + Clarke/Park modules of [FOC Training](https://www.youtube.com/watch?v=_6-_jvZe7iA). *Focus:* projecting 3-phase currents onto rotor frame `(d, q)`, keeping $I_d = 0$, $\tau = K_t I_q$. *Done:* **Ex 1** verified numerically (`Id = 0, Iq = Ipeak`).
- [ ] **Day 2 (~45 min) — SimpleFOC Hardware:** [SimpleFOC Docs](https://docs.simplefoc.com/) (*FOC Theory*, *Torque Control*), [SimpleFOC & ESP32](https://www.youtube.com/watch?v=_VDx6vjQMKs), [Sensorless FOC](https://www.youtube.com/watch?v=WQlTYPqzlNI). *Focus:* `voltage`/`dc_current`/`foc_current` modes, current sensing vs voltage-only, `AS5600` (12-bit) alignment. *Done:* pick driver/sensor/current-sense mode for gimbal (`>5 Ω`) vs drone (`<0.5 Ω`) motors.
- [ ] **Day 3 (~45 min) — Haptics & Drives:** [Arduino FOC Haptics](https://www.youtube.com/watch?v=xTlv1rPEqv4), skim [FOC on STM32](https://www.youtube.com/watch?v=AmS22zwl2EA) + [simplefoc/Arduino-FOC](https://github.com/simplefoc/Arduino-FOC) examples. *Focus:* virtual springs ($\tau = -k\theta$), dampers ($\tau = -b\omega$), soft end-stops. *Done:* **Ex 2** sketch ready to flash on ESP32 + `AS5600` + gimbal motor.

### Try it — Study Now / Build Later

- [ ] **Ex 1 (Theory Now):** Read SimpleFOC's *FOC Theory* intro (`Clarke/Park transforms`, magnetic encoder feedback, voltage vs current torque control).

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

← [[ESP32 & MicroPython]]  |  **Next:** [[Electrical Machinery & Power]] — Size batteries, regeneration protection, and gear ratios for humanoid loads.
