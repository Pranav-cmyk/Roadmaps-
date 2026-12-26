# Statistics & ML Math (Lean ISLP)

Policy training is applied statistics: overfitting, seed variance, validation splits, and distribution shift.

## Lean Chapters

- **Ch. 2:** Bias-Variance & train/test error · **Ch. 3–4:** Linear/Logistic regression · **Ch. 5:** CV & bootstrap · **Ch. 6:** Ridge/Lasso (`weight_decay`) · **Ch. 12:** PCA & K-means *(skip Ch. 11 & 13 for now)*.

### Is 65% Better Than 55%?

At `N = 20` rollouts (11/20 vs 13/20), $\text{SE} = \sqrt{0.6 \times 0.4 / 20} \approx 11\%$. Always report confidence intervals across multiple seeds & larger `N`.

**Read / clone:** [An Introduction to Statistical Learning with Python (ISLP — Free PDF/Labs)](https://www.statlearning.com/)

### Daily milestones

- [ ] **Day 1 (~35 min) — Bias-Variance & Eval Noise:** [StatQuest — Intro to ML (12m)](https://www.youtube.com/watch?v=Gv9_4yMHFhI) + skim ISLP Ch. 2 ([ISLP PDF/Labs](https://www.statlearning.com/)). *Focus:* train vs test gap & `N=20` coin-flip noise. *Done:* **Ex 1** runs + minimum `N` noted.
- [ ] **Day 2 (~40 min) — Regularization & CV:** Ridge/Lasso & CV videos via [StatQuest Index](https://statquest.org/video-index/) + least-squares in [MIT 18.06 Lec 1](https://www.youtube.com/watch?v=J7DzL2_Na80) (skim ISLP Ch. 3–6). *Focus:* L2 Ridge = `AdamW weight_decay`, CV hygiene. *Done:* **Ex 2** plots U-shaped val MSE.

### Try it

- [ ] **Ex 1 (Eval Noise Simulator):** Simulate two policies with *identical* true success rate `p = 0.6` over `N = 10, 20, 100, 500` trials, repeated 1,000 times. How often does noise fool you into thinking one beats the other by ≥10%?

> [!check]- Solution — Ex 1
> ```python
> import random
> rng, p_true, trials = random.Random(42), 0.6, 1000
> for N in [10, 20, 100, 500]:
>     fooled = sum(abs(sum(rng.random() < p_true for _ in range(N)) / N - sum(rng.random() < p_true for _ in range(N)) / N) >= 0.10 for _ in range(trials))
>     print(f"N={N:3d} rollouts -> fooled by >=10% gap: {fooled / trials * 100:5.1f}%")
> ```
> Seed 42: `N=10`: `54.5%` · `N=20`: `45.9%` · `N=100`: `13.4%` · `N=500`: `0.1%`. Use ≥50–100 rollouts (or Wilson/bootstrap CIs).

- [ ] **Ex 2 (Bias-Variance Plot):** Fit polynomial degrees 1, 3, and 15 to noisy sine-wave points. Plot train vs validation MSE to feel overfitting visually.

> [!check]- Solution — Ex 2
> ```python
> import numpy as np, matplotlib.pyplot as plt
> rng = np.random.default_rng(0)
> x_tr = np.sort(rng.uniform(-np.pi, np.pi, 20))
> y_tr = np.sin(x_tr) + rng.normal(0, 0.25, size=x_tr.shape)
> x_va = np.linspace(-np.pi, np.pi, 200)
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

← [[Physics Core (Feynman Highlights)]]  |  **Next:** [[C# & Simulation Loop (Unity)]] — Translate that math into 3D simulation loops inside Unity.
