---
type: index
up: "[[Home_RadTranBook]]"
---

# Log — RadTranBook

Chronological record of wiki activity.

## [2026-09-24] create | Wiki initialized
- by: Ryan McClarren via codex
- Created wiki structure with namespaced navigation files
- Ready for first ingest

## [2026-09-24] ingest | Gentile and Morel 2011 material-motion IMC
- by: Ryan McClarren via codex
- Added a source summary preserving the paper's frame transformations, source laws, operator split, modified Fleck factor, and validation configurations
- Created six linked concept pages, including a staged map to the gray and multigroup IMC implementations in this repository
- Updated the index and home page with concept and source-summary navigation

## [2026-09-24] decision | Moving-material multigroup IMC implementation
- by: Ryan McClarren via codex
- Chose a new 1-D multigroup slab solver with full three-dimensional lab directions and prescribed cellwise velocity
- Defined continuous lab photon energy as authoritative, with fluid-frame interaction groups recomputed per path segment
- Specified material energy and momentum tallies, staged implementation scope, deferred physics, and deterministic through paper-reproduction tests

## [2026-09-24] update | Moving-material IMC Phase 1 kinematics
- by: Ryan McClarren via codex
- Added shared Lorentz photon transforms, velocity validation, and per-segment fluid-group lookup
- Added the moving 1-D multigroup state contract with lab radiation energy and three-component momentum construction
- Passed 8 focused tests under Python 3.13, including 512 seeded round trips through speeds of `0.99 c`; source sampling and transport remain pending

## [2026-09-24] update | Moving-material IMC Phase 2 sources
- by: Ryan McClarren via codex
- Added moving-equilibrium initialization and opacity-weighted multigroup material emission with continuous photon energy and full three-dimensional direction
- Distinguished the `D_F^2` equal-lab-weight equilibrium angular law from the `D_F` material-emission law and recorded their analytic lab energy-momentum moments
- Passed 23 focused Python 3.13 tests, including repeated-seed group, energy, momentum, and recovered fluid-temperature checks; transport and material source-debit tallies remain Phase 3 work

## [2026-09-24] update | Moving-material IMC Phase 3 transport
- by: Ryan McClarren via codex
- Added segmentwise Doppler opacity and fluid-group lookup, implicit capture, moving effective-scattering redistribution, cell crossing, escape/reflection accounting, and lab-frame material energy-momentum tallies
- Added a source-plus-transport step with the gamma-corrected multigroup Fleck factor, fixed-velocity internal-energy update, and separate energy and momentum residuals
- Passed 28 focused Python 3.13 tests, including analytic segment attenuation, velocity-discontinuity group remapping, scattering momentum telescoping, boundary loss, and closed-step conservation; moving face injection remains Phase 4 work

## [2026-09-24] update | Moving-material IMC Phase 4 face sources
- by: Ryan McClarren via codex
- Added cached conditional-CDF sampling of the joint moving blackbody face law with normal and tangential velocity, continuous transformed photon energy, and exact analytic lab source energy
- Integrated independent left/right face energy-momentum injection into the transport step and its boundary conservation residuals
- Passed 41 focused Python 3.13 tests, including seven angular-normalization configurations through normal and mixed total speeds of `0.999 c`; the full published face-flux velocity sweep remains a Phase 6 slow benchmark

## [2026-09-25] update | Moving-material IMC Phase 5 population control
- by: Ryan McClarren via codex
- Added per-cell systematic resampling that preserves cell radiation energy and copies complete continuous-energy, three-direction-component particle records
- Separated stochastic comb momentum changes from physical material/boundary exchanges and expanded lab/fluid radiation and event diagnostics
- Passed 45 focused Python 3.13 tests and a five-step, two-cell/two-group bounded-population smoke run; paper-reproduction validation remains Phase 6

## [2026-09-25] update | Moving-material IMC deterministic validation
- by: Ryan McClarren via codex
- Added a dedicated Phase 6 deterministic corpus covering ultra-relativistic frame transforms, analytic equilibrium moments, wall momentum balance, face-flux limiting cases, segment transport, and population control
- Passed all 31 deterministic tests in 2.62s at main commit `eb5d206`; the full focused moving-material suite passed all 59 tests in 4.24s under Python 3.13
- Recorded statistical sampler convergence, stationary-solver regression, and paper-problem reproduction as the remaining validation tiers

## [2026-09-25] update | Moving-material IMC statistical validation
- by: Ryan McClarren via codex
- Added 12-seed volume, equilibrium, and face-source ensemble checks with simultaneous `99.9%` confidence bands and `3,000`-to-`12,000`-particle convergence tests
- Found that Python seeding did not reset the inherited Numba Planck RNG; added a synchronized seed contract and exact full-particle-record replay test
- Passed all 7 statistical tests and all 66 focused moving-material tests at main commit `ac2636a`; stationary regression and paper-problem reproduction remain open

## [2026-09-25] update | Moving-material IMC stationary regression
- by: Ryan McClarren via codex
- Added exact zero-velocity transport and high-level slab-step comparisons with the stationary gray solver, including temperature, radiation energy, leakage, and residual
- Added zero-velocity gray source-energy checks and a unit-volume spectral comparison with the stationary multigroup emission kernel
- Passed all 4 stationary-regression tests and all 70 focused moving-material tests at main commit `43386a8`; the published moving-material problems remain the final validation tier

## [2026-09-25] create | Published-problem comparison scoreboard
- by: Ryan McClarren via codex
- Created a dedicated comparison page for the moving-equilibrium, moving-face-flux, and modified-Fleck-factor stability reproductions
- Separated paper-reported targets from RadTranBook measurements and marked every full reproduction as not yet run
- Defined the provenance, uncertainty, configuration, artifact, and like-for-like comparison fields required when results are added

## [2026-09-25] update | Published-problem run readiness
- by: Ryan McClarren via codex
- Classified equilibrium and face-flux reduced runs as ready while retaining all full paper-scale reproductions as not yet operationalized
- Identified the missing original-Fleck-factor switch as a blocker for the matched stability comparison
- Recorded the physical-to-normalized time, radiation, and heat-capacity mapping that must be verified before paper-scale execution

## [2026-09-25] update | Reduced moving-equilibrium reproduction
- by: Ryan McClarren via codex
- Added a shared published-problem driver with reduced and paper equilibrium presets, self-describing artifacts, and normalized diagnostics
- Added validation-only original-Fleck-factor selection and an exchange-form energy residual conditioned for the paper's `10^51` heat capacity
- On the five-velocity, three-seed reduced corpus, measured maximum seed-mean errors of `0.018581` for the path estimator, `0.303112` for the census estimator, and `0.117916` for fluid radiation temperature
- Passed all `72` focused moving-material tests in `9.74s` at main commit `55b6ed1`; the full paper-scale equilibrium run remains pending

## [2026-09-25] update | Moving-equilibrium particle convergence
- by: Ryan McClarren via codex
- Measured the reduced 20-zone problem at `5,000`, `20,000`, and `80,000` particles per step over five velocities and three seeds, with census-noise slopes from `-0.422` to `-0.572` and median `-0.474`
- Reduced maximum central-region path RMS from `0.032203` to `0.006433`; the untested paper-density census-noise projection is `2.23%` to `8.56%`
- Added atomic per-case artifacts and validated `--resume` behavior at main commit `313a7d1`; all `73` focused moving-material tests passed in `8.97s`
- Launched the 100-zone, 10-step, `10^6`-particle, 12-velocity paper preset as a resumable background run; measured results remain pending
