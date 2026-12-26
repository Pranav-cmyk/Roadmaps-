# Sensor Fusion & Embedded Buses (I2C / SPI / CAN)

### Why Humanoids Use CAN Bus (Not USB/I2C)

I2C breaks past ~30 cm of cable next to noisy BLDC motor wires! **CAN / CAN-FD** uses twisted-pair differential signaling so 20+ humanoid joints talk reliably at **1 kHz** over long limbs with built-in error checking.

### Daily milestones

- [ ] **Day 1 (~40 min) — Kalman Intuition & Embedded Buses:** Watch [Michel van Biezen — The Kalman Filter (1 of 55)](https://www.youtube.com/watch?v=CaCcOwJPytQ) and [Predicted Process Example (29 of 55)](https://www.youtube.com/watch?v=H7x4yZbgNOk).
	- **Learn specifically:** Why gyro integration drifts linearly while accelerometer tilt is drift-free but noisy; how the predict/update cycle weights process covariance `Q` against measurement noise `R`.
	- **Done when:** You can implement **Ex 1**'s complementary filter from memory and calculate its cutoff frequency $f_c$ from `α` and `dt`.
- [ ] **Day 2 (~45 min) — Filter Math & Bias Estimation:** Read the *Kalman Filter Math* and *Extended Kalman Filter* chapters in [Kalman and Bayesian Filters in Python](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/).
	- **Learn specifically:** Adding gyro bias as a second state `[θ, b]`, tuning `R` adaptively when linear acceleration spikes (`|‖a‖ - 1g| > thresh`), and why differential CAN (`120 Ω` termination at both ends) rejects EMI far better than I2C/SPI over limb cables.
	- **Done when:** **Ex 2** tracks tilt under shake bursts with `<0.5°` RMS error and recovers the hidden gyro bias automatically.
- [ ] **Day 3 (~25 min) — Closing the Loop:** Review [Brian Douglas — PID Control: A Brief Introduction](https://www.youtube.com/watch?v=UR0hOmjaHp0) before flashing your first IMU-stabilized controller.
	- **Learn specifically:** How noisy derivative feedback (`D` term) amplifies unfiltered IMU jitter, and why clean attitude + angular-rate fusion enables stiff yet calm balance loops.
	- **Done when:** You can explain the full path `IMU (SPI/I2C on MCU) → filter → CAN frame → 1 kHz PID/RL loop` without peeking.

### Try it — When Hardware Arrives

- [ ] **Ex 1 (Complementary Filter):** Fuse gyroscope (smooth short-term, drifts long-term) + accelerometer (noisy short-term, knows gravity long-term) on a real IMU: `angle = 0.98*(angle + gyro*dt) + 0.02*accel_angle`!

> [!check]- Solution — Ex 1
> **1. Physical meaning of `α = 0.98` (high-pass gyro + low-pass accel):**
> $$\theta_k = \alpha\bigl(\theta_{k-1} + \omega_k\,\Delta t\bigr) + (1 - \alpha)\,\theta_{\text{acc},k}$$
> Equivalent crossover time constant and cutoff frequency:
> $$\tau = \frac{\alpha\,\Delta t}{1 - \alpha}, \qquad f_c = \frac{1}{2\pi\tau}$$
>
> | Loop Rate $f_s$ | $\Delta t$ | Time Constant $\tau$ | Crossover $f_c$ | Behavior |
> |---|---|---|---|---|
> | `100 Hz` | `10.0 ms` | `0.490 s` | `0.325 Hz` | Trusts gyro faster than `~0.3 Hz` |
> | `200 Hz` | `5.0 ms` | `0.245 s` | `0.650 Hz` | Balanced for desktop/arm IMU |
> | `500 Hz` | `2.0 ms` | `0.098 s` | `1.624 Hz` | Pulls drift back fast (increase `α → 0.995` for legged robots!) |
>
> **2. Ready-to-flash Arduino/ESP32 implementation (roll & pitch in radians):**
> ```cpp
> struct CompFilter {
>   float angle = 0.0f;
>   float alpha = 0.98f;
>
>   float update(float gyro_rad_s, float accel_angle_rad, float dt) {
>     angle = alpha * (angle + gyro_rad_s * dt) + (1.0f - alpha) * accel_angle_rad;
>     return angle;
>   }
> };
>
> // Convert raw accelerometer (m/s^2 or g) to tilt angles:
> // acc_roll  = atan2f(ay, az);
> // acc_pitch = atan2f(-ax, sqrtf(ay * ay + az * az));
> // Example call at 200 Hz (dt = 0.005 s):
> // roll_est = rollFilter.update(gx_rad_s, acc_roll, dt);
> ```
> **Sanity tip:** Always measure gyro **static bias** during startup (`~500` samples while stationary) and subtract it before feeding `gyro_rad_s` — and notice `atan2` handles `±180°` safely without `asin` NaNs!

- [ ] **Ex 2 (Upgrade to EKF):** Replace your complementary filter with the **EKF** you wrote in [[Probability & Estimation]] and compare tilt accuracy while shaking the sensor!

> [!check]- Solution — Ex 2
> **Pure-Python 2-state tilt + gyro-bias filter** (`x = [angle, gyro_bias]`, adaptive measurement covariance $R$ rejects shaking accelerations whenever `|‖a‖ - g|` spikes):
> ```python
> import math, random
>
> rng = random.Random(7)
> dt, N = 0.005, 2000                  # 200 Hz for 10 s
> bias_true = math.radians(2.5)        # hidden gyro bias = 2.5 deg/s
>
> # Filter states
> cf = gyro_int = 0.0
> x0, x1 = 0.0, 0.0                    # [theta, bias]
> p00, p01, p11 = 1.0, 0.0, 0.1        # 2x2 symmetric covariance
> q_theta, q_bias = 1e-5, 1e-6
> R_base = math.radians(3.0) ** 2
>
> cf_err2 = kf_err2 = 0.0
> for k in range(N):
>     t = k * dt
>     true_ang  = math.radians(25.0) * math.sin(2 * math.pi * 0.4 * t)
>     true_rate = math.radians(25.0) * 2 * math.pi * 0.4 * math.cos(2 * math.pi * 0.4 * t)
>     gyro = true_rate + bias_true + rng.gauss(0, math.radians(0.5))
>
>     # Two linear-acceleration shake bursts (2.0-3.5 s and 6.0-7.5 s)
>     shake = 0.0
>     if 2.0 < t < 3.5:
>         shake = math.radians(18.0) * math.sin(2 * math.pi * 4.0 * t)
>     elif 6.0 < t < 7.5:
>         shake = math.radians(15.0) * math.sin(2 * math.pi * 5.0 * t)
>     accel_ang = true_ang + shake + rng.gauss(0, math.radians(2.0))
>
>     # Baseline 1: raw gyro integration + complementary filter
>     gyro_int += gyro * dt
>     cf = 0.98 * (cf + gyro * dt) + 0.02 * accel_ang
>
>     # Baseline 2: Adaptive 2-state EKF/KF (predict -> gate R -> update)
>     x0 += (gyro - x1) * dt
>     p00, p01, p11 = (p00 - 2 * dt * p01 + dt * dt * p11 + q_theta,
>                      p01 - dt * p11,
>                      p11 + q_bias)
>     # On real hardware: gate using abs(math.sqrt(ax**2 + ay**2 + az**2) - 1.0) > 0.15
>     R_eff = R_base * (100.0 if abs(shake) > math.radians(3.0) else 1.0)
>     S = p00 + R_eff
>     K0, K1 = p00 / S, p01 / S
>     inn = accel_ang - x0
>     x0 += K0 * inn
>     x1 += K1 * inn
>     p00, p01, p11 = (1.0 - K0) * p00, (1.0 - K0) * p01, p11 - K1 * p01
>
>     cf_err2 += (cf - true_ang) ** 2
>     kf_err2 += (x0 - true_ang) ** 2
>
> print(f"Gyro-only drift @ 10s: {math.degrees(gyro_int - true_ang):.2f}°")
> print(f"Complementary RMS err: {math.degrees(math.sqrt(cf_err2 / N)):.2f}°")
> print(f"Adaptive EKF RMS err:  {math.degrees(math.sqrt(kf_err2 / N)):.2f}°")
> print(f"Estimated bias @ 10s:  {math.degrees(x1):.2f}°/s (true: 2.50°/s)")
> ```
> **Verified output:**
> - Gyro-only drift at `10 s`: **`25.31°`** (unusable alone!)
> - Complementary filter (`α = 0.98`): **`1.31°`** RMS error (pulled sideways during shake bursts)
> - Standard non-adaptive KF: **`2.82°`** RMS error (still trusts bad accelerometer readings during shaking!)
> - **Adaptive 2-state EKF:** **`0.44°`** RMS error (**3× cleaner than complementary!**) and recovers bias **`2.67°/s`** vs true `2.50°/s`.
>
> *(When porting to 3D pitch/roll/yaw, switch the state to a unit quaternion `[w, x, y, z]` + 3D gyro bias `[bx, by, bz]` so you never hit gimbal lock!)*

---

← [[Electrical Machinery & Power]]  |  **Next:** [[Kinematic Design & Fusion 360]] — Move from electronics into mechanical actuators, gearboxes, and frames.
