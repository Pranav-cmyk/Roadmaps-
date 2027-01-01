# Probability, Bayes & State Estimation

*1-Week Module · Module A (Math & Physics) · Goal: Fuse noisy sensors with a 2-state Kalman filter that beats raw readings and odometry*

## 1. Introduction

Real robot sensors are messy: `IMU`s drift, cameras drop frames, and encoders quantize. **Kalman filters** fuse noisy sensors weighted by inverse variance so you trust sharper readings more:

$$x_{\text{new}} = \frac{\sigma_z^2 x + \sigma_x^2 z}{\sigma_x^2 + \sigma_z^2} = \frac{0.01(1.0) + 0.04(1.3)}{0.05} = 1.24\,\text{m}$$

(Prior `1.0 ± 0.2 m`, camera `1.3 ± 0.1 m` → lands closer to camera because it's 4× tighter.)

**How this builds toward Sim → Humanoid:** Every physical robot and humanoid state estimator fuses drifting `IMU` accelerations, wheel/joint encoders, and noisy camera poses using Bayes / Kalman filtering to know *where it actually is* before picking an action.

> Continues your Week 7 work on Feynman's Probability lecture!

**Read / clone:** [Feynman Lectures on Physics — Probability](https://www.feynmanlectures.caltech.edu/) · [Kalman and Bayesian Filters in Python (Interactive Book, free!)](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) · [Web version of Kalman & Bayesian Filters](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/)

---

## 2. Quickstart — Jump Straight to What We're Building

Fuse a noisy prior (`1.0 ± 0.2 m`) with a sharper camera reading (`1.3 ± 0.1 m`) in 5 lines of Python:

```python
x_pred, P_pred = 1.0, 0.2**2
z_meas, R_meas = 1.3, 0.1**2
K = P_pred / (P_pred + R_meas)
x_new, P_new = x_pred + K * (z_meas - x_pred), (1.0 - K) * P_pred
print(f"K={K:.2f}, x_new={x_new:.2f} m, std_new={P_new**0.5:.3f} m")
```

**Expected output:** `K=0.80, x_new=1.24 m, std_new=0.089 m` (uncertainty *shrinks* below both sensors!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Bayes & Gaussians

- [ ] Watch Bayes & Normal videos via [StatQuest Playlists](https://www.youtube.com/@statquest/playlists) ([Index](https://statquest.org/video-index/)) *(<= 35 min total)*
- [ ] Skim [Feynman Probability](https://www.feynmanlectures.caltech.edu/) · *ISLP link:* Ch. 4 (Bayes classifier & Gaussian LDA) in [[Statistics & ML Math (ISLP)]]
- [ ] Re-derive `1.24 m` on paper

> **Why it matters:** Builds the core rule `prior × likelihood = posterior` and shows why multiplying two Gaussians always shrinks uncertainty (`variance`).

---

### Day 2 (~40 min) — 1D Kalman Loop

- [ ] Watch [van Biezen — Kalman Filter 1/55](https://www.youtube.com/watch?v=CaCcOwJPytQ) + the next 2–3 clips *(<= 40 min)*
- [ ] Read Ch. 1–3 of [Kalman Book Repo](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) ([Web](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/))
- [ ] Complete **Ex 1** and confirm `K ∈ [0, 1]` (`K` = Kalman gain)

> **Why it matters:** Gives you the 2-step loop running inside nearly every robot localizer: Predict (`+Q` motion noise) → Update (`K = P/(P+R)` blending gain).

**Try it:**

- [ ] **Ex 1 (Noisy Tracker):** Complete Chapters 1–4 of *Kalman and Bayesian Filters in Python* (Discrete Bayes + 1D Kalman Filter notebooks).

> [!check]- Solution — Ex 1 (Core 1D Predict/Update Reference)
> ```python
> x_pred, P_pred = 1.0, 0.2**2  # predicted state & variance (m, m^2)
> z_meas, R_meas = 1.3, 0.1**2  # camera measurement & noise variance
> K = P_pred / (P_pred + R_meas)  # Kalman gain in [0, 1]
> x_new = x_pred + K * (z_meas - x_pred)  # blend prediction & sensor
> P_new = (1.0 - K) * P_pred  # updated variance shrinks
> print(f"K={K:.2f}, x_new={x_new:.2f} m, std_new={P_new**0.5:.3f} m")
> ```
> Output: `K=0.80, x_new=1.24 m, std_new=0.089 m` (`P_new < min(P_pred, R_meas)` always).

---

### Day 3 (~40 min) — 2-State Filter & Tuning

- [ ] Read Book Ch. 4
- [ ] Code **Ex 2–3** below
- [ ] Verify the `KF` (Kalman filter) beats both raw measurement and odometry `RMSE` (error)

> **Why it matters:** Teaches the `[pos, vel]` state, the `Q` vs `R` lag/jitter trade-off, and outlier gating when a camera spikes.

**Try it:**

- [ ] **Ex 2 (Sensor Fusion Sim):** Generate a ground-truth sine-wave position. Add high-noise measurements + drifting velocity odometry (`odom`). Fuse them with a 2-state `[pos, vel]` Kalman filter and show `RMSE` (root mean square error) beats *both* individual sensors.

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> rng = np.random.default_rng(7)
> dt, N = 0.1, 200
> t = np.arange(N) * dt
> x_true, v_true = np.sin(0.5 * t), 0.5 * np.cos(0.5 * t)
> z_meas = x_true + rng.normal(0, 0.3, N)
> v_odo = v_true + 0.15 + rng.normal(0, 0.05, N)
> x_odo = np.cumsum(np.r_[0.0, v_odo[:-1] * dt])
> x, P = np.array([0.0, 0.5]), np.eye(2)  # initial [pos, vel] and covariance P
> F, H = np.array([[1.0, dt], [0.0, 1.0]]), np.array([[1.0, 0.0]])  # motion & sensor models
> Q, R = np.diag([1e-3, 1e-2]), np.array([[0.3**2]])  # process & measurement noise
> kf_pos = np.zeros(N)
> for i in range(N):
>     x, P = F @ x, F @ P @ F.T + Q  # predict step (.T = transpose, @ = matmul)
>     y, S = z_meas[i] - (H @ x)[0], (H @ P @ H.T + R)[0, 0]  # innovation & its variance
>     K = (P @ H.T)[:, 0] / S  # Kalman gain
>     x, P = x + K * y, (np.eye(2) - np.outer(K, H[0])) @ P  # update step
>     kf_pos[i] = x[0]
> rmse = lambda a, b: float(np.sqrt(np.mean((a - b) ** 2)))
> print(f"RMSE raw meas : {rmse(z_meas, x_true):.3f} m")
> print(f"RMSE odom only: {rmse(x_odo, x_true):.3f} m")
> print(f"RMSE Kalman   : {rmse(kf_pos, x_true):.3f} m")
> ```
> Seed 7 RMSE: raw `0.298 m` · odom `1.784 m` · Kalman **`0.123 m`** (2.4× better than camera, 14× better than odom).

- [ ] **Ex 3 (Break It On Purpose):** Set measurement noise `R` to `0.0001` (over-trust camera) vs `100` (ignore camera). Plot how the filter reacts to a sudden outlier spike!

> [!check]- Solution — Ex 3
> ```python
> import numpy as np, matplotlib.pyplot as plt
> def run_1d_kf(z, R_val, Q_val=0.01):
>     x, P, est = 0.0, 1.0, []
>     for zi in z:
>         P = P + Q_val
>         K = P / (P + R_val)
>         x = x + K * (zi - x)
>         P = (1.0 - K) * P
>         est.append(x)
>     return np.array(est)
> z = np.zeros(40); z[15] = 5.0  # inject a sudden 5 m outlier spike
> for R_val, label in [(1e-4, "R=0.0001 (over-trust)"), (0.5, "R=0.5 (balanced)"), (100.0, "R=100 (ignore)")]:
>     est = run_1d_kf(z, R_val)
>     print(f"{label:22s}: peak response at outlier = {est[15]:.3f} m")
>     plt.plot(est, label=label)
> plt.plot(z, "k--", alpha=0.4, label="raw z (with spike)")
> plt.xlabel("step"); plt.ylabel("estimated x (m)"); plt.legend(); plt.grid(True); plt.show()
> ```
> `R=1e-4` snaps to `~4.95 m` · `R=0.5` bumps moderately · `R=100` ignores (`~0.05 m`) but lags fast motion. Real robots add **Mahalanobis gating** (`|y|/sqrt(S) > 3`, rejecting huge surprises).

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `IMU` | Inertial Measurement Unit (measures acceleration & spin; drifts over time) |
| `x`, `z` | Estimated robot state (`x`) and raw sensor measurement (`z`) |
| `σ²`, `P`, `R`, `Q` | Variances (uncertainty²): state `P`, measurement noise `R`, motion noise `Q` |
| `K` | Kalman gain (`0` = ignore sensor, `1` = trust sensor completely) |
| `F`, `H` | Motion matrix (`F`: steps state forward) and sensor matrix (`H`: maps state to reading) |
| `.T` / `@` | Matrix transpose (swaps rows & columns) / matrix multiplication |
| `y`, `S` | Innovation (`z - Hx`, sensor surprise) and its expected variance (`S`) |
| `prior` / `likelihood` / `posterior` | Belief before reading / sensor evidence / updated belief after fusing |
| `KF` / `RMSE` | Kalman Filter / Root Mean Square Error (average error size; lower is better) |
| `odom` | Odometry (tracking motion by summing wheel/IMU speeds; drifts over time) |
| `std` | Standard deviation (`√variance`, spread in real units like meters) |
| `Mahalanobis gating` | Outlier filter that ignores wild spikes when `|y|/√S > 3` |

---

## 5. Next Module

← [[Linear Algebra & 3D Transforms]]  |  **Next:** [[Physics Core (Feynman Highlights)]] — Tie the math back to physical torque, inertia, momentum, and resonance.
