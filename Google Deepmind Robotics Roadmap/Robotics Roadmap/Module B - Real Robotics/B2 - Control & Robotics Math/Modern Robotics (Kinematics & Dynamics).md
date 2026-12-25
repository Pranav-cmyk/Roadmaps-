# Modern Robotics (Kinematics & Dynamics)

Screw theory, **Product of Exponentials (PoE)**, **Jacobians**, Inverse Kinematics, and rigid-body dynamics are the exact vocabulary used in every DeepMind/Figure control interview and physics engine.

### The Jacobian Links Joints ↔ Hand

Suppose a 2-link arm has joint velocities $\dot{\theta}$. The **Jacobian** $J(\theta)$ maps:
$$\dot{x}_{\text{hand}} = J(\theta)\,\dot{\theta}$$
And by virtual work, its **transpose** maps desired hand forces back to joint torques:
$$\tau = J(\theta)^\top F_{\text{hand}}$$
Want your robot hand to push down with `10 N`? Multiply $J^\top [0, -10]^\top$ — instant joint torques!

**Read / clone:** [Modern Robotics — Free Textbook, Videos & Code (Northwestern)](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) · [Robotics Toolbox for Python (Peter Corke)](https://github.com/petercorke/robotics-toolbox-python)

### Watch & learn

1. **Primary All-in-One Course (Theory → ROS 2 Python, 2h 17m):** Follow Kevin Wood's [Robotics Course on Kinematics & Dynamics](https://www.youtube.com/watch?v=oMwpsOjmWRM) — goes straight from FK/IK and transformation matrices into simulated ROS 2 Python code.
2. **Official Lightboard Lecture Series:** Deepen any chapter with Prof. Kevin Lynch's [Modern Robotics Course 1 — Foundations of Robot Motion](https://www.youtube.com/watch?v=zrDh66RQb-w), [Ch. 2.2: DOF of a Robot](https://www.youtube.com/watch?v=PCeP30q795g), [Ch. 3: Rigid-Body Motions](https://www.youtube.com/watch?v=29LhXWjn7Pc), and [Ch. 9.1–9.2: Trajectory Generation](https://www.youtube.com/watch?v=0ZqeBEa_MWo).
3. **Full Free Book & Video Index:** Keep the official [Northwestern Modern Robotics Resource Page](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) open beside your scripts.

### Try it

- [ ] **Ex 1 (2-Link FK & IK in Python):** Write analytical **forward kinematics** `(θ1, θ2) → (x, y)` AND **numerical Jacobian IK** `(x_target, y_target) → (θ1, θ2)` using `np.linalg.pinv(J)`. Animate the arm tracing a square!
- [ ] **Ex 2 (Singularities):** Move the target straight past full arm extension (`r = L1 + L2`). Watch `det(J) → 0` and see why `pinv` explodes — then fix it with **damped least squares** $(J^\top J + \lambda^2 I)^{-1} J^\top$!
- [ ] **Ex 3 (Watch Key Lectures):** Watch *Modern Robotics* Ch. 3 (Rigid-Body Motions), Ch. 4 (FK), Ch. 5 (Velocity/Jacobian), and Ch. 6 (IK).

---

← [[Rerun, Foxglove & MoveIt 2]]  |  **Next:** [[PID, LQR & State-Space Control]] — Turn kinematic models into closed-loop feedback with PID and LQR.
