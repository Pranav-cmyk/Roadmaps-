# A* Pathfinding & Grids (Sebastian Lague)

**ROS 2 Nav2** and **PythonRobotics** run graph search (Dijkstra, A*, Hybrid A*) using `f(n) = g(n) + h(n)`:
- `g(n)`: exact cost from start (guarantees shortest path).
- `h(n)`: admissible heuristic to goal (aims the search; if it never overestimates, path stays optimal with far fewer nodes).

**Read / clone:** [Sebastian Lague — A* Pathfinding E01 (Algorithm Explanation)](https://www.youtube.com/watch?v=-L-WgKMFuhE) · [PythonRobotics Path Planning Examples](https://github.com/AtsushiSakai/PythonRobotics)

### Daily milestones

- [ ] **Day 1 (~40 min) — Intuition & Grid:** [E01: Explanation](https://www.youtube.com/watch?v=-L-WgKMFuhE) + [E02: Node Grid](https://www.youtube.com/watch?v=nhiFx28e7JY) (keep [PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics) open). *Focus:* `g`, `h`, `f=g+h`, open/closed sets, parent pointers. *Done:* hand-trace 4×4 grid + start **Ex 1**.
- [ ] **Day 2 (~45 min) — Heap Speedup:** [E03: Implementation](https://www.youtube.com/watch?v=mZfyt03LDH4) + [E04: Heap Optimization](https://www.youtube.com/watch?v=3Dw5d7PlcTM). *Focus:* list scan $O(V^2)$ vs `heapq` $O(\log V)$. *Done:* **Ex 1–2** print counts for `h=0`, `h`, `5h`.
- [ ] **Day 3 (~35 min) — Nav2 Costmaps:** First 10m of [E10: Threading](https://www.youtube.com/watch?v=TFyEWDMQUKc) + costmap section of [Articulated Robotics — Nav2](https://www.youtube.com/watch?v=jkoGkAd0GYk). *Focus:* inflate obstacles by `robot_radius + margin`. *Done:* **Ex 3** routes safely around corners.

### Try it

- [ ] **Ex 1 (Watch + Implement):** Follow Sebastian Lague's A* E01–E03 in Unity *or* implement A* on a 20×20 NumPy occupancy grid in Python.

> [!check]- Solution — Ex 1 (Complete 8-Connected A* in Python)
> ```python
> import heapq, math, numpy as np
> def astar(grid: np.ndarray, start: tuple[int, int], goal: tuple[int, int], weight: float = 1.0):
>     H, W = grid.shape
>     h = lambda a, b: weight * math.hypot(a[0] - b[0], a[1] - b[1])
>     pq, best_g, parent, expanded = [(h(start, goal), 0.0, start)], {start: 0.0}, {}, 0
>     while pq:
>         _, g, cur = heapq.heappop(pq)
>         if g > best_g.get(cur, float("inf")):
>             continue
>         expanded += 1
>         if cur == goal:
>             path = [cur]
>             while cur in parent:
>                 cur = parent[cur]; path.append(cur)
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
>                         best_g[(nr, nc)], parent[(nr, nc)] = ng, cur
>                         heapq.heappush(pq, (ng + h((nr, nc), goal), ng, (nr, nc)))
>     return None, expanded, float("inf")
> grid = np.zeros((20, 20), dtype=int)
> grid[3:14, 10] = 1; grid[3, 6:11] = 1; grid[13, 6:11] = 1
> path, expanded, length = astar(grid, (10, 2), (10, 18), weight=1.0)
> print(f"Found path: {len(path)} waypoints, length={length:.2f}, expanded={expanded}")
> ```
> Output: `length = 19.31`, `expanded = 94` on 400 cells.

- [ ] **Ex 2 (Compare Heuristics):** Run your A* with (a) `h = 0` (Dijkstra), (b) Manhattan/Euclidean `h`, and (c) `h * 5` (weighted/greedy). Log **nodes expanded** and **path length** for each!

> [!check]- Solution — Ex 2
> Run below `astar(...)` from **Ex 1**:
> ```python
> for label, w in [("Dijkstra (h=0)", 0.0), ("Euclidean (w=1)", 1.0), ("Greedy (w=5)", 5.0)]:
>     _, expanded, length = astar(grid, (10, 2), (10, 18), weight=w)
>     print(f"{label:16s}: expanded={expanded:3d}  path_len={length:.2f}")
> ```
> Verified: `Dijkstra (h=0)`: `333`, `19.31` · `Euclidean (w=1)`: `94`, `19.31` (3.5× fewer, optimal) · `Greedy (w=5)`: `82`, `20.49` (suboptimal).

- [ ] **Ex 3 (Inflation Radius):** Robots aren't 1-pixel dots! Inflate every obstacle cell by 1–2 cells (just like **Nav2 costmaps**) and watch the planner safely hug corners with clearance.

> [!check]- Solution — Ex 3
> ```python
> def inflate_obstacles(grid: np.ndarray, radius: int = 1) -> np.ndarray:
>     H, W = grid.shape
>     inflated = grid.copy()
>     for r, c in zip(*np.where(grid == 1)):
>         for dr in range(-radius, radius + 1):
>             for dc in range(-radius, radius + 1):
>                 nr, nc = r + dr, c + dc
>                 if 0 <= nr < H and 0 <= nc < W and dr*dr + dc*dc <= radius*radius:
>                     inflated[nr, nc] = 1
>     return inflated
> safe_grid = inflate_obstacles(grid, radius=1)
> path_safe, exp_safe, len_safe = astar(safe_grid, (10, 2), (10, 18), weight=1.0)
> print(f"Original path_len={astar(grid, (10, 2), (10, 18))[2]:.2f}  ->  Inflated(r=1) path_len={len_safe:.2f} (expanded={exp_safe})")
> ```
> Keeps ≥1 full cell clearance around every corner (like Nav2 `inflation_layer`).

---

← [[C# & Simulation Loop (Unity)]]  |  **Next:** [[Procedural Physics & Neural Nets (Sebastian Lague)]] — Explore emergent physics, swarms, and scratch-built neural nets.
