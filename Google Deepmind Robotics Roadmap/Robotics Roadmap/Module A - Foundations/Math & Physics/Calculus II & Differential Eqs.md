# Calculus II & Differential Equations

Every robot is a differential equation: $M(q)\ddot{q} + C(q,\dot{q})\dot{q} + g(q) = \tau$. Physics engines (MuJoCo, Unity, Isaac Sim) integrate it hundreds of times per second.

> Matches your active **Week 7** work on Grant's (3B1B) Differential Equations series!

### Spring-Damper (Every PD Controller)

$$m\ddot{x} + c\dot{x} + kx = 0$$
- $k$ (P-gain): pulls toward target — too high oscillates.
- $c$ (D-gain): damps velocity to kill oscillation.
- **Explicit Euler** drifts energy; **semi-implicit Euler / RK4** (MuJoCo default style) stays bounded.

**Read / clone:** [3Blue1Brown — Differential Equations](https://www.youtube.com/watch?v=p_di4Zn4wz4&list=PLZHQObOWTQDNPOjrT6KVlfJuKtYTftqH6) · [3Blue1Brown — Essence of Calculus (Integrals & Taylor Series)](https://www.youtube.com/watch?v=WUvTyaaNkzM&list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr)

### Daily milestones

- [ ] **Day 1 (~35 min) — ODEs as Vector Fields:** [3B1B — Differential Equations](https://www.youtube.com/watch?v=p_di4Zn4wz4) Ep. 1–2 (focus on pendulum phase space). *Focus:* 2nd-order → $[\theta, \dot{\theta}]$ state & explicit Euler energy drift. *Done:* **Ex 1** contrasts explicit vs semi-implicit energy.
- [ ] **Day 2 (~35 min) — Integration & Taylor Series:** First 20m of [Prof. Leonard — Calc 2 Lec 7.1](https://www.youtube.com/watch?v=EOwjiFpDY_s) + [Lec 9.2 (Series)](https://www.youtube.com/watch?v=DGcWMdW-72M) + 3B1B Taylor episode above. *Focus:* Euler $O(dt)$ vs RK4 $O(dt^4)$ error. *Done:* 2-line explanation of $\sin(\theta) \approx \theta$.
- [ ] **Day 3 (~45 min) — Phase Portraits & Damping:** First 35m of [MIT 6.832 — Lec 2 (Simple Pendulum)](https://www.youtube.com/watch?v=-RRYZ-b9NpI). *Focus:* under/critical/overdamped response & nonlinear period shift. *Done:* **Ex 2–3** run; critical damping $c = 2\sqrt{km}$ clear.

### Try it

- [ ] **Ex 1 (30 lines of Python):** Simulate a mass-spring-damper ($m=1, k=10$) with **Euler** vs **semi-implicit Euler** (`v` updated *before* `x`) for 10 seconds at `dt=0.05`. Plot total energy $E = \frac{1}{2}mv^2 + \frac{1}{2}kx^2$ — watch Euler explode while semi-implicit stays bounded!

> [!check]- Solution — Ex 1
> ```python
> import numpy as np, matplotlib.pyplot as plt
> m, k, c, dt = 1.0, 10.0, 0.0, 0.05
> steps = int(10.0 / dt)
> t = np.arange(steps + 1) * dt
> def run(semi_implicit: bool):
>     x, v = 1.0, 0.0
>     energies = [0.5 * m * v**2 + 0.5 * k * x**2]
>     for _ in range(steps):
>         a = (-c * v - k * x) / m
>         if semi_implicit:
>             v += a * dt; x += v * dt
>         else:
>             x_new = x + v * dt; v += a * dt; x = x_new
>         energies.append(0.5 * m * v**2 + 0.5 * k * x**2)
>     return np.array(energies)
> e_exp, e_sym = run(False), run(True)
> print(f"Explicit Euler: E0={e_exp[0]:.2f} -> E_end={e_exp[-1]:.2f}")
> print(f"Semi-implicit : E0={e_sym[0]:.2f} -> E_end={e_sym[-1]:.2f} (max={e_sym.max():.2f})")
> plt.plot(t, e_exp, label="Explicit Euler")
> plt.plot(t, e_sym, label="Semi-implicit Euler")
> plt.xlabel("Time (s)"); plt.ylabel("Total Energy (J)")
> plt.legend(); plt.grid(True); plt.show()
> ```
> Explicit Euler blows up `5.00 → 697.82 J`; semi-implicit stays bounded (`max = 5.43 J`, `E_end = 4.82 J`).

- [ ] **Ex 2 (Damping Tuning):** Test $c = 0$ (undamped), $c = 2$ (underdamped), $c = 2\sqrt{km}$ (critically damped), and $c = 15$ (overdamped). Which one reaches the target fastest *without* overshoot?

> [!check]- Solution — Ex 2
> ```python
> import numpy as np, matplotlib.pyplot as plt
> m, k, dt, T = 1.0, 10.0, 0.01, 6.0
> t = np.arange(int(T / dt) + 1) * dt
> for label, c in [("undamped", 0.0), ("underdamped", 2.0), ("critical", 2 * np.sqrt(k * m)), ("overdamped", 15.0)]:
>     x, v, xs = 1.0, 0.0, [1.0]
>     for _ in range(len(t) - 1):
>         a = (-c * v - k * x) / m
>         v += a * dt; x += v * dt
>         xs.append(x)
>     xs = np.array(xs)
>     out_idx = np.where(np.abs(xs) >= 0.02)[0]
>     t_settle = t[out_idx[-1]] if len(out_idx) else 0.0
>     print(f"{label:12s} c={c:5.3f}  min_x={xs.min():7.4f}  settle(2%)={t_settle:.2f}s")
>     plt.plot(t, xs, label=f"{label} (c={c:.2f})")
> plt.axhline(0, color="k", linestyle="--", linewidth=0.8)
> plt.xlabel("Time (s)"); plt.ylabel("x (m)"); plt.legend(); plt.grid(True); plt.show()
> ```
> Output: `undamped` oscillates forever · `underdamped` (`-0.3489`, `3.51 s`) · **`critical` (`c=6.325`): 0 overshoot, fastest (`1.86 s`)** · `overdamped` (`0.0320`, `5.67 s`).

- [ ] **Ex 3 (Double Pendulum Chaos):** Write an RK4 stepper for a simple pendulum $\ddot{\theta} = -(g/L)\sin(\theta)$ and compare small angle ($5^\circ$) vs large angle ($150^\circ$).

> [!check]- Solution — Ex 3
> ```python
> import math
> g, L, dt = 9.81, 1.0, 0.001
> def f(theta, omega):
>     return omega, -(g / L) * math.sin(theta)
> def measure_period(deg: float) -> float:
>     theta, omega = math.radians(deg), 0.0
>     prev_om = omega
>     for i in range(1, 10001):
>         k1 = f(theta, omega)
>         k2 = f(theta + 0.5*dt*k1[0], omega + 0.5*dt*k1[1])
>         k3 = f(theta + 0.5*dt*k2[0], omega + 0.5*dt*k2[1])
>         k4 = f(theta + dt*k3[0],     omega + dt*k3[1])
>         theta += (dt / 6.0) * (k1[0] + 2*k2[0] + 2*k3[0] + k4[0])
>         omega += (dt / 6.0) * (k1[1] + 2*k2[1] + 2*k3[1] + k4[1])
>         if prev_om < 0 and omega >= 0 and theta < 0:
>             return 2.0 * i * dt
>         prev_om = omega
>     return float("nan")
> print(f"Small-angle formula: {2 * math.pi * math.sqrt(L / g):.4f} s")
> print(f"RK4 at   5°        : {measure_period(5):.4f} s")
> print(f"RK4 at 150°        : {measure_period(150):.4f} s")
> ```
> Linear $2\pi\sqrt{L/g} = 2.0061\text{ s}$ · RK4 `5°`: `2.0080 s` · RK4 `150°`: `3.5360 s` (76% slower — nonlinear $\sin\theta$).

---

← [[Function, Limits & Derivatives]]  |  **Next:** [[Linear Algebra & 3D Transforms]] — Add 3D coordinate frames, rotations, and matrix chains.
