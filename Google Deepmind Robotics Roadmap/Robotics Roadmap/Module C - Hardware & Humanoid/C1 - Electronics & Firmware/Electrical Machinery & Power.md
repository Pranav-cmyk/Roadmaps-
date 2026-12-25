# Electrical Machinery & Power Systems (Humanoid Spec)

### Torque-Speed Tradeoff & Regenerative Current

When a humanoid jumps or lands, its falling legs spin motors *backward* — turning motors into **generators** that shove current *back* into the battery (regenerative braking!). Without a proper BMS/capacitor/brake resistor, that voltage spike blows your motor drivers instantly!

**Read / clone:** *Electrical Machinery Fundamentals* (Stephen J. Chapman) — parked from your existing folder · *Feynman Lectures Vol. 2* (Electromagnetism, Inductance, Back-EMF)

### Watch & learn

1. **Visual Motor Physics:** Watch [Brushless DC Motor — How It Works (Animated)](https://www.youtube.com/watch?v=bCEiOnuODac) and [What is FOC (Field-Oriented Control) and Why Use It?](https://www.youtube.com/watch?v=Nhy6g9wGHow).
2. **Circuits Backbone:** Review [MIT 6.002 — Lecture 13 (Energy & Power)](https://www.youtube.com/watch?v=TXJIhDHtHSI) for capacitor/inductor transient behavior and power rails.

### Try it (Paper Spec Sheet, ₹0)

- [ ] **Ex 1 (Power Budget):** Estimate total battery Wh needed for a 15 kg humanoid averaging 200 W (walking) for 45 minutes, with a 25% safety margin.
- [ ] **Ex 2 (Gear Ratio Math):** Given a BLDC motor with peak torque `2 Nm` and max speed `3000 RPM`, choose a reduction ratio to hit `16 Nm` at the knee — what is the new max knee speed in rad/s?

---

← [[BLDC Motors & SimpleFOC]]  |  **Next:** [[Sensor Fusion & Embedded Control]] — Wire IMUs and actuators together cleanly over differential CAN bus.
