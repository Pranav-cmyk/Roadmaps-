# Sensor Fusion & Embedded Buses (I2C / SPI / CAN)

### Why Humanoids Use CAN Bus (Not USB/I2C)

I2C breaks past ~30 cm of cable next to noisy BLDC motor wires! **CAN / CAN-FD** uses twisted-pair differential signaling so 20+ humanoid joints talk reliably at **1 kHz** over long limbs with built-in error checking.

### Watch & learn

1. **Kalman Filter Deep Dive:** Work through [Michel van Biezen — The Kalman Filter (1 of 55)](https://www.youtube.com/watch?v=CaCcOwJPytQ) and [Predicted Process Example (29 of 55)](https://www.youtube.com/watch?v=H7x4yZbgNOk) alongside [Kalman and Bayesian Filters in Python](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/).
2. **Loop Tuning Intuition:** Review [Brian Douglas — PID Control: A Brief Introduction](https://www.youtube.com/watch?v=UR0hOmjaHp0) before flashing your first IMU-stabilized controller.

### Try it — When Hardware Arrives

- [ ] **Ex 1 (Complementary Filter):** Fuse gyroscope (smooth short-term, drifts long-term) + accelerometer (noisy short-term, knows gravity long-term) on a real IMU: `angle = 0.98*(angle + gyro*dt) + 0.02*accel_angle`!
- [ ] **Ex 2 (Upgrade to EKF):** Replace your complementary filter with the **EKF** you wrote in [[Probability & Estimation]] and compare tilt accuracy while shaking the sensor!

---

← [[Electrical Machinery & Power]]  |  **Next:** [[Kinematic Design & Fusion 360]] — Move from electronics into mechanical actuators, gearboxes, and frames.
