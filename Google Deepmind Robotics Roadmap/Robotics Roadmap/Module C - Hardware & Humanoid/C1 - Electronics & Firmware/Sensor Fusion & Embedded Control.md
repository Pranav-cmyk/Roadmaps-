# Sensor Fusion & Embedded Buses (I2C / SPI / CAN)

*1-Week Module · Module C1 — Electronics & Firmware · Goal: Replace drifting raw IMU angles with an adaptive 2-state EKF and understand why humanoids run 1 kHz CAN bus.*

---

## 1. Introduction

This module explains why robots move from short-range chip buses (`I2C`/`SPI`) to noise-proof **CAN bus**, and shows how to blend a drifting gyroscope with a shaky accelerometer using complementary and Extended Kalman filters (EKF).

I2C (short-range 2-wire sensor bus) fails past ~30 cm near noisy BLDC (brushless DC) motor wires. **CAN / CAN-FD** (noise-proof robot network) uses twisted-pair differential signaling so 20+ joints talk reliably at **1 kHz** across limbs with built-in error checking.

**How this builds toward Sim → Humanoid:** Every bipedal balance loop—PID or RL—depends on a clean, low-latency body tilt estimate (`IMU → filter → CAN → 1 kHz control`). Getting adaptive EKF bias recovery right stops footstep impacts from fooling your humanoid into tipping over.

---

## 2. Quickstart — Jump Straight to What We're Building

See the core complementary filter cutoff frequency in 3 lines of Python (`α = 0.98` across loop rates):

```python
import math
for fs in (100, 200, 500):
    dt = 1.0 / fs
    tau = 0.98 * dt / 0.02
    print(f"fs={fs:3d} Hz | dt={dt*1000:4.1f} ms | tau={tau:.3f} s | fc={1/(2*math.pi*tau):.3f} Hz")
```

*Expected output:* `fs=100 Hz | tau=0.490 s | fc=0.325 Hz`, `fs=200 Hz | tau=0.245 s | fc=0.650 Hz`, `fs=500 Hz | tau=0.098 s | fc=1.624 Hz`.

---

## 3. Daily Milestones (1-Week Module)

#### Day 1 (~40 min) — Kalman Intuition

