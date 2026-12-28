# NumPy & Matplotlib — Bare-Minimum Toolkit (~15 min)

Think of **`NumPy`** as Python's **matrix calculator** and **`Matplotlib`** as its **graph paper**. Learn just the ~8 commands below and pick up everything else *only when a robot problem asks for it*.

### Terms used here

| Term / Symbol       | Plain-English meaning                                                       |
| ------------------- | --------------------------------------------------------------------------- |
| `np.array`          | NumPy vector or matrix (supports real math, unlike plain Python lists)      |
| `@`                 | Matrix multiply (applies the right transform first, then the left)          |
| `R` / `.T`          | Rotation matrix / transpose (swaps rows & columns; undoes a rotation)       |
| `det(R)`            | Determinant (checks scaling or mirror flip; `+1` = pure rotation)           |
| `np.allclose`       | Checks if two arrays match while ignoring tiny floating-point rounding dust |
| `rad` / `2π`        | Radians (angle unit computers use; `360° = 2π rad`, `180° = π rad`)         |
| `cos`, `sin`        | Trig functions turning an angle into `(x, y)` coordinates on a circle       |
| `plt.axis("equal")` | Locks X and Y scale so circles stay round and robot angles look true        |
| `v` / `t` / `r`     | Vector (arrow), angle/time step array, and radius from the origin           |
| `FK`                | Forward Kinematics (finding hand position from joint angles)                |

---

### One-Time Install

```bash
pip install numpy matplotlib
```

---

### The Only 8 Commands You Need Right Now

| Tool | Code | What it means (plain English) |
|---|---|---|
| **Vector / Matrix** | `v = np.array([1, 2])` | Stores numbers so math actually works (`[1, 2] * 3` won't repeat the list!) |
| **Matrix multiply** | `A @ B` | Applies transform `B` first, then `A` (never use `*` for matrices!) |
| **Transpose / flip** | `R.T` | Swaps rows ↔ columns (for rotations, `R.T` *undoes* the spin!) |
| **Angles & trig** | `np.deg2rad(90)`, `np.cos(a)`, `np.sin(a)` | Computers think in radians, not degrees |
| **Quick number ranges** | `np.linspace(0, 2*np.pi, 100)` | Makes 100 evenly spaced numbers between `0` and `2π` |
| **Matrix checks** | `np.linalg.det(R)`, `np.allclose(A, B)` | `det` checks area/flip; `allclose` ignores tiny `0.0000000001` float dust |
| **Draw lines / dots** | `plt.plot(x, y)` / `plt.scatter(x, y)` | Connects points with a line, or drops dots on graph paper |
| **Keep proportions true** | `plt.axis("equal"); plt.grid(True); plt.show()` | **Critical for robots!** Without `"equal"`, circles look like eggs and angles look wrong |

---

### 3 Fun 2-Minute Mini-Challenges

- [x] **Mini 1 — Spin an Arrow Like a Robot Arm:** Take an arrow pointing right `[1, 0]`, rotate it `0°, 45°, 90°, 135°, 180°` using `A @ v` (`@` = matrix multiply, `v` = vector), and draw a pinwheel!

> [!check]- Solution — Mini 1 (Pinwheel)
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> arrow = np.array([1.0, 0.0])  # points right along +X
> for deg in [0, 45, 90, 135, 180]:
>     a = np.deg2rad(deg)
>     R = np.array([[np.cos(a), -np.sin(a)], [np.sin(a), np.cos(a)]])
>     tip = R @ arrow           # matrix multiply rotates the vector!
>     plt.plot([0, tip[0]], [0, tip[1]], "o-", lw=3, label=f"{deg}°")
>
> plt.axis("equal"); plt.grid(True); plt.legend()
> plt.title("Same Vector, 5 Rotations"); plt.show()
> ```
> **Aha moment:** Every `R @ arrow` (`R` = rotation matrix) keeps length `1.0` — it only spins direction!

- [ ] **Mini 2 — Plot a Spiral (Hello, Trajectories!):** Make `t = np.linspace(0, 4*np.pi, 300)` (`t` = angle steps in radians), let radius `r` grow with `t`, and plot a smooth galaxy spiral.

> [!check]- Solution — Mini 2 (Spiral)
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> t = np.linspace(0, 4 * np.pi, 300)  # 300 smooth angle steps
> r = t / 10.0                        # radius grows steadily
> x, y = r * np.cos(t), r * np.sin(t) # polar -> (x, y) coordinates!
>
> plt.plot(x, y, lw=2, color="teal")
> plt.scatter([0], [0], s=80, color="orange", label="start")
> plt.axis("equal"); plt.grid(True); plt.legend()
> plt.title("Polar Spiral with NumPy + Matplotlib"); plt.show()
> ```
> **Aha moment:** Notice there's **no `for` loop** — `np.cos(t)` computes all 300 points in one instant!

- [ ] **Mini 3 — Draw a Tiny Stick Robot:** Use `plt.plot` for two links and `plt.scatter` for its shoulder, elbow, and hand. Change the two angles and watch it reach!

> [!check]- Solution — Mini 3 (Stick Robot)
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> a1, a2 = np.deg2rad(35), np.deg2rad(50)  # shoulder & elbow angles
> shoulder = np.array([0.0, 0.0])
> elbow = np.array([np.cos(a1), np.sin(a1)])
> hand = elbow + np.array([0.8 * np.cos(a1 + a2), 0.8 * np.sin(a1 + a2)])
>
> xs = [shoulder[0], elbow[0], hand[0]]
> ys = [shoulder[1], elbow[1], hand[1]]
> plt.plot(xs, ys, "-", lw=4, label="links")
> plt.scatter(xs, ys, s=120, zorder=5, color=["black", "royalblue", "crimson"], label="joints")
> plt.axis("equal"); plt.grid(True); plt.legend()
> plt.title(f"Hand at ({hand[0]:.2f}, {hand[1]:.2f})"); plt.show()
> ```
> **Aha moment:** Congrats — you just wrote your first 2-link **Forward Kinematics** (`FK`) visualizer! Now [[Linear Algebra & 3D Transforms]] and [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]] will feel effortless.

---

← [[01. Hardware & Compute Setup (LOQ + RPi 5)]]  |  **Next:** [[Linear Algebra & 3D Transforms]]
