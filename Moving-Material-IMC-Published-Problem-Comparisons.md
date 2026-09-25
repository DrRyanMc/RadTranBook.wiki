---
type: comparison
up: "[[Moving-Material-IMC-Validation-Problems]]"
tags: [imc, validation, paper-reproduction, comparison, material-motion]
source: /Users/ryanmcclarren/Downloads/48031827.pdf
related:
  - "[[Gentile-Morel-2011-Material-Motion-Corrections]]"
  - "[[Moving-Material-Multigroup-IMC-Implementation]]"
---

# Moving-Material IMC Published-Problem Comparisons

This page is the canonical scoreboard for RadTranBook reproductions of the three Gentile and Morel 2011 moving-material IMC validation problems.

## Status at a glance

| Published problem | Paper evidence | RadTranBook status | Comparison result |
|---|---|---|---|
| Moving equilibrium | Eq. 60 and Fig. 1 | Convergence complete; paper-scale run active | Paper-scale result pending |
| Moving blackbody face flux | Figs. 2-3 | Not yet run | Pending |
| Modified Fleck-factor stability | Fig. 4 | Not yet run | Pending |

The statuses above describe full problem reproductions. Completed component evidence is available in [deterministic validation](Moving-Material-IMC-Deterministic-Validation), [statistical validation](Moving-Material-IMC-Statistical-Validation), and [stationary regression](Moving-Material-IMC-Stationary-Regression), but those results are not substitutes for the published configurations.

## Run readiness

| Published problem | Reduced diagnostic run | Full paper-scale run | Remaining work |
|---|---|---|---|
| Moving equilibrium | Completed at 5,000, 20,000, and 80,000 particles per step | Background run active at `10^6` particles per step | Monitor the resumable run, then analyze and file the measured 100-zone results |
| Moving blackbody face flux | Ready | Not operationalized | Add a problem driver, reconstruct and record the velocity grid, save transmitted-flux artifacts, and profile the `10^7`-particle sweep |
| Modified Fleck-factor stability | Both factors selectable; driver pending | Not ready | Add the matched dual-run driver, temperature histories through the Fig. 4 time range, and a practical execution profile for the scattering-heavy case |

The solver already exposes the census lab/fluid radiation moments, path-length tally, moving face source, transmitted boundary energy, gamma-corrected Fleck factor, and material/radiation temperature histories needed by these problems. The equilibrium driver and its first reduced artifact now exist; dedicated face-flux and stability drivers do not.

The shared driver implements the equilibrium subcommand, and the [reduced equilibrium and convergence results](Moving-Equilibrium-Reduced-Reproduction) are recorded. Commit `313a7d1` adds cellwise convergence metrics plus atomic case-level checkpoint/resume; the paper-scale preset is running in the background. Commit `55b6ed1` added an explicit default-on gamma correction switch so a future stability driver can select the original factor without changing production behavior.

For a dimensionless reproduction while retaining the code's physical constants and using the paper's length and temperature units, use `Delta t_code = Delta t_paper/C_LIGHT`, normalize radiation energy densities and fluxes by `A_RAD`, and set the code's volumetric heat capacity to `A_RAD` times the paper's normalized `rho c_v`. This preserves `c Delta t`, `a T^4`, optical depth, and the ratio `4aT^3/(rho c_v)` entering the Fleck factor. The reduced path estimator and particle-count sweep support this mapping; the active paper-scale run is the like-for-like test.

## Reporting contract

Each comparison will record the main-repository commit, executable command, physical units, mesh, time steps, particle count, seed set, estimator, uncertainty method, runtime, and artifact path. Tables will keep paper-reported quantities and RadTranBook measurements in separate columns. Fractional differences will be computed only for like-for-like quantities on the same velocity and time points; projections will remain labeled as untested.

Full-fidelity runs use the paper's reported particle counts. Smaller continuous-integration cases may be added separately, but their results will be labeled with their own corpus and will not be presented as paper reproductions.

## 1. Moving equilibrium

### Published configuration

```text
Geometry:       1-D slab, 100 zones, x_L in [0,10]
Units:          c = a = 1
Fluid opacity:  sigma_a,F = 100
Initial matter: T = 1
Boundaries:     vacuum
Heat capacity:  c_v = 10^51
Time:           Delta t_L = 1, 10 steps
Sampling:       10^6 particles per step
Velocity scan:  0 through 0.999 c
```

The published acceptance curve is

```text
T_r,F = 1
e_r,L = a T^4 gamma^2 (1 + beta^2/3).
```

The dimensionless form is used because the paper's Eq. 60 includes an apparent extra `/c^2` after `beta^2`, although Eq. 6 defines `beta = v/c`. The paper's normalized units do not distinguish the two printed forms.

### Comparison table

