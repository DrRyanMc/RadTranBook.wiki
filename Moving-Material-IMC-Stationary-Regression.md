---
type: synthesis
up: "[[Moving-Material-IMC-Validation-Problems]]"
tags: [imc, validation, regression, stationary-limit, material-motion]
supports: "[[Moving-Material-Multigroup-IMC-Implementation]]"
---

# Moving-Material IMC Stationary Regression

The Phase 6c regression verifies that the moving-material solver reduces to the established stationary IMC behavior when material velocity is zero.

## Configuration

The recorded result is for RadTranBook main commit `43386a8` on 2026-09-25 using `/usr/local/bin/python3.13`.

```text
/usr/local/bin/python3.13 -m pytest -q \
  MG_IMC/fleck_cummings/tests/test_material_motion_stationary_regression.py
```

Observed result: `4 passed in 12.58s`. The complete focused moving-material suite passed `70` tests in `8.52s`.

## Gray slab regression

Five prescribed particles stream through a three-cell slab with cell opacities `(0.4, 1.2, 0.1) cm^-1`, no effective scattering, vacuum boundaries, and `Delta t = 0.04 ns`. The stationary `IMC/fleck_cummings/src/IMC1D.py` kernel and zero-velocity moving solver agree on:

- surviving particle weights, direction cosines, positions, and cell indices;
- cellwise implicit-capture deposition and path-length tallies;
- boundary leakage and transport event counts; and
- initial radiation energy partitioned among census, material deposition, and leakage.

Floating-point comparisons use relative tolerance `2e-14`; each implementation's radiation-energy balance closes to absolute tolerance `2e-14 GJ` on this prescribed-particle corpus.

The same census is also advanced through both high-level slab `step` functions with `theta = 0`, thermal emission suppressed by a temperature floor, no boundary source, and no population control. The resulting particle census, material temperature, census-derived radiation temperature, total radiation energy, boundary leakage, and energy residual agree at the same tolerances.

To make that comparison possible without introducing stochastic resampling, commit `43386a8` defines `NMax = 0` in the stationary gray solver as “combing disabled,” matching the existing stationary multigroup convention. Positive `NMax` behavior is unchanged.

## Source-energy regression

At zero velocity, moving equilibrium, material-volume, and face-source total energies were compared with the stationary gray slab samplers on a three-cell configuration with `6,000` particles per source call. Cellwise equilibrium and volume-source energies and total face energy agree to relative tolerance `2e-15`.

## Multigroup regression

The stationary 1-D multigroup solver is spherical, so a trajectory-by-trajectory slab comparison would mix frame physics with geometry. Instead, the stationary spherical emission cell was assigned radius `(3/(4 pi))^(1/3) cm`, giving unit volume, and its geometry-independent multigroup emission energy was compared with a unit-width zero-velocity moving slab cell.

For group edges `(0, 1, 3, 10) keV`, opacities `(1, 2, 4) cm^-1`, `T = 1 keV`, and `Delta t = 0.2 ns`, the stationary kernel's emitted group fractions are `(0.011021, 0.228195, 0.760784)`. Across 12 seeds, `7201` through `7212`, with `12,000` moving particles per seed, the observed fractions are `(0.010667, 0.225181, 0.764153)`. The largest absolute standardized bias is `2.996`, below the simultaneous `99.9%` Bonferroni limit of `3.5879`. Total emitted energy agrees with the stationary kernel to relative tolerance `2e-15` for every seed.

## Limits of this result

The gray result is an end-to-end matched slab step. The multigroup result covers the stationary spectral and emission-energy limit, not a full spatial run against `MG_IMC1D.py`, whose geometry is spherical, or a one-row `MG_IMC2D.py` calculation. A Cartesian 2-D comparison remains useful if later transport changes make a second spatial implementation necessary.

This tier does not reproduce the moving equilibrium, face-flux velocity sweep, or modified-Fleck-factor stability problem from the source paper.

## Conclusion

The moving solver has the expected zero-velocity gray slab limit and agrees with the stationary multigroup emission law at commit `43386a8`. The remaining Phase 6 work is reproduction of the published moving-material validation problems.

See also: [Statistical validation](Moving-Material-IMC-Statistical-Validation), [deterministic validation](Moving-Material-IMC-Deterministic-Validation), [validation problems](Moving-Material-IMC-Validation-Problems), and [implementation decision](Moving-Material-Multigroup-IMC-Implementation).
