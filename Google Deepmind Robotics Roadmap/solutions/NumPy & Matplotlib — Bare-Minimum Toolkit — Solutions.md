# NumPy & Matplotlib — Bare-Minimum Toolkit — Solutions
*Back to note: [[NumPy & Matplotlib — Bare-Minimum Toolkit]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Mini 1 (Pinwheel)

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


## Solution — Mini 2 (Spiral)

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


## Solution — Mini 3 (Stick Robot)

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

