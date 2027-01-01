# Function, Limits & Derivatives — Solutions
*Back to note: [[Function, Limits & Derivatives]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

> [!check]- Solution — Ex 1
> ```python
> import numpy as np, matplotlib.pyplot as plt
> f = lambda t: np.sin(2.0 * t)
> df_true = lambda t: 2.0 * np.cos(2.0 * t)  # exact analytical derivative
> t = np.linspace(0, 2 * np.pi, 400)
> for h in [1e-1, 1e-4, 1e-8]:  # test large, medium, and tiny step sizes
>     err = np.abs((f(t + h) - f(t - h)) / (2.0 * h) - df_true(t))
>     print(f"h={h:.0e}  max_err={err.max():.2e}")
>     plt.semilogy(t, err + 1e-16, label=f"h={h:.0e}")
> plt.xlabel("t (s)"); plt.ylabel("|approx - true|")
> plt.title("Central Finite-Difference Error for d/dt sin(2t)")
> plt.grid(True); plt.legend(); plt.show()
> ```
> At `t = 0.7` (`true = 0.339934285800`): `h=1e-1` → `err=2.26e-03`, `h=1e-4` → `err=2.27e-09`, `h=1e-8` → `err=4.75e-10` (rounding floor near `h ≈ ε^(1/3) ≈ 6e-6`, where `ε` = float rounding precision).


## Solution — Ex 2

> [!check]- Solution — Ex 2
> ```python
> def stopping_profile(v0: float, a_max: float = 3.0) -> tuple[float, float]:
>     assert v0 >= 0 and a_max > 0
>     return v0 / a_max, (v0 ** 2) / (2 * a_max)  # (t_stop, d_stop)
> for v0 in [1.0, 3.0, 6.0]:
>     t_s, d_s = stopping_profile(v0, a_max=3.0)
>     print(f"v0={v0:.1f} m/s -> t_stop={t_s:.3f} s, d_stop={d_s:.3f} m")
> ```
> Output: `1.0 → 0.333 s, 0.167 m` · `3.0 → 1.000 s, 1.500 m` · `6.0 → 2.000 s, 6.000 m` (2× speed → 4× distance).

