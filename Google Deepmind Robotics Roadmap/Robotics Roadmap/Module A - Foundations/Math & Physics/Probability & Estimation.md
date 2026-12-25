# Probability, Bayes & State Estimation

Real sensors lie. IMUs drift, cameras lose frames, encoders quantize. **Kalman filters** and **Bayesian estimation** turn noisy sensors into rock-solid beliefs about where your robot actually is.

> Continues your Week 7 work on Feynman's Probability lecture!

### 1D Sensor Fusion

Your wheeled robot thinks it drove `x = 1.0 m` (`± 0.2 m`, variance `0.04`), while a noisy vision detector says `z = 1.3 m` (`± 0.1 m`, variance `0.01`).
The Kalman update weights whichever source is **more confident** (smaller variance):
$$x_{\text{new}} = \frac{\sigma_z^2 x + \sigma_x^2 z}{\sigma_x^2 + \sigma_z^2} = \frac{0.01(1.0) + 0.04(1.3)}{0.05} = 1.24\,\text{m}$$
It lands much closer to `1.3` because the camera is 4× tighter (`0.01` vs `0.04`)!

**Read / clone:** [Feynman Lectures on Physics — Probability](https://www.feynmanlectures.caltech.edu/) · [Kalman and Bayesian Filters in Python (Interactive Book, free!)](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) · [Web version of Kalman & Bayesian Filters](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/)

### Watch & learn

1. **Visual Probability & Bayes:** Browse [StatQuest with Josh Starmer — Playlists](https://www.youtube.com/@statquest/playlists) (and the searchable [StatQuest Video Index](https://statquest.org/video-index/)) for distributions, likelihood, and Bayes' rule in crisp 10-minute animations.
2. **Kalman Filter Step-by-Step:** Watch [Michel van Biezen — The Kalman Filter (1 of 55)](https://www.youtube.com/watch?v=CaCcOwJPytQ) and work through his non-matrix 1D example before coding along in [Kalman and Bayesian Filters in Python](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/).

### Try it

- [ ] **Ex 1 (Noisy Tracker):** Complete Chapters 1–4 of *Kalman and Bayesian Filters in Python* (Discrete Bayes + 1D Kalman Filter notebooks).
- [ ] **Ex 2 (Sensor Fusion Sim):** Generate a ground-truth sine-wave position. Add high-noise measurements + drifting velocity odometry. Fuse them with a 2-state `[pos, vel]` Kalman filter and show RMSE beats *both* individual sensors.
- [ ] **Ex 3 (Break It On Purpose):** Set measurement noise `R` to `0.0001` (over-trust camera) vs `100` (ignore camera). Plot how the filter reacts to a sudden outlier spike!

---

← [[Linear Algebra & 3D Transforms]]  |  **Next:** [[Physics Core (Feynman Highlights)]] — Tie the math back to physical torque, inertia, momentum, and resonance.
