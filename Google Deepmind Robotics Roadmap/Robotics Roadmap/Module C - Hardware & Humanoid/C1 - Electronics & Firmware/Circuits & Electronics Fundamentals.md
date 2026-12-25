# Circuits & Electronics Fundamentals

> Carried over from your existing note: *"Reference books downloaded on my phone along with David A Bell's."* Practice for ₹0 in the browser until you buy parts!

### Voltage = Pressure, Current = Flow, Resistance = Narrow Pipe

A robot actuator pulls high current when stalled. If your wire or battery is too weak ("narrow pipe"), **voltage sags** ($V = IR$), brown-outing your Raspberry Pi 5 mid-stride! Always power logic (`RPi 5`) through a regulated buck converter isolated from motor spikes.

**Read / clone:** [Falstad Circuit Simulator (Browser)](https://falstad.com/) · [Tinkercad Circuits (Free Arduino/Circuit Sim)](https://www.tinkercad.com/circuits)

### Watch & learn

1. **MIT 6.002 Classic Course:** Watch [Lecture 1: Introduction & Lumped Abstraction](https://www.youtube.com/watch?v=AfQxyVuLeCs), [Lecture 2: Basic Circuit Analysis](https://www.youtube.com/watch?v=2vHGYdepKLw), and [Lecture 10: Op-Amps / Filtering](https://www.youtube.com/watch?v=9RqFFlZgf60) — full syllabus at [MIT OCW 6.002](https://ocw.mit.edu/courses/6-002-circuits-and-electronics-spring-2007/).
2. **Hands-On Starter (When Funded):** Queue [Paul McWhorter — Arduino Tutorial 1 for Absolute Beginners](https://www.youtube.com/watch?v=fJWR7dBuc18) to bridge theory onto a breadboard.

### Try it — ₹0 in Browser

- [ ] **Ex 1 (Voltage Divider & Pull-up):** Build a voltage divider in Falstad stepping 5 V down to 3.3 V (safe for RPi 5 GPIO!). Test what happens when you attach a low-resistance load.
- [ ] **Ex 2 (H-Bridge Direction):** Build a 4-switch H-bridge in Falstad to spin a DC motor forward, reverse, and brake!

---

← [[Real-Time Telemetry & Logging]]  |  **Next:** [[KiCad PCB Design]] — Turn browser schematics into real two-layer copper layouts for free.
