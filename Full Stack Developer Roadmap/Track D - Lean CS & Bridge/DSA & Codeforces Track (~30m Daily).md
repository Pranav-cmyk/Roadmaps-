# DSA & Codeforces Track (~30 min/day)

*Daily Habit · CS & Robotics Bridge · Goal: Build fast, calm interview & C++17 problem-solving in 30 min/day using Codeforces + NeetCode*

## 1. Introduction

This is your lean daily practice loop matching **`2027-2028 Master Plan`** (`0.5 h/day = 3 h/week · 3 problems/week, 1 also in C++`).

- **Codeforces (800 → 1400 rating):** sharpens reading constraints, edge cases, greedy/math intuition, and bug-free **Modern C++17** under time pressure.
- **NeetCode / LeetCode:** teaches the exact **interview data structures & patterns** (Hash Maps, Sliding Window, Trees, Graphs, Heaps, DP) you'll get asked in Full Stack AI & Robotics SWE interviews.

**Read / practice:** [NeetCode Practice](https://neetcode.io/practice) · [CSES Problem Set](https://cses.fi/problemset/) · [CP-Algorithms](https://cp-algorithms.com/) · [Competitive Programmer's Handbook (PDF)](https://cses.fi/book/book.pdf) · [Short Codeforces Problems by Rating](https://github.com/alwa97/codeforces-1000) · [LeetCode Company-Wise](https://github.com/liquidslr/leetcode-company-wise-problems)

---

## 2. The 30-Minute Daily Loop

Do this right after coaching — **stop at 30 minutes**, no grinding:

| Time | Action |
|---|---|
| **0–5 min** | Read carefully. Write constraints (`n`, time limit) and 2 edge cases (`n=1`, empty, all-equal). |
| **5–20 min** | Solve on paper first, then code (**zero peeking**). |
| **20–27 min** | If stuck, read **only the editorial idea** (not code), close it, and write it from memory. |
| **27–30 min** | Log 2 lines below: *pattern used · bug hit · time & space complexity*. |

**Weekly 3-Problem Mix (fits `3 h/week`):**
- **2 problems:** 1 **NeetCode/LeetCode** pattern + 1 **Codeforces** problem at your current rating band.
- **1 problem in Modern C++17:** solve or port using `std::vector`, `std::sort`, `std::priority_queue`, `const&` *(double-counts for ROS 2!)*.

---

## 3. 12-Week Ladder (Codeforces 800 → 1400 + Interview Patterns)

| Weeks | CF Rating | Interview Pattern (NeetCode) | C++17 Skill Unlocked | Gate |
|---|---|---|---|---|
| **1–2** | `800–900` | Arrays & Hashing | `std::vector`, `unordered_map`, fast I/O | 6 solved, 2 in C++17 |
| **3–4** | `900–1000` | Two Pointers & Sliding Window | `std::sort` + lambda comparators | 6 solved, clean `O(n)` windows |
| **5–6** | `1000–1100` | Prefix Sums, Intervals & Stacks | `std::pair`, `std::stack`, `const&` | Shift-overlap & bracket checks |
| **7–8** | `1100–1200` | Binary Search & Heaps | `std::lower_bound`, `priority_queue` | 1 binary-search-on-answer |
| **9–10** | `1200–1300` | Trees, BFS/DFS & Shortest Path | Adjacency lists + `std::queue` | Clean grid/tree traversal in C++ |
| **11–12** | `1300–1400` | 1D/2D DP + 1 Virtual Div. 3/4 | Memoization + bottom-up tables | 1 timed mock contest logged |

*Pick short, high-signal Codeforces problems from [codeforces-1000](https://github.com/alwa97/codeforces-1000) or the matching [CSES Problem Set](https://cses.fi/problemset/) section.*

---

## 4. Fast C++17 Starter Template

Save as `sol.cpp` and compile with `g++ -std=c++17 -Wall -Wextra -O2 sol.cpp && ./a.out`:

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    if (!(cin >> n)) return 0;
    vector<int> a(n);
    for (int& x : a) cin >> x;

    sort(a.begin(), a.end());
    for (int x : a) cout << x << ' ';
    cout << '\n';
}
```

---

## 5. Rolling Practice Log (Add 1 Line Per Session)

| Date | Platform & Problem | Rating / Pattern | Lang | Bug / Takeaway |
|---|---|---|---|---|
| `YYYY-MM-DD` | *Example: CF 800 — Array* | `800 / Implementation` | `C++17` | Forgot `n == 1` edge case |

---

## 6. Key Terms Used

| Term | Plain-English meaning |
|---|---|
| `Rating (800–1400)` | Codeforces difficulty score (start at 800; move up once you solve ~4/5 in <20m) |
| `Editorial` | Official solution idea published after a contest (read only the idea, then rewrite!) |
| `Virtual Contest` | Taking a past timed Div. 3/4 round solo for realistic interview pacing |
| `Binary Search on Answer` | Searching the valid answer space when checking feasibility is easy |
| `BFS` / `DFS` | Breadth-first (shortest unweighted path) / Depth-first (trees, components) |
| `DP` | Dynamic Programming: caching overlapping subproblem results |
| `const&` | C++ read-only reference — avoids copying vectors/strings |
| `sync_with_stdio(false)` | Makes C++ `cin`/`cout` fast enough for large competitive inputs |

---

## 7. Next Module

← [[DSA Interview Track (Lean)]]  |  **Next:** [[Robotics Synergy Bridge (Shared CV & Edge)]] — Reuse your C++17 graph & priority-queue muscle inside ROS 2.
