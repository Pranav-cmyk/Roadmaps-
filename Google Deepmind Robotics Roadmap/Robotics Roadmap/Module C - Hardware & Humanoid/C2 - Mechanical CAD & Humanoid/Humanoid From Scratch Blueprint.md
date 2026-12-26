# Humanoid From Scratch Blueprint

> **Your Endgame Milestone** — combine **all of Module A + B + C** into building a real bipedal humanoid once funded!

## Step-by-Step Build Path (Don't Skip Steps!)

1. **Free Today:** Study `berkeley-humanoid-lite` CAD/URDF/MJCF & train a walking policy on it in **MuJoCo / Isaac Lab**.
2. **Milestone 1 (~$120):** Build **SO-101** arm → master real servos, calibration & `lerobot` VLA deployment.
3. **Milestone 2 (~$300–$500):** Build a **single 3-DOF BLDC leg** mounted on a vertical rail/boom (using **SimpleFOC**) → jump/squat in real life safely!
4. **Milestone 3 (Full Budget):** Scale to a full bipedal robot (**Berkeley Humanoid Lite** BOM or custom design) running your own sim-to-real RL walking controller + VLM/VLA brain!

**Read / clone:** [Berkeley Humanoid Lite (`HybridRobotics/berkeley-humanoid-lite`)](https://github.com/hybridrobotics/berkeley-humanoid-lite) *(sub-$5k open-source humanoid, 3D-printed gearboxes!)* · [Berkeley Humanoid Lite Assets (Onshape → URDF/MJCF/USD)](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets) · [MuJoCo Menagerie (`google-deepmind/mujoco_menagerie`)](https://github.com/google-deepmind/mujoco_menagerie) *(Unitree G1)*

### Daily milestones

- [ ] **Day 1 (~45 min) — Whole-Body Dynamics & Sim-to-Real:** Watch [MIT 6.832 Underactuated Robotics — Lecture 1](https://www.youtube.com/watch?v=VeEqtTgDXFc) and [How Robots Can Backflip with RL (Sim-to-Real)](https://www.youtube.com/watch?v=cWSTqbt5dyg).
	- **Learn specifically:** Why legged locomotion is underactuated and hybrid (contact switching), and how domain randomization bridges simulation physics to noisy real motors/floors.
	- **Done when:** You can list the exact randomization ranges and pass/fail gates in **Ex 2** before touching hardware.
- [ ] **Day 2 (~45 min) — Actuator Electronics & PCB Step-Up:** Watch the architecture/power sections of [FOC on STM32 From Scratch](https://www.youtube.com/watch?v=AmS22zwl2EA) and skim [Phil's Lab #65 — KiCad STM32 PCB Design](https://www.youtube.com/watch?v=aVUqaB0IMh4).
	- **Learn specifically:** How one compact joint module unifies BLDC motor + FOC driver + magnetic encoder + CAN transceiver into a 2-cable (power + CAN) daisy-chainable actuator.
	- **Done when:** You understand every electronics row of the `berkeley-humanoid-lite` BOM in **Ex 1**.
- [ ] **Day 3 (~45 min) — Dissect the Open-Source Humanoid:** Clone [`HybridRobotics/berkeley-humanoid-lite`](https://github.com/hybridrobotics/berkeley-humanoid-lite) and [`Berkeley-Humanoid-Lite-Assets`](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets) (plus compare hip/ankle mass distribution against Unitree G1 in [`mujoco_menagerie`](https://github.com/google-deepmind/mujoco_menagerie)).
	- **Learn specifically:** Mass (`16 kg`), height (`0.8 m`), 22 actuated DoFs (`10× 6512` legs + `12× 5010` arms), cycloidal gear efficiency/stiffness tradeoffs, and why every component is off-the-shelf + 200 mm³ FDM-printable.
	- **Done when:** You complete **Ex 1**'s full BOM table and sanity-check gravity torque on a single bent leg!

### Try it — Do Step 1 Right Now for ₹0

- [ ] **Ex 1 (Dissect the BOM):** Clone `berkeley-humanoid-lite` and list its motor KV, gearbox ratio, IMU, and onboard compute board — *why* did UC Berkeley pick each part?

> [!check]- Solution — Ex 1
> **Verified `Berkeley Humanoid Lite` Architecture & BOM** (`16 kg`, `0.8 m` tall, `22` actuated DoFs + `2` grippers; `$4,312` US / `$3,236` CN):
>
> | Subsystem | Exact Part Chosen | Cost (US / CN) | *Why* UC Berkeley Picked It |
> |---|---|---|---|
> | **Leg Actuators (×10)** | **6512 module**: MAD Components **`M6C12` `150 KV`** BLDC drone motor (`6811ZZ` bearing) | `$188 / $157` ea (`$1,880 / $1,563` total) | Low KV = high torque per amp at `24 V` (`6S`); widely stocked drone motors avoid custom windings |
> | **Arm Actuators (×12)** | **5010 module**: **`5010`** BLDC drone motor | `$136 / $94` ea (`$1,632 / $1,130` total) | Smaller, lighter arms reduce hip/knee inertia & total BOM cost |
> | **Gearbox (in every joint)** | **3D-printed PLA cycloidal reducer** (`~90%` efficiency, `~319.5 Nm/rad` stiffness, `<0.023 rad` max backlash) | `$3–$4 / $1` ea (printed on `200×200×200 mm` FDM!) | Shares load across *multiple* teeth (survives FDM plastic far better than spur/planetary) & swaps cheaply if broken |
> | **Motor Driver (×22)** | **`B-G431B-ESC1`** (STM32G4 FOC board) | `$19 / $23` ea | Off-the-shelf at Mouser/DigiKey with STM32G4 hardware math & built-in CAN transceiver |
> | **Position Encoder (×22)** | **`AS5600`** 12-bit magnetic encoder | `$3 / $1` ea | `0.088°` resolution, zero-contact wear, dirt-proof inside 3D-printed housing |
> | **IMU** | **`BNO085`** (cellphone-grade 9-DOF, USB via Arduino) | `$13 / $12` | Onboard quaternion fusion offloads host CPU; dirt-cheap vs `$500+` industrial IMUs |
> | **Onboard Compute** | **Intel N95 mini PC** (torso center) + 4× USB-CAN adapters | `$129 + $68` US | Runs `25 Hz` PPO locomotion policy + `250 Hz` comms on x86 Linux with zero Jetson markup |
> | **Fieldbus** | **4× `1 Mbps` CAN 2.0 buses** (1 per limb, up to 64 nodes/bus) | Included above | Differential twisted pair survives BLDC EMI & makes limb reconfiguration plug-and-play |
> | **Battery** | **`6S 4000 mAh` LiPo** (`22.2 V` nom → **`88.8 Wh`**) | `$70 / $81` | Gives `~30 min` runtime (`~178 W` average load) at high burst C-rate |
> | **Structure** | Aluminum extrusions (torso) + FDM PLA prints (all limbs) | `$39 + $200` US | Stiff spine carries compute/battery; limbs stay modular, light, and field-repairable |
>
> **Quick torque sanity check:** At `16 kg`, supporting the full body on 1 bent leg at a `0.15 m` horizontal knee moment arm takes $\tau = 16 \times 9.81 \times 0.15 = \mathbf{23.5\text{ Nm}}$ (`11.8 Nm/leg` in a two-leg squat). Their `6512` cycloidal actuators comfortably keep walking within **`~30%`** of peak torque limit — proving room to scale up to adult-sized carbon-fiber legs later! *(Check exact gear ratio & updated STLs directly inside your cloned `berkeley-humanoid-lite` / `Berkeley-Humanoid-Lite-Assets` repo since community revisions evolve.)*

- [ ] **Ex 2 (Sim-First Design Rule):** Never order a single frame part until your *exact* CAD/URDF model walks stably across uneven ground inside **MuJoCo / Isaac Lab** with randomized mass & pushes!

> [!check]- Solution — Ex 2
> **Pre-Purchase Sim-to-Real Validation Checklist (Export Onshape → URDF/MJCF → MuJoCo / Isaac Lab):**
>
> **1. Domain Randomization Ranges (must stay upright across ALL simultaneous variations):**
>
> | Physical Parameter | Randomization Range | Real-World Failure It Catches |
> |---|---|---|
> | Link masses & torso payload | `±20%` (`CoM` offset `±3 cm`) | Wrong battery weight / printed infill variance |
> | Ground friction $\mu$ | `[0.4, 1.2]` | Tile/carpet/concrete slip transitions |
> | Joint Kp / Kd & torque cap | `±15%` gains, `±10%` torque | Motor heating drift & battery voltage sag |
> | Action / sensor latency | `5–25 ms` (1–5 ticks) | USB-CAN + Python scheduling jitter |
> | External impulse pushes | `0.5–1.0 m/s` random XY velocity kicks every `3–5 s` | Accidental bumps & uneven-step recovery |
> | Floor height & slope | `±3–5 cm` bumps, `±8°` ramps | Real-world cracks, rugs, outdoor curbs |
>
> **2. Quantitative Pass/Fail Gate (run 1,000 parallel envs or 100 sequential rollouts):**
> - **Fall rate:** `< 2%` over `20 s` episodes across randomized rough terrain + pushes.
> - **Peak torque margin:** `99th-percentile` knee/hip torque **`< 70%`** of real actuator peak limit (never train a policy that rides saturation 100% of the time!).
> - **Peak joint velocity:** `< 80%` of loaded motor no-load speed at `22.2 V` nominal battery voltage.
> - **Self-collision check:** `0` frame/foot interpenetrations during full turning, crouching, and recovery gaits.
> - **Power budget check:** Mean mechanical + copper ($I^2R$) power over walking cycle matches your battery sizing target (`~180–250 W` for a 15–16 kg biped).
>
> **Rule:** If *any* gate fails, edit CAD/gear ratio/link lengths in **Onshape for ₹0** and re-run — never try to "fix" an undersized knee motor after ordering 10 actuators!

---

← [[SO-ARM100 & SO-101 Build]]  |  **Loop back:** [[02. Capstone Progression (Sim to Humanoid)]] — Return to your portfolio roadmap and track every milestone live.
