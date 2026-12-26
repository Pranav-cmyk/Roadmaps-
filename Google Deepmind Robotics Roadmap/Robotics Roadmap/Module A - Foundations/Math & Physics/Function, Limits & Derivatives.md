# Functions, Limits & Derivatives

Velocity is the derivative of position, acceleration is the derivative of velocity, and **gradient descent** is just following derivatives downhill.

> Carried over from your completed James Stewart notes (`Function & Models`, `Limits & derivitives`, `Differentiation rules`).

Imagine a robot arm joint at angle $\theta(t) = \sin(2t)$:
- Position: $\theta(t) = \sin(2t)$
- Angular velocity: $\dot{\theta}(t) = 2\cos(2t)$
- Angular acceleration: $\ddot{\theta}(t) = -4\sin(2t)$

The **chain rule** is literally backpropagation: if motor torque affects velocity, and velocity affects position, and position affects error, multiplying those three sensitivities tells you how to nudge torque.

**Read / clone:** [3Blue1Brown — Essence of Calculus](https://www.youtube.com/watch?v=WUvTyaaNkzM&list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) · [Michigan ROB 201 — Calculus for Engineers](https://github.com/Michigan-ROB/ROB201) *(optional reference)*

### Daily milestones

- [ ] **Day 1 (~35 min) — Geometric Derivatives & Chain Rule:** Watch [Essence of Calculus — 3Blue1Brown](https://www.youtube.com/watch?v=WUvTyaaNkzM) Ch. 1–4 (*Essence of calculus*, *Paradox of the derivative*, *Geometric formulas*, *Visualizing the chain rule & product rule*).
	- **Learn specifically:** Why `dθ/dt` is local linear sensitivity, why multiplying local slopes gives the chain rule (exact intuition for backprop), and how `dt → 0` separates exact derivatives from step-size error.
	- **Done when:** You can differentiate $\theta(t) = \sin(2t)$ to velocity and acceleration by hand and solve **Ex 1** from scratch.
- [ ] **Day 2 (~35 min) — Limits, Integrals & Stopping Physics:** Watch [Professor Leonard — Calculus 1 Lecture 1.2 (Limits & Techniques)](https://www.youtube.com/watch?v=VSqOZNULRjQ) (first 25 min on limit laws/cancellation) and skim the visual intuition of [Lecture 4.5 (Fundamental Theorem of Calculus)](https://www.youtube.com/watch?v=xjtEfS0vY2o) (use [Michigan ROB 201 — Calculus for Engineers](https://github.com/Michigan-ROB/ROB201) if you want extra robotics examples).
	- **Learn specifically:** How integrating constant deceleration gives stopping time $v_0 / a_{\max}$ and quadratic stopping distance $v_0^2 / (2a_{\max})$.
	- **Done when:** **Ex 1 and Ex 2** both run cleanly and you can explain why doubling robot speed **quadruples** stopping distance.

### Try it — Quick Check / Reinforce

- [x] Complete Stewart basics (Functions, Limits, Differentiation Rules)
- [ ] **Ex 1 (Numerical Derivative):** In Python, approximate $d/dt\,\sin(2t)$ using finite differences `(f(t+h)-f(t-h))/(2*h)` for `h = 1e-1, 1e-4, 1e-8` and plot the error vs `2*cos(2t)`.

> [!check]- Solution — Ex 1
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> f = lambda t: np.sin(2.0 * t)
> df_true = lambda t: 2.0 * np.cos(2.0 * t)
>
> t = np.linspace(0, 2 * np.pi, 400)
> for h in [1e-1, 1e-4, 1e-8]:
>     approx = (f(t + h) - f(t - h)) / (2.0 * h)
>     err = np.abs(approx - df_true(t))
>     print(f"h={h:.0e}  max_err={err.max():.2e}")
>     plt.semilogy(t, err + 1e-16, label=f"h={h:.0e}")
>
> plt.xlabel("t (s)"); plt.ylabel("|approx - true|")
> plt.title("Central Finite-Difference Error for d/dt sin(2t)")
> plt.grid(True); plt.legend(); plt.show()
> ```
> **Verified point check at `t = 0.7` (`true = 0.339934285800`):**
> - `h = 1e-1`: `approx = 0.337672585371`, `err = 2.26e-03` (truncation error dominates)
> - `h = 1e-4`: `approx = 0.339934283534`, `err = 2.27e-09` (sweet spot!)
> - `h = 1e-8`: `approx = 0.339934286275`, `err = 4.75e-10` (near float64 rounding floor — smaller `h` gets *worse*!)
> **Takeaway:** Central difference error scales as $O(h^2)$ until floating-point cancellation kicks in around `h ≈ ε^(1/3) ≈ 6e-6` for `float64`.

- [ ] **Ex 2 (Robot Stopping Distance):** Given max deceleration $a_{\max} = 3\,\text{m/s}^2$, write a function that predicts stopping time and distance from initial speed $v_0$.

> [!check]- Solution — Ex 2
> ```python
> def stopping_profile(v0: float, a_max: float = 3.0) -> tuple[float, float]:
>     assert v0 >= 0 and a_max > 0
>     t_stop = v0 / a_max            # from v(t) = v0 - a_max * t = 0
>     d_stop = (v0 ** 2) / (2 * a_max)  # integral of v(t) from 0 to t_stop
>     return t_stop, d_stop
>
> for v0 in [1.0, 3.0, 6.0]:
>     t_s, d_s = stopping_profile(v0, a_max=3.0)
>     print(f"v0={v0:.1f} m/s -> t_stop={t_s:.3f} s, d_stop={d_s:.3f} m")
> ```
> **Expected output:**
> - `v0 = 1.0 m/s` → `t_stop = 0.333 s`, `d_stop = 0.167 m`
> - `v0 = 3.0 m/s` → `t_stop = 1.000 s`, `d_stop = 1.500 m`
> - `v0 = 6.0 m/s` → `t_stop = 2.000 s`, `d_stop = 6.000 m`
> Notice doubling speed from `3 → 6 m/s` doubles stopping time but **quadruples** stopping distance (`1.5 → 6.0 m`)!

---

← [[02. Capstone Progression (Sim to Humanoid)]]  |  **Next:** [[Calculus II & Differential Eqs]] — Extend derivatives into differential equations and physics stepping.
