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

### Try it

- [ ] **Ex 1 (30 lines of Python):** Simulate a mass-spring-damper ($m=1, k=10$) with **Euler** vs **semi-implicit Euler** (`v` updated *before* `x`) for 10 seconds at `dt=0.05`. Plot total energy $E = \frac{1}{2}mv^2 + \frac{1}{2}kx^2$ — watch Euler explode while semi-implicit stays bounded!
- [ ] **Ex 2 (Damping Tuning):** Test $c = 0$ (undamped), $c = 2$ (underdamped), $c = 2\sqrt{km}$ (critically damped), and $c = 15$ (overdamped). Which one reaches the target fastest *without* overshoot?
- [ ] **Ex 3 (Double Pendulum Chaos):** Write an RK4 stepper for a simple pendulum $\ddot{\theta} = -(g/L)\sin(\theta)$ and compare small angle ($5^\circ$) vs large angle ($150^\circ$).

---

← [[Function, Limits & Derivatives]]  |  **Next:** [[Linear Algebra & 3D Transforms]] — Add 3D coordinate frames, rotations, and matrix chains.
