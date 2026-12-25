# PID, LQR & State-Space Control

Before training a deep RL policy to balance a humanoid, understand **classical optimal control (PID & LQR)**. Many frontier robots *combine* classical feedback loops inside low-level actuators with learned policies on top!

### PID vs LQR on a Cart-Pole

- **PID** fixes *one* error at a time (`angle`). You hand-tune `Kp, Ki, Kd` by trial and error.
- **LQR** minimizes a **weighted cost**: *"keep pole upright + cart near center + don't waste motor power"* ($\sum x^\top Q x + u^\top R u$). Hand it `A, B, Q, R` and math hands you the **exact mathematically optimal** gain matrix `K`!

**Read / clone:** [PythonRobotics (PID, LQR, MPC demos)](https://github.com/AtsushiSakai/PythonRobotics) · [MIT Underactuated Robotics — Linear Control & LQR](https://underactuated.csail.mit.edu/)

### Watch & learn

1. **Intuitive PID First:** Watch [Brian Douglas — PID Control: A Brief Introduction](https://www.youtube.com/watch?v=UR0hOmjaHp0), [Simple Examples of PID Control](https://www.youtube.com/watch?v=XfAt6hNV8XM), and [MATLAB — Anti-Windup & Real PID Pitfalls](https://www.youtube.com/watch?v=2L4p18-PaUo).
2. **State-Space & Control Bootcamp:** Step up with Steve Brunton's [Laplace & Transfer Functions](https://www.youtube.com/watch?v=0mnTByVKqLM), [Observability](https://www.youtube.com/watch?v=iRZmJBcg1ZA), [Sensitivity & Robustness](https://www.youtube.com/watch?v=7lzH-HnUFZg), and [Loop Shaping](https://www.youtube.com/watch?v=sfNwLmgK5sE).

### Try it

- [ ] **Ex 1 (Tune PID From Scratch):** Write a 1D drone-altitude PID simulator (`m = 1 kg`, gravity `g = 9.81`). Step target `0 → 5 m`: observe pure P (oscillates forever), PD (steady-state droop under gravity!), and PID (zero steady-state error!).
- [ ] **Ex 2 (Anti-Windup Trap):** Clamp max thrust to `15 N` and watch the `I` term wind up and cause huge overshoot — then add integral clamping!
- [ ] **Ex 3 (LQR Cart-Pole):** Linearize the cart-pole around $\theta = 0$, compute `K` with `scipy.linalg.solve_continuous_are`, and kick the pole with an impulse disturbance. How big a push can LQR survive?

---

← [[Modern Robotics (Kinematics & Dynamics)]]  |  **Next:** [[PythonRobotics Algorithms]] — See localization, mapping, planning, and control come alive in plain Python.
