---
type: concept
up: "[[Material-Motion-Corrections-for-IMC]]"
tags: [imc, fleck-factor, effective-scattering, stability]
source: /Users/ryanmcclarren/Downloads/48031827.pdf
dependsOn: "[[Operator-Split-Radiation-Hydrodynamics-Coupling]]"
---

# Moving-Material Fleck Factor

For the paper's operator split, motion multiplies the stationary Fleck-factor denominator by the Lorentz factor and therefore increases effective scattering.

## Derivation result

Define the material coupling coefficient

```text
beta_FC = 4 a T^3 / (rho c_v),
```

where this `beta_FC` is unrelated to velocity ratio `beta = v/c`. Linearizing end-of-step thermal emission and using the [operator-split material equation](Operator-Split-Radiation-Hydrodynamics-Coupling) gives

```text
f = 1 / (1 + gamma beta_FC c sigma_P Delta t).
```

This is Gentile and Morel Eq. 54. In a code with an implicitness parameter `theta` or `alpha`, the stationary implementation may already use that parameter in the denominator; its placement in a moving-material generalization must follow the code's chosen time discretization rather than be inferred solely from Eq. 54.

## Effective interactions

The semi-implicit transport equation has reduced effective absorption `f sigma_L` and effective scattering `(1-f) sigma_L`. The redistribution kernel has the same lab-frame angular and frequency dependence as moving thermal emission. This means the change is not only a scalar update to `f`: a complete implementation also needs the [motion-aware emission distribution](Moving-Material-Thermal-Sources) for effective-scattering outcomes.

Since `gamma >= 1`, motion decreases `f` relative to the same stationary material state, time step, and Planck opacity. Consequently `(1-f)` increases and the coupling becomes more implicit.

## Reported stability test

The [paper's one-zone test](Moving-Material-IMC-Validation-Problems#modified-fleck-factor-stability) uses `v = 0.9 c`, `sigma_F = 100`, `c_v = rho = 1`, initial `T_r = T = 1`, temperature-1 face sources, `Delta t = 1`, and `10^6` particles. The original factor produces growing material-temperature oscillations for `alpha <= 1/2`; Eq. 54 remains stable (pp. 17-19, Fig. 4).

This is source-reported evidence and has not yet been reproduced in RadTranBook.

## Repository insertion points

- Gray 1-D: `IMC/fleck_cummings/src/IMC1D.py` currently evaluates `f = 1/(1 + theta beta sigma_a c dt)` per cell and then sets effective absorption and scattering.
- Multigroup 1-D: `MG_IMC/fleck_cummings/src/MG_IMC1D.py` first computes the Planck-weighted `sigma_P`, then the per-cell factor and groupwise effective opacities.
- Moving multigroup slab: Phase 3 of `MG_IMC/fleck_cummings/src/MG_IMC1DMoving.py` now forms fluid-frame `sigma_P` from group opacities and Planck fractions, includes cellwise `gamma` in the denominator, and splits each transformed segment opacity into `f sigma_L` capture and `(1-f) sigma_L` effective scattering.

The staged implementation and its stationary-limit guard are recorded on [Material Motion Corrections for IMC](Material-Motion-Corrections-for-IMC#repository-integration-map).

See also: [Gentile and Morel 2011](Gentile-Morel-2011-Material-Motion-Corrections), [operator splitting](Operator-Split-Radiation-Hydrodynamics-Coupling), [moving thermal sources](Moving-Material-Thermal-Sources), [material-motion IMC](Material-Motion-Corrections-for-IMC), and [validation problems](Moving-Material-IMC-Validation-Problems).
