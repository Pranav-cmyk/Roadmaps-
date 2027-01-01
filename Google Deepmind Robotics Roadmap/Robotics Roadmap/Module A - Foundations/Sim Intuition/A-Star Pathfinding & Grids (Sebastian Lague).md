# A* Pathfinding & Grids (Sebastian Lague)

*1-Week Module · Module A (Sim Intuition) · Goal: Build heap-accelerated 8-connected A* with Nav2-style obstacle inflation*

## 1. Introduction

**ROS 2 Nav2** (the robot navigation stack) and **PythonRobotics** plan collision-free routes using graph search (`Dijkstra`, `A*`, `Hybrid A*`). Every cell gets a priority score `f(n) = g(n) + h(n)` that balances distance already traveled with an estimate of distance left. Understanding occupancy grids, admissible heuristics, and obstacle inflation gives you direct intuition for mobile navigation and collision-free motion planning inside the **Sim → Humanoid** progression.

**Read / clone:** [Sebastian Lague — A* Pathfinding E01 (Algorithm Explanation)](https://www.youtube.com/watch?v=-L-WgKMFuhE) · [PythonRobotics Path Planning Examples](https://github.com/AtsushiSakai/PythonRobotics)

## 2. Quickstart — Jump Straight to What We're Building

Compute the A* priority score `f(n) = g(n) + h(n)` for two candidate grid cells in 4 lines of Python:

```python
import math
start, goal = (0, 0), (6, 8)
for cell, g in [((1, 0), 1.0), ((1, 1), math.sqrt(2))]:
    h = math.hypot(goal[0] - cell[0], goal[1] - cell[1])
    print(f"cell={cell}  g={g:.2f}  h={h:.2f}  f={g + h:.2f}  (lower wins)")
```

**Expected output:** `cell=(1, 1)` gets the lower `f` score (`10.02` vs `10.43`) so A* explores the diagonal step first.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Intuition & Grid

- [ ] Watch [E01: Explanation](https://www.youtube.com/watch?v=-L-WgKMFuhE) + [E02: Node Grid](https://www.youtube.com/watch?v=nhiFx28e7JY) (keep [PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics) open).
- [ ] Trace `g(n)` (cost so far), `h(n)` (estimated cost left), `f = g + h` (total score), open/closed sets, and parent pointers on a 4×4 grid by hand.
- [ ] Start **Ex 1** (8-connected `A*` on a 20×20 grid).

> **Why it matters:** Seeing `g(n)` guarantee the shortest path while `h(n)` aims the search makes `ROS 2 Nav2` feel transparent instead of magical.

**Try it:**

- [ ] **Ex 1 (Watch + Implement):** Follow Sebastian Lague's A* E01–E03 in Unity *or* implement A* on a 20×20 NumPy occupancy grid (0 = free, 1 = wall) in Python.

> **Solution (Solution — Ex 1 (Complete 8-Connected A* in Python)):** [[A-Star Pathfinding & Grids (Sebastian Lague) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~45 min) — Heap Speedup

- [ ] Watch [E03: Implementation](https://www.youtube.com/watch?v=mZfyt03LDH4) + [E04: Heap Optimization](https://www.youtube.com/watch?v=3Dw5d7PlcTM).
- [ ] Compare a plain list scan (`O(V²)`, slow as map size `V` grows) against a `heapq` min-heap (`O(log V)` per push/pop).
- [ ] Finish **Ex 1–2** and print expanded-node counts for `h=0`, `h`, and `5h`.

> **Why it matters:** Real robot maps have thousands of cells; swapping a linear scan for a heap keeps planning fast enough to run live.

**Try it:**

- [ ] **Ex 2 (Compare Heuristics):** Run your A* with (a) `h = 0` (Dijkstra, blind shortest-path search), (b) Manhattan/Euclidean `h` (straight-line/grid distance estimate), and (c) `h * 5` (weighted/greedy, trades optimality for speed). Log **nodes expanded** and **path length** for each!

> **Solution (Solution — Ex 2):** [[A-Star Pathfinding & Grids (Sebastian Lague) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~35 min) — Nav2 Costmaps

- [ ] Watch the first 10m of [E10: Threading](https://www.youtube.com/watch?v=TFyEWDMQUKc) + the costmap section (`<= 25m` slice) of [Articulated Robotics — Nav2](https://www.youtube.com/watch?v=jkoGkAd0GYk).
- [ ] Inflate obstacles by `robot_radius + margin` (padding every wall so the robot center stays safe).
- [ ] Finish **Ex 3** so the planned path curves cleanly around corners with clearance.

> **Why it matters:** A grid planner treats the robot as a single dot unless you inflate obstacles to match the robot's physical footprint.

**Try it:**

- [ ] **Ex 3 (Inflation Radius):** Robots aren't 1-pixel dots! Inflate every obstacle cell by 1–2 cells (just like **Nav2 costmaps**, padded safety maps) and watch the planner safely hug corners with clearance.

> **Solution (Solution — Ex 3):** [[A-Star Pathfinding & Grids (Sebastian Lague) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ROS 2 Nav2` | Standard navigation toolkit for moving mobile robots around obstacles |
| `A*` / `Dijkstra` | Shortest-path grid search algorithms (`Dijkstra` is `A*` with no goal guess) |
| `g(n)` | Exact distance traveled so far from the start to cell `n` |
| `h(n)` | Heuristic: estimated distance left from cell `n` to the goal |
| `f(n)` | Total priority score (`g(n) + h(n)`); lowest `f(n)` is checked next |
| `Admissible heuristic` | A goal estimate that never guesses higher than the true shortest distance |
| `Open / closed set` | Cells waiting to be checked (`open`) vs already finished (`closed`) |
| `Parent pointer` | Link from each cell back to the neighbor it came from, used to rebuild the path |
| `O(V²)` / `O(log V)` | How runtime grows with total cell count `V` (linear scan vs fast heap lookup) |
| `heapq` | Python min-heap tool that pops the smallest `f(n)` cell quickly |
| `Occupancy grid` | 2D map where `0` means free space and `1` means an obstacle |
| `Costmap` / `inflation radius` | Map that pads obstacles outward so a real-sized robot keeps clearance |

## 5. Next Module

← [[C# & Simulation Loop (Unity)]]  |  **Next:** [[Procedural Physics & Neural Nets (Sebastian Lague)]] — Explore emergent physics, swarms, and scratch-built neural nets.
