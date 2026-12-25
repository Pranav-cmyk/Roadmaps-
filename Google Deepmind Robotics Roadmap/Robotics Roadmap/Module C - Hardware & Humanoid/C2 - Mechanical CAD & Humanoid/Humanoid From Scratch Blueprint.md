# Humanoid From Scratch Blueprint

> **Your Endgame Milestone** — combine **all of Module A + B + C** into building a real bipedal humanoid once funded!

## Step-by-Step Build Path (Don't Skip Steps!)

1. **Free Today:** Study `berkeley-humanoid-lite` CAD/URDF/MJCF & train a walking policy on it in **MuJoCo / Isaac Lab**.
2. **Milestone 1 (~$120):** Build **SO-101** arm → master real servos, calibration & `lerobot` VLA deployment.
3. **Milestone 2 (~$300–$500):** Build a **single 3-DOF BLDC leg** mounted on a vertical rail/boom (using **SimpleFOC**) → jump/squat in real life safely!
4. **Milestone 3 (Full Budget):** Scale to a full bipedal robot (**Berkeley Humanoid Lite** BOM or custom design) running your own sim-to-real RL walking controller + VLM/VLA brain!

**Read / clone:** [Berkeley Humanoid Lite (`HybridRobotics/berkeley-humanoid-lite`)](https://github.com/hybridrobotics/berkeley-humanoid-lite) *(sub-$5k open-source humanoid, 3D-printed gearboxes!)* · [Berkeley Humanoid Lite Assets (Onshape → URDF/MJCF/USD)](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets) · [MuJoCo Menagerie (`google-deepmind/mujoco_menagerie`)](https://github.com/google-deepmind/mujoco_menagerie) *(Unitree G1)*

### Watch & learn

1. **Full-Stack Humanoid Control View:** Combine [MIT 6.832 Underactuated Robotics — Lecture 1](https://www.youtube.com/watch?v=VeEqtTgDXFc), [How Robots Can Backflip with RL (Sim-to-Real)](https://www.youtube.com/watch?v=cWSTqbt5dyg), and [FOC on STM32 From Scratch](https://www.youtube.com/watch?v=AmS22zwl2EA) — those three lectures bridge software policy, sim-to-real, and actuator electronics into one mental model.
2. **PCB Step-Up:** Bookmark [Phil's Lab #65 — KiCad STM32 PCB Design](https://www.youtube.com/watch?v=aVUqaB0IMh4) for designing custom joint/IMU carrier boards.

### Try it — Do Step 1 Right Now for ₹0

- [ ] **Ex 1 (Dissect the BOM):** Clone `berkeley-humanoid-lite` and list its motor KV, gearbox ratio, IMU, and onboard compute board — *why* did UC Berkeley pick each part?
- [ ] **Ex 2 (Sim-First Design Rule):** Never order a single frame part until your *exact* CAD/URDF model walks stably across uneven ground inside **MuJoCo / Isaac Lab** with randomized mass & pushes!

---

← [[SO-ARM100 & SO-101 Build]]  |  **Loop back:** [[02. Capstone Progression (Sim to Humanoid)]] — Return to your portfolio roadmap and track every milestone live.
