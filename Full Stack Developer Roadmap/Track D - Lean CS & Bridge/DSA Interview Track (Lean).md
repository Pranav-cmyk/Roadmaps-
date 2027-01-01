# DSA Interview Track (Lean)
*1-Week Module · Track D · Goal: Ship 2–3 pattern-focused problems in Python & port 1 to Modern C++17*

---

## 1. Introduction

Skip grinding 500 random LeetCode problems — ship **2–3 targeted problems per week** focused on patterns that show up in real interviews, backends, and robotics (graphs, BFS, A\*, sliding windows, hash maps, intervals, heaps, and trees).

Every problem here reinforces real engineering work: **Intervals** catch duplicate/overlapping worker shifts in Gaurav's Startup, while **Priority Queues / Graphs** power A\* pathfinding in your Robotics roadmap.

**Read / clone:** [LeetCode Company-Wise Problems (from Routine.canvas)](https://github.com/liquidslr/leetcode-company-wise-problems) · **Daily 30m loop:** [[DSA & Codeforces Track (~30m Daily)]]

---

## 2. Quickstart — Jump Straight to What We're Building

Test the tiny shift-overlap detector you'll ship in both Python and Modern C++17 this week:

```python
shifts = sorted([(480, 720), (690, 960), (1020, 1200)])
overlap = sum(max(0, min(b1, e2) - s2) for (_, b1), (s2, e2) in zip(shifts, shifts[1:]))
print(f"Flagged overlap: {overlap} min")
```

**Expected output:** `Flagged overlap: 30 min`

---

## 3. Daily Milestones (1-Week Module)

> [!tip] Pacing Rule
> Keep each study session tight (**≤ 55 min** per video/topic slice).

### Day 1 (~35 min) — Pattern + 2 Python Problems

- [ ] Review [NeetCode Courses](https://neetcode.io/courses) (Arrays/Hashing → Two Pointers → Sliding Window → Intervals → Trees → Graphs/Heaps → DP (dynamic programming)).
- [ ] Pick 2 matching problems from [LeetCode Company-Wise Problems](https://github.com/liquidslr/leetcode-company-wise-problems).
- [ ] Drill trigger phrases: overlapping shifts → Merge Intervals (`O(n log n)` sort); weighted grid → Dijkstra/A\* (heuristic shortest path); window max → Sliding Window.
- [ ] Solve Intervals & A\* in Python (**Ex 1**).

> **Why it matters:** Recognizing the pattern cue in a problem statement turns "blank screen panic" into a calm, repeatable recipe you also reuse in shift billing and robot path planning.

**Try it:**

- [ ] Pick 1 pattern per week (e.g., **Intervals** for shift overlap/overtime detection in Gaurav's Startup, **Priority Queues / Graphs** for A\* (heuristic grid search) in Robotics!).

> **Solution (Ex 1 (Python: Intervals Shift Overlap + A\* Grid)):** [[DSA Interview Track (Lean) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~30 min) — Port 1 to Modern C++17

- [ ] Port one Python solution using `std::vector`, `std::sort`, `std::priority_queue`, and `const&` — zero raw `new`/`delete`.
- [ ] Map Python containers to C++ equivalents (`list` → `vector`, `heapq` → `priority_queue`, `dict` → `unordered_map`).
- [ ] Compile cleanly with `-Wall -Wextra -std=c++17` and pass asserts (**Ex 2**).

> **Why it matters:** Porting tiny algorithms straight into Modern C++17 builds the exact muscle memory ROS 2 robotics nodes expect without needing separate study hours.

**Try it:**

- [ ] Solve 2 problems in Python **and** port 1 per fortnight into **Modern C++** (using `std::vector` and `const&` — directly feeds Robotics B1!).

> **Solution (Ex 2 (Modern C++17 `merge_shifts`)):** [[DSA Interview Track (Lean) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `DSA` | Data Structures & Algorithms — reusable ways to organize and search data |
| `BFS` | Breadth-First Search — explores a graph/grid layer by layer (shortest unweighted path) |
| `Dijkstra` | Shortest-path algorithm for weighted graphs using a min-heap |
| `A*` | Goal-guided shortest-path search (`cost so far + heuristic estimate`) |
| `heuristic` (`h`) | Fast guess of remaining distance (here Manhattan: `|Δrow| + |Δcol|`) |
| `Sliding Window` | Two pointers tracking a moving subarray/time window without re-scanning |
| `Two Pointers` | Two indices moving inward or forward together to avoid nested loops |
| `Hash Map` (`dict`) | Key-value lookup table with average constant-time access |
| `Intervals` | `[start, end]` ranges (like shifts) merged by sorting start times |
| `Heap` / `Priority Queue` | Data structure always popping the smallest/highest-priority item first (`heapq`) |
| `DP` | Dynamic Programming — caching overlapping subproblem results |
| `O(n log n)` | Typical sorting cost (fast even for tens of thousands of shifts) |
| `std::vector` / `std::sort` | Modern C++ dynamic array / built-in sorter |
| `std::priority_queue` | Modern C++ heap container (counterpart to Python's `heapq`) |
| `const&` | C++ read-only reference — avoids copying objects in memory |
| `new` / `delete` | Manual raw C++ heap memory calls (avoid — use RAII containers like `vector`) |
| `-Wall -Wextra -std=c++17` | Compiler flags enabling strict warnings and the C++17 standard |
| `-O2` | Compiler optimization flag for fast native binaries |

---

## 5. Next Module

← [[System Design (Scale & Reliability)]]  |  **Next:** [[Robotics Synergy Bridge (Shared CV & Edge)]] — Double-count every CV, ONNX, and RPi 5 session straight into your Robotics canvas.
