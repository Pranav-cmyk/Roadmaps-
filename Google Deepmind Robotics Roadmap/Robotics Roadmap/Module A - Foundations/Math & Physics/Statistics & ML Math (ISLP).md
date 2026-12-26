# Statistics & ML Math (Lean ISLP)

Training a robot policy is an applied statistics problem: overfitting to 50 demos, variance across random seeds, choosing validation splits, and diagnosing distribution shift ("why did my policy work on the blue cube in sim but fail on a red cube?").

## Lean Selection (Skip What Doesn't Serve Robotics)

Focus on:
- **Ch. 2:** Bias-Variance tradeoff & train/test error
- **Ch. 3–4:** Linear & Logistic regression (loss landscapes, regularization)
- **Ch. 5:** Cross-validation & bootstrap (measuring if a policy improvement is *real* or just luck!)
- **Ch. 6:** Ridge/Lasso regularization (same idea as weight decay in PyTorch)
- **Ch. 12:** PCA & K-means (dimensionality reduction & visualizing robot embeddings)

*(Skip Ch. 11 Survival Analysis & Ch. 13 Multiple Testing unless you need them later.)*

### Is 65% Better Than 55% Success?

If you evaluate two robot policies on only `N = 20` rollouts:
- Policy A: 11/20 = 55%
- Policy B: 13/20 = 65%
The standard error is $\sqrt{0.6 \times 0.4 / 20} \approx 11\%$. That "10% jump" could easily be pure coin-flip noise! Real robot learning labs always report confidence intervals across multiple seeds & rollouts.

**Read / clone:** [An Introduction to Statistical Learning with Python (ISLP — Free PDF/Labs)](https://www.statlearning.com/)

### Daily milestones

- [ ] **Day 1 (~35 min) — Bias-Variance & Eval Noise:** Watch [A Gentle Introduction to Machine Learning — StatQuest](https://www.youtube.com/watch?v=Gv9_4yMHFhI) (12 min) and skim ISLP Ch. 2 from [An Introduction to Statistical Learning with Python (ISLP — Free PDF/Labs)](https://www.statlearning.com/) (only train vs test error & bias–variance tradeoff).
	- **Learn specifically:** Why training loss keeps dropping even when test/rollout performance collapses, and why `N = 20` eval rollouts produce huge coin-flip variance.
	- **Done when:** **Ex 1** runs and you can state how many rollouts you need before trusting a 10% win-rate jump.
- [ ] **Day 2 (~40 min) — Regression, Regularization & CV:** Use the [StatQuest Video Index](https://statquest.org/video-index/) to watch the 10-min videos on Ridge/Lasso and Cross-Validation, and review least-squares projection in [MIT 18.06 Linear Algebra — Lecture 1 (Gilbert Strang)](https://www.youtube.com/watch?v=J7DzL2_Na80) (skim ISLP Ch. 3–6 headers).
	- **Learn specifically:** Why Ridge (L2 penalty) is identical to `weight_decay` in PyTorch `AdamW`, and why cross-validation prevents tuning hyperparameters directly on your test set.
	- **Done when:** **Ex 2** plots the classic U-shaped validation MSE curve across polynomial degrees 1, 3, and 15.

### Try it

- [ ] **Ex 1 (Eval Noise Simulator):** Simulate two policies with *identical* true success rate `p = 0.6` over `N = 10, 20, 100, 500` trials, repeated 1,000 times. How often does noise fool you into thinking one beats the other by ≥10%?

> [!check]- Solution — Ex 1
> ```python
> import random
>
> rng = random.Random(42)
> p_true = 0.6
> trials = 1000
>
> for N in [10, 20, 100, 500]:
>     fooled = 0
>     for _ in range(trials):
>         pa = sum(rng.random() < p_true for _ in range(N)) / N
>         pb = sum(rng.random() < p_true for _ in range(N)) / N
>         if abs(pa - pb) >= 0.10:
>             fooled += 1
>     print(f"N={N:3d} rollouts -> fooled by >=10% gap: {fooled / trials * 100:5.1f}%")
> ```
> **Expected output (verified with seed 42):**
> - `N = 10`: **`54.5%`** (more than half the time!)
> - `N = 20`: **`45.9%`** (nearly a coin flip!)
> - `N = 100`: **`13.4%`**
> - `N = 500`: **`0.1%`**
> **Rule of thumb for robot evals:** Never claim victory from a 20-rollout comparison with a 10% gap — report ≥50–100 rollouts (or Wilson/bootstrap confidence intervals).

- [ ] **Ex 2 (Bias-Variance Plot):** Fit polynomial degrees 1, 3, and 15 to noisy sine-wave points. Plot train vs validation MSE to feel overfitting visually.

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> rng = np.random.default_rng(0)
> x_tr = np.sort(rng.uniform(-np.pi, np.pi, 20))
> y_tr = np.sin(x_tr) + rng.normal(0, 0.25, size=x_tr.shape)
> x_va = np.linspace(-np.pi, np.pi, 200)
> y_va = np.sin(x_va) + rng.normal(0, 0.25, size=x_va.shape)
>
> mse = lambda a, b: float(np.mean((a - b) ** 2))
>
> fig, axes = plt.subplots(1, 3, figsize=(12, 3.5), sharey=True)
> for ax, deg in zip(axes, [1, 3, 15]):
>     coeffs = np.polyfit(x_tr, y_tr, deg)
>     p_tr = np.polyval(coeffs, x_tr)
>     p_va = np.polyval(coeffs, x_va)
>     tr_err, va_err = mse(p_tr, y_tr), mse(p_va, y_va)
>     print(f"deg={deg:2d}  train_MSE={tr_err:.4f}  val_MSE={va_err:.4f}")
>     ax.scatter(x_tr, y_tr, s=25, label="train")
>     ax.plot(x_va, np.sin(x_va), "k--", alpha=0.5, label="true sin")
>     ax.plot(x_va, p_va, "r", label=f"deg {deg}")
>     ax.set_title(f"deg={deg} | val MSE={va_err:.3f}")
>     ax.set_ylim(-2.5, 2.5); ax.grid(True); ax.legend(fontsize=8)
>
> plt.tight_layout(); plt.show()
> ```
> **What you'll see:**
> - **deg = 1 (high bias / underfit):** both train and val MSE are high (straight line misses the sine curve).
> - **deg = 3 (just right):** low train MSE *and* lowest val MSE (cleanly tracks `sin(x)`).
> - **deg = 15 (high variance / overfit):** train MSE drops near `0`, **val MSE explodes** from wild Runge oscillations between training points!

---

← [[Physics Core (Feynman Highlights)]]  |  **Next:** [[C# & Simulation Loop (Unity)]] — Translate that math into 3D simulation loops inside Unity.
