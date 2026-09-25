---
type: synthesis
up: "[[Moving-Material-IMC-Validation-Problems]]"
tags: [imc, validation, statistical-tests, sampling, material-motion]
supports: "[[Moving-Material-Multigroup-IMC-Implementation]]"
---

# Moving-Material IMC Statistical Validation

The Phase 6b repeated-seed corpus validates the volume, equilibrium, and face-source sampling laws against analytic or independently integrated moments.

## Configuration

The recorded result is for RadTranBook main commit `ac2636a` on 2026-09-25 using `/usr/local/bin/python3.13`.

```text
/usr/local/bin/python3.13 -m pytest -q \
  MG_IMC/fleck_cummings/tests/test_material_motion_statistical_validation.py
```

The corpus uses 12 seeds, `6201` through `6212`, and `12,000` particles per seed for each ensemble-moment result. Acceptance uses two-sided normal intervals with family error probability `alpha = 0.001` and a Bonferroni correction over each three-component metric family, giving a simultaneous critical value of `3.5879`. A separate convergence check compares `3,000` and `12,000` particles per seed.

Observed result: `7 passed in 3.81s`; an immediate isolated replay also passed all seven tests in `3.15s`. The complete focused moving-material suite passed `66` tests in `4.69s`.

## Results

| Ensemble | Expected mean | Observed pooled mean | Largest absolute standardized bias |
|---|---|---|---|
| Stationary volume direction | `(0, 0, 0)` | `(-0.002084, -0.000942, 0.001124)` | `1.370` |
| Stationary volume group fractions | `(0.011021, 0.228195, 0.760784)` | `(0.011014, 0.224611, 0.764375)` | `3.241` |
| Moving volume direction, `beta = (0.2,-0.3,0.45)` | `(0.2, -0.3, 0.45)` | `(0.200044, -0.301299, 0.449787)` | `1.041` |
| Moving equilibrium direction, `beta = (0.2,-0.3,0.45)` | `(0.240060, -0.360090, 0.540135)` | `(0.238912, -0.361383, 0.540795)` | `1.163` |
| Stationary left-face direction | `(2/3, 0, 0)` | `(0.667393, -0.000552, 0.000110)` | `1.169` |
| Moving left-face direction, `(beta_n,beta_t) = (0.4,0.3)` | `(0.739291, 0.3, 0)` from independent Gauss-Legendre quadrature | `(0.739865, 0.298482, 0.000495)` | `1.460` |

All standardized biases are below the simultaneous `3.5879` acceptance limit on this 12-seed, `144,000`-particle-per-ensemble corpus. Total emitted lab energy is deterministic for these equal-weight samplers and matched the analytic moving-volume and equilibrium energies to the asserted relative tolerance of `2e-15` for every seed.

The normalized root-mean-square direction error decreased by factors of `1.560` for the stationary volume sampler and `2.273` for the stationary face sampler when the per-seed population increased from `3,000` to `12,000`. Both fall inside the asserted `[1.4, 2.8]` interval around the independent-Monte-Carlo expectation of two.

## Reproducibility finding

The first isolated statistical run passed six tests, but the first combined-suite run failed the stationary multigroup fraction check: calling Python's `np.random.seed` did not reset the thread-local RNG used by the inherited Numba Planck sampler. The sampled distribution was not shown to be wrong, but the claimed repeated-seed experiment was not reproducible across test order.

Commit `ac2636a` adds `seed_moving_imc_random`, which validates the seed and synchronizes the Python/NumPy and Numba random streams. All moving-material stochastic tests now use that entry point. A direct replay test requires complete equality of particle weights, directions, continuous energies, groups, positions, times, and cell indices after reseeding.

## Limits of this result

The normal confidence bands assume the central-limit approximation for pooled sample means; they are not distribution-free guarantees. The convergence interval is deliberately broad because it compares only 12 fixed seed pairs. This tier validates source statistics at stationary and representative moderate moving states, not the near-light-speed face-flux sweep or complete time-dependent solver behavior.

The subsequent [stationary-solver regression](Moving-Material-IMC-Stationary-Regression) is complete. The three [paper validation problems](Moving-Material-IMC-Validation-Problems) remain open.

## Conclusion

The repeated-seed source samplers satisfy the Phase 6b moment, group-fraction, deterministic-energy, reproducibility, and Monte Carlo error-scaling checks at commit `ac2636a`. The subsequent zero-velocity regression against the stationary gray and multigroup implementations is recorded separately.

See also: [Stationary regression](Moving-Material-IMC-Stationary-Regression), [deterministic validation](Moving-Material-IMC-Deterministic-Validation), [validation problems](Moving-Material-IMC-Validation-Problems), [implementation decision](Moving-Material-Multigroup-IMC-Implementation), and [moving thermal sources](Moving-Material-Thermal-Sources).