| Quantity | Published target | RadTranBook measurement | Difference |
|---|---|---|---|
| Fluid radiation temperature after 10 steps | `T_r,F = 1` | Paper scale not yet run; reduced maximum mean absolute error `0.117916` after 5 steps | Reduced result inconclusive |
| Lab census energy density | `a T^4 gamma^2(1+beta^2/3)` | Paper scale not yet run; reduced maximum mean fractional error `0.303112` | Reduced result inconclusive |
| Lab path-length energy density | Same analytic curve | Paper scale not yet run; reduced maximum mean fractional error `0.018581` | Reduced result encouraging |
| Velocity coverage | Through `0.999 c` | Not yet run | Not computed |

### Implementation mapping

Use moving-equilibrium initialization, prescribed uniform cell velocity, gray opacity represented by one broad energy group, vacuum faces, fixed material velocity, and the lab/fluid radiation diagnostics in `MG_IMC/fleck_cummings/src/MG_IMC1DMoving.py`. Both census and path-length estimators must be retained for the comparison.

## 2. Moving blackbody face flux

### Published configuration

```text
Geometry:       1-D slab, 100 zones, x_L in [0,1], transverse area 1
Material:       sigma_a,F = 100, c_v = 10^51, T = 1
Time:           one step, Delta t_L = 4
Sampling:       10^7 particles
Velocity scan:  normal and tangential components through |beta| = 0.999
Tally:          energy crossing x_L = 1
```

The stationary flux is unity in the paper's normalized configuration. Figures 2-3 show strong enhancement for positive normal velocity, suppression for negative normal velocity, and fractional errors generally of order `0.01`, with larger sampling error when few particles cross or near-light-speed beaming is difficult to sample.

### Comparison table

| Quantity | Published target | RadTranBook measurement | Difference |
|---|---|---|---|
| Stationary transmitted flux | `1` | Not yet run | Not computed |
| Normal-velocity sweep | Fig. 2 / analytic face law | Not yet run | Not computed |
| Tangential and mixed-velocity sweep | Figs. 2-3 / analytic face law | Not yet run | Not computed |
| Fractional-error profile | Approximately `O(0.01)` away from low-count cases | Not yet run | Not computed |
| Velocity coverage | Through total speed `0.999 c` | Not yet run | Not computed |

### Implementation mapping

Use `sample_moving_face_source` for the incident face and the right-boundary energy-loss tally for transmitted energy. The existing face table already supports normal and tangential motion and has component checks through `0.999 c`; the reproduction must add the published velocity grid, full transport, and paper-scale particle count.

## 3. Modified Fleck-factor stability

### Published configuration

```text
Geometry:       one-zone slab, x_L in [0,10]
Material:       sigma_F = 100, c_v = 1, rho = 1
Initial state:  T_r = T = 1
Velocity:       0.9 c transverse to x_L
Boundaries:     temperature-1 face sources at both edges
Time:           constant Delta t_L = 1
Sampling:       10^6 particles
```

The paper reports growing material-temperature oscillations with the original Fleck factor when `alpha <= 1/2`, while the gamma-corrected Eq. 54 remains stable. Boundary sources keep radiation temperature near unity in both cases.

### Comparison table

| Quantity | Published behavior | RadTranBook measurement | Comparison |
|---|---|---|---|
| Original Fleck factor, `alpha <= 1/2` | Growing material-temperature oscillations | Not yet run | Pending |
| Gamma-corrected Fleck factor | Stable material temperature | Not yet run | Pending |
| Radiation temperature | Remains near `1` | Not yet run | Pending |
| Transverse speed | `0.9 c` | Not yet run | Pending |

### Implementation mapping

The production moving solver uses the gamma-corrected factor `f = 1/(1 + theta gamma beta_FC c sigma_P Delta t)`. Commit `55b6ed1` adds a default-on `include_gamma_in_fleck` switch; setting it false selects the original factor for a controlled validation run without changing the production default. The matched stability driver remains to be implemented.

## Update procedure

When a published problem runs, replace only its pending cells, add the exact configuration and artifact links beneath that section, and retain unfavorable or inconclusive results. If a RadTranBook setup differs from the paper because a paper detail is unavailable, record the difference before interpreting agreement.

See also: [Reduced equilibrium reproduction](Moving-Equilibrium-Reduced-Reproduction), [validation problem definitions](Moving-Material-IMC-Validation-Problems), [Gentile and Morel 2011](Gentile-Morel-2011-Material-Motion-Corrections), [implementation decision](Moving-Material-Multigroup-IMC-Implementation), [deterministic validation](Moving-Material-IMC-Deterministic-Validation), [statistical validation](Moving-Material-IMC-Statistical-Validation), and [stationary regression](Moving-Material-IMC-Stationary-Regression).
