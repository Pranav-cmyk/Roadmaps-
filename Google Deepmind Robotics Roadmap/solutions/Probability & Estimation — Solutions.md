# Probability & Estimation — Solutions
*Back to note: [[Probability & Estimation]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1 (Core 1D Predict/Update Reference)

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


## Solution — Ex 2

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


## Solution — Ex 3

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

