# DSA Interview Track (Lean)

Don't grind 500 random LeetCode problems while shipping two startups and learning robotics. Keep it sharp and consistent: **2–3 problems per week** focusing on the core patterns that actually appear in interviews *and* real robotics/backend code (graphs/BFS/A*, sliding windows, hash maps, intervals, heaps/priority queues, trees).

**Read / clone:** [LeetCode Company-Wise Problems (from Routine.canvas)](https://github.com/liquidslr/leetcode-company-wise-problems)

### Daily milestones

- [ ] **Day 1 (~35 min) — Pick One Pattern & Solve 2 in Python:** Work through one pattern module from [NeetCode Courses](https://neetcode.io/courses) (recommended order: Arrays/Hashing → Two Pointers → Sliding Window → Intervals → Trees → Graphs/Heaps → DP), then pick 2 matching problems from [LeetCode Company-Wise Problems](https://github.com/liquidslr/leetcode-company-wise-problems).
	- **Learn specifically:** Recognize the **trigger phrase** (*"overlapping shifts"* → Sort + Merge Intervals; *"shortest weighted grid path"* → Min-Heap Dijkstra/A*; *"contiguous window max"* → Sliding Window).
	- **Done when:** You solve the **Intervals** shift-overlap problem and **A\*** grid pathfinder in Python (**Ex 1**).
- [ ] **Day 2 (~30 min) — Port 1 Solution to Modern C++17:** Re-implement one of this week's Python solutions using `std::vector`, `std::sort`, `std::priority_queue`, and `const&` parameters — zero raw `new`/`delete`.
	- **Learn specifically:** Python-to-C++ container mapping (`list` → `std::vector`, `heapq` → `std::priority_queue<..., std::greater<>>`, `dict` → `std::unordered_map`).
	- **Done when:** Your C++17 port compiles with `-Wall -Wextra -std=c++17` and passes assertions (**Ex 2**).

### Try it

- [ ] Pick 1 pattern per week (e.g., **Intervals** for shift overlap/overtime detection in Gaurav's Startup, **Priority Queues / Graphs** for A* in Robotics!).

> [!check]- Solution — Ex 1 (Python: Intervals Shift Overlap + A* Grid Planner)
> **Pattern A — Merge / Detect Overlapping Worker Shifts (Gaurav's Startup ghost-worker check!):**
> ```python
> def merge_shifts(intervals: list[tuple[int, int]]) -> tuple[list[tuple[int, int]], int]:
>     """Return (merged_shifts, overlap_minutes). Time: O(n log n), Space: O(n)."""
>     if not intervals:
>         return [], 0
>     ordered = sorted(intervals, key=lambda x: x[0])
>     merged = [list(ordered[0])]
>     overlap = 0
>
>     for start, end in ordered[1:]:
>         prev = merged[-1]
>         if start < prev[1]:  # Real overlap (double check-in / billing fraud!)
>             overlap += min(prev[1], end) - start
>             prev[1] = max(prev[1], end)
>         else:
>             merged.append([start, end])
>
>     return [(s, e) for s, e in merged], overlap
>
> merged, dup_mins = merge_shifts([(480, 720), (690, 960), (1020, 1200)])
> assert merged == [(480, 960), (1020, 1200)] and dup_mins == 30
> print("Merged:", merged, "| Flagged overlap min:", dup_mins)
> ```
> **Pattern B — A\* Shortest Path on a 2D Occupancy Grid (Robotics!):**
> ```python
> import heapq
>
> def astar_grid(grid: list[list[int]], start: tuple[int, int], goal: tuple[int, int]) -> list[tuple[int, int]]:
>     """0 = free, 1 = obstacle. Manhattan heuristic h is admissible for 4-connected grids."""
>     rows, cols = len(grid), len(grid[0])
>     h = lambda p: abs(p[0] - goal[0]) + abs(p[1] - goal[1])
>
>     pq: list[tuple[int, int, tuple[int, int]]] = [(h(start), 0, start)]
>     g_score = {start: 0}
>     parent: dict[tuple[int, int], tuple[int, int]] = {}
>
>     while pq:
>         _, g, curr = heapq.heappop(pq)
>         if curr == goal:
>             path = [curr]
>             while curr in parent:
>                 curr = parent[curr]
>                 path.append(curr)
>             return list(reversed(path))
>         if g > g_score.get(curr, float("inf")):
>             continue  # Skip stale heap entry
>
>         r, c = curr
>         for dr, dc in ((-1, 0), (1, 0), (0, -1), (0, 1)):
>             nr, nc = r + dr, c + dc
>             if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 0:
>                 nxt = (nr, nc)
>                 ng = g + 1
>                 if ng < g_score.get(nxt, float("inf")):
>                     g_score[nxt] = ng
>                     parent[nxt] = curr
>                     heapq.heappush(pq, (ng + h(nxt), ng, nxt))
>     return []
>
> grid = [
>     [0, 0, 0, 0],
>     [1, 1, 0, 1],
>     [0, 0, 0, 0],
> ]
> path = astar_grid(grid, (0, 0), (2, 0))
> assert path[0] == (0, 0) and path[-1] == (2, 0) and len(path) == 7
> print("A* path:", path)
> ```

- [ ] Solve 2 problems in Python **and** port 1 per fortnight into **Modern C++** (directly feeds Robotics B1!).

> [!check]- Solution — Ex 2 (Modern C++17 Port of `merge_shifts`)
> Save as `merge_shifts.cpp` and run `g++ -std=c++17 -O2 -Wall -Wextra merge_shifts.cpp -o merge_shifts && ./merge_shifts`:
> ```cpp
> #include <algorithm>
> #include <cassert>
> #include <iostream>
> #include <utility>
> #include <vector>
>
> using Interval = std::pair<int, int>;
>
> std::pair<std::vector<Interval>, int> merge_shifts(std::vector<Interval> intervals) {
>     if (intervals.empty()) return {{}, 0};
>
>     std::sort(intervals.begin(), intervals.end(),
>               [](const Interval& a, const Interval& b) { return a.first < b.first; });
>
>     std::vector<Interval> merged;
>     merged.reserve(intervals.size());
>     merged.push_back(intervals.front());
>     int overlap_minutes = 0;
>
>     for (std::size_t i = 1; i < intervals.size(); ++i) {
>         auto& prev = merged.back();
>         const auto& curr = intervals[i];
>         if (curr.first < prev.second) {
>             overlap_minutes += std::min(prev.second, curr.second) - curr.first;
>             prev.second = std::max(prev.second, curr.second);
>         } else {
>             merged.push_back(curr);
>         }
>     }
>     return {merged, overlap_minutes};
> }
>
> int main() {
>     auto [merged, dup_mins] = merge_shifts({{480, 720}, {690, 960}, {1020, 1200}});
>     assert(merged.size() == 2);
>     assert(merged[0].first == 480 && merged[0].second == 960);
>     assert(dup_mins == 30);
>     std::cout << "Merged count: " << merged.size() << " | Overlap min: " << dup_mins << "\n";
>     return 0;
> }
> ```
> **Bonus habit:** Notice `std::pair`, `reserve()`, `const auto&`, and zero raw pointers — the exact Modern C++ style used in ROS 2 nodes and robotics path planners.

---

← [[System Design (Scale & Reliability)]]  |  **Next:** [[Robotics Synergy Bridge (Shared CV & Edge)]] — Double-count every CV, ONNX, and RPi 5 session straight into your Robotics canvas.
