# Sensor Fusion & Embedded Buses (I2C / SPI / CAN)

### Why Humanoids Use CAN Bus (Not USB/I2C)

I2C breaks past ~30 cm of cable next to noisy BLDC motor wires! **CAN / CAN-FD** uses twisted-pair differential signaling so 20+ humanoid joints talk reliably at **1 kHz** over long limbs with built-in error checking.

### Try it — When Hardware Arrives

- [ ] **Ex 1 (Complementary Filter):** Fuse gyroscope (smooth short-term, drifts long-term) + accelerometer (noisy short-term, knows gravity long-term) on a real IMU: `angle = 0.98*(angle + gyro*dt) + 0.02*accel_angle`!
- [ ] **Ex 2 (Upgrade to EKF):** Replace your complementary filter with the **EKF** you wrote in [[Probability & Estimation]] and compare tilt accuracy while shaking the sensor!

---

← [[Electrical Machinery & Power]]  |  **Next:** [[Kinematic Design & Fusion 360]] — Move from electronics into mechanical actuators, gearboxes, and frames.
