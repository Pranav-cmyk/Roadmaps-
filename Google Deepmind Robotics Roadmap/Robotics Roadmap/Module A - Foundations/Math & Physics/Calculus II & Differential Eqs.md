# Calculus II & Differential Equations

*1-Week Module · Module A (Math & Physics) · Goal: Simulate stable differential equations and critically damped PD control*

## 1. Introduction

Every robot moves according to a differential equation relating forces, motion, and gravity: $M(q)\ddot{q} + C(q,\dot{q})\dot{q} + g(q) = \tau$. Physics engines (**MuJoCo**, **Unity**, **Isaac Sim**) step that equation forward hundreds of times per second.

**How this builds toward Sim → Humanoid:** Humanoid balance and joint tracking rely on spring-damper `PD` controllers ($m\ddot{x} + c\dot{x} + kx = 0$) running inside a physics integrator. Getting `dt`, damping, and integrator stability right here is what stops your simulated robot from vibrating or exploding later:

- $k$ (P-gain, spring stiffness): pulls toward target — too high oscillates.
- $c$ (D-gain, damping): damps velocity to kill oscillation.
- **Explicit Euler** drifts energy; **semi-implicit Euler / RK4** (`RK4` = 4th-order Runge-Kutta, MuJoCo default style) stays bounded.

> Matches your active **Week 7** work on Grant's (3B1B) Differential Equations series!

**Read / clone:** [3Blue1Brown — Differential Equations](https://www.youtube.com/watch?v=p_di4Zn4wz4&list=PLZHQObOWTQDNPOjrT6KVlfJuKtYTftqH6) · [3Blue1Brown — Essence of Calculus (Integrals & Taylor Series)](https://www.youtube.com/watch?v=WUvTyaaNkzM&list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr)

---

## 2. Quickstart — Jump Straight to What We're Building

By the end of this week you'll know why naive Euler blows up in simulation while semi-implicit Euler stays rock-steady. Run this 8-line preview right now:

```python
m, k, dt = 1.0, 10.0, 0.05
x_e, v_e, x_s, v_s = 1.0, 0.0, 1.0, 0.0
for _ in range(200):
    x_e, v_e = x_e + v_e * dt, v_e + (-k * x_e / m) * dt  # explicit Euler
    v_s += (-k * x_s / m) * dt; x_s += v_s * dt          # semi-implicit Euler
print(f"E_explicit={0.5*m*v_e**2+0.5*k*x_e**2:.2f} J | E_semi={0.5*m*v_s**2+0.5*k*x_s**2:.2f} J")
```

**Expected output:** `E_explicit=697.82 J | E_semi=4.82 J` (true energy is `5.00 J` — explicit Euler explodes!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — ODEs as Vector Fields

- [ ] Watch [3B1B — Differential Equations](https://www.youtube.com/watch?v=p_di4Zn4wz4) Ep. 1–2 (focus on pendulum phase space; ~35 min, within the <= 55 min limit)
- [ ] Run **Ex 1** to contrast explicit vs semi-implicit Euler energy

> **Why it matters:** Turns a 2nd-order `ODE` (ordinary differential equation) into a 2-number state $[\theta, \dot{\theta}]$ (`θ` = angle, `θ̇` = speed) and shows why naive Euler explodes in physics sims.

**Try it:**

- [ ] **Ex 1 (30 lines of Python):** Simulate a mass-spring-damper ($m=1, k=10$) (`m` = mass, `k` = stiffness) with **Euler** vs **semi-implicit Euler** (`v` updated *before* `x`) for 10 seconds at `dt=0.05` (time step). Plot total energy $E = \frac{1}{2}mv^2 + \frac{1}{2}kx^2$ — watch Euler explode while semi-implicit stays bounded!

> **Solution (Solution — Ex 1):** [[Calculus II & Differential Eqs — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~35 min) — Integration & Taylor Series

- [ ] Watch Part 1 (0:00–0:20, <= 55 min) of [Prof. Leonard — Calc 2 Lec 7.1](https://www.youtube.com/watch?v=EOwjiFpDY_s)
- [ ] Skim Part 1 (<= 15 min) of [Lec 9.2 (Series)](https://www.youtube.com/watch?v=DGcWMdW-72M) + the 3B1B Taylor episode above
- [ ] Write a 2-line explanation of $\sin(\theta) \approx \theta$ for small angles

> **Why it matters:** Explains why Euler has $O(dt)$ error while `RK4` (4th-order Runge-Kutta) shrinks error as $O(dt^4)$ as time step `dt` gets smaller.

---

### Day 3 (~45 min) — Phase Portraits & Damping

- [ ] Watch Part 1 (0:00–0:35, <= 55 min) of [MIT 6.832 — Lec 2 (Simple Pendulum)](https://www.youtube.com/watch?v=-RRYZ-b9NpI) *(optional intuition primer for oscillatory complex poles: [Welch Labs — Imaginary Numbers Are Real, Part 1](https://www.youtube.com/watch?v=T647CGsuOVU))*
- [ ] Run **Ex 2–3** and verify critical damping $c = 2\sqrt{km}$

> **Why it matters:** Connects underdamped, critically damped, and overdamped `PD` (spring-damper) response to real robot motion and nonlinear pendulum period shifts.

**Try it:**

- [ ] **Ex 2 (Damping Tuning):** Test $c = 0$ (undamped), $c = 2$ (underdamped), $c = 2\sqrt{km}$ (critically damped), and $c = 15$ (overdamped) (`c` = damping). Which one reaches the target fastest *without* overshoot?

> **Solution (Solution — Ex 2):** [[Calculus II & Differential Eqs — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Double Pendulum Chaos):** Write an `RK4` (4th-order Runge-Kutta) stepper for a simple pendulum $\ddot{\theta} = -(g/L)\sin(\theta)$ (`g` = gravity, `L` = rod length) and compare small angle ($5^\circ$) vs large angle ($150^\circ$).

> **Solution (Solution — Ex 3):** [[Calculus II & Differential Eqs — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `q`, `q̇`, `q̈` | Joint angle, joint speed (velocity), and joint acceleration |
| `M(q)` | Mass / inertia matrix (how heavy the robot feels to move) |
| `C(q, q̇)` | Coriolis & centrifugal forces (from swinging links while rotating) |
| `g(q)` | Gravity term (torque needed just to hold the robot up) |
| `τ` | Joint torque (rotational force applied by a motor) |
| `ODE` | Ordinary Differential Equation (links a state to its rate of change) |
| `m`, `c`, `k` | Mass, damping (`D`-gain), and spring stiffness (`P`-gain) |
| `PD` | Proportional-Derivative controller (spring pulls to target, damper kills wobble) |
| `dt` | Simulation time step (smaller `dt` = more accurate, slower) |
| `O(dt)` / `O(dt⁴)` | Error scaling: halving `dt` cuts Euler error 2× vs RK4 error 16× |
| `RK4` | 4th-order Runge-Kutta (accurate stepper averaging 4 slope estimates) |
| `θ`, `θ̇`, `θ̈`, `ω`, `L`, `g` | Pendulum angle, speed, acceleration, length, and gravity (`g = 9.81 m/s²`) |

---

## 5. Next Module

← [[Function, Limits & Derivatives]]  |  **Next:** [[Linear Algebra & 3D Transforms]] — Add 3D coordinate frames, rotations, and matrix chains.
