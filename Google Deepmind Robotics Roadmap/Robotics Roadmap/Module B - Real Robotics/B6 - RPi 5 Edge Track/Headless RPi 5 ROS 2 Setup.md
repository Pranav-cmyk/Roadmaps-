# Headless RPi 5 ROS 2 Setup (Over SSH)

USB-booted, SSH-headless **Raspberry Pi 5** acts as your onboard robot computer (stand-in for a torso Jetson/NUC).

### Single-Machine vs Distributed DDS

Nodes on the same LAN + `ROS_DOMAIN_ID` auto-discover via **DDS** (no hardcoded IPs):
```bash
export ROS_DOMAIN_ID=42   # add to ~/.bashrc on BOTH LOQ and RPi 5
```

**Read / clone:** [ROS 2 Jazzy Documentation](https://docs.ros.org/en/jazzy/index.html)

### Daily milestones

- [ ] **Day 1 (~40 min) — Headless Jazzy Install:** [ROS 2 Jazzy on RPi 5](https://www.youtube.com/watch?v=Vl9tkUv7Y7o) (or [Docker RPi Setup](https://www.youtube.com/watch?v=03wKo-riJlA)), [ROS 2 Jazzy Docs](https://docs.ros.org/en/jazzy/index.html). *Focus:* `setup.bash`, matching `ROS_DOMAIN_ID=42`, `ros-jazzy-ros-base`. *Done:* **Ex 1** `ros2 doctor`/`topic list` works via SSH.
- [ ] **Day 2 (~40 min) — Multi-Machine DDS & Thermals:** [ROS 2 on RPi](https://www.youtube.com/watch?v=8aoFndU7jos), [Learn ROS 2 (2h 37m)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) (DDS/discovery chapter). *Focus:* Wi-Fi multicast drops + CycloneDDS unicast peer XML. *Done:* **Ex 2** talker/listener + **Ex 3** load/temp baseline.

### Try it

- [ ] **Ex 1 (Install ROS 2 on RPi 5):** Run ROS 2 Jazzy natively (Ubuntu 24.04) or in a Docker container on your USB-booted RPi 5 over SSH.

> [!check]- Solution — Ex 1
> **Native Ubuntu 24.04 ARM64:**
> ```bash
> sudo apt update && sudo apt install -y locales software-properties-common curl
> sudo locale-gen en_US en_US.UTF-8 && sudo add-apt-repository universe
> sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
>   -o /usr/share/keyrings/ros-archive-keyring.gpg
> echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] \
>   http://packages.ros2.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" \
>   | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
> sudo apt update && sudo apt install -y ros-jazzy-ros-base ros-jazzy-demo-nodes-cpp ros-jazzy-rmw-cyclonedds-cpp
> echo -e "source /opt/ros/jazzy/setup.bash\nexport ROS_DOMAIN_ID=42" >> ~/.bashrc && source ~/.bashrc
> ```
> **Docker:** `docker run -it --rm --net=host --ipc=host -e ROS_DOMAIN_ID=42 ros:jazzy-ros-base bash`
> *Verify:* `ros2 --help` works and `printenv ROS_DOMAIN_ID` prints `42`.

- [ ] **Ex 2 (Cross-Machine Ping):** Run `talker` on LOQ and `listener` on RPi 5 (and vice versa). If multicast fails over Wi-Fi, configure `CYCLONEDDS_URI` or connect with an Ethernet cable!

> [!check]- Solution — Ex 2
> ```bash
> # LOQ:
> export ROS_DOMAIN_ID=42 && ros2 run demo_nodes_cpp talker
> # RPi 5 (SSH):
> export ROS_DOMAIN_ID=42 && ros2 run demo_nodes_cpp listener
> ```
> If Wi-Fi drops multicast, save `~/cyclonedds.xml` on both hosts (replace LAN IPs):
> ```xml
> <CycloneDDS>
>   <Domain>
>     <General><AllowMulticast>false</AllowMulticast></General>
>     <Discovery>
>       <Peers><Peer Address="192.168.1.10"/><Peer Address="192.168.1.20"/></Peers>
>     </Discovery>
>   </Domain>
> </CycloneDDS>
> ```
> ```bash
> export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
> export CYCLONEDDS_URI=file://$HOME/cyclonedds.xml
> ```
> *Expected:* `I heard: [Hello World: 1]`, `[2]`, … then swap roles.

- [ ] **Ex 3 (Resource Check):** Monitor CPU%, RAM, and CPU temp (`vcgencmd measure_temp`) on the Pi while running your ROS 2 node with `htop`.

> [!check]- Solution — Ex 3
> Run `htop` in terminal 1, and in terminal 2:
> ```bash
> for i in $(seq 1 15); do
>   TEMP=$(vcgencmd measure_temp 2>/dev/null || awk '{printf "temp=%.1f'\''C", $1/1000}' /sys/class/thermal/thermal_zone0/temp)
>   THROT=$(vcgencmd get_throttled 2>/dev/null || echo "throttled=n/a")
>   MEM=$(free -h | awk '/Mem:/ {print $3 "/" $2}')
>   echo "$(date +%H:%M:%S) | $TEMP | $THROT | RAM=$MEM | load=$(cut -d' ' -f1-3 /proc/loadavg)"
>   sleep 1
> done
> ```
> *Healthy:* `45–62°C`, `throttled=0x0`, idle talker/listener `< 5%` CPU and `< 60 MB` RAM.

---

← [[Gemini Robotics SDK & Frontier VLAs]]  |  **Next:** [[Distributed LOQ-to-RPi5 Bridge]] — Close a real distributed control loop between MuJoCo on your LOQ and the Pi.
