# BLDC Motors & SimpleFOC (`simplefoc/Arduino-FOC`)

> **High Priority When Funded!** Straight from your X post (#05) — **Field-Oriented Control (FOC)** on brushless motors is the exact technology powering modern humanoids (Unitree G1, Figure, Berkeley Humanoid Lite)!

### Hobby Servos vs Quasi-Direct-Drive (QDD) BLDC

- Cheap hobby servos scream with stiff high-ratio plastic gears — hit a table and the gear snaps!
- **FOC BLDC + low gear ratio (~6:1–10:1)** controls **exact torque smoothly** and stays **backdrivable** (push a humanoid's arm and it yields cleanly like a human muscle, turning impacts into safe springs!).

**Read / clone:** [SimpleFOC (`simplefoc/Arduino-FOC`)](https://github.com/simplefoc/Arduino-FOC) · [SimpleFOC Official Docs](https://docs.simplefoc.com/)

### Daily milestones

- [ ] **Day 1 (~45 min) — FOC Math & Physics:** Watch [What is FOC?](https://www.youtube.com/watch?v=Nhy6g9wGHow) and the Clarke/Park transform modules of [Field-Oriented Control Training](https://www.youtube.com/watch?v=_6-_jvZe7iA).
	- **Learn specifically:** Why 3-phase AC currents get projected onto the spinning rotor frame `(d, q)`, why keeping $I_d = 0$ maximizes efficiency, and why torque is directly proportional to $I_q$ ($\tau = K_t I_q$).
	- **Done when:** You finish **Ex 1** and can verify numerically that Clarke + Park turn a balanced 3-phase sine wave into constant `Id = 0, Iq = Ipeak`.
- [ ] **Day 2 (~45 min) — SimpleFOC Hardware Stack:** Read [SimpleFOC Official Docs](https://docs.simplefoc.com/) (*FOC Theory* + *Torque Control*) and watch [BLDC Position Control with SimpleFOC & ESP32](https://www.youtube.com/watch?v=_VDx6vjQMKs) plus [Sensorless FOC with SimpleFOC](https://www.youtube.com/watch?v=WQlTYPqzlNI).
	- **Learn specifically:** `voltage` vs `dc_current` vs `foc_current` torque modes, why inline/low-side current sensing beats voltage-only at high speeds, and why `AS5600` (12-bit) magnetic encoders align the stator field accurately.
	- **Done when:** You can pick the right SimpleFOC driver/sensor/current-sense mode for both a gimbal motor (`>5 Ω`) and a low-resistance drone motor (`<0.5 Ω`).
- [ ] **Day 3 (~45 min) — Haptics & Custom Humanoid Drives:** Watch [Arduino FOC Haptic Control](https://www.youtube.com/watch?v=xTlv1rPEqv4) and scan [FOC on STM32 From Scratch](https://www.youtube.com/watch?v=AmS22zwl2EA) alongside [simplefoc/Arduino-FOC](https://github.com/simplefoc/Arduino-FOC) examples.
	- **Learn specifically:** Turning pure torque commands into virtual springs ($\tau = -k\theta$), dampers ($\tau = -b\omega$), and soft end-stops — the exact impedance-control law used in humanoid legs.
	- **Done when:** You have the complete **Ex 2** haptic spring-damper sketch ready to flash onto an ESP32 + `AS5600` + gimbal motor.

### Try it — Study Now / Build Later

- [ ] **Ex 1 (Theory Now):** Read SimpleFOC's *FOC Theory* intro (`Clarke/Park transforms`, magnetic encoder feedback, voltage vs current torque control).

> [!check]- Solution — Ex 1
> **1. The FOC Transform Pipeline (`abc → αβ → dq`):**
> Measures three stationary phase currents $(i_a, i_b, i_c)$ summing to $0$, projects them to a 2-axis stationary frame $(\alpha, \beta)$ (**Clarke**), then rotates into the rotor's magnetic angle $\theta_e = p \cdot \theta_{\text{mech}}$ (**Park**, where $p$ = pole pairs):
> $$\begin{bmatrix} i_\alpha \\ i_\beta \end{bmatrix} = \frac{2}{3}\begin{bmatrix} 1 & -\frac{1}{2} & -\frac{1}{2} \\ 0 & \frac{\sqrt{3}}{2} & -\frac{\sqrt{3}}{2} \end{bmatrix}\begin{bmatrix} i_a \\ i_b \\ i_c \end{bmatrix}, \qquad \begin{bmatrix} i_d \\ i_q \end{bmatrix} = \begin{bmatrix} \cos\theta_e & \sin\theta_e \\ -\sin\theta_e & \cos\theta_e \end{bmatrix}\begin{bmatrix} i_\alpha \\ i_\beta \end{bmatrix}$$
> - **d-axis ($i_d$):** Points straight at the rotor magnet — pushes radially (wastes heat, zero torque). Target **`i_d = 0`**.
> - **q-axis ($i_q$):** Points $90^\circ$ ahead of the rotor magnet — pure tangential force! Torque is **$\tau = K_t \cdot i_q$**.
>
> **Numeric verification (`I_peak = 2.0 A`, `θ_e = 30°`, optimal 90° lead):**
> - Phase currents: `i_a = 2 cos(120°) = -1.000 A`, `i_b = 2 cos(0°) = +2.000 A`, `i_c = 2 cos(240°) = -1.000 A` (sum = `0`).
> - Clarke: `i_α = (2/3)(-1 - 1 + 0.5) = -1.000 A`, `i_β = (2/3)(0.866 × 3) = +1.732 A`.
> - Park at `θ_e = 30°`: `i_d = -1(0.866) + 1.732(0.5) = 0.000 A`, **`i_q = -(-1)(0.5) + 1.732(0.866) = +2.000 A`**!
> - Inverse Park converts controller voltages `(V_d, V_q)` back to `(V_α, V_β)` → **Space-Vector PWM (SVPWM)** generates the 3-phase duty cycles.
>
> **2. Magnetic Encoder Feedback (`AS5600`):**
> - `12-bit` resolution → `4096` counts/rev = **`0.0879°` (`0.001534 rad`)** per count. Place a diametrically magnetized magnet centered `0.5–3 mm` above the IC.
>
> **3. Voltage vs Current Torque Control:**
>
> | SimpleFOC Mode | Needs Shunt Resistors? | Best For | Tradeoff |
> |---|---|---|---|
> | `TorqueControlType::voltage` | No (simplest!) | High-$R$ gimbal motors (`>5 Ω`), slow haptics | Ignores back-EMF & $R$ heating drift → approximate torque |
> | `TorqueControlType::dc_current` | Yes (1 low-side shunt) | Mid-power BLDC | Regulates total current magnitude; still assumes $i_d \approx 0$ |
> | `TorqueControlType::foc_current` | Yes (2–3 inline/low-side) | **Humanoids / QDD** (`M6C12`, `5010`) | True independent PI loops on `i_d = 0` & `i_q = τ/K_t`! |

- [ ] **Ex 2 (First Funded Actuator):** Spin a single gimbal BLDC motor + magnetic encoder (`AS5600`) with SimpleFOC in **torque mode** — feel virtual springs & dampers with your bare hand!

> [!check]- Solution — Ex 2
> **Wiring:** `AS5600` (`3V3`, `GND`, `SDA=21`, `SCL=22`) → ESP32; 3-phase driver (e.g. `SimpleFOCMini` / `DRV8313`) `IN1/2/3 → GPIO 25/26/27`, `EN → GPIO 14`, `12 V` PSU with `470 µF` bulk cap across `+12 V/GND`!
>
> ```cpp
> #include <SimpleFOC.h>
>
> // Verify pole pairs: count magnets / 2 (e.g. 2804 gimbal = 7, 2208 = 7, 5010 = 7)
> BLDCMotor motor = BLDCMotor(7);
> BLDCDriver3PWM driver = BLDCDriver3PWM(25, 26, 27, 14);
> MagneticSensorI2C sensor = MagneticSensorI2C(AS5600_I2C);
>
> // Virtual spring-damper parameters (voltage-mode impedance control)
> constexpr float TARGET_RAD = 0.0f;   // equilibrium angle (0 rad)
> constexpr float K_SPRING   = 3.0f;   // V/rad stiffness (feel it gently!)
> constexpr float B_DAMP     = 0.08f;  // V/(rad/s) viscous damping
> constexpr float V_LIMIT    = 6.0f;   // safe current cap on 12 V supply
>
> void setup() {
>   Serial.begin(115200);
>   sensor.init();
>   motor.linkSensor(&sensor);
>
>   driver.voltage_power_supply = 12.0f;
>   driver.voltage_limit        = V_LIMIT;
>   driver.init();
>   motor.linkDriver(&driver);
>
>   motor.torque_controller = TorqueControlType::voltage;
>   motor.controller        = MotionControlType::torque;
>   motor.voltage_limit     = V_LIMIT;
>   motor.LPF_velocity.Tf   = 0.01f;   // smooths AS5600 quantization noise
>
>   motor.init();
>   motor.initFOC();                   // auto-detects sensor dir + zero_electric_angle
>   Serial.println("Ready! Twist the rotor to feel the virtual spring-damper.");
> }
>
> void loop() {
>   motor.loopFOC();                   // call as fast as possible (>1–5 kHz!)
>   const float err = TARGET_RAD - motor.shaft_angle;
>   const float u_v = K_SPRING * err - B_DAMP * motor.shaft_velocity;
>   motor.move(constrain(u_v, -V_LIMIT, V_LIMIT));
> }
> ```
> **Safety check before power-on:** Set `V_LIMIT` low enough that `V_LIMIT / R_phase < I_rated` (e.g. a `10 Ω` gimbal motor at `6 V` pulls at most `0.6 A`, cool and safe to hold by hand!). Never use a high-torque drone motor (`0.1 Ω`) in `voltage` mode without current sensing or a strict `0.5–1 V` cap!

---

← [[ESP32 & MicroPython]]  |  **Next:** [[Electrical Machinery & Power]] — Size batteries, regeneration protection, and gear ratios for humanoid loads.
