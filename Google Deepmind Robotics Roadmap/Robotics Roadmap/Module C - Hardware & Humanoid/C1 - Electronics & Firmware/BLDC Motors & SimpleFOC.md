# BLDC Motors & SimpleFOC (`simplefoc/Arduino-FOC`)

> **High Priority When Funded!** Straight from your X post (#05) — **Field-Oriented Control (FOC)** on brushless motors is the exact technology powering modern humanoids (Unitree G1, Figure, Berkeley Humanoid Lite)!

### Hobby Servos vs Quasi-Direct-Drive (QDD) BLDC

- Cheap hobby servos scream with stiff high-ratio plastic gears — hit a table and the gear snaps!
- **FOC BLDC + low gear ratio (~6:1–10:1)** controls **exact torque smoothly** and stays **backdrivable** (push a humanoid's arm and it yields cleanly like a human muscle, turning impacts into safe springs!).

**Read / clone:** [SimpleFOC (`simplefoc/Arduino-FOC`)](https://github.com/simplefoc/Arduino-FOC) · [SimpleFOC Official Docs](https://docs.simplefoc.com/)

### Try it — Study Now / Build Later

- [ ] **Ex 1 (Theory Now):** Read SimpleFOC's *FOC Theory* intro (`Clarke/Park transforms`, magnetic encoder feedback, voltage vs current torque control).
- [ ] **Ex 2 (First Funded Actuator):** Spin a single gimbal BLDC motor + magnetic encoder (`AS5600`) with SimpleFOC in **torque mode** — feel virtual springs & dampers with your bare hand!

---

← [[ESP32 & MicroPython]]  |  **Next:** [[Electrical Machinery & Power]] — Size batteries, regeneration protection, and gear ratios for humanoid loads.
