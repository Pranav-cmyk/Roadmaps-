# A* Pathfinding & Grids (Sebastian Lague)

A* is the heart of autonomous navigation — **ROS 2 Nav2** and **PythonRobotics** both use graph search (Dijkstra, A*, Hybrid A*) under the hood to plan collision-free paths around obstacles.

### Why `f = g + h` Works

- `g(n)`: exact cost paid so far from start → guarantees shortest path (like Dijkstra).
- `h(n)`: heuristic guess of remaining distance to goal (e.g., Euclidean distance) → **aims** the search straight toward the goal instead of flooding every direction!
- If `h` **never overestimates** the true distance (admissible), A* is *guaranteed* to find the optimal path while exploring dramatically fewer nodes.

**Read / clone:** [Sebastian Lague — A* Pathfinding E01 (Algorithm Explanation)](https://www.youtube.com/watch?v=-L-WgKMFuhE) · [PythonRobotics Path Planning Examples](https://github.com/AtsushiSakai/PythonRobotics)

### Try it

- [ ] **Ex 1 (Watch + Implement):** Follow Sebastian Lague's A* E01–E03 in Unity *or* implement A* on a 20×20 NumPy occupancy grid in Python.
- [ ] **Ex 2 (Compare Heuristics):** Run your A* with (a) `h = 0` (Dijkstra), (b) Manhattan/Euclidean `h`, and (c) `h * 5` (weighted/greedy). Log **nodes expanded** and **path length** for each!
- [ ] **Ex 3 (Inflation Radius):** Robots aren't 1-pixel dots! Inflate every obstacle cell by 1–2 cells (just like **Nav2 costmaps**) and watch the planner safely hug corners with clearance.

---

← [[C# & Simulation Loop (Unity)]]  |  **Next:** [[Procedural Physics & Neural Nets (Sebastian Lague)]] — Explore emergent physics, swarms, and scratch-built neural nets.
