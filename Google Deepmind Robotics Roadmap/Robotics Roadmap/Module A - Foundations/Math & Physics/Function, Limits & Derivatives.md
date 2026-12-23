# Functions, Limits & Derivatives

**Why this matters:** Velocity is the derivative of position, acceleration is the derivative of velocity, and **gradient descent** is just following derivatives downhill.

> Carried over from your completed James Stewart notes (`Function & Models`, `Limits & derivitives`, `Differentiation rules`).

## Tutorials & References
- [3Blue1Brown — Essence of Calculus](https://www.youtube.com/watch?v=WUvTyaaNkzM&list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr)
- [Michigan ROB 201 — Calculus for Engineers](https://github.com/Michigan-ROB/ROB201) *(optional reference)*

## Intuitive Example
Imagine a robot arm joint at angle $\theta(t) = \sin(2t)$:
- Position: $\theta(t) = \sin(2t)$
- Angular velocity: $\dot{\theta}(t) = 2\cos(2t)$
- Angular acceleration: $\ddot{\theta}(t) = -4\sin(2t)$

The **chain rule** is literally backpropagation: if motor torque affects velocity, and velocity affects position, and position affects error, multiplying those three sensitivities tells you how to nudge torque.

## Exercises (Quick Check / Reinforce)
- [x] Complete Stewart basics (Functions, Limits, Differentiation Rules)
- [ ] **Ex 1 (Numerical Derivative):** In Python, approximate $d/dt\,\sin(2t)$ using finite differences `(f(t+h)-f(t-h))/(2*h)` for `h = 1e-1, 1e-4, 1e-8` and plot the error vs `2*cos(2t)`.
- [ ] **Ex 2 (Robot Stopping Distance):** Given max deceleration $a_{\max} = 3\,\text{m/s}^2$, write a function that predicts stopping time and distance from initial speed $v_0$.
