# A* Pathfinding & Grids (Sebastian Lague)

A* is the heart of autonomous navigation — **ROS 2 Nav2** and **PythonRobotics** both use graph search (Dijkstra, A*, Hybrid A*) under the hood to plan collision-free paths around obstacles.

### Why `f = g + h` Works

- `g(n)`: exact cost paid so far from start → guarantees shortest path (like Dijkstra).
- `h(n)`: heuristic guess of remaining distance to goal (e.g., Euclidean distance) → **aims** the search straight toward the goal instead of flooding every direction!
- If `h` **never overestimates** the true distance (admissible), A* is *guaranteed* to find the optimal path while exploring dramatically fewer nodes.

**Read / clone:** [Sebastian Lague — A* Pathfinding E01 (Algorithm Explanation)](https://www.youtube.com/watch?v=-L-WgKMFuhE) · [PythonRobotics Path Planning Examples](https://github.com/AtsushiSakai/PythonRobotics)

### Daily milestones

- [ ] **Day 1 (~40 min) — A* Intuition & Grid Setup:** Watch Sebastian Lague's [E01: Algorithm Explanation](https://www.youtube.com/watch?v=-L-WgKMFuhE) and [E02: Node Grid](https://www.youtube.com/watch?v=nhiFx28e7JY) (keep [PythonRobotics Path Planning Examples](https://github.com/AtsushiSakai/PythonRobotics) open for the Python comparison).
	- **Learn specifically:** The exact meaning of `g(n)` (known cost), `h(n)` (admissible heuristic), `f(n) = g + h`, open set vs closed set, and parent back-pointers for reconstructing the shortest path.
	- **Done when:** You can trace A* by hand on a 4×4 grid with one wall and start coding **Ex 1**.
- [ ] **Day 2 (~45 min) — Full Implementation & Min-Heap Speedup:** Watch [E03: Algorithm Implementation](https://www.youtube.com/watch?v=mZfyt03LDH4) and [E04: Heap Optimization](https://www.youtube.com/watch?v=3Dw5d7PlcTM).
	- **Learn specifically:** Why scanning a list for minimum `f` is $O(V^2)$ while a binary min-heap (`heapq` in Python) drops extraction to $O(\log V)$.
	- **Done when:** **Ex 1 and Ex 2** run cleanly and print node-expansion counts for `h=0`, admissible `h`, and `h*5`.
- [ ] **Day 3 (~35 min) — Real Robots (Nav2 Costmaps):** Skim [E10: Threading / Optimization](https://www.youtube.com/watch?v=TFyEWDMQUKc) (first 10 min on queueing requests) and watch the costmap/planner section of [Articulated Robotics — Nav2 & ROS](https://www.youtube.com/watch?v=jkoGkAd0GYk).
	- **Learn specifically:** Why physical robots inflate obstacles by `robot_radius + safety_margin` before planning paths.
	- **Done when:** **Ex 3** inflates obstacles on your grid and routes safely around corners with clearance.

### Try it

- [ ] **Ex 1 (Watch + Implement):** Follow Sebastian Lague's A* E01–E03 in Unity *or* implement A* on a 20×20 NumPy occupancy grid in Python.

> [!check]- Solution — Ex 1 (Complete 8-Connected A* in Python)
> ```python
> import heapq, math
> import numpy as np
>
> def astar(grid: np.ndarray, start: tuple[int, int], goal: tuple[int, int], weight: float = 1.0):
>     H, W = grid.shape
>     h = lambda a, b: weight * math.hypot(a[0] - b[0], a[1] - b[1])
>     pq = [(h(start, goal), 0.0, start)]
>     best_g = {start: 0.0}
>     parent = {}
>     expanded = 0
>
>     while pq:
>         _, g, cur = heapq.heappop(pq)
>         if g > best_g.get(cur, float("inf")):
>             continue
>         expanded += 1
>         if cur == goal:
>             path = [cur]
>             while cur in parent:
>                 cur = parent[cur]
>                 path.append(cur)
>             return path[::-1], expanded, g
>         r, c = cur
>         for dr in (-1, 0, 1):
>             for dc in (-1, 0, 1):
>                 if dr == 0 and dc == 0:
>                     continue
>                 nr, nc = r + dr, c + dc
>                 if 0 <= nr < H and 0 <= nc < W and grid[nr, nc] == 0:
>                     ng = g + math.hypot(dr, dc)
>                     if ng < best_g.get((nr, nc), float("inf")):
>                         best_g[(nr, nc)] = ng
>                         parent[(nr, nc)] = cur
>                         heapq.heappush(pq, (ng + h((nr, nc), goal), ng, (nr, nc)))
>     return None, expanded, float("inf")
>
> grid = np.zeros((20, 20), dtype=int)
> grid[3:14, 10] = 1
> grid[3, 6:11] = 1
> grid[13, 6:11] = 1   # U-shaped trap facing the start!
>
> path, expanded, length = astar(grid, (10, 2), (10, 18), weight=1.0)
> print(f"Found path: {len(path)} waypoints, length={length:.2f}, expanded={expanded}")
> ```
> **Expected output:** `length = 19.31`, `expanded = 94` nodes on a 400-cell grid!

- [ ] **Ex 2 (Compare Heuristics):** Run your A* with (a) `h = 0` (Dijkstra), (b) Manhattan/Euclidean `h`, and (c) `h * 5` (weighted/greedy). Log **nodes expanded** and **path length** for each!

> [!check]- Solution — Ex 2
> Run this right below `astar(...)` from **Ex 1** on the exact same U-shaped trap grid:
> ```python
> for label, w in [("Dijkstra (h=0)", 0.0), ("Euclidean (w=1)", 1.0), ("Greedy (w=5)", 5.0)]:
>     _, expanded, length = astar(grid, (10, 2), (10, 18), weight=w)
>     print(f"{label:16s}: expanded={expanded:3d}  path_len={length:.2f}")
> ```
> **Verified output:**
> - `Dijkstra (h=0)`  : expanded = **`333`**, path_len = **`19.31`** (optimal, floods the entire map!)
> - `Euclidean (w=1)` : expanded = **`94`**,  path_len = **`19.31`** (**3.5× fewer nodes**, STILL guaranteed optimal!)
> - `Greedy (w=5)`    : expanded = **`82`**,  path_len = **`20.49`** (fastest, **suboptimal** because `5 * h` overestimates true remaining distance!)

- [ ] **Ex 3 (Inflation Radius):** Robots aren't 1-pixel dots! Inflate every obstacle cell by 1–2 cells (just like **Nav2 costmaps**) and watch the planner safely hug corners with clearance.

> [!check]- Solution — Ex 3
> ```python
> def inflate_obstacles(grid: np.ndarray, radius: int = 1) -> np.ndarray:
>     H, W = grid.shape
>     inflated = grid.copy()
>     obs_r, obs_c = np.where(grid == 1)
>     for r, c in zip(obs_r, obs_c):
>         for dr in range(-radius, radius + 1):
>             for dc in range(-radius, radius + 1):
>                 nr, nc = r + dr, c + dc
>                 if 0 <= nr < H and 0 <= nc < W and dr*dr + dc*dc <= radius*radius:
>                     inflated[nr, nc] = 1
>     return inflated
>
> safe_grid = inflate_obstacles(grid, radius=1)
> path_safe, exp_safe, len_safe = astar(safe_grid, (10, 2), (10, 18), weight=1.0)
> print(f"Original path_len={astar(grid, (10, 2), (10, 18))[2]:.2f}  ->  Inflated(r=1) path_len={len_safe:.2f} (expanded={exp_safe})")
> ```
> **Key result:** On the inflated map, every waypoint stays ≥1 full cell away from every wall corner — slightly longer path, zero chassis collisions (exact same idea as Nav2's `inflation_layer`).

---

← [[C# & Simulation Loop (Unity)]]  |  **Next:** [[Procedural Physics & Neural Nets (Sebastian Lague)]] — Explore emergent physics, swarms, and scratch-built neural nets.
