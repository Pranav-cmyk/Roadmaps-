# PythonRobotics Algorithms (`AtsushiSakai/PythonRobotics`)

Pure-Python, minimal-dependency, animated implementations of **every core robotics algorithm** — bridges math equations straight into visual understanding in minutes!

### Reading Code Beats Reading 50 Pages

Instead of memorizing Extended Kalman Filter Jacobian derivations passively, clone `PythonRobotics`, run `extended_kalman_filter.py`, change one noise parameter, and *watch* the uncertainty ellipse grow and shrink live!

**Read / clone:** [PythonRobotics (`AtsushiSakai/PythonRobotics`)](https://github.com/AtsushiSakai/PythonRobotics)

### Watch & learn

1. **Kalman Filter Step-by-Step:** Watch [Michel van Biezen — What is a Kalman Filter? (1 of 55)](https://www.youtube.com/watch?v=CaCcOwJPytQ) and [Tracking Example (27 of 55)](https://www.youtube.com/watch?v=fwM66qohrJ8) before running the EKF/UKF scripts in `PythonRobotics`.
2. **Interactive Python Companion:** Walk through the live notebooks in [Kalman and Bayesian Filters in Python](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/) alongside the repo.
3. **Planning Tie-In:** Compare A* in Python with your Unity build from [Sebastian Lague — A* Algorithm](https://www.youtube.com/watch?v=-L-WgKMFuhE).

### Try it — Pick 1 Algorithm Per Week

- [ ] **Ex 1 (Localization):** Run `extended_kalman_filter.py` and `particle_filter.py`. Break the initial pose guess badly — which recovers better?
- [ ] **Ex 2 (Mapping):** Run `ray_casting_grid_map.py` and visualize how LiDAR hits mark *occupied* and beams mark *free* space.
- [ ] **Ex 3 (Planning):** Run `rrt_star.py` vs `a_star.py` on the same obstacle layout — compare speed vs smoothness vs optimality!
- [ ] **Ex 4 (Tracking):** Run `pure_pursuit.py` vs `model_predictive_speed_and_steer_control.py` (MPC) on a curvy path and crank the speed up until pure pursuit cuts corners!

---

← [[PID, LQR & State-Space Control]]  |  **Next:** [[MuJoCo MPC & Underactuated Robotics]] — Scale classical control up to real-time receding-horizon planning for humanoids.
