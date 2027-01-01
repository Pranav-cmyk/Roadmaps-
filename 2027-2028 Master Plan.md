# Roadmap Master Plan — January 2027 to June 2028

**Aim:** Become someone who can take a robot from CAD → simulation → real hardware, build your own LLMs and VLAs, and work professionally as a Full Stack AI Developer. *No artificial deadline — gates matter more than dates.*

**Hardware:** Lenovo LOQ (RTX 4060), webcam, Raspberry Pi 5 (8 GB). Pi camera optional.

---

## 1. Weekly Rhythm (6 h/day · 6 days study, 1 day rest)

| Block | Daily | Weekly | Focus |
|---|---|---|---|
| **Robotics build** | 2.5 h | 15 h | Current phase project & hardware |
| **LLM/VLA & theory** | 1.25 h | 7.5 h | Section 3B + pen-and-paper derivations |
| **Full Stack AI** | 1.5 h | 9 h | Section 3C (`SCARF` flagship + `Con-Fin-Ops` MVP) |
| **DSA & C++** | 0.5 h | 3 h | 3 problems/week, 1 also in C++ |
| **Lab notebook** | 0.25 h | 1.5 h | See [[TEMPLATE\|Lab Notebook Template]] |
| **Total** | **6 h** | **36 h** | |

- **Split the day:** e.g. 3 h before coaching (theory → build) + 3 h after (other projects, DSA, log).
- **Bad day rule:** 2 h robotics build + log. Skip the rest — no guilt, no "catching up".
- **Every 8th week:** Zero new material. Fix, document, and rest.
- **Startup work:** One active feature at a time across both startups. Move robotics dates before sacrificing sleep.

---

## 2. The 8 Rules for Intuition & Rigour

1. **Predict first.** Write what you expect and why before running.
2. **Derive small.** Solve the 1-joint / 2-link case by hand before trusting a library.
3. **Build, then import.** Write PID, Kalman filter, IK, and PPO once yourself.
4. **Change one thing.** Keep everything else fixed.
5. **3+ random seeds** for learning results, showing the spread.
6. **Break it on purpose.** Inject latency, noise, wrong mass, or low friction.
7. **Try 30 min before opening a solution** (`solutions/` folder), then close it and rewrite from memory.
8. **Teach it on Sunday.** Record a 5-min explanation without notes.

*(Copy [[TEMPLATE|lab-notebook/TEMPLATE.md]] for every experiment.)*

---

## 3. Structural Decisions Applied

| Area | New Standard |
|---|---|
| **Structure** | Phases with **pass/fail gates** (dates are targets) |
| **Focus** | **One active robotics phase** at a time |
| **ROS 2** | **Jazzy in Docker** (supported to May 2029) as the pinned container; move to Lyrical when packages support it |
| **MuJoCo Playground** | **Playground 1.0** uses **PyTorch + RSL-RL** (0.2 used JAX) — follow current quickstart |
| **JAX** | Added in **Phase 3** (`[[JAX (jit, grad, vmap)]]`) |
| **Isaac Sim / Lab** | **Deferred** — MuJoCo covers Phases 0–5 |
| **TAPNet / Depth / Open X** | **Optional side quests** |
| **Nav2 & SLAM** | **Deferred** — mobile robots; balance & walking come first |
| **ESP32 / KiCad / Motors** | Grouped into **Phase 6** |
| **Con-Fin-Ops extras** | Hardware, WhatsApp voice, DPDP, BIM moved to [[confinops-backlog]] |
| **Exercise solutions** | Separated into `Google Deepmind Robotics Roadmap/solutions/` & `Full Stack Developer Roadmap/solutions/` |

---

## 3A. First CAD → Sim → Real Loop (Mar–May 2027)

**Project:** A **pan-tilt head** that follows your body during a set (alongside Phases 1–2).

