---
type: synthesis
up: "[[Moving-Material-IMC-Published-Problem-Comparisons]]"
tags: [imc, validation, moving-equilibrium, reduced-reproduction, material-motion]
supports: "[[Moving-Material-IMC-Published-Problem-Comparisons]]"
---

# Moving-Equilibrium Reduced Reproduction

The first executable Gentile-Morel reproduction tests the dimensionless mapping at reduced particle count, finding close path-estimator agreement while the census estimator remains under-resolved.

## Configuration

The run used RadTranBook main commit `55b6ed1` under Python 3.13.

```text
/usr/local/bin/python3.13 -m \
  MG_IMC.fleck_cummings.problems.run_moving_material_published \
  equilibrium --preset reduced
```

```text
Mesh:                 20 uniform zones on x_L in [0,10]
Opacity:              sigma_a,F = 100 cm^-1
Material temperature: T = 1 keV
Heat capacity:        A_RAD * 10^51 GJ cm^-3 keV^-1
Time step:            1/C_LIGHT = 0.0333556 ns
Steps:                5
Particles per step:   5,000
Population target:    5,000
Seeds:                8101, 8102, 8103
Velocity beta_x:      0, 0.3, 0.6, 0.9, 0.99
Energy groups:        one broad group, [0,100] keV
```

The time, heat-capacity, and result normalization implement the paper's `c = a = 1` system using the code's physical `C_LIGHT` and `A_RAD`. Metrics are from the middle cell after step 5. The stored artifact is `results/moving_material_published/equilibrium/reduced/results.npz`.

## Results

Values are mean plus or minus sample standard deviation over the three seeds. Lab energy densities are normalized by `A_RAD`.

| `beta` | Analytic lab energy | Census lab energy | Path-length lab energy | Fluid `T_r` |
|---:|---:|---:|---:|---:|
| `0` | `1.000000` | `0.696888 +/- 0.422175` | `0.999367 +/- 0.009937` | `0.882084 +/- 0.177850` |
| `0.3` | `1.131868` | `0.902590 +/- 0.263298` | `1.130076 +/- 0.007832` | `0.940669 +/- 0.060211` |
| `0.6` | `1.750000` | `1.998885 +/- 0.312795` | `1.761664 +/- 0.023345` | `1.031508 +/- 0.050835` |
| `0.9` | `6.684211` | `7.257813 +/- 1.823630` | `6.719230 +/- 0.127744` | `1.015568 +/- 0.084367` |
| `0.99` | `66.668342` | `58.900300 +/- 4.015078` | `67.907089 +/- 2.000970` | `0.962851 +/- 0.027938` |

Across this reduced corpus, the maximum fractional error of the seed-mean path estimator is `0.018581`. The maximum fractional error of the seed-mean census estimator is `0.303112`, and the maximum absolute error of the seed-mean fluid radiation temperature is `0.117916`. The largest exchange-form energy residual across all steps, velocities, and seeds is `3.40e-13 GJ`.

Total measured driver runtime was `22.74 s`; mean per-velocity runtimes across seeds ranged from `1.20 s` to `1.84 s` for five steps.

## Diagnostic finding

The original total-energy residual subtracts material energies of order `A_RAD * 10^51` and cannot resolve radiation-scale changes in double precision. Commit `55b6ed1` adds an exchange-form residual based on radiation change, material exchange, boundary injection/loss, and population-control change. Existing total-energy diagnostics remain available; the new residual is the meaningful conservation measure for the paper's intentionally enormous heat capacity.

## Interpretation

The path-length result supports the physical-to-normalized mapping and transport implementation across the reduced velocity sweep. Its worst seed-mean deviation is below `1.9%` on this corpus.

The census result is inconclusive rather than contradictory. With `sigma_a Delta x = 50` per reduced cell and continuous implicit capture, only a small effective fraction of emitted packet weight survives to census in the middle cell. Three seeds with 5,000 particles per step therefore produce large census variance. The derived fluid radiation temperature inherits that noise.

This run is not a paper reproduction: it uses one-fifth as many zones, one-half as many time steps, and 200 times fewer particles per step than the published configuration. A convergence run must increase the effective middle-cell census population before the paper-scale result is attempted.

## Next run

Increase particles per step while retaining the same velocity points and seeds, then verify approximate inverse-square-root reduction in census uncertainty. The driver also needs checkpoint/resume support before the full `10^6`-particle, 10-step velocity sweep is practical.

See also: [Published-problem comparisons](Moving-Material-IMC-Published-Problem-Comparisons), [validation problem definition](Moving-Material-IMC-Validation-Problems), [statistical validation](Moving-Material-IMC-Statistical-Validation), and [stationary regression](Moving-Material-IMC-Stationary-Regression).
