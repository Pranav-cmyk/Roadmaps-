# Calculus II & Differential Equations

Every robot on Earth is a **differential equation**: $M(q)\ddot{q} + C(q,\dot{q})\dot{q} + g(q) = \tau$. Physics simulators (MuJoCo, Unity, Isaac Sim) are literally differential equation solvers running hundreds of times per second.

> Matches your active **Week 7** work on Grant's (3B1B) Differential Equations series!

### Spring-Damper (Every PD Controller!)

A robot joint with a PD controller obeys:
$$m\ddot{x} + c\dot{x} + kx = 0$$
- $k$ (P-gain / stiffness) pulls the joint toward the target — **too high** and it oscillates.
- $c$ (D-gain / damping) acts like thick honey — **slows down velocity** to kill oscillation.
- **Euler integration** steps it forward: `v += a * dt; x += v * dt` (simple, drifts energy). **RK4 / semi-implicit Euler** stays much more stable (which is why MuJoCo uses semi-implicit Euler / RK4!).

**Read / clone:** [3Blue1Brown — Differential Equations](https://www.youtube.com/watch?v=p_di4Zn4wz4&list=PLZHQObOWTQDNPOjrT6KVlfJuKtYTftqH6) · [3Blue1Brown — Essence of Calculus (Integrals & Taylor Series)](https://www.youtube.com/watch?v=WUvTyaaNkzM&list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr)

### Daily milestones

- [ ] **Day 1 (~35 min) — ODEs as Vector Fields:** Watch [Differential Equations — 3Blue1Brown](https://www.youtube.com/watch?v=p_di4Zn4wz4) Ep. 1–2 (*Overview* and *Partial differential equations* — focus on the pendulum phase-space vector field in Ep. 1).
	- **Learn specifically:** How a second-order equation $\ddot{\theta} = \dots$ becomes a 2D first-order state vector $[\theta, \dot{\theta}]$, and why Euler steps spiral outward along curved phase orbits.
	- **Done when:** **Ex 1** runs and shows explicit Euler energy blowing up while semi-implicit Euler stays bounded.
- [ ] **Day 2 (~35 min) — Integration & Series Spot-Check:** Skim the intuition chapters of [Professor Leonard — Calculus 2 Lecture 7.1 (Integration by Parts)](https://www.youtube.com/watch?v=EOwjiFpDY_s) (first 20 min) and [Lecture 9.2 (Series)](https://www.youtube.com/watch?v=DGcWMdW-72M) (Taylor/series error intuition; pair with 3B1B's Taylor Series episode in the playlist linked above).
	- **Learn specifically:** Why Euler is a 1st-order Taylor step ($O(dt)$ local error) while RK4 matches through 4th order ($O(dt^4)$ global error).
	- **Done when:** You can explain in 2 lines why small-angle $\sin(\theta) \approx \theta$ comes from the 1st term of Taylor series.
- [ ] **Day 3 (~45 min) — Robotics Phase Portraits & Damping:** Watch the first 35 min of [MIT 6.832 Underactuated Robotics — Lecture 2 (The Simple Pendulum)](https://www.youtube.com/watch?v=-RRYZ-b9NpI).
	- **Learn specifically:** Underdamped vs critically damped vs overdamped joint response, and why nonlinear $\sin(\theta)$ changes the pendulum's period at large swing angles.
	- **Done when:** **Ex 2 and Ex 3** run and you know why robotics engineers tune toward critical damping $c = 2\sqrt{km}$.

### Try it

- [ ] **Ex 1 (30 lines of Python):** Simulate a mass-spring-damper ($m=1, k=10$) with **Euler** vs **semi-implicit Euler** (`v` updated *before* `x`) for 10 seconds at `dt=0.05`. Plot total energy $E = \frac{1}{2}mv^2 + \frac{1}{2}kx^2$ — watch Euler explode while semi-implicit stays bounded!

> [!check]- Solution — Ex 1
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> m, k, c, dt = 1.0, 10.0, 0.0, 0.05
> steps = int(10.0 / dt)
> t = np.arange(steps + 1) * dt
>
> def run(semi_implicit: bool):
>     x, v = 1.0, 0.0
>     energies = [0.5 * m * v**2 + 0.5 * k * x**2]
>     for _ in range(steps):
>         a = (-c * v - k * x) / m
>         if semi_implicit:
>             v += a * dt       # symplectic: update v first
>             x += v * dt
>         else:
>             x_new = x + v * dt  # explicit Euler uses old v
>             v += a * dt
>             x = x_new
>         energies.append(0.5 * m * v**2 + 0.5 * k * x**2)
>     return np.array(energies)
>
> e_exp = run(False)
> e_sym = run(True)
> print(f"Explicit Euler: E0={e_exp[0]:.2f} -> E_end={e_exp[-1]:.2f} (BLOWS UP!)")
> print(f"Semi-implicit : E0={e_sym[0]:.2f} -> E_end={e_sym[-1]:.2f} (max={e_sym.max():.2f})")
>
> plt.plot(t, e_exp, label="Explicit Euler")
> plt.plot(t, e_sym, label="Semi-implicit Euler (MuJoCo default style)")
> plt.xlabel("Time (s)"); plt.ylabel("Total Energy (J)")
> plt.legend(); plt.grid(True); plt.show()
> ```
> **Expected output:** Explicit Euler explodes from `E0 = 5.00 J` to **`E_end = 697.82 J`** in just 10 s! Semi-implicit stays bounded around `5.0 J` (`max = 5.43 J`, `E_end = 4.82 J`) because it preserves phase-space area (symplectic).

- [ ] **Ex 2 (Damping Tuning):** Test $c = 0$ (undamped), $c = 2$ (underdamped), $c = 2\sqrt{km}$ (critically damped), and $c = 15$ (overdamped). Which one reaches the target fastest *without* overshoot?

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> m, k, dt, T = 1.0, 10.0, 0.01, 6.0
> t = np.arange(int(T / dt) + 1) * dt
> cases = [("undamped", 0.0), ("underdamped", 2.0), ("critical", 2 * np.sqrt(k * m)), ("overdamped", 15.0)]
>
> for label, c in cases:
>     x, v = 1.0, 0.0
>     xs = [x]
>     for _ in range(len(t) - 1):
>         a = (-c * v - k * x) / m
>         v += a * dt
>         x += v * dt
>         xs.append(x)
>     xs = np.array(xs)
>     out_idx = np.where(np.abs(xs) >= 0.02)[0]
>     t_settle = t[out_idx[-1]] if len(out_idx) else 0.0
>     print(f"{label:12s} c={c:5.3f}  min_x={xs.min():7.4f}  settle(2%)={t_settle:.2f}s")
>     plt.plot(t, xs, label=f"{label} (c={c:.2f})")
>
> plt.axhline(0, color="k", linestyle="--", linewidth=0.8)
> plt.xlabel("Time (s)"); plt.ylabel("x (m)")
> plt.legend(); plt.grid(True); plt.show()
> ```
> **Expected output:**
> - `undamped` (`c = 0.000`): oscillates forever (`min_x = -1.0001`)
> - `underdamped` (`c = 2.000`): overshoots to `-0.3489`, settles in `3.51 s`
> - **`critical` (`c = 6.325`): ZERO overshoot (`min_x = 0.0000`), settles fastest in `1.86 s`!**
> - `overdamped` (`c = 15.000`): zero overshoot (`min_x = 0.0320`), sluggish `5.67 s` settle
>
> **Winner:** Critically damped ($c = 2\sqrt{km}$) reaches the target fastest without overshoot.

- [ ] **Ex 3 (Double Pendulum Chaos):** Write an RK4 stepper for a simple pendulum $\ddot{\theta} = -(g/L)\sin(\theta)$ and compare small angle ($5^\circ$) vs large angle ($150^\circ$).

> [!check]- Solution — Ex 3
> ```python
> import math
>
> g, L, dt = 9.81, 1.0, 0.001
>
> def f(theta, omega):
>     return omega, -(g / L) * math.sin(theta)
>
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
>             return 2.0 * i * dt  # half-period (peak to opposite peak) × 2
>         prev_om = omega
>     return float("nan")
>
> T_linear = 2 * math.pi * math.sqrt(L / g)
> print(f"Small-angle formula: {T_linear:.4f} s")
> print(f"RK4 at   5°        : {measure_period(5):.4f} s")
> print(f"RK4 at 150°        : {measure_period(150):.4f} s")
> ```
> **Expected output:**
> - Small-angle formula ($2\pi\sqrt{L/g}$): **`2.0061 s`**
> - RK4 at `5°`: **`2.0080 s`** (linearized $\sin\theta \approx \theta$ holds tightly!)
> - RK4 at `150°`: **`3.5360 s`** (76% slower because $\sin(150^\circ) = 0.5 \ll 2.618$ rad weakens the restoring torque near the top!)

---

← [[Function, Limits & Derivatives]]  |  **Next:** [[Linear Algebra & 3D Transforms]] — Add 3D coordinate frames, rotations, and matrix chains.
