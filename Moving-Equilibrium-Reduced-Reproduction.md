---
type: synthesis
up: "[[Moving-Material-IMC-Published-Problem-Comparisons]]"
tags: [imc, validation, moving-equilibrium, reduced-reproduction, material-motion]
supports: "[[Moving-Material-IMC-Published-Problem-Comparisons]]"
---

# Moving-Equilibrium Reduced Reproduction

The reduced Gentile-Morel equilibrium campaign tests the dimensionless mapping and particle-count convergence, finding Monte Carlo-consistent census scaling and close path-estimator agreement.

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

This run is not a paper reproduction: it uses one-fifth as many zones, one-half as many time steps, and 200 times fewer particles per step than the published configuration.

## Particle-count convergence

Commit `313a7d1` adds cellwise diagnostics, a convergence-sweep mode, and atomic case-level checkpoint/resume. The measured sweep retained the reduced mesh, five steps, velocities `0`, `0.3`, `0.6`, `0.9`, and `0.99`, and seeds `8101`, `8102`, and `8103`, while varying particles per step over `5,000`, `20,000`, and `80,000`. RMS statistics pool the central 10 cells across all three seeds at each velocity.

```text
/usr/local/bin/python3.13 -m \
  MG_IMC.fleck_cummings.problems.run_moving_material_published \
  equilibrium --preset reduced --particle-counts 5000,20000,80000
```

| Particles per step | Maximum census relative RMS | Maximum path relative RMS | Maximum fluid-`T_r` RMS | Measured total runtime |
|---:|---:|---:|---:|---:|
| `5,000` | `0.430992` | `0.032203` | `0.144169` | `19.18 s` |
| `20,000` | `0.233820` | `0.017225` | `0.056249` | `74.05 s` |
| `80,000` | `0.124594` | `0.006433` | `0.032362` | `290.86 s` |

The fitted census-noise slopes versus total particle count are `-0.422`, `-0.444`, `-0.474`, `-0.572`, and `-0.485` in ascending velocity order. The median is `-0.474`, close to the ideal Monte Carlo slope of `-0.5`. The largest exchange-form energy residual over the convergence corpus is `2.05e-12 GJ`. The focused moving-material suite passed all `73` tests in `8.97 s` under Python 3.13 at commit `313a7d1`.

The `80,000`-particle reduced case supplies `4,000` particles per zone per step; the paper configuration supplies `10,000`. Extrapolating each measured slope from `4,000` to `10,000` particles per zone predicts, but does not measure, per-zone census relative noise from `2.23%` to `8.56%`, with a `5.50%` median across the five tested velocities. This untested projection and the observed slopes are sufficient to launch the paper-scale run, but they are not paper-scale validation results.

The convergence artifact is `results/moving_material_published/equilibrium/convergence/results.npz`.

## Paper-scale run

The resumable paper preset was launched in the background on 2026-09-25 from commit `313a7d1`:

```text
/usr/local/bin/python3.13 -u -m \
  MG_IMC.fleck_cummings.problems.run_moving_material_published \
  equilibrium --preset paper --resume
```

The run uses 100 zones, 10 steps, `10^6` particles per step, seed `8101`, and 12 velocities from `0` through `0.999`. It is hosted by the detached `screen` session `radtranbook-moving-equilibrium`. Its live log is `results/moving_material_published/equilibrium/paper/run.log`; atomic completed-case data are written to `results/moving_material_published/equilibrium/paper/results.npz`. The PID is recorded in `results/moving_material_published/equilibrium/paper/run.pid`. Based on the measured `80,000`-particle runtime, completion was projected at launch to require approximately `1.6 h`; that estimate is untested at paper scale.

## Next run

Monitor the active paper-scale run, then replace the projected uncertainty and pending comparison cells with measured 100-zone results. If interrupted, relaunch the same command with `--resume`; completed seed/velocity cases will be skipped.

See also: [Published-problem comparisons](Moving-Material-IMC-Published-Problem-Comparisons), [validation problem definition](Moving-Material-IMC-Validation-Problems), [statistical validation](Moving-Material-IMC-Statistical-Validation), and [stationary regression](Moving-Material-IMC-Stationary-Regression).
