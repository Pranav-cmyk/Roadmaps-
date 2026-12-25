# Functions, Limits & Derivatives

Velocity is the derivative of position, acceleration is the derivative of velocity, and **gradient descent** is just following derivatives downhill.

> Carried over from your completed James Stewart notes (`Function & Models`, `Limits & derivitives`, `Differentiation rules`).

Imagine a robot arm joint at angle $\theta(t) = \sin(2t)$:
- Position: $\theta(t) = \sin(2t)$
- Angular velocity: $\dot{\theta}(t) = 2\cos(2t)$
- Angular acceleration: $\ddot{\theta}(t) = -4\sin(2t)$

The **chain rule** is literally backpropagation: if motor torque affects velocity, and velocity affects position, and position affects error, multiplying those three sensitivities tells you how to nudge torque.

**Read / clone:** [3Blue1Brown — Essence of Calculus](https://www.youtube.com/watch?v=WUvTyaaNkzM&list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) · [Michigan ROB 201 — Calculus for Engineers](https://github.com/Michigan-ROB/ROB201) *(optional reference)*

### Watch & learn

1. **Visual Intuition First:** Watch [Essence of Calculus — 3Blue1Brown](https://www.youtube.com/watch?v=WUvTyaaNkzM) (first chapters) to *see* derivatives and integrals geometrically before touching algebra.
2. **Worked Classroom Lectures:** Whenever a limit or derivative rule feels fuzzy, follow [Professor Leonard — Calculus 1 Lecture 1.2 (Limits & Techniques)](https://www.youtube.com/watch?v=VSqOZNULRjQ) and [Lecture 4.5 (Fundamental Theorem of Calculus)](https://www.youtube.com/watch?v=xjtEfS0vY2o) — work problems alongside him on pause.

### Try it — Quick Check / Reinforce

- [x] Complete Stewart basics (Functions, Limits, Differentiation Rules)
- [ ] **Ex 1 (Numerical Derivative):** In Python, approximate $d/dt\,\sin(2t)$ using finite differences `(f(t+h)-f(t-h))/(2*h)` for `h = 1e-1, 1e-4, 1e-8` and plot the error vs `2*cos(2t)`.
- [ ] **Ex 2 (Robot Stopping Distance):** Given max deceleration $a_{\max} = 3\,\text{m/s}^2$, write a function that predicts stopping time and distance from initial speed $v_0$.

---

← [[02. Capstone Progression (Sim to Humanoid)]]  |  **Next:** [[Calculus II & Differential Eqs]] — Extend derivatives into differential equations and physics stepping.
