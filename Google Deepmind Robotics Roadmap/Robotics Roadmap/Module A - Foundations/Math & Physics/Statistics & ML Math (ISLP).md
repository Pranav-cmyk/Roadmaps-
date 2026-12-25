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

### Watch & learn

1. **Start With Visual Intuition:** Watch [A Gentle Introduction to Machine Learning — StatQuest](https://www.youtube.com/watch?v=Gv9_4yMHFhI) and use the [StatQuest Video Index](https://statquest.org/video-index/) alongside each ISLP chapter (bias–variance, regression, cross-validation, trees).
2. **Linear Algebra Backbone:** When regression matrix formulas appear, review [MIT 18.06 Linear Algebra — Lecture 1 (Gilbert Strang)](https://www.youtube.com/watch?v=J7DzL2_Na80) to keep least-squares projections crystal clear.

### Try it

- [ ] **Ex 1 (Eval Noise Simulator):** Simulate two policies with *identical* true success rate `p = 0.6` over `N = 10, 20, 100, 500` trials, repeated 1,000 times. How often does noise fool you into thinking one beats the other by ≥10%?
- [ ] **Ex 2 (Bias-Variance Plot):** Fit polynomial degrees 1, 3, and 15 to noisy sine-wave points. Plot train vs validation MSE to feel overfitting visually.

---

← [[Physics Core (Feynman Highlights)]]  |  **Next:** [[C# & Simulation Loop (Unity)]] — Translate that math into 3D simulation loops inside Unity.
