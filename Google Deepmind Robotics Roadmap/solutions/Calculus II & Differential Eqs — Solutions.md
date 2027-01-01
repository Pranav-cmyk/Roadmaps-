# Calculus II & Differential Eqs — Solutions
*Back to note: [[Calculus II & Differential Eqs]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

> [!check]- Solution — Ex 1
> ```python
> import numpy as np, matplotlib.pyplot as plt
> m, k, c, dt = 1.0, 10.0, 0.0, 0.05  # mass, spring k, damping c, time step
> steps = int(10.0 / dt)
> t = np.arange(steps + 1) * dt
> def run(semi_implicit: bool):
>     x, v = 1.0, 0.0  # start stretched to x=1 m, at rest
>     energies = [0.5 * m * v**2 + 0.5 * k * x**2]  # kinetic + spring energy
>     for _ in range(steps):
>         a = (-c * v - k * x) / m  # F = ma acceleration
>         if semi_implicit:
>             v += a * dt; x += v * dt  # update v first -> keeps energy bounded
>         else:
>             x_new = x + v * dt; v += a * dt; x = x_new  # explicit Euler drifts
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


## Solution — Ex 2

> [!check]- Solution — Ex 2
> ```python
> import numpy as np, matplotlib.pyplot as plt
> m, k, dt, T = 1.0, 10.0, 0.01, 6.0  # T = total sim time (s)
> t = np.arange(int(T / dt) + 1) * dt
> for label, c in [("undamped", 0.0), ("underdamped", 2.0), ("critical", 2 * np.sqrt(k * m)), ("overdamped", 15.0)]:
>     x, v, xs = 1.0, 0.0, [1.0]
>     for _ in range(len(t) - 1):
>         a = (-c * v - k * x) / m
>         v += a * dt; x += v * dt
>         xs.append(x)
>     xs = np.array(xs)
>     out_idx = np.where(np.abs(xs) >= 0.02)[0]  # 2% settling threshold
>     t_settle = t[out_idx[-1]] if len(out_idx) else 0.0
>     print(f"{label:12s} c={c:5.3f}  min_x={xs.min():7.4f}  settle(2%)={t_settle:.2f}s")
>     plt.plot(t, xs, label=f"{label} (c={c:.2f})")
> plt.axhline(0, color="k", linestyle="--", linewidth=0.8)
> plt.xlabel("Time (s)"); plt.ylabel("x (m)"); plt.legend(); plt.grid(True); plt.show()
> ```
> Output: `undamped` oscillates forever · `underdamped` (`-0.3489`, `3.51 s`) · **`critical` (`c=6.325`): 0 overshoot, fastest (`1.86 s`)** · `overdamped` (`0.0320`, `5.67 s`).


## Solution — Ex 3

> [!check]- Solution — Ex 3
> ```python
> import math
> g, L, dt = 9.81, 1.0, 0.001  # gravity (m/s^2), length (m), time step (s)
> def f(theta, omega):
>     return omega, -(g / L) * math.sin(theta)  # (d_theta/dt, d_omega/dt)
> def measure_period(deg: float) -> float:
>     theta, omega = math.radians(deg), 0.0
>     prev_om = omega
>     for i in range(1, 10001):
>         k1 = f(theta, omega)  # 4 slope samples for RK4
>         k2 = f(theta + 0.5*dt*k1[0], omega + 0.5*dt*k1[1])
>         k3 = f(theta + 0.5*dt*k2[0], omega + 0.5*dt*k2[1])
>         k4 = f(theta + dt*k3[0],     omega + dt*k3[1])
>         theta += (dt / 6.0) * (k1[0] + 2*k2[0] + 2*k3[0] + k4[0])
>         omega += (dt / 6.0) * (k1[1] + 2*k2[1] + 2*k3[1] + k4[1])
>         if prev_om < 0 and omega >= 0 and theta < 0:
>             return 2.0 * i * dt  # half-period * 2 = full swing period
>         prev_om = omega
>     return float("nan")
> print(f"Small-angle formula: {2 * math.pi * math.sqrt(L / g):.4f} s")
> print(f"RK4 at   5°        : {measure_period(5):.4f} s")
> print(f"RK4 at 150°        : {measure_period(150):.4f} s")
> ```
> Linear $2\pi\sqrt{L/g} = 2.0061\text{ s}$ · RK4 `5°`: `2.0080 s` · RK4 `150°`: `3.5360 s` (76% slower — nonlinear $\sin\theta$).

