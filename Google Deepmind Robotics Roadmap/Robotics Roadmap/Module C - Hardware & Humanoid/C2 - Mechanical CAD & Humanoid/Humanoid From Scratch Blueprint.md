# Humanoid From Scratch Blueprint

*1-Week Module · Module C2 — Mechanical CAD & Humanoid · Goal: Dissect the open-source Berkeley Humanoid Lite BOM and lock in strict sim-to-real safety gates before ordering a single frame part.*

---

## 1. Introduction

This module maps the staged path from free simulation studies to a real bipedal humanoid — dissecting the open-source **Berkeley Humanoid Lite** parts list and setting strict sim-to-real safety gates before you buy a single frame piece.

> **Endgame Milestone** — combine Modules A + B + C into a real bipedal humanoid once funded.

**Step-by-Step Build Path:**
1. **Free Today:** Study `berkeley-humanoid-lite` CAD/URDF/MJCF (3D blueprint & simulator robot files) & train a walking policy in **MuJoCo / Isaac Lab**.
2. **Milestone 1 (~$120):** Build **SO-101** → master servos, calibration, 50 demos & `lerobot` VLA (vision-language-action) deployment.
3. **Milestone 2 (~$300–$500):** Build a **3-DOF BLDC leg** (3-joint brushless leg) on a vertical rail/boom (**SimpleFOC**) → jump/squat safely.
4. **Milestone 3 (Full Budget):** Full biped (**Berkeley Humanoid Lite** BOM or custom) running sim-to-real RL + VLM/VLA.

**How this builds toward Sim → Humanoid:** This is the capstone blueprint tying together every layer of Modules A, B, and C—from math, MuJoCo RL, and ROS 2 edge compute to FOC BLDC actuators, CAN bus, and lightweight mechanical design.

---

## 2. Quickstart — Jump Straight to What We're Building

Check the bent-leg gravity torque for a `16 kg` humanoid (`0.15 m` lever arm) in 3 lines of Python:

```python
mass_kg, g, arm_m = 16.0, 9.81, 0.15
tau_1leg = mass_kg * g * arm_m
print(f"1-leg hold = {tau_1leg:.1f} Nm | 2-leg squat = {tau_1leg/2:.1f} Nm per leg")
```

