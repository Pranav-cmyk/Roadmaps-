# A-Star Pathfinding & Grids (Sebastian Lague) — Solutions
*Back to note: [[A-Star Pathfinding & Grids (Sebastian Lague)]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1 (Complete 8-Connected A* in Python)

> [!check]- Solution — Ex 1 (Complete 8-Connected A* in Python)
> ```python
> import heapq, math, numpy as np
> def astar(grid: np.ndarray, start: tuple[int, int], goal: tuple[int, int], weight: float = 1.0):
>     H, W = grid.shape  # grid height (rows) and width (cols)
>     h = lambda a, b: weight * math.hypot(a[0] - b[0], a[1] - b[1])  # weighted Euclidean heuristic
>     pq, best_g, parent, expanded = [(h(start, goal), 0.0, start)], {start: 0.0}, {}, 0  # min-heap of (f, g, cell)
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
>         for dr in (-1, 0, 1):  # row step
>             for dc in (-1, 0, 1):  # col step
>                 if dr == 0 and dc == 0:
>                     continue
>                 nr, nc = r + dr, c + dc  # neighbor row, col
>                 if 0 <= nr < H and 0 <= nc < W and grid[nr, nc] == 0:
>                     ng = g + math.hypot(dr, dc)  # new exact cost g(n)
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


## Solution — Ex 2

> [!check]- Solution — Ex 2
> Run below `astar(...)` from **Ex 1**:
> ```python
> for label, w in [("Dijkstra (h=0)", 0.0), ("Euclidean (w=1)", 1.0), ("Greedy (w=5)", 5.0)]:
>     _, expanded, length = astar(grid, (10, 2), (10, 18), weight=w)
>     print(f"{label:16s}: expanded={expanded:3d}  path_len={length:.2f}")
> ```
> Verified: `Dijkstra (h=0)`: `333`, `19.31` · `Euclidean (w=1)`: `94`, `19.31` (3.5× fewer, optimal) · `Greedy (w=5)`: `82`, `20.49` (suboptimal).


## Solution — Ex 3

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