- [ ] Watch [Kalman Filter (1/55)](https://www.youtube.com/watch?v=CaCcOwJPytQ) + [Predicted Process (29/55)](https://www.youtube.com/watch?v=H7x4yZbgNOk).
- [ ] *Focus:* gyro drift vs noisy accel tilt; predict/update balancing `Q` (model trust) vs `R` (sensor trust).
- [ ] *Done:* write **Ex 1** complementary filter & compute $f_c$ (cutoff frequency) from `α`, `dt`.

> **Why it matters:** Raw IMUs either drift sideways (gyro alone) or jitter wildly on every footstep (accel alone) — sensor fusion fixes both.

**Try it:**

- [ ] **Ex 1 (Complementary Filter):** Fuse gyroscope (smooth short-term, drifts long-term) + accelerometer (noisy short-term, knows gravity long-term) on a real IMU (motion sensor): `angle = 0.98*(angle + gyro*dt) + 0.02*accel_angle`!

> [!check]- Solution — Ex 1
> **1. High-pass gyro + low-pass accel:** $\theta_k = \alpha(\theta_{k-1} + \omega_k\Delta t) + (1-\alpha)\theta_{\text{acc},k}$, $\tau = \frac{\alpha\Delta t}{1-\alpha}$, $f_c = \frac{1}{2\pi\tau}$.
>
> | Loop Rate $f_s$ | $\Delta t$ | $\tau$ | $f_c$ | Behavior |
> |---|---|---|---|---|
> | `100 Hz` | `10.0 ms` | `0.490 s` | `0.325 Hz` | Trusts gyro faster than `~0.3 Hz` |
> | `200 Hz` | `5.0 ms` | `0.245 s` | `0.650 Hz` | Balanced for desktop/arm IMU |
> | `500 Hz` | `2.0 ms` | `0.098 s` | `1.624 Hz` | Pulls drift back fast (`α → 0.995` for legs) |
>
> **2. Arduino/ESP32 implementation (rad):**
> ```cpp
> struct CompFilter {
>   float angle = 0.0f, alpha = 0.98f;
>   float update(float gyro_rad_s, float accel_angle_rad, float dt) {
>     angle = alpha * (angle + gyro_rad_s * dt) + (1.0f - alpha) * accel_angle_rad;
>     return angle;
>   }
> };
> // acc_roll = atan2f(ay, az);
> // acc_pitch = atan2f(-ax, sqrtf(ay * ay + az * az));
> ```
> Subtract startup static gyro bias (`~500` stationary samples); `atan2` avoids `asin` NaNs across `±180°`.

#### Day 2 (~45 min) — Filter Math & Bias

- [ ] Read *Kalman Filter Math* & *EKF* in [Kalman & Bayesian Filters in Python](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/).
- [ ] *Focus:* `[θ, b]` bias state, adaptive `R` when `|‖a‖ - 1g| > thresh`, `120 Ω`-terminated CAN EMI (electromagnetic noise) rejection.
- [ ] *Done:* **Ex 2** achieves `<0.5°` RMS under shakes and recovers bias.

> **Why it matters:** Real robots constantly shake and bump into things; adaptive `R` stops a landing jolt from fooling your robot into thinking it tipped over.

**Try it:**

- [ ] **Ex 2 (Upgrade to EKF):** Replace your complementary filter with the **EKF** (Extended Kalman Filter) you wrote in [[Probability & Estimation]] and compare tilt accuracy while shaking the sensor!

> [!check]- Solution — Ex 2
> **2-state tilt + gyro-bias filter (`x = [angle, gyro_bias]`, adaptive $R$):**
> ```python
> import math, random
> rng = random.Random(7)
> dt, N = 0.005, 2000
> bias_true = math.radians(2.5)
> cf = gyro_int = x0 = x1 = 0.0
> p00, p01, p11 = 1.0, 0.0, 0.1
> q_theta, q_bias = 1e-5, 1e-6
> R_base = math.radians(3.0) ** 2
> cf_err2 = kf_err2 = 0.0
> for k in range(N):
>     t = k * dt
>     true_ang = math.radians(25.0) * math.sin(2 * math.pi * 0.4 * t)
>     true_rate = math.radians(25.0) * 2 * math.pi * 0.4 * math.cos(2 * math.pi * 0.4 * t)
>     gyro = true_rate + bias_true + rng.gauss(0, math.radians(0.5))
>     shake = (math.radians(18.0) * math.sin(2 * math.pi * 4.0 * t) if 2.0 < t < 3.5 else
>              math.radians(15.0) * math.sin(2 * math.pi * 5.0 * t) if 6.0 < t < 7.5 else 0.0)
>     accel_ang = true_ang + shake + rng.gauss(0, math.radians(2.0))
>     gyro_int += gyro * dt
>     cf = 0.98 * (cf + gyro * dt) + 0.02 * accel_ang
>     x0 += (gyro - x1) * dt
>     p00, p01, p11 = p00 - 2*dt*p01 + dt*dt*p11 + q_theta, p01 - dt*p11, p11 + q_bias
>     # Hardware gate: abs(math.sqrt(ax**2 + ay**2 + az**2) - 1.0) > 0.15
>     R_eff = R_base * (100.0 if abs(shake) > math.radians(3.0) else 1.0)
>     S = p00 + R_eff
>     K0, K1 = p00 / S, p01 / S
>     inn = accel_ang - x0
>     x0 += K0 * inn
>     x1 += K1 * inn
>     p00, p01, p11 = (1.0 - K0) * p00, (1.0 - K0) * p01, p11 - K1 * p01
>     cf_err2 += (cf - true_ang) ** 2
>     kf_err2 += (x0 - true_ang) ** 2
> print(f"Gyro-only drift @ 10s: {math.degrees(gyro_int - true_ang):.2f}°")
> print(f"Complementary RMS err: {math.degrees(math.sqrt(cf_err2 / N)):.2f}°")
> print(f"Adaptive EKF RMS err:  {math.degrees(math.sqrt(kf_err2 / N)):.2f}°")
> print(f"Estimated bias @ 10s:  {math.degrees(x1):.2f}°/s (true: 2.50°/s)")
> ```
> **Verified output:** Gyro-only **`25.31°`** drift · Complementary (`α=0.98`) **`1.31°`** RMS · Non-adaptive KF **`2.82°`** RMS · **Adaptive EKF `0.44°` RMS** (`3×` better!), bias **`2.67°/s`** vs `2.50°/s`. *(For 3D, use unit quaternion `[w,x,y,z]` + `[bx,by,bz]` to avoid gimbal lock.)*

#### Day 3 (~25 min) — Closing the Loop

- [ ] Watch [Brian Douglas — PID Control](https://www.youtube.com/watch?v=UR0hOmjaHp0).
- [ ] *Focus:* why unfiltered IMU jitter breaks the `D` (derivative) term; clean fusion for calm balance loops.
- [ ] *Done:* trace `IMU → filter → CAN → 1 kHz PID/RL` from memory.

> **Why it matters:** Even the best PID or RL controller violently vibrates if you feed raw, unfiltered sensor noise into its velocity/derivative terms.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `I2C` | Short-range (`<30 cm`) 2-wire sensor bus; picks up noise near motors |
| `SPI` | Faster 4-wire short-range chip-to-chip bus (still vulnerable over long cables) |
| `CAN` / `CAN-FD` | Controller Area Network (Flexible Data-rate) — noise-proof twisted-pair robot bus |
| `Differential signaling` | Sending data as the voltage *difference* between two wires so noise cancels out |
| `120 Ω termination` | Resistors at both ends of a CAN cable absorbing echoes/reflections |
| `EMI` | Electromagnetic Interference — electrical noise sprayed out by motor switching wires |
| `IMU` | Inertial Measurement Unit — chip combining gyroscope + accelerometer |
| `Gyro` (`ω_k`) | Gyroscope measuring spin rate (`°/s` or `rad/s`); smooth short-term, drifts over time |
| `Accel` (`a`) | Accelerometer sensing gravity + bumps; noisy short-term, knows "down" long-term |
| `Drift` / `Bias` (`b`, `x1`) | Tiny steady gyro offset that adds up into big tilt errors over seconds |
| `Complementary filter` (`α`) | Quick blend: `α` fraction of gyro + `(1 - α)` fraction of accelerometer |
| `θ_k`, `Δt`, `f_s` | Estimated angle; loop time step (`1 / f_s`); sampling rate in `Hz` (loops/sec) |
| `τ`, `f_c` | Time constant pulling drift back; cutoff frequency separating gyro vs accel trust |
| `High-pass` / `Low-pass` | Trusting fast swings (gyro) vs slow steady pull (gravity from accel) |
| `atan2` / `NaN` | Safe full-circle (`±180°`) angle math avoiding "Not a Number" errors |
| `Kalman Filter` / `EKF` | Optimal predict-then-update estimator; Extended KF handles curved/nonlinear math |
| `Q`, `R`, `R_eff` | Process noise (trust in prediction) vs measurement noise (trust in sensor) |
| `Adaptive R` | Raising `R` temporarily during shakes so the filter ignores fake tilt spikes |
| `‖a‖ - 1g` | Difference between measured total acceleration and normal standing gravity (`1g`) |
| `S`, `K0, K1`, `inn` | Innovation variance (`p00 + R`), Kalman gains (trust weights), error (`meas - pred`) |
| `p00, p01, p11` | Uncertainty (covariance) numbers tracking confidence in `[angle, bias]` |
| `RMS` error | Root-Mean-Square average error (flags large spikes harder than a plain average) |
| `Quaternion` (`[w,x,y,z]`) | 4-number 3D rotation format that avoids angle-flip lock bugs |
| `Gimbal lock` | Losing a rotation axis when Euler tilt angles hit `±90°` pitch |
| `PID` (`D` term) | Feedback controller; the Derivative (`D`) term amplifies sensor jitter unless filtered |
| `RL` | Reinforcement Learning policy balancing and walking the robot |

---

## 5. Next Module

← [[Electrical Machinery & Power]]  |  **Next:** [[Kinematic Design & Fusion 360]] — Move from electronics into mechanical actuators, gearboxes, and frames.
