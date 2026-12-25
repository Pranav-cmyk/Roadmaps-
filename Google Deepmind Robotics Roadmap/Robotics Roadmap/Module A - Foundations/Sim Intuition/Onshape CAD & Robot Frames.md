# Onshape CAD & Robot Frames

Every real robot — including **Berkeley Humanoid Lite** and **SO-101** — is modeled in CAD first, then exported directly to **URDF / MJCF / USD** for ROS 2, MuJoCo, and Isaac Sim. **Onshape** runs 100% free in your browser (zero GPU load!).

### Why Mass & Inertia Matter in CAD

A hollow 3D-printed robot shin and a solid aluminum shin look identical on screen—but their **mass** and **inertia tensor** differ by 10×. In Onshape, assigning material density (`PLA`, `PETG`, `6061 Aluminum`) gives you exact mass & center-of-mass before printing a single gram!

**Read / clone:** [Onshape Learning Center (Free Official Courses)](https://learn.onshape.com/) · [Berkeley Humanoid Lite Assets (Onshape → URDF → MJCF/USD pipeline!)](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets)

### Watch & learn

1. **Robotics-First Beginner Course:** Follow [The Best Beginner Onshape Tutorial for Robotics (Onshape4FTC Pt. 1)](https://www.youtube.com/watch?v=UHU5yu860gc) and [Onshape Tutorial for Absolute Beginners: Part 2](https://www.youtube.com/watch?v=CbCQCB2ts28).
2. **Full Robot Arm Build-Along:** Build a real articulated mechanism in [Onshape Robot Arm Tutorial — Layout Sketch to Full Assembly](https://www.youtube.com/watch?v=BM-IX82N-C0).
3. **Simulate Straight From CAD:** Try [Onshape Prototwin Tutorial for Beginners](https://www.youtube.com/watch?v=BQ3qsnO2RfY) before exporting frames into URDF/MJCF.

### Try it

- [ ] **Ex 1 (Browser Mastery):** Complete Onshape's *CAD Basics* path (Sketches, Extrude, Constraints, Assemblies, Revolute Mates).
- [ ] **Ex 2 (Design a 2-DOF Arm):** Model a simple 2-link arm with two revolute joints, assign materials, and inspect the **Mass Properties** panel (CoM + moments of inertia).
- [ ] **Ex 3 (Study Real Humanoid CAD):** Inspect the repo structure of `Berkeley-Humanoid-Lite-Assets` to see how a real open-source humanoid converts Onshape assemblies into **URDF & MJCF** files for MuJoCo and Isaac Sim.

---

← [[Procedural Physics & Neural Nets (Sebastian Lague)]]  |  **Next:** [[Perceptron & Gradient Descent]] — Begin coding the learning side from a single perceptron and gradient descent.
