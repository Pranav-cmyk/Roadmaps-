# Headless RPi 5 ROS 2 Setup (Over SSH)

Your **Raspberry Pi 5** (USB-booted, SSH headless) is your exact stand-in for an onboard robot computer (just like a Jetson/NUC inside a humanoid torso!). Mastering headless deployment + networking is essential systems engineering.

### Single-Machine vs Distributed DDS

When two ROS 2 nodes share the same Wi-Fi/Ethernet LAN and the same `ROS_DOMAIN_ID`, they discover each other automatically over **DDS** — no hardcoded IP addresses required!
```bash
# On BOTH LOQ and RPi 5 (~/.bashrc):
export ROS_DOMAIN_ID=42
```

**Read / clone:** [ROS 2 Jazzy Documentation](https://docs.ros.org/en/jazzy/index.html)

### Watch & learn

1. **Exact RPi 5 Guide:** Follow [How to Correctly Install ROS 2 Jazzy on Raspberry Pi 5 and Linux Ubuntu](https://www.youtube.com/watch?v=Vl9tkUv7Y7o) (or the [Docker-based RPi ROS setup](https://www.youtube.com/watch?v=03wKo-riJlA) if you prefer containers).
2. **Core ROS 2 Companion:** Keep Kevin Wood's [Learn ROS 2: Beginner to Advanced (2h 37m)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) handy alongside [Getting Started with ROS 2 on Raspberry Pi](https://www.youtube.com/watch?v=8aoFndU7jos).

### Try it

- [ ] **Ex 1 (Install ROS 2 on RPi 5):** Run ROS 2 Jazzy natively (Ubuntu 24.04) or in a Docker container on your USB-booted RPi 5 over SSH.
- [ ] **Ex 2 (Cross-Machine Ping):** Run `talker` on LOQ and `listener` on RPi 5 (and vice versa). If multicast fails over Wi-Fi, configure `CYCLONEDDS_URI` or connect with an Ethernet cable!
- [ ] **Ex 3 (Resource Check):** Monitor CPU%, RAM, and CPU temp (`vcgencmd measure_temp`) on the Pi while running your ROS 2 node with `htop`.

---

← [[Gemini Robotics SDK & Frontier VLAs]]  |  **Next:** [[Distributed LOQ-to-RPi5 Bridge]] — Close a real distributed control loop between MuJoCo on your LOQ and the Pi.