*Expected output:* `1-leg hold = 23.5 Nm | 2-leg squat = 11.8 Nm per leg` (keeping `6512` walking torque at `~30%` of peak).

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [Berkeley Humanoid Lite (`HybridRobotics/berkeley-humanoid-lite`)](https://github.com/hybridrobotics/berkeley-humanoid-lite) *(sub-$5k, 3D-printed gearboxes)* · [Assets (Onshape → URDF/MJCF/USD)](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets) · [MuJoCo Menagerie (`google-deepmind/mujoco_menagerie`)](https://github.com/google-deepmind/mujoco_menagerie) *(Unitree G1)*

#### Day 1 (~45 min) — Whole-Body & Sim-to-Real

- [ ] Watch [MIT 6.832 Lec 1](https://www.youtube.com/watch?v=VeEqtTgDXFc) + [RL Backflip Sim-to-Real](https://www.youtube.com/watch?v=cWSTqbt5dyg).
- [ ] *Focus:* underactuated hybrid contact dynamics, domain randomization (testing across randomized physics).
- [ ] *Done:* list **Ex 2** randomization ranges & pass/fail gates.

> **Why it matters:** Debugging a fall in simulation costs zero dollars; discovering a bad center of mass or weak knee after buying 22 motors is brutal.

**Try it:**

- [ ] **Ex 2 (Sim-First Design Rule):** Never order a single frame part until your *exact* CAD/URDF (3D blueprint / simulator) model walks stably across uneven ground inside **MuJoCo / Isaac Lab** with randomized mass & pushes!

> **Solution (Solution — Ex 2):** [[Humanoid From Scratch Blueprint — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~45 min) — Actuator Electronics

- [ ] Watch architecture/power sections *(≤45 min)* of [FOC on STM32](https://www.youtube.com/watch?v=AmS22zwl2EA) + skim [Phil's Lab #65 STM32 PCB](https://www.youtube.com/watch?v=aVUqaB0IMh4).
- [ ] *Focus:* 2-cable (power + CAN) daisy-chained BLDC + FOC + encoder + CAN joint module.
- [ ] *Done:* verify every electronics row in **Ex 1**'s BOM (parts list).

> **Why it matters:** Clean 2-cable daisy-chaining keeps a 22-joint humanoid from turning into an unmaintainable rat's nest of wires.

**Try it:**

- [ ] **Ex 1 (Dissect the BOM):** Clone `berkeley-humanoid-lite` and list its motor KV (RPM per volt speed constant), gearbox ratio, IMU (motion sensor), and onboard compute board — *why* did UC Berkeley pick each part?

> **Solution (Solution — Ex 1):** [[Humanoid From Scratch Blueprint — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~45 min) — Dissect Humanoid

- [ ] Clone [`berkeley-humanoid-lite`](https://github.com/hybridrobotics/berkeley-humanoid-lite) & [`Berkeley-Humanoid-Lite-Assets`](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets).
- [ ] Compare hip/ankle mass vs Unitree G1 in [`mujoco_menagerie`](https://github.com/google-deepmind/mujoco_menagerie).
- [ ] *Focus:* `16 kg`, `0.8 m`, 22 DoFs (`10× 6512` legs, `12× 5010` arms), cycloidal stiffness, 200 mm³ FDM (3D-printed) parts.
- [ ] *Done:* **Ex 1** BOM table + bent-leg gravity torque check.

> **Why it matters:** Studying a proven sub-$5k open-source design reveals where you can save money with 3D prints and where you must spend on real hardware.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `DOF` / `DoF` | Degrees of Freedom — number of independently controlled joints |
| `CAD` | Computer-Aided Design — 3D mechanical blueprint (e.g. Onshape) |
| `URDF` / `MJCF` / `USD` | Standard 3D robot description formats (ROS / MuJoCo / Isaac Sim) |
| `MuJoCo` / `Isaac Lab` | Physics simulators letting you train and crash-test walking robots for free |
| `RL` / `PPO` | Reinforcement Learning; Proximal Policy Optimization (common walking-AI algorithm) |
| `VLM` / `VLA` | Vision-Language Model / Vision-Language-Action model (maps sight + text to motion) |
| `Sim-to-real` | Training in a physics simulator and transferring that brain onto physical hardware |
| `Domain randomization` | Randomly varying mass, grip, lag, and pushes in sim so real hardware stays stable |
| `Underactuated hybrid contact` | Fewer motors than free motions, plus feet suddenly hitting/leaving the floor |
| `BLDC` / `FOC` | Brushless DC motor / Field-Oriented Control (smooth torque math) |
| `KV` | Motor speed constant (`RPM per volt`); lower `KV` = more torque per amp |
| `BOM` | Bill of Materials — complete parts list with quantities and prices |
| `FDM` / `PLA` / `STL` | 3D printing (fused filament); common rigid plastic; 3D mesh file format |
| `Cycloidal gearbox` | Compact multi-tooth 3D-printable reducer with low slop and strong shock resistance |
| `Backlash` (`rad`) | Tiny wiggle/slop inside a gearbox when reversing direction |
| `AS5600` | 12-bit magnetic rotary angle encoder (`0.088°` steps, non-contact) |
| `B-G431B-ESC1` | Ready-made STM32G4 motor driver board with FOC + CAN support |
| `IMU` (`BNO085`) | Inertial Measurement Unit with built-in 3D quaternion orientation fusion |
| `CAN 2.0` (`1 Mbps`) | Noise-proof twisted-pair robot network linking joints with 2 signal wires |
| `EMI` | Electromagnetic Interference — electrical noise created by switching motors |
| `6S LiPo` (`Wh`, `C-rate`) | 6-cell lithium-polymer battery (`22.2 V` nom); energy in watt-hours; burst-current rating |
| `CoM` | Center of Mass — average balance point of the whole robot |
| `μ` | Surface friction coefficient (`0.4` slippery tile → `1.2` grippy rubber) |
| `Kp / Kd` | Joint proportional (stiffness) and derivative (damping) control gains |
| `p99` | 99th percentile — worst typical peak load, excluding rare 1% glitches |
| `τ = m · g · r` | Gravity torque (`mass × 9.81 m/s² × horizontal lever arm`) |
| `I²R` | Heat power wasted inside motor wire resistance |
| `SO-101` / `lerobot` | Affordable starter desktop robot arm + Hugging Face robot-learning library |

---

## 5. Next Module

← [[SO-ARM100 & SO-101 Build]]  |  **Loop back:** [[02. Capstone Progression (Sim to Humanoid)]] — Return to your portfolio roadmap and track every milestone live.
