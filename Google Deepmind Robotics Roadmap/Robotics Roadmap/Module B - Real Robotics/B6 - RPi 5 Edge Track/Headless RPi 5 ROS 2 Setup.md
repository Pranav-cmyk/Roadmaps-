# Headless RPi 5 ROS 2 Setup (Over SSH)

*1-Week Module · Module B6 — RPi 5 Edge Track · Goal: Bring up a headless Ubuntu 24.04 + ROS 2 Jazzy Raspberry Pi 5 and verify cross-machine DDS comms with your LOQ.*

---

## 1. Introduction

A USB-booted, **headless** (no monitor/keyboard) **Raspberry Pi 5** acts as your onboard robot computer—a low-cost stand-in for a humanoid's torso Jetson or NUC. This module sets up **ROS 2 Jazzy** on it and verifies multi-machine communication with your LOQ laptop over **`DDS`**.

**How this builds toward Sim → Humanoid:** Every real humanoid splits compute between an offboard workstation/laptop (for heavy planning, training, and dashboards) and a headless onboard computer tucked inside the torso. Mastering SSH bring-up, `ROS_DOMAIN_ID` discovery, `CycloneDDS` unicast fallback, and thermal monitoring on an RPi 5 gives you the exact networking foundation you will later use on a Jetson or mini PC inside your humanoid.

---

## 2. Quickstart — Jump Straight to What We're Building

Before diving into the install steps, here is the 3-line check that proves your LOQ and headless RPi 5 share a live ROS 2 DDS bus over your LAN:

```bash
export ROS_DOMAIN_ID=42   # add to ~/.bashrc on BOTH LOQ and RPi 5
ros2 run demo_nodes_cpp talker    # terminal 1 (LOQ)
ros2 run demo_nodes_cpp listener  # terminal 2 (RPi 5 over SSH)
```

