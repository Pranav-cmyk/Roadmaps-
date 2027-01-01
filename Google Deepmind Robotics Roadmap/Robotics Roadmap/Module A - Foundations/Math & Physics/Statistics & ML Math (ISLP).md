# Statistics & ML Math (Lean ISLP)

*1-Week Module · Module A (Math & Physics) · Goal: Spot overfitting, measure eval noise, and trust real policy improvements over luck*

## 1. Introduction

Training robot policies is applied statistics: spotting overfitting, measuring seed variance, splitting validation data cleanly, and surviving distribution shift.

**How this builds toward Sim → Humanoid:** When comparing two sim-to-real checkpoints, is **65% better than 55%**? At `N = 20` rollouts (11/20 vs 13/20), $\text{SE} = \sqrt{0.6 \times 0.4 / 20} \approx 11\%$ (`SE` = standard error). Always report confidence intervals (`CI`) across multiple seeds & larger `N` before promoting a policy to real hardware.

**Lean Chapters & Cross-Roadmap Bridge:**

| ISLP Chapter | Core Idea | Pairs With Card |
|---|---|---|
| **Ch. 2** | Bias-variance & train/test error | [[Perceptron & Gradient Descent]] |
| **Ch. 3–4** | Linear/Logistic regression & Bayes classifier | [[Probability & Estimation]] |
| **Ch. 5** | Cross-validation (`CV`) & bootstrap | Eval noise checks (Stage 4 VLAs) |
| **Ch. 6** | Ridge/Lasso (`weight_decay`) | [[Perceptron & Gradient Descent]] & [[Transformers & Attention]] |
| **Ch. 10** | Deep learning overview | [[Backprop & Neural Nets (micrograd)]] & [[CNNs & Visual Features]] |
| **Ch. 12** | `PCA` & K-means | [[Linear Algebra & 3D Transforms]] *(eigenvectors!)* |

*(Skip Ch. 11 & 13 for now. Companion book: Welch Labs **Illustrated Guide to AI** Ch. 6 — Neural Scaling Laws, p. 217.)*

