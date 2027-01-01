# Functions, Limits & Derivatives

*1-Week Module · Module A (Math & Physics) · Goal: Turn derivatives and the chain rule into numerical robot motion & stopping limits*

## 1. Introduction

Derivatives measure how fast a robot quantity changes: velocity is $\dot{\theta}$, acceleration is $\ddot{\theta}$, and **gradient descent** steps downhill along derivatives. For a joint $\theta(t) = \sin(2t)$: $\dot{\theta}(t) = 2\cos(2t)$, $\ddot{\theta}(t) = -4\sin(2t)$, and the **chain rule** is just backprop multiplying local sensitivities (`torque → vel → pos → error`).

**How this builds toward Sim → Humanoid:** Every neural-network policy and optimal controller in MuJoCo/Isaac Sim differentiates a loss or trajectory through joints and actuators. Mastering finite differences and stopping limits gives you intuition for *both* backpropagation and physical robot safety.

> Carried over from your completed James Stewart notes (`Function & Models`, `Limits & derivitives`, `Differentiation rules`).

**Read / clone:** [3Blue1Brown — Essence of Calculus](https://www.youtube.com/watch?v=WUvTyaaNkzM&list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) · [Michigan ROB 201 — Calculus for Engineers](https://github.com/Michigan-ROB/ROB201) *(optional reference)*

---

## 2. Quickstart — Jump Straight to What We're Building

Compare an exact joint velocity `2*cos(2t)` against a numerical finite-difference estimate at `t = 0.7 s`:

```python
import numpy as np
f, t, h = lambda x: np.sin(2.0 * x), 0.7, 1e-4
num_vel, true_vel = (f(t + h) - f(t - h)) / (2 * h), 2.0 * np.cos(2.0 * t)
print(f"num={num_vel:.9f} | true={true_vel:.9f} | err={abs(num_vel - true_vel):.2e}")
```

**Expected output:** `num=0.339934284 | true=0.339934286 | err=2.27e-09`

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Derivatives & Chain Rule

- [ ] Watch [3B1B — Essence of Calculus](https://www.youtube.com/watch?v=WUvTyaaNkzM) Ch. 1–4 *(<= 55 min session)*
- [ ] Differentiate $\sin(2t)$ twice on paper
- [ ] Run **Ex 1** below to compare numerical vs exact derivatives

> **Why it matters:** Builds intuition for `dθ/dt` (rate of change of angle) as local sensitivity — the exact chain rule behind neural-network backprop.

**Try it:**

- [x] Complete Stewart basics (Functions, Limits, Differentiation Rules)

- [ ] **Ex 1 (Numerical Derivative):** In Python, approximate $d/dt\,\sin(2t)$ using finite differences `(f(t+h)-f(t-h))/(2*h)` (`h` = tiny step size) for `h = 1e-1, 1e-4, 1e-8` and plot the error vs `2*cos(2t)`.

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

---

### Day 2 (~35 min) — Limits, Integrals & Stopping

- [ ] Watch Part 1 (0:00–0:25, <= 55 min) of [Prof. Leonard — Calc 1 Lec 1.2](https://www.youtube.com/watch?v=VSqOZNULRjQ)
- [ ] Skim Part 1 (<= 10 min) of [Lec 4.5 (FTC)](https://www.youtube.com/watch?v=xjtEfS0vY2o) (optional: [ROB 201](https://github.com/Michigan-ROB/ROB201))
- [ ] Run **Ex 1–2** and confirm 2× speed = 4× stopping distance

> **Why it matters:** Links the `FTC` (Fundamental Theorem of Calculus) to real safety limits: $t_{\text{stop}} = v_0/a_{\max}$ and $d_{\text{stop}} = v_0^2/(2a_{\max})$ (`v₀` = starting speed, `a_max` = max braking).

**Try it:**

- [ ] **Ex 2 (Robot Stopping Distance):** Given max deceleration $a_{\max} = 3\,\text{m/s}^2$, write a function that predicts stopping time and distance from initial speed $v_0$.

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

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `θ(t)` | Joint angle as a function of time `t` |
| `θ̇` / `dθ/dt` | First derivative: angular velocity (how fast the angle changes) |
| `θ̈` | Second derivative: angular acceleration (how fast velocity changes) |
| `sin`, `cos` | Smooth wave functions used for cyclical motion and angles |
| `h` | Tiny step size used to approximate a slope numerically |
| `ε` | Machine epsilon (smallest rounding precision limit in floating-point math) |
| `FTC` | Fundamental Theorem of Calculus (links derivatives to integrals/areas) |
| `v₀` | Initial forward speed before braking (m/s) |
| `a_max` | Maximum safe braking deceleration (m/s²) |
| `t_stop`, `d_stop` | Time (s) and distance (m) needed to stop completely |

---

## 5. Next Module

← [[02. Capstone Progression (Sim to Humanoid)]]  |  **Next:** [[Calculus II & Differential Eqs]] — Extend derivatives into differential equations and physics stepping.