*Expected output on the Pi:* `I heard: [Hello World: 1]`, `I heard: [Hello World: 2]`, …

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [ROS 2 Jazzy Documentation](https://docs.ros.org/en/jazzy/index.html)

#### Day 1 (~40 min) — Headless Jazzy Install

- [ ] Watch [ROS 2 Jazzy on RPi 5](https://www.youtube.com/watch?v=Vl9tkUv7Y7o) (or [Docker RPi Setup](https://www.youtube.com/watch?v=03wKo-riJlA))
- [ ] Browse [ROS 2 Jazzy Docs](https://docs.ros.org/en/jazzy/index.html)
- [ ] Complete **Ex 1** (`ros2 doctor` / `topic list` works via SSH)

> **Why it matters:** Sourcing `setup.bash`, matching `ROS_DOMAIN_ID=42`, and installing slim `ros-jazzy-ros-base` gives you a clean, reproducible onboard computer with zero desktop bloat.

**Try it:**

- [ ] **Ex 1 (Install ROS 2 on RPi 5):** Run ROS 2 Jazzy natively (Ubuntu 24.04) or in a Docker container on your USB-booted RPi 5 over SSH.

> **Solution (Solution — Ex 1):** [[Headless RPi 5 ROS 2 Setup — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~55 min) — ROS 2 Foundations (Part 1) & Multi-Machine Ping

- [ ] Watch [ROS 2 on RPi](https://www.youtube.com/watch?v=8aoFndU7jos)
- [ ] Watch **Part 1 (0:00–0:55)** of [Learn ROS 2 (2h 37m)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) *(split into 3 ≤55 min sessions)*
- [ ] Complete **Ex 2** (`talker`/`listener` across machines)

> **Why it matters:** Many Wi-Fi routers silently drop multicast packets; knowing how to switch to a `CycloneDDS` unicast peer XML saves hours of debugging later.

**Try it:**

- [ ] **Ex 2 (Cross-Machine Ping):** Run `talker` on LOQ and `listener` on RPi 5 (and vice versa). If multicast (Wi-Fi auto-discovery) fails over Wi-Fi, configure `CYCLONEDDS_URI` or connect with an Ethernet cable!

> **Solution (Solution — Ex 2):** [[Headless RPi 5 ROS 2 Setup — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~55 min) — ROS 2 Foundations (Part 2)

- [ ] Watch **Part 2 (0:55–1:50)** of [Learn ROS 2 (2h 37m)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) *(topics, nodes, services & DDS discovery)*
- [ ] Practice `ros2 node list`, `ros2 topic list`, and `ros2 topic echo` over SSH while `talker`/`listener` run.

> **Why it matters:** Being fluent with ROS 2 CLI introspection lets you verify whether a sensor or controller node is actually alive without needing a monitor attached to the robot.

#### Day 4 (~50 min) — ROS 2 Foundations (Part 3) & Thermals

- [ ] Watch **Part 3 (1:50–2:37)** of [Learn ROS 2 (2h 37m)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) *(finishing the DDS/discovery workflow)*
- [ ] Complete **Ex 3** (load/temp baseline on the Pi)

> **Why it matters:** Checking CPU temperature and `get_throttled=0x0` before running heavy controllers ensures your robot won't silently slow down or brown out from overheating or a weak USB power supply.

**Try it:**

- [ ] **Ex 3 (Resource Check):** Monitor CPU%, RAM, and CPU temp (`vcgencmd measure_temp`) on the Pi while running your ROS 2 node with `htop`.

> **Solution (Solution — Ex 3):** [[Headless RPi 5 ROS 2 Setup — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 5 (~25 min) — Weekly Checkpoint & Hardening

- [ ] Confirm `ROS_DOMAIN_ID=42` and `source /opt/ros/jazzy/setup.bash` persist in `~/.bashrc` across a reboot.
- [ ] Verify SSH login + `ros2 topic list` works cleanly from your LOQ with zero monitor attached.

> **Why it matters:** A headless onboard computer that survives a reboot and reconnects automatically is the minimum bar for real robot field testing.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Headless` | Running a computer without a monitor, keyboard, or mouse—controlled completely remotely |
| `SSH` | **Secure Shell**: encrypted remote terminal login over your local network |
| `USB-booted` | Booting Ubuntu from a fast USB SSD instead of a slow, easily corrupted microSD card |
| `Jetson` / `NUC` | Small onboard computers used inside real robots (NVIDIA Jetson / Intel NUC) |
| `ROS 2 Jazzy` | Standard robotics middleware release (2024 LTS) pairing well with Ubuntu 24.04 |
| `ros-jazzy-ros-base` | Minimal command-line ROS 2 install without heavy desktop GUI packages |
| `setup.bash` | Environment script sourced in `~/.bashrc` so your terminal finds `ros2` commands |
| `DDS` | **Data Distribution Service**: peer-to-peer networking layer ROS 2 uses to discover nodes automatically |
| `ROS_DOMAIN_ID` | Numeric group ID (e.g. `42`) isolating your robots; machines must share the same ID to see each other |
| `LAN` | Local Area Network (your home Wi-Fi router or Ethernet switch) |
| `Multicast` | Network broadcast method DDS uses by default for auto-discovery (some Wi-Fi routers drop it!) |
| `Unicast` / `CycloneDDS` | Direct IP-to-IP DDS fallback (`CYCLONEDDS_URI`) when Wi-Fi blocks multicast discovery |
| `RMW_IMPLEMENTATION` | ROS 2 setting choosing which DDS driver to use (e.g. `rmw_cyclonedds_cpp`) |
| `ARM64` | 64-bit ARM CPU architecture used by Raspberry Pi 5 |
| `Docker` (`--net=host --ipc=host`) | Container option sharing the host's network/memory so ROS 2 DDS discovery still works |
| `talker` / `listener` | Built-in ROS 2 test nodes sending and receiving `"Hello World"` messages |
| `vcgencmd measure_temp` / `get_throttled` | RPi commands checking CPU temperature (`45–62°C` healthy) and power/thermal throttling (`0x0` = none) |
| `htop` / `loadavg` | Live terminal monitors for CPU%, RAM usage, and system load |

---

## 5. Next Module

← [[Gemini Robotics SDK & Frontier VLAs]]  |  **Next:** [[Distributed LOQ-to-RPi5 Bridge]] — Close a real distributed control loop between MuJoCo on your LOQ and the Pi.
