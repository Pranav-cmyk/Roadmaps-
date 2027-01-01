# Physics Core (Feynman Highlights) — Solutions
*Back to note: [[Physics Core (Feynman Highlights)]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

> [!check]- Solution — Ex 1
> With $I = mr^2$, $\tau = I\ddot{\theta}$ ($m = 0.5\,\text{kg}$, $\ddot{\theta} = 20\,\text{rad/s}^2$):
> - **Hip ($r = 0.1\,\text{m}$):** $I = 0.0050\,\text{kg}\cdot\text{m}^2$, $\tau = \mathbf{0.100\,\text{N}\cdot\text{m}}$
> - **Ankle ($r = 0.6\,\text{m}$):** $I = 0.1800\,\text{kg}\cdot\text{m}^2$, $\tau = \mathbf{3.600\,\text{N}\cdot\text{m}}$
> Moving 6× farther increases $I$ and $\tau$ by **$36\times$** (**`+3.500 N·m`** extra).


## Solution — Ex 2

> [!check]- Solution — Ex 2
> ```python
> import numpy as np, matplotlib.pyplot as plt
> def compute_com(links):
>     total_m = sum(m for _, m, _, _ in links)  # sum of all link masses
>     return sum(m * x for _, m, x, _ in links) / total_m, sum(m * y for _, m, _, y in links) / total_m, total_m
> foot_min, foot_max = -0.10, 0.12  # support polygon bounds (m)
> upright = [("torso", 10.0, 0.05, 0.90), ("thigh", 3.0, 0.02, 0.50), ("shin", 1.5, 0.00, 0.20)]
> tilted  = [("torso", 10.0, 0.20, 0.85), ("thigh", 3.0, 0.02, 0.50), ("shin", 1.5, 0.00, 0.20)]
> for name, pose in [("upright", upright), ("tilted", tilted)]:
>     cx, cy, M = compute_com(pose)
>     print(f"{name:8s}: M={M:.1f} kg  CoM=({cx:.4f}, {cy:.4f}) m  -> {'STABLE' if foot_min <= cx <= foot_max else 'TIPS OVER!'}")
> fig, ax = plt.subplots()
> ax.hlines(0, foot_min, foot_max, colors="green", linewidth=6, label="support polygon")
> for label, pose, col in [("upright", upright, "tab:blue"), ("tilted", tilted, "tab:red")]:
>     xs, ys = [0.0] + [p[2] for p in reversed(pose)], [0.0] + [p[3] for p in reversed(pose)]
>     cx, cy, _ = compute_com(pose)
>     ax.plot(xs, ys, "o-", color=col, label=label); ax.plot([cx, cx], [cy, 0], "--", color=col); ax.scatter([cx], [cy], s=120, color=col, marker="X")
> ax.set_aspect("equal"); ax.grid(True); ax.legend(); ax.set_title("Humanoid CoM vs Support Polygon"); plt.show()
> ```
> Output: `upright` `CoM=(0.0386, 0.7448)` → `STABLE` · `tilted` `CoM=(0.1421, 0.7103)` → `TIPS OVER!` (past `+0.12 m`).

