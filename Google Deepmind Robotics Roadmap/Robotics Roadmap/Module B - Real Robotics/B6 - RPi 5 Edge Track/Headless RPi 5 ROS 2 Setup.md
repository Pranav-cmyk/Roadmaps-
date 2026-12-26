# Headless RPi 5 ROS 2 Setup (Over SSH)

Your **Raspberry Pi 5** (USB-booted, SSH headless) is your exact stand-in for an onboard robot computer (just like a Jetson/NUC inside a humanoid torso!). Mastering headless deployment + networking is essential systems engineering.

### Single-Machine vs Distributed DDS

When two ROS 2 nodes share the same Wi-Fi/Ethernet LAN and the same `ROS_DOMAIN_ID`, they discover each other automatically over **DDS** — no hardcoded IP addresses required!
```bash
# On BOTH LOQ and RPi 5 (~/.bashrc):
export ROS_DOMAIN_ID=42
```

**Read / clone:** [ROS 2 Jazzy Documentation](https://docs.ros.org/en/jazzy/index.html)

### Daily milestones

- [ ] **Day 1 (~40 min) — Headless ROS 2 Jazzy Install:** Follow [How to Correctly Install ROS 2 Jazzy on Raspberry Pi 5 and Linux Ubuntu](https://www.youtube.com/watch?v=Vl9tkUv7Y7o) (or the [Docker-based RPi ROS setup](https://www.youtube.com/watch?v=03wKo-riJlA) if keeping the host OS minimal) alongside the [ROS 2 Jazzy Documentation](https://docs.ros.org/en/jazzy/index.html).
	- **Learn specifically:** Sourcing `/opt/ros/jazzy/setup.bash`, setting `ROS_DOMAIN_ID=42` identically on both hosts, and choosing `ros-jazzy-ros-base` on headless ARM64.
	- **Done when:** You finish **Ex 1** and `ros2 doctor` / `ros2 topic list` works over SSH.
- [ ] **Day 2 (~40 min) — Multi-Machine DDS & Thermal Health:** Watch [Getting Started with ROS 2 on Raspberry Pi](https://www.youtube.com/watch?v=8aoFndU7jos) and skim the DDS/discovery chapter of Kevin Wood's [Learn ROS 2: Beginner to Advanced (2h 37m)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw).
	- **Learn specifically:** Why consumer Wi-Fi routers often drop UDP multicast packets and how CycloneDDS unicast peer XML bypasses that cleanly.
	- **Done when:** You finish **Ex 2** (LOQ ↔ RPi 5 talker/listener) and **Ex 3** (CPU/RAM/temp check under load).

### Try it

- [ ] **Ex 1 (Install ROS 2 on RPi 5):** Run ROS 2 Jazzy natively (Ubuntu 24.04) or in a Docker container on your USB-booted RPi 5 over SSH.

> [!check]- Solution — Ex 1
> **Option A — Native Ubuntu 24.04 (ARM64) over SSH:**
> ```bash
> sudo apt update && sudo apt install -y locales software-properties-common curl
> sudo locale-gen en_US en_US.UTF-8
> sudo add-apt-repository universe
> sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
>   -o /usr/share/keyrings/ros-archive-keyring.gpg
> echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] \
>   http://packages.ros2.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" \
>   | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
> sudo apt update && sudo apt install -y ros-jazzy-ros-base ros-jazzy-demo-nodes-cpp ros-jazzy-rmw-cyclonedds-cpp
>
> echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
> echo "export ROS_DOMAIN_ID=42" >> ~/.bashrc
> source ~/.bashrc
> ```
> **Option B — Docker (zero host clutter):**
> ```bash
> docker run -it --rm --net=host --ipc=host -e ROS_DOMAIN_ID=42 ros:jazzy-ros-base bash
> ```
> **Verify:** `ros2 --help` prints available CLI verbs and `printenv ROS_DOMAIN_ID` outputs `42`.

- [ ] **Ex 2 (Cross-Machine Ping):** Run `talker` on LOQ and `listener` on RPi 5 (and vice versa). If multicast fails over Wi-Fi, configure `CYCLONEDDS_URI` or connect with an Ethernet cable!

> [!check]- Solution — Ex 2
> First test automatic DDS discovery (run on both machines):
> ```bash
> # On LOQ:
> export ROS_DOMAIN_ID=42
> ros2 run demo_nodes_cpp talker
>
> # On RPi 5 (via SSH):
> export ROS_DOMAIN_ID=42
> ros2 run demo_nodes_cpp listener
> ```
> **If Wi-Fi blocks multicast** (listener prints nothing), save `~/cyclonedds.xml` on both hosts with each machine's LAN IP (example: LOQ `192.168.1.10`, RPi 5 `192.168.1.20`):
> ```xml
> <CycloneDDS>
>   <Domain>
>     <General>
>       <AllowMulticast>false</AllowMulticast>
>     </General>
>     <Discovery>
>       <Peers>
>         <Peer Address="192.168.1.10"/>
>         <Peer Address="192.168.1.20"/>
>       </Peers>
>     </Discovery>
>   </Domain>
> </CycloneDDS>
> ```
> Then export on both hosts and retry `talker`/`listener`:
> ```bash
> export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
> export CYCLONEDDS_URI=file://$HOME/cyclonedds.xml
> ```
> **Expected output:** RPi 5 immediately prints `I heard: [Hello World: 1]`, `[2]`, `[3]`… then swap roles to confirm bidirectional traffic!

- [ ] **Ex 3 (Resource Check):** Monitor CPU%, RAM, and CPU temp (`vcgencmd measure_temp`) on the Pi while running your ROS 2 node with `htop`.

> [!check]- Solution — Ex 3
> Quick one-shot check alongside `htop`:
> ```bash
> # Terminal 1: interactive monitor
> htop
>
> # Terminal 2: log CPU%, RAM%, temp, and throttling flags every 1s for 15s
> for i in $(seq 1 15); do
>   TEMP=$(vcgencmd measure_temp 2>/dev/null || awk '{printf "temp=%.1f'\''C", $1/1000}' /sys/class/thermal/thermal_zone0/temp)
>   THROT=$(vcgencmd get_throttled 2>/dev/null || echo "throttled=n/a")
>   MEM=$(free -h | awk '/Mem:/ {print $3 "/" $2}')
>   LOAD=$(cut -d' ' -f1-3 /proc/loadavg)
>   echo "$(date +%H:%M:%S) | $TEMP | $THROT | RAM=$MEM | load=$LOAD"
>   sleep 1
> done
> ```
> **Healthy baseline:** `temp=45–62°C` (active cooler keeps it `< 65°C`), `throttled=0x0` (zero under-voltage or thermal throttling), idle `talker`/`listener` uses `< 5%` CPU and `< 60 MB` RAM!

---

← [[Gemini Robotics SDK & Frontier VLAs]]  |  **Next:** [[Distributed LOQ-to-RPi5 Bridge]] — Close a real distributed control loop between MuJoCo on your LOQ and the Pi.
