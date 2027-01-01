# Statistics & ML Math (ISLP) — Solutions
*Back to note: [[Statistics & ML Math (ISLP)]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

> [!check]- Solution — Ex 1
> ```python
> import random
> rng, p_true, trials = random.Random(42), 0.6, 1000
> for N in [10, 20, 100, 500]:  # rollout count per policy
>     fooled = sum(abs(sum(rng.random() < p_true for _ in range(N)) / N - sum(rng.random() < p_true for _ in range(N)) / N) >= 0.10 for _ in range(trials))
>     print(f"N={N:3d} rollouts -> fooled by >=10% gap: {fooled / trials * 100:5.1f}%")
> ```
> Seed 42: `N=10`: `54.5%` · `N=20`: `45.9%` · `N=100`: `13.4%` · `N=500`: `0.1%`. Use ≥50–100 rollouts (or Wilson/bootstrap `CI`s = confidence intervals).


## Solution — Ex 2

> [!check]- Solution — Ex 2
> ```python
> import numpy as np, matplotlib.pyplot as plt
> rng = np.random.default_rng(0)
> x_tr = np.sort(rng.uniform(-np.pi, np.pi, 20))  # 20 noisy training points
> y_tr = np.sin(x_tr) + rng.normal(0, 0.25, size=x_tr.shape)
> x_va = np.linspace(-np.pi, np.pi, 200)          # 200 held-out validation points
> y_va = np.sin(x_va) + rng.normal(0, 0.25, size=x_va.shape)
> mse = lambda a, b: float(np.mean((a - b) ** 2))
> fig, axes = plt.subplots(1, 3, figsize=(12, 3.5), sharey=True)
> for ax, deg in zip(axes, [1, 3, 15]):
>     coeffs = np.polyfit(x_tr, y_tr, deg)
>     p_tr, p_va = np.polyval(coeffs, x_tr), np.polyval(coeffs, x_va)
>     tr_err, va_err = mse(p_tr, y_tr), mse(p_va, y_va)
>     print(f"deg={deg:2d}  train_MSE={tr_err:.4f}  val_MSE={va_err:.4f}")
>     ax.scatter(x_tr, y_tr, s=25, label="train"); ax.plot(x_va, np.sin(x_va), "k--", alpha=0.5, label="true sin")
>     ax.plot(x_va, p_va, "r", label=f"deg {deg}"); ax.set_title(f"deg={deg} | val MSE={va_err:.3f}")
>     ax.set_ylim(-2.5, 2.5); ax.grid(True); ax.legend(fontsize=8)
> plt.tight_layout(); plt.show()
> ```
> `deg=1` underfits (high bias) · `deg=3` lowest val MSE · `deg=15` overfits (train `≈0`, val explodes).

