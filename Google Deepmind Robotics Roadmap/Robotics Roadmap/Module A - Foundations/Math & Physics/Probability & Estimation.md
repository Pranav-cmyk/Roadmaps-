# Probability, Bayes & State Estimation

Real sensors lie. IMUs drift, cameras lose frames, encoders quantize. **Kalman filters** and **Bayesian estimation** turn noisy sensors into rock-solid beliefs about where your robot actually is.

> Continues your Week 7 work on Feynman's Probability lecture!

### 1D Sensor Fusion

Your wheeled robot thinks it drove `x = 1.0 m` (`± 0.2 m`, variance `0.04`), while a noisy vision detector says `z = 1.3 m` (`± 0.1 m`, variance `0.01`).
The Kalman update weights whichever source is **more confident** (smaller variance):
$$x_{\text{new}} = \frac{\sigma_z^2 x + \sigma_x^2 z}{\sigma_x^2 + \sigma_z^2} = \frac{0.01(1.0) + 0.04(1.3)}{0.05} = 1.24\,\text{m}$$
It lands much closer to `1.3` because the camera is 4× tighter (`0.01` vs `0.04`)!

**Read / clone:** [Feynman Lectures on Physics — Probability](https://www.feynmanlectures.caltech.edu/) · [Kalman and Bayesian Filters in Python (Interactive Book, free!)](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) · [Web version of Kalman & Bayesian Filters](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/)

### Daily milestones

- [ ] **Day 1 (~35 min) — Bayes & Gaussians:** Watch the Bayes' theorem and Normal distribution videos from [StatQuest with Josh Starmer — Playlists](https://www.youtube.com/@statquest/playlists) (lookup via [StatQuest Video Index](https://statquest.org/video-index/)) and skim Feynman's Probability lecture intro at [Feynman Lectures on Physics — Probability](https://www.feynmanlectures.caltech.edu/).
	- **Learn specifically:** Prior × likelihood = posterior, how multiplying two Gaussians shrinks variance (more certainty!), and what variance $\sigma^2$ means physically for sensor noise.
	- **Done when:** You can re-derive the 1D fusion result `1.24 m` above on paper without peeking.
- [ ] **Day 2 (~40 min) — 1D Kalman Predict/Update Loop:** Watch [Michel van Biezen — The Kalman Filter (1 of 55)](https://www.youtube.com/watch?v=CaCcOwJPytQ) plus the next 2–3 short 1D episodes, then work Chapters 1–3 of [Kalman and Bayesian Filters in Python (Interactive Book, free!)](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) ([Web version of Kalman & Bayesian Filters](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/)).
	- **Learn specifically:** The 2-step heartbeat: **Predict** (move belief forward, variance *grows* via `Q`) → **Update** (fuse sensor `z`, variance *shrinks* via Kalman gain `K = P / (P + R)`).
	- **Done when:** **Ex 1** is complete and you understand how `K` shifts between 0 and 1.
- [ ] **Day 3 (~40 min) — Multivariate 2-State Filter & Tuning:** Read Chapter 4 of the online book and build **Ex 2** and **Ex 3** in Python.
	- **Learn specifically:** Why velocity enters the state vector `[pos, vel]`, how process noise `Q` vs measurement noise `R` trades lag against jitter, and why outlier rejection (gating) matters on real robots.
	- **Done when:** Your 2-state KF beats *both* raw position measurements and integrated odometry RMSE.

### Try it

- [ ] **Ex 1 (Noisy Tracker):** Complete Chapters 1–4 of *Kalman and Bayesian Filters in Python* (Discrete Bayes + 1D Kalman Filter notebooks).

> [!check]- Solution — Ex 1 (Core 1D Predict/Update Reference)
> Once you finish the Ch. 1–4 notebooks, confirm your 1D scalar Kalman filter matches this exact 10-line pattern:
> ```python
> # 1D Gaussian fusion check (matches the note's example!)
> x_pred, P_pred = 1.0, 0.2**2      # prior: 1.0 m ± 0.2 m (var 0.04)
> z_meas, R_meas = 1.3, 0.1**2      # camera: 1.3 m ± 0.1 m (var 0.01)
>
> K = P_pred / (P_pred + R_meas)    # Kalman gain = 0.04 / 0.05 = 0.80
> x_new = x_pred + K * (z_meas - x_pred)  # 1.0 + 0.8 * 0.3 = 1.24 m
> P_new = (1.0 - K) * P_pred        # 0.2 * 0.04 = 0.008 (std ≈ 0.089 m, tighter than both!)
> print(f"K={K:.2f}, x_new={x_new:.2f} m, std_new={P_new**0.5:.3f} m")
> ```
> **Key sanity checks from Ch. 1–4:** `P_new` is *always* strictly smaller than both `P_pred` and `R_meas`, and `K = 0.80` means trust the camera 80% because its variance is 4× smaller.

- [ ] **Ex 2 (Sensor Fusion Sim):** Generate a ground-truth sine-wave position. Add high-noise measurements + drifting velocity odometry. Fuse them with a 2-state `[pos, vel]` Kalman filter and show RMSE beats *both* individual sensors.

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
>
> rng = np.random.default_rng(7)
> dt, N = 0.1, 200
> t = np.arange(N) * dt
> x_true = np.sin(0.5 * t)
> v_true = 0.5 * np.cos(0.5 * t)
>
> z_meas = x_true + rng.normal(0, 0.3, N)            # noisy camera/GPS position
> v_odo = v_true + 0.15 + rng.normal(0, 0.05, N)     # drifting velocity odometry
>
> # Odometry-only dead reckoning
> x_odo = np.cumsum(np.r_[0.0, v_odo[:-1] * dt])
>
> # 2-state Kalman Filter: state = [pos, vel]
> x = np.array([0.0, 0.5])
> P = np.eye(2)
> F = np.array([[1.0, dt], [0.0, 1.0]])
> H = np.array([[1.0, 0.0]])
> Q = np.diag([1e-3, 1e-2])
> R = np.array([[0.3**2]])
>
> kf_pos = np.zeros(N)
> for i in range(N):
>     x = F @ x
>     P = F @ P @ F.T + Q
>     y = z_meas[i] - (H @ x)[0]
>     S = (H @ P @ H.T + R)[0, 0]
>     K = (P @ H.T)[:, 0] / S
>     x = x + K * y
>     P = (np.eye(2) - np.outer(K, H[0])) @ P
>     kf_pos[i] = x[0]
>
> rmse = lambda a, b: float(np.sqrt(np.mean((a - b) ** 2)))
> print(f"RMSE raw meas : {rmse(z_meas, x_true):.3f} m")
> print(f"RMSE odom only: {rmse(x_odo, x_true):.3f} m")
> print(f"RMSE Kalman   : {rmse(kf_pos, x_true):.3f} m  (beats both!)")
> ```
> **Expected RMSE (verified with seed 7):** raw position ≈ **`0.298 m`**, drifting odometry ≈ **`1.784 m`**, Kalman filter ≈ **`0.123 m`** — **2.4× cleaner than the camera and 14× cleaner than odometry!**

- [ ] **Ex 3 (Break It On Purpose):** Set measurement noise `R` to `0.0001` (over-trust camera) vs `100` (ignore camera). Plot how the filter reacts to a sudden outlier spike!

> [!check]- Solution — Ex 3
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> def run_1d_kf(z, R_val, Q_val=0.01):
>     x, P = 0.0, 1.0
>     est = []
>     for zi in z:
>         P = P + Q_val                 # predict (static target)
>         K = P / (P + R_val)           # Kalman gain
>         x = x + K * (zi - x)          # update
>         P = (1.0 - K) * P
>         est.append(x)
>     return np.array(est)
>
> z = np.zeros(40)
> z[15] = 5.0                           # sudden 5 m camera outlier glitch!
>
> for R_val, label in [(1e-4, "R=0.0001 (over-trust)"), (0.5, "R=0.5 (balanced)"), (100.0, "R=100 (ignore)")]:
>     est = run_1d_kf(z, R_val)
>     print(f"{label:22s}: peak response at outlier = {est[15]:.3f} m")
>     plt.plot(est, label=label)
>
> plt.plot(z, "k--", alpha=0.4, label="raw z (with spike)")
> plt.xlabel("step"); plt.ylabel("estimated x (m)")
> plt.legend(); plt.grid(True); plt.show()
> ```
> **Expected behavior:**
> - **`R = 0.0001`:** `K ≈ 0.99` → snaps straight to **`~4.95 m`** (completely fooled by the glitch!).
> - **`R = 0.5`:** smooth moderate bump, quickly recovers.
> - **`R = 100`:** `K ≈ 0.01` → ignores the outlier (`~0.05 m`), **but** lags severely when the robot truly moves fast.
> Real robots add **Mahalanobis gating** (reject `|y| / sqrt(S) > 3`) before updating!

---

← [[Linear Algebra & 3D Transforms]]  |  **Next:** [[Physics Core (Feynman Highlights)]] — Tie the math back to physical torque, inertia, momentum, and resonance.