1. **CAD:** Brackets in [Onshape](https://www.onshape.com/) for two hobby servos.
2. **Sim:** MJCF model in MuJoCo; tune control.
3. **Build:** 3D print at college lab / makerspace / print service.
4. **Electronics:** Pi 5 + PCA9685 servo driver + **separate 5 V supply with shared ground** *(never power servos from the Pi)*.
5. **Software:** Camera + pose detection + ROS 2 Jazzy nodes + controller.
6. **Compare:** Send the same step command to sim & real, plot both, inject measured delay & speed limit into sim.

**Gate:** Smooth tracking + plot comparing sim vs real before and after tuning.

---

## 3B. Your Own LLM → Your Own VLA

| When | Build | Gate |
|---|---|---|
| **Feb–Mar 2027** | `micrograd` + small MLP | Gradients match numerical check |
| **Apr–May** | Tokenizer, attention & tiny GPT | Trains cleanly; explain every tensor shape |
| **Jun–Aug** | Small GPT + KV cache + evals + LoRA fine-tune | Before/after results on fixed test set |
| **Sep–Dec** | Mini-VLA (image + text → actions in sim) | Beats random & scripted baselines |
| **2028** | Fine-tune SmolVLA with LeRobot (+ real arm if funded) | Success rate over 20+ trials w/ failure types |

**Resources:** [Karpathy Zero to Hero](https://karpathy.ai/zero-to-hero.html) · [LLMs from Scratch (Raschka)](https://github.com/rasbt/LLMs-from-scratch) · [Stanford CS336](https://cs336.stanford.edu/) · [nanochat](https://github.com/karpathy/nanochat) · [SmolVLA paper](https://arxiv.org/pdf/2506.01844) · [LeRobot](https://github.com/huggingface/lerobot)

---

## 3C. Full Stack AI Developer Track (`SCARF` Flagship)

| When | Ship | Proof |
|---|---|---|
| **Jan–Mar 2027** | Solid core: auth, tests, CI, deploy | Live demo + passing tests |
| **Apr–Jun** | AI coaching assistant (consent + strict access control) | 50+ eval questions + cost & latency |
| **Jul–Sep** | Phase 0 AI Rep Judge as a product feature | Accuracy report + user feedback |
| **Oct–Dec** | Monitoring, fallbacks, rate limits, backups | Short architecture write-up |

*(Have a coach review anything the assistant tells clients about training or injuries.)*

**Positioning:** *"Full Stack AI Developer who also builds robots."* Two CVs built from the same real repos; 1 write-up/month.

---

## 4. Robotics Phases & Pass/Fail Gates

| Phase | Dates (Target) | Fun Project | Gate |
|---|---|---|---|
| **Phase 0: Reset** | 4–31 Jan 2027 | **AI calisthenics rep judge** (MediaPipe Pose + webcam) | Demo video + human vs program precision/recall table on unseen clips |
| **Phase 1: Frames & Kinematics** | Feb–Mar 2027 | **Digital twin** (webcam drives simulated humanoid arms) | 3-link Jacobian by hand matches numerically; no joint-limit blow-ups |
| **Phase 2: Dynamics & Control** | Apr–May 2027 | **Balance lab** (PID vs LQR vs MPC + Kalman filter) | Single plot: recovery from same push across all 3 controllers + max surviving push |
| **Phase 3: RL + JAX** | Jun–Aug 2027 | **Stand then walk** (PPO, [[JAX (jit, grad, vmap)]], G1 in MuJoCo Playground) | Walking on 3 seeds, DR vs no-DR under identical pushes & friction changes |
| **Phase 4: Signature Project** | Sep–Oct 2027 | **Calisthenics on a humanoid** (retarget squat, lunge, push-up, stretch: handstand via [GMR](https://github.com/YanjieZe/GMR) + [mjlab](https://github.com/mujocolab/mjlab)) | Side-by-side video + per-joint tracking error + short paper-format report |
| **Phase 5: Humanoid Sim Design** | Nov 2027–Jan 2028 | Design biped leg (10 leg joints) in Onshape → MJCF ([Berkeley Humanoid Lite](https://github.com/hybridrobotics/berkeley-humanoid-lite) ref) | Stable walk in randomized sim within motor limits + priced BOM |
| **Phase 6: 1 Joint → 1 Leg** | Feb–Jun 2028 *(funded)* | Electronics safety → 1 actuator bench (CAN / [SimpleFOC](https://github.com/simplefoc/Arduino-FOC)) → sys-ID → 3-joint leg on rail | Sim vs real command tracking plot + tested emergency stop |
| **Phase 7: Full Build** | After Phase 6 *(funded)* | 2nd leg → torso/IMU → tether stand → weight shift → step → walk → arms | Never skip the tether |

---

## 5. Money Snapshot

| Stage | Est. Cost | When |
|---|---|---|
| Phases 0–5 | ₹0 (+ a few thousand ₹ for pan-tilt head) | 2027 |
| Optional [SO-101 arm](https://github.com/TheRobotStudio/SO-ARM100) | ~$120 *(verify local price + duty)* | After Phase 3 |
| Actuator bench & 1 leg | ~$300–$500 *(low estimate)* | Phase 6 |
| Full Humanoid Lite | ~$4,312 *(US parts ref)* | Phase 7 |

---

## 6. Monthly Review

- Did I pass the gate, or only watch videos?
- Can I explain the main idea without notes?
- What was my most wrong prediction?
- Did I sleep enough and keep my rest day?
- Was it fun? If not, what smaller project makes it fun again?
