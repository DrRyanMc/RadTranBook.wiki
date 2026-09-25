---
type: concept
up: "[[Material-Motion-Corrections-for-IMC]]"
tags: [imc, verification, validation, material-motion]
source: /Users/ryanmcclarren/Downloads/48031827.pdf
dependsOn:
  - "[[Lab-and-Fluid-Frame-IMC]]"
  - "[[Moving-Material-Thermal-Sources]]"
  - "[[Moving-Material-Fleck-Factor]]"
---

# Moving-Material IMC Validation Problems

Gentile and Morel test equilibrium frame transformations, moving blackbody face flux, and stability of the gamma-corrected Fleck factor.

The three paper-problem results below are reported by the [2011 source](Gentile-Morel-2011-Material-Motion-Corrections) and have not yet been reproduced at full scale. RadTranBook's completed component-level checks are recorded in [deterministic validation](Moving-Material-IMC-Deterministic-Validation).

## Moving equilibrium

Purpose: jointly test lab-frame emission and absorption plus transformation of radiation energy and momentum back to the fluid frame.

```text
Geometry:       1-D, 100 zones, x_L in [0,10]
Units:          c = a = 1
Fluid opacity:  sigma_a,F = 100
Initial matter: T = 1
Boundaries:     vacuum at both ends
Heat capacity:  c_v = 10^51 (chosen to keep T effectively fixed)
Time:           Delta t_L = 1, 10 steps
Sampling:       10^6 particles per step
Velocity scan:  0 through 0.999 c
```

Acceptance target from the dimensionless stress-energy transformation and Fig. 1:

```text
T_r,F = T = 1
e_r,L = a T^4 gamma^2 (1 + beta^2/3).
```

Eq. 60 prints `beta^2/(3 c^2)` even though Eq. 6 defines `beta = v/c`; the extra `/c^2` appears to be a dimensional typo. Because the reported test sets `c = 1`, it does not resolve that discrepancy. The implementation should test the dimensionless form above with physical `c` as well as in normalized units.

The paper evaluates lab energy both from census particle energy per lab volume and a path-length estimator; both agree with the analytic curve. Fluid radiation energy uses energy and momentum through `E_r,F = gamma(E_r,L - v/c . M_r,L)` and `V_F = gamma V_L`. See [frame handling](Lab-and-Fluid-Frame-IMC).

## Moving blackbody face flux

Purpose: test the [moving face-source normalization and angular distribution](Moving-Material-Thermal-Sources).

```text
Geometry:       1-D, 100 zones, x_L in [0,1], transverse area 1
Material:       same opacity and heat capacity as equilibrium test
Time:           one step, Delta t_L = 4
Sampling:       10^7 particles
Velocity scan:  normal and tangential components through magnitude 0.999 c,
                restricted to total speed below c
Tally:          energy of particles crossing x_L = 1
```

The time step makes the stationary flux unity. Positive normal velocity greatly enhances the flux and negative normal velocity suppresses it. Figure 3 reports fractional error about `O(0.01)` except when few particles cross or near-light-speed beaming is poorly sampled; increasing the particle count reduces those statistical errors.

## Modified Fleck-factor stability

Purpose: isolate the effect of the [gamma-corrected Fleck factor](Moving-Material-Fleck-Factor).

```text
Geometry:       one zone, x_L in [0,10]
Material:       sigma_F = 100, c_v = 1, rho = 1
Initial state:  T_r = T = 1
Velocity:       0.9 c in the z_L direction
Boundaries:     temperature-1 face sources at both edges
Time:           constant Delta t_L = 1
Sampling:       10^6 particles
```

The source reports growing material-temperature oscillations with the original effective scattering when `alpha <= 1/2`, while Eq. 54 remains stable. The face sources hold radiation temperature near 1 even when the material temperature oscillates.

## RadTranBook regression order

The adopted [implementation and test plan](Moving-Material-Multigroup-IMC-Implementation) adds these tests in increasing scope:

1. `v = 0` identity tests for every transformation and sampler.
2. Analytic transformation tests for frequency, direction, weight, and opacity.
3. Moving equilibrium using gray 1-D prescribed velocities.
4. Face-source flux normalization and angular moments over a velocity grid.
5. Original-versus-corrected Fleck-factor stability at `0.9 c`.
6. Multigroup tests in which lab frequency stays fixed during streaming but fluid-frame opacity group changes across velocity discontinuities.

The final item is a project extension inferred from the source equations and current multigroup code, not a validation problem reported in the paper.

## Deterministic validation status

Phase 6 began with a dedicated deterministic corpus at main commit `eb5d206`. All `31` tests passed in `2.62s` under Python 3.13, and the full focused moving-material suite passed all `59` tests in `4.24s`. The corpus verifies the component contracts behind regression-order items 1, 2, and 6, together with exact transport, boundary, conservation, and population-control accounting. See [the recorded configuration and acceptance tolerances](Moving-Material-IMC-Deterministic-Validation).

The [Phase 6b statistical corpus](Moving-Material-IMC-Statistical-Validation) subsequently passed all `7` repeated-seed tests at main commit `ac2636a`. It covers stationary and moving volume moments, equilibrium moments, multigroup fractions, stationary and moving face moments, exact seed replay across Python and Numba RNGs, and `3,000`-to-`12,000`-particle error scaling.

The [Phase 6c stationary regression](Moving-Material-IMC-Stationary-Regression) passed all `4` tests at main commit `43386a8`. It includes a matched high-level gray slab step and a geometry-normalized comparison with the stationary multigroup emission kernel.

These results do not reproduce the equilibrium, face-flux, or modified-Fleck-factor paper problems. Paper-scale reproduction remains the final validation tier, tracked in the [published-problem comparison scoreboard](Moving-Material-IMC-Published-Problem-Comparisons).

The paper-scale particle counts and full velocity sweep are slow benchmarks, not default continuous-integration settings. Continuous integration uses representative velocity cases and acceptance bands established by repeated-seed convergence; the full configurations remain the final reproduction standard.

Phase 4 now covers the component-level face-source checks: stationary cosine recovery over repeated seeds, analytic angular normalization through normal/tangential speeds of `0.999 c`, an independently integrated mixed-velocity angular moment, right-face orientation, and boundary energy-momentum conservation. This does not complete item 4 above: the full source-reported velocity grid and paper-scale `10^7`-particle face-flux reproduction remain pending slow benchmarks.

The first [reduced moving-equilibrium reproduction](Moving-Equilibrium-Reduced-Reproduction) completed a five-velocity, three-seed sweep with 5,000 particles per step for five steps. On that reduced corpus, the seed-mean path estimator stayed within `1.8581%` of the analytic lab energy, while the census estimator's `30.3112%` maximum error remained under-resolved. Full paper-scale reproduction is still pending.

See also: [Published-problem comparisons](Moving-Material-IMC-Published-Problem-Comparisons), [reduced equilibrium reproduction](Moving-Equilibrium-Reduced-Reproduction), [deterministic validation](Moving-Material-IMC-Deterministic-Validation), [statistical validation](Moving-Material-IMC-Statistical-Validation), [stationary regression](Moving-Material-IMC-Stationary-Regression), [implementation plan](Moving-Material-Multigroup-IMC-Implementation), [Material-motion IMC](Material-Motion-Corrections-for-IMC), [Gentile and Morel 2011](Gentile-Morel-2011-Material-Motion-Corrections), [frame handling](Lab-and-Fluid-Frame-IMC), [thermal sources](Moving-Material-Thermal-Sources), and [Fleck factor](Moving-Material-Fleck-Factor).
