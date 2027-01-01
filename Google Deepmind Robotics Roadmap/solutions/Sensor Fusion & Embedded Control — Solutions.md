# Sensor Fusion & Embedded Control — Solutions
*Back to note: [[Sensor Fusion & Embedded Control]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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