**Read / clone:** [An Introduction to Statistical Learning with Python (ISLP — Free PDF/Labs)](https://www.statlearning.com/)

---

## 2. Quickstart — Jump Straight to What We're Building

See how often random noise tricks you into thinking two *identical* 60% policies differ by ≥10%:

```python
import random
rng, p_true, trials = random.Random(42), 0.6, 1000
for N in [20, 100]:
    fooled = sum(abs(sum(rng.random() < p_true for _ in range(N))/N - sum(rng.random() < p_true for _ in range(N))/N) >= 0.10 for _ in range(trials))
    print(f"N={N:3d} -> fooled by >=10% gap: {fooled/trials*100:5.1f}%")
```

**Expected output:** `N= 20 -> fooled by >=10% gap:  45.9%` · `N=100 -> fooled by >=10% gap:  13.4%`

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Bias-Variance & Eval Noise

- [ ] Watch [StatQuest — Intro to ML (12m)](https://www.youtube.com/watch?v=Gv9_4yMHFhI)
- [ ] Skim `ISLP` Ch. 2 ([ISLP PDF/Labs](https://www.statlearning.com/))
- [ ] Run **Ex 1** and write down your minimum rollout count `N`

> **Why it matters:** Shows the train vs test gap and why small evals (`N=20`) look like coin-flip noise — keeping you from chasing fake policy gains.

**Try it:**

- [ ] **Ex 1 (Eval Noise Simulator):** Simulate two policies with *identical* true success rate `p = 0.6` over `N = 10, 20, 100, 500` trials (`N` = rollouts per policy), repeated 1,000 times. How often does noise fool you into thinking one beats the other by ≥10%?

> [!check]- Solution — Ex 1
> ```python
> import random
> rng, p_true, trials = random.Random(42), 0.6, 1000
> for N in [10, 20, 100, 500]:  # rollout count per policy
>     fooled = sum(abs(sum(rng.random() < p_true for _ in range(N)) / N - sum(rng.random() < p_true for _ in range(N)) / N) >= 0.10 for _ in range(trials))
>     print(f"N={N:3d} rollouts -> fooled by >=10% gap: {fooled / trials * 100:5.1f}%")
> ```
> Seed 42: `N=10`: `54.5%` · `N=20`: `45.9%` · `N=100`: `13.4%` · `N=500`: `0.1%`. Use ≥50–100 rollouts (or Wilson/bootstrap `CI`s = confidence intervals).

---

### Day 2 (~40 min) — Regularization & CV

- [ ] Watch Ridge/Lasso & `CV` videos via [StatQuest Index](https://statquest.org/video-index/) *(<= 25 min)*
- [ ] Watch least-squares in [MIT 18.06 Lec 1](https://www.youtube.com/watch?v=J7DzL2_Na80) *(Part 1, <= 40 min)* (skim ISLP Ch. 3–6)
- [ ] Run **Ex 2** to plot the U-shaped validation `MSE` (mean squared error)

> **Why it matters:** Connects L2 Ridge directly to `AdamW weight_decay` and teaches `CV` (cross-validation) hygiene before training big robot policies.

**Try it:**

- [ ] **Ex 2 (Bias-Variance Plot):** Fit polynomial degrees 1, 3, and 15 to noisy sine-wave points. Plot train vs validation `MSE` (mean squared error) to feel overfitting visually.

> [!check]- Solution — Ex 2
> ```python
> import numpy as np, matplotlib.pyplot as plt
> rng = np.random.default_rng(0)
> x_tr = np.sort(rng.uniform(-np.pi, np.pi, 20))  # 20 noisy training points
> y_tr = np.sin(x_tr) + rng.normal(0, 0.25, size=x_tr.shape)
> x_va = np.linspace(-np.pi, np.pi, 200)          # 200 held-out validation points
> y_va = np.sin(x_va) + rng.normal(0, 0.25, size=x_va.shape)
> mse = lambda a, b: float(np.mean((a - b) ** 2))
> fig, axes = plt.subplots(1, 3, figsize=(12, 3.5), sharey=True)
> for ax, deg in zip(axes, [1, 3, 15]):
>     coeffs = np.polyfit(x_tr, y_tr, deg)
>     p_tr, p_va = np.polyval(coeffs, x_tr), np.polyval(coeffs, x_va)
>     tr_err, va_err = mse(p_tr, y_tr), mse(p_va, y_va)
>     print(f"deg={deg:2d}  train_MSE={tr_err:.4f}  val_MSE={va_err:.4f}")
>     ax.scatter(x_tr, y_tr, s=25, label="train"); ax.plot(x_va, np.sin(x_va), "k--", alpha=0.5, label="true sin")
>     ax.plot(x_va, p_va, "r", label=f"deg {deg}"); ax.set_title(f"deg={deg} | val MSE={va_err:.3f}")
>     ax.set_ylim(-2.5, 2.5); ax.grid(True); ax.legend(fontsize=8)
> plt.tight_layout(); plt.show()
> ```
> `deg=1` underfits (high bias) · `deg=3` lowest val MSE · `deg=15` overfits (train `≈0`, val explodes).

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ISLP` | *An Introduction to Statistical Learning with Python* (free book) |
| `ML` / `PDF` | Machine Learning / downloadable document format for the book |
| `SE` | Standard Error (typical random wiggle in a measured rate; shrinks as `1/√N`) |
| `N` | Sample size (number of robot evaluation rollouts/trials) |
| `p` | True success probability (e.g., `0.6` = succeeds 60% of the time) |
| `CI` | Confidence Interval (plausible range for the true success rate) |
| `CV` | Cross-Validation (testing on held-out splits to catch overfitting) |
| `MSE` | Mean Squared Error (average squared prediction error; lower is better) |
| `Bias` / `Variance` | Underfitting (too simple) vs overfitting (memorizing random noise) |
| `Ridge` / `Lasso` | Regularization adding L2 (`weight_decay`) or L1 penalty to prevent overfitting |
| `AdamW` | Common neural-network optimizer with built-in L2 `weight_decay` |
| `PCA` / `K-means` | Principal Component Analysis (finds main axes) / clustering algorithm |

---

## 5. Next Module

← [[Physics Core (Feynman Highlights)]]  |  **Next:** [[C# & Simulation Loop (Unity)]] — Translate that math into 3D simulation loops inside Unity.
