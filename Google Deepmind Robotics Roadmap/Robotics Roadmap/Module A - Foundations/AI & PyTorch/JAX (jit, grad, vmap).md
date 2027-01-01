# JAX (`jit`, `grad`, `vmap`) — Phase 3

*Phase 3 · Weeks 7–8 (June–August 2027) · Goal: Rewrite your pendulum simulator in JAX and batch 1,000 environments on GPU with `vmap`.*

## 1. Introduction

In **Phase 3**, you transition from a single CPU pendulum to **thousands of parallel physics simulations** running together. JAX lets you write plain NumPy-style math and transform it with three pure functions: **`jit`** (compile fast XLA code), **`grad`** (automatic differentiation), and **`vmap`** (vectorize automatically across a batch dimension).

*Note:* **MuJoCo Playground 1.0** uses **PyTorch + RSL-RL** (whereas 0.2 used JAX) — follow the current quickstart, and use this module to master JAX's functional mental model for fast simulation, `MJX`, and research papers.

**Read / clone:** [JAX Documentation](https://docs.jax.dev/) · [MuJoCo Playground](https://github.com/google-deepmind/mujoco_playground) · [playground.mujoco.org](https://playground.mujoco.org/)

## 2. Quickstart — Jump Straight to What We're Building

Batch 1,000 pendulum steps at once using `jax.jit` + `jax.vmap` in 6 lines:

```python
import jax, jax.numpy as jnp

def step(state, u, dt=0.02, g=9.81, L=1.0):
    th, thd = state
    thd_next = thd + (-(g / L) * jnp.sin(th) + u) * dt
    return jnp.array([th + thd_next * dt, thd_next])

batch_step = jax.jit(jax.vmap(step, in_axes=(0, 0)))
states = jnp.zeros((1000, 2))
print(batch_step(states, jnp.ones(1000)).shape)  # (1000, 2)
```

## 3. Milestones (Phase 3 · Weeks 7–8)

### Week 7 — `jit` & `grad`

- [ ] Read the [JAX Quickstart & Sharp Bits](https://docs.jax.dev/en/latest/quickstart.html) (why functions must be pure — no in-place array edits).
- [ ] **Ex 1:** Differentiate a 1-step pendulum rollout with `jax.grad` and verify it matches finite differences.
- [ ] **Break it on purpose:** Put a Python `print()` or in-place mutation inside a `@jax.jit` function and observe what happens.

### Week 8 — `vmap` & Parallel Rollouts

- [ ] **Ex 2:** Rewrite your Phase 2 pendulum simulator in JAX and benchmark 1 env vs 1,024 batched envs with `jax.vmap` + `jax.lax.scan`.
- [ ] Compare speed against your NumPy loop and record the result in your lab notebook.
- [ ] **Gate:** 3-seed check running cleanly with `jax.random.PRNGKey`, documented with speed plot.

## 4. Key Terms Used

| Term | Plain-English meaning |
|---|---|
| `jax.jit` | Compiles a pure Python function into fast fused machine/GPU code (XLA) |
| `jax.grad` | Computes exact derivative of a scalar-output function automatically |
| `jax.vmap` | Automatically vectorizes a single-example function over a batch axis |
| `jax.lax.scan` | Fast compiled loop for stepping physics over time without Python overhead |
| `PRNGKey` | Explicit random seed state required for reproducible parallel JAX runs |
| `Purity` | No hidden global state or in-place mutations inside traced functions |

## 5. Next Module

← [[Backprop & Neural Nets (micrograd)]]  |  **Next:** [[MuJoCo Playground]] — Run Unitree G1 walking with Playground 1.0 (PyTorch + RSL-RL).
