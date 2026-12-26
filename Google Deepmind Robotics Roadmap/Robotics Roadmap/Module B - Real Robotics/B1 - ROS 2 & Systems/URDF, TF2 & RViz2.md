# URDF, TF2 & RViz2

**URDF** describes *what* your robot is (links, joints, masses, collision meshes). **TF2** tracks *where every frame is right now* over time. **RViz2** lets you *see inside your robot's brain*!

### TF Tree = Family Tree of Frames

A humanoid's TF tree looks like:
`odom → base_link → torso → shoulder → elbow → wrist → gripper_tip`
Ask TF2 *"where is `gripper_tip` relative to `camera_optical_frame`?"* and it walks up and down the tree multiplying every 4×4 transform automatically — **even using exact timestamps** so moving arms don't blur coordinates!

**Read / clone:** [ROS 2 Jazzy — Building a Visual Robot Model with URDF](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/URDF/Building-a-Visual-Robot-Model-with-URDF-from-Scratch.html) · [ROS 2 Jazzy — Intermediate Tutorials (TF2 & RViz)](https://docs.ros.org/en/jazzy/Tutorials/Intermediate.html)

### Daily milestones

- [ ] **Day 1 (~45 min) — URDF Links, Joints & RViz2:** Watch [Basics of URDF Robot Modeling for ROS 2 Jazzy](https://www.youtube.com/watch?v=Nwr4VvJ17uM) (full video) + skim [Basics of URDF in ROS 2](https://www.youtube.com/watch?v=6vW-iJil6q4) and the URDF/RViz chapters of Kevin Wood's [Learn ROS 2: Beginner to Advanced](https://www.youtube.com/watch?v=HJAE5Pk8Nyw).
	- **Learn specifically:** Difference between `<visual>`, `<collision>`, and `<inertial>`; `<origin xyz rpy>` vs `<axis xyz>`; `fixed` vs `revolute` vs `continuous` joints.
	- **Done when:** You build `my_arm.urdf` (**Ex 1**) and move both joints cleanly with sliders in RViz2.
- [ ] **Day 2 (~45 min) — TF2 Frame Trees & `robot_state_publisher`:** Watch [All You Need to Know About TF and TF2 in ROS](https://www.youtube.com/watch?v=_t4HZ8r_qFM) and [ROS 2 — How to Publish TFs Using URDF and Robot State Publisher](https://www.youtube.com/watch?v=V_C8Cmv4fgk).
	- **Learn specifically:** Why every link can have at most **one** parent (tree, never a cycle), `/tf` (dynamic) vs `/tf_static` (fixed), and the camera optical-frame convention (`Z` forward, `X` right, `Y` down).
	- **Done when:** You run **Ex 2** (`view_frames`) and see one single connected root tree from `base_link` out to `camera_optical_frame`.
- [ ] **Day 3 (~35 min) — Xacro & URDF vs MJCF:** Watch [ROS 2 URDF, Xacro and tf2: Build a Robot Model and Verify Frames](https://www.youtube.com/watch?v=tEVa6h8OxgQ) (focus on frame verification and `tf2_echo`).
	- **Learn specifically:** How `check_urdf` catches broken trees before launch and the structural differences between URDF and MuJoCo MJCF XML.
	- **Done when:** You finish **Ex 3** and can name 3 concrete differences between URDF and MJCF from memory.

### Try it

- [ ] **Ex 1 (Build a 3-Link Arm URDF):** Create a `my_arm.urdf` with base + 2 revolute joints + a camera link, and drag sliders in `joint_state_publisher_gui` inside **RViz2**.

> [!check]- Solution — Ex 1
> Save as `~/ros2_ws/my_arm.urdf`:
> ```xml
> <?xml version="1.0"?>
> <robot name="my_arm">
>   <material name="slate"><color rgba="0.25 0.30 0.38 1.0"/></material>
>   <material name="amber"><color rgba="0.92 0.58 0.15 1.0"/></material>
>   <material name="cyan"><color rgba="0.15 0.72 0.85 1.0"/></material>
>
>   <link name="base_link">
>     <visual>
>       <origin xyz="0 0 0.05" rpy="0 0 0"/>
>       <geometry><cylinder radius="0.10" length="0.10"/></geometry>
>       <material name="slate"/>
>     </visual>
>     <collision>
>       <origin xyz="0 0 0.05" rpy="0 0 0"/>
>       <geometry><cylinder radius="0.10" length="0.10"/></geometry>
>     </collision>
>     <inertial>
>       <origin xyz="0 0 0.05"/>
>       <mass value="2.0"/>
>       <inertia ixx="0.0067" ixy="0" ixz="0" iyy="0.0067" iyz="0" izz="0.0100"/>
>     </inertial>
>   </link>
>
>   <link name="link_1">
>     <visual>
>       <origin xyz="0 0 0.20" rpy="0 0 0"/>
>       <geometry><box size="0.05 0.05 0.40"/></geometry>
>       <material name="amber"/>
>     </visual>
>     <collision>
>       <origin xyz="0 0 0.20" rpy="0 0 0"/>
>       <geometry><box size="0.05 0.05 0.40"/></geometry>
>     </collision>
>     <inertial>
>       <origin xyz="0 0 0.20"/>
>       <mass value="1.0"/>
>       <inertia ixx="0.0135" ixy="0" ixz="0" iyy="0.0135" iyz="0" izz="0.0004"/>
>     </inertial>
>   </link>
>
>   <link name="link_2">
>     <visual>
>       <origin xyz="0 0 0.15" rpy="0 0 0"/>
>       <geometry><box size="0.04 0.04 0.30"/></geometry>
>       <material name="amber"/>
>     </visual>
>     <collision>
>       <origin xyz="0 0 0.15" rpy="0 0 0"/>
>       <geometry><box size="0.04 0.04 0.30"/></geometry>
>     </collision>
>     <inertial>
>       <origin xyz="0 0 0.15"/>
>       <mass value="0.6"/>
>       <inertia ixx="0.0046" ixy="0" ixz="0" iyy="0.0046" iyz="0" izz="0.0002"/>
>     </inertial>
>   </link>
>
>   <link name="camera_link">
>     <visual>
>       <geometry><box size="0.04 0.08 0.03"/></geometry>
>       <material name="cyan"/>
>     </visual>
>   </link>
>
>   <link name="camera_optical_frame"/>
>
>   <joint name="shoulder_pitch" type="revolute">
>     <parent link="base_link"/>
>     <child link="link_1"/>
>     <origin xyz="0 0 0.10" rpy="0 0 0"/>
>     <axis xyz="0 1 0"/>
>     <limit lower="-1.57" upper="1.57" effort="20.0" velocity="2.0"/>
>   </joint>
>
>   <joint name="elbow_pitch" type="revolute">
>     <parent link="link_1"/>
>     <child link="link_2"/>
>     <origin xyz="0 0 0.40" rpy="0 0 0"/>
>     <axis xyz="0 1 0"/>
>     <limit lower="-2.20" upper="2.20" effort="15.0" velocity="2.5"/>
>   </joint>
>
>   <joint name="camera_mount" type="fixed">
>     <parent link="link_2"/>
>     <child link="camera_link"/>
>     <origin xyz="0.03 0 0.30" rpy="0 0 0"/>
>   </joint>
>
>   <!-- REP-103 optical convention: Z forward, X right, Y down -->
>   <joint name="camera_optical_joint" type="fixed">
>     <parent link="camera_link"/>
>     <child link="camera_optical_frame"/>
>     <origin xyz="0 0 0" rpy="-1.5707963 0 -1.5707963"/>
>   </joint>
> </robot>
> ```
>
> Validate and launch in RViz2:
> ```bash
> sudo apt install -y ros-jazzy-urdf-tutorial ros-jazzy-joint-state-publisher-gui \
>   ros-jazzy-robot-state-publisher liburdfdom-tools
> check_urdf ~/ros2_ws/my_arm.urdf
> ros2 launch urdf_tutorial display.launch.py model:=$HOME/ros2_ws/my_arm.urdf
> ```
> **Expected output:** `check_urdf` prints `robot name is: my_arm` and `---------- Successfully Parsed XML ---------------` with `root Link: base_link`. In RViz2, add **TF** if not shown, and drag `shoulder_pitch` and `elbow_pitch` sliders to watch the camera link swing smoothly.

- [ ] **Ex 2 (Inspect the TF Tree):** Generate a live TF graph PDF (`ros2 run tf2_tools view_frames`) and verify there are no disconnected roots or cycles.

> [!check]- Solution — Ex 2
> While `display.launch.py` from **Ex 1** is running:
> ```bash
> cd /tmp
> ros2 run tf2_tools view_frames
> # Query exact live 4x4 transform from base_link to camera_optical_frame:
> ros2 run tf2_ros tf2_echo base_link camera_optical_frame
> # Inspect the generated PDF:
> ls -la frames_*.pdf && xdg-open frames_*.pdf
> ```
> **Expected output:** The PDF shows a single connected chain:
> `base_link → link_1 → link_2 → camera_link → camera_optical_frame`
> with `shoulder_pitch` and `elbow_pitch` publishing dynamically at ~10–30 Hz on `/tf`, and the two fixed camera joints marked as static transforms (published once on `/tf_static`). At zero joint angles, `tf2_echo` reports translation `[0.030, 0.000, 0.800]` (base `0.10` + link_1 `0.40` + link_2 `0.30` = `0.80 m` in Z).

- [ ] **Ex 3 (URDF → MJCF Awareness):** Compare a simple URDF side-by-side with a MuJoCo XML (`.xml` MJCF) file from `mujoco_menagerie` — list 3 differences (e.g., collision/inertial defaults, actuator definitions, closed kinematic loops).

> [!check]- Solution — Ex 3
> Quick side-by-side comparison (`urdf` vs `mjcf` — e.g. Franka Panda in `mujoco_menagerie`):
>
> | Aspect | URDF (ROS 2) | MJCF (MuJoCo XML) |
> |---|---|---|
> | **Kinematic graph** | Strict **tree only** — no closed loops (parallel linkages require hacks/mimic tags). | Supports **closed kinematic loops** natively via `<equality><connect .../></equality>` or `<weld>`. |
> | **Actuators & physics defaults** | No native actuator/motor model (delegated to `ros2_control` YAML) and no global `<default>` inheritance; every link must repeat `<inertial>`. | Built-in `<actuator>` tags (`<motor>`, `<position>`, `<velocity>`, gear ratios, force limits) plus `<default>` classes for shared friction, damping, and `armature`. |
> | **Contact & inertial handling** | Requires explicit `<inertia>` tensors and separate mesh files; contacts are defined outside URDF in Gazebo/Isaac tags. | Can auto-compute mass/inertia from `<geom>` density (`compiler inertiafromgeom="auto"`), supports primitive contact capsules/ellipsoids, and exposes solver params (`solref`, `solimp`, `condim`) directly on each geom. |
> | **Degrees / units** | Always **radians** (`rpy`, joint limits). | Defaults to **degrees** unless `<compiler angle="radian"/>` is set — classic silent bug! |
>
> **Tip:** To convert a URDF directly into MJCF to inspect it, add `<mujoco><compiler discardvisual="false"/></mujoco>` inside the URDF or load it with `mujoco.MjModel.from_xml_path("my_arm.urdf")` and call `mujoco.mj_saveLastXML("my_arm_mjcf.xml", model)`.

---

← [[Modern C++ & CMake for Robotics]]  |  **Next:** [[ros2_control & Hardware Interfaces]] — Abstract motor drivers cleanly behind hardware-agnostic controllers.
