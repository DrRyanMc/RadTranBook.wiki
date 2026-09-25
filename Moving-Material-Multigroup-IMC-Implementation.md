---
type: decision
up: "[[Material-Motion-Corrections-for-IMC]]"
tags: [imc, multigroup, material-motion, implementation, testing]
source: /Users/ryanmcclarren/Downloads/48031827.pdf
dependsOn: "[[Material-Motion-Corrections-for-IMC]]"
decided_at: "2026-09-24"
---

# Moving-Material Multigroup IMC Implementation

RadTranBook will implement the Gentile-Morel material-motion formulation in a new one-dimensional multigroup slab solver, preserving the stationary spherical solver as a reference for multigroup source and coupling behavior.

## Question

How should material velocity, Doppler-shifted multigroup transport, momentum deposition, source sampling, and verification be added to the repository without destabilizing the current IMC solvers?

## Context

`MG_IMC/fleck_cummings/src/MG_IMC1D.py` already has continuous photon energy, energy-group state, Planck-weighted opacity, Fleck effective scattering, material and boundary sources, energy deposition, path-length estimators, and energy diagnostics. It is nevertheless specialized to spherical geometry and stores only the radial direction cosine.

The [Gentile-Morel validation problems](Moving-Material-IMC-Validation-Problems) use slab geometry. The face-flux test varies both normal and tangential velocity, and the stability test uses a material velocity transverse to the spatial axis. A faithful one-dimensional solver must therefore retain a full three-dimensional photon direction even though position varies only along `x`.

The current solver also treats group as persistent particle truth and resets continuous photon energy to group center after combing. [Lab/fluid-frame transport](Lab-and-Fluid-Frame-IMC) instead requires continuous lab-frame photon energy to remain authoritative while the fluid-frame interaction group is recomputed in every cell.

## Options considered

### Modify `MG_IMC1D.py` in place

Pros: reuses the existing public API and all optional physics. Cons: mixes slab material-motion work into a spherical solver, risks stationary regressions, and cannot represent transverse velocity with its current angular state.

### Add material motion to the gray slab solver first

Pros: smaller state and easier initial debugging. Cons: postpones the frequency/group transformation that motivated using the multigroup code and creates a second implementation path that would later be replaced.

### Build a new 1-D multigroup slab solver

Pros: matches the paper's tests, preserves the stationary solver as a reference, makes frame ownership explicit, and supports normal and tangential velocity without introducing a multidimensional spatial mesh. Cons: initially duplicates some sampling, combing, and high-level stepping structure.

### Start in the 2-D multigroup solver

Pros: already carries multidimensional directions and faces. Cons: adds geometry and indexing complexity before the relativistic transport kernel and conservation accounting are verified.

## Decision

Create `MG_IMC/fleck_cummings/src/MG_IMC1DMoving.py` as a new slab-geometry solver. Keep `MG_IMC1D.py` unchanged as the stationary spherical reference. Put small, independently testable Lorentz and sampling helpers in `MG_IMC/fleck_cummings/src/material_motion.py` when they are shared by more than one kernel.

Version 1 has a fixed lab-frame slab mesh and a prescribed, piecewise-constant material velocity in each cell during a time step. It implements multigroup absorption and Fleck effective scattering. True scattering, Compton, Kompaneets, moving mesh geometry, and a hydrodynamic velocity update are deferred until the core transport and coupling tests pass.

### Frame and state contract

| State | Representation |
|---|---|
| Position and time | Lab frame; one spatial coordinate `x_L` |
| Direction | Lab-frame unit vector `(Omega_x, Omega_y, Omega_z)` |
| Packet weight | Lab-frame packet energy |
| Photon energy | Continuous lab-frame photon energy in keV; authoritative |
| Material velocity | Per-cell `(v_x,v_y,v_z)` in cm/ns |
| Temperature and internal energy | Fluid frame |
| Opacity functions and group edges | Fluid frame |
| Persistent diagnostic group | Lab-frame group derived from continuous lab energy |
| Interaction group | Fluid-frame group recomputed for every path segment |

The simulation state will use a new `SimulationState1DMovingMG` dataclass with particle structure-of-arrays fields `weights`, `dir_x`, `dir_y`, `dir_z`, `photon_energies_lab`, `positions`, `times`, and `cell_indices`; material arrays for `internal_energy`, `temperature`, and `material_velocity` of shape `(I,3)`; and radiation energy/momentum diagnostics. `init_simulation` requires the initial velocity field. `step` may accept a replacement velocity field at the start of a time step, but the state remains the single authoritative copy.

Validate `|v| < c` before entering JIT kernels. Precompute cellwise `beta_vec = v/c` and `gamma` once per step.

### Segment physics

For every particle segment in cell `i`:

1. Compute `D_L = 1 - Omega_L . v_i/c` and `E_F = gamma_i D_L E_L`.
2. Locate the fluid-frame group `g_F` from `E_F`; do not overwrite the persistent lab energy or direction at a cell crossing.
3. Evaluate fluid-frame absorption opacity in `g_F` and transform it with `sigma_L = gamma_i D_L sigma_F`.
4. Use `f_i sigma_L` for implicit capture and `(1-f_i) sigma_L` for effective scattering, with `f_i = 1/(1 + theta gamma_i beta_FC,i c sigma_P,i Delta t)` for the chosen time discretization.
5. At effective scattering, sample an outgoing fluid-frame energy and direction from the same moving thermal redistribution kernel used by material emission, transform them to the lab frame, and keep packet lab energy weight unchanged.

The combined scattering opacity used in the stationary kernel is insufficient here: effective scattering and true scattering require different redistribution laws and must have separately sampled event types. Version 1 carries only effective scattering; the interface should leave an explicit place for later true scattering.

### Multigroup emission rule

Continuous fluid-frame photon energy is sampled from the opacity-weighted thermal emissivity represented by the existing group opacities and Planck integrals. Direction is sampled from the fluid-frame density proportional to `D_F = 1 + Omega_F . v/c`, then energy and direction are Lorentz transformed to the lab frame. Total lab-frame volume emission includes the cellwise `gamma` factor.

This opacity-weighted multigroup source is a RadTranBook extension of the paper's gray/Planck-mean presentation. It must recover the current stationary multigroup source when `v = 0` and the paper's gray source when all groups use the same opacity.

Continuous lab photon energy must survive census, boundary crossings, and particle combing. The comb will carry and replicate photon energy and all three direction components; it must not reconstruct energy at group center. Binning for comb population control may use lab-frame diagnostic group, but interaction opacity never uses that cached group.

### Thermal face sources

Boundary particles use the paper's joint lab-frame face distribution in `mu` and `phi`, including normal and tangential velocity. The implementation should build a conditional numerical CDF from Eq. 33 for each distinct boundary velocity and reuse it during the step. Grid/quadrature convergence is part of the test contract, especially near `|v|/c = 0.999`, where the density is strongly beamed.

External face sources contribute to boundary energy and momentum injection, not material deposition. Escaping particles contribute to boundary losses. Reflecting walls, when enabled later, require a separate wall-momentum tally.

### Material energy and momentum tallies

Define per-cell lab-frame material gains `Delta E_m,L` and `Delta p_m,L`, with momentum units equal to energy divided by speed. The sign convention is positive into matter.

- Implicit capture of packet energy `Delta W`: add `Delta W` and `Delta W Omega_in/c`.
- Material volume emission of weight `W`: subtract `W` and `W Omega_out/c`.
- Effective scattering at fixed lab packet weight: add `W(Omega_in - Omega_out)/c` and zero lab energy.
- Boundary injection or escape: record separate external energy and momentum terms.

The material internal-energy update follows the paper's documented operator split and applies `Delta E_m,L/V_L` while holding density and velocity fixed. The momentum exchange is returned in `info["material_momentum_exchange_lab"]` for later hydrodynamic coupling and is also used to transform lab radiation moments to the fluid frame. It is not silently applied to velocity in version 1.

Diagnostics will report per-cell and global material energy exchange, the three momentum components, radiation energy and momentum in both frames, boundary energy/momentum injection and loss, and conservation residuals. Energy and momentum residuals must remain separate.

### Implementation phases

1. **Kinematics:** add the new module/state plus tested Lorentz transforms, velocity validation, lab/fluid group mapping, and stationary identity behavior.
2. **Volume sources:** implement moving equilibrium initialization and material emission with full directions, continuous energies, and source energy/momentum accounting.
3. **Transport:** add path-dependent opacity, implicit capture, effective-scattering redistribution, cell-crossing group remap, and deposition tallies.
4. **Face sources:** implement the joint angular sampler and boundary energy/momentum accounting.
5. **Population control and diagnostics:** preserve continuous energy/direction through combing and expose lab/fluid moments plus conservation residuals.
6. **Validation:** pass deterministic, statistical, stationary-regression, and paper-reproduction tests before adding deferred physics.

### Implementation status

#### Phase 1: kinematics - implemented 2026-09-24

Implemented:

- `MG_IMC/fleck_cummings/src/material_motion.py` with cellwise velocity validation, `beta` and `gamma` precomputation, lab-to-fluid and fluid-to-lab photon transformations, diagnostic lab grouping, and per-segment fluid-group lookup.
- `MG_IMC/fleck_cummings/src/MG_IMC1DMoving.py` with `SimulationState1DMovingMG` and a validated explicit-particle constructor. Particle energy, direction, position, and time are lab-frame quantities; material temperature and internal energy are fluid-frame quantities.
- Lab radiation energy and three-component momentum construction by cell, using unit transverse area for the slab state energy total.
- No placeholder `step` or moving-equilibrium initializer. Volume-source physics begins in Phase 2.

Verification command:

```text
/usr/local/bin/python3.13 -m pytest -q MG_IMC/fleck_cummings/tests/test_material_motion_kinematics.py
```

Result: `8 passed`. The round-trip test used 512 seeded random lab directions, velocity directions, photon energies, and speed magnitudes from zero through `0.99 c`; energy and direction returned within the test's `2e-13` relative/absolute tolerances. Separate tests covered zero-velocity identity, the analytic transverse-aberration case at `0.9 c`, group remapping across a `0.5 c` velocity discontinuity, invalid/superluminal/non-finite inputs, and state energy/momentum construction.

The host's default `python3` is Python 3.6 and cannot parse modern annotation syntax already used by this repository. Verification therefore used the installed Python 3.13 runtime; this was an environment compatibility issue, not a failed physics test.

#### Phase 2: equilibrium and volume sources - implemented 2026-09-24

Implemented:

- `sample_moving_equilibrium_particles` constructs a moving blackbody census with continuous fluid-frame Planck energies, full three-dimensional directions, uniform lab positions, and equal lab energy weights within each cell. Its cell energy is `a T_r^4 gamma^2 (1 + beta^2/3) dx`, and its fluid-direction density is proportional to `D_F^2`. The extra Doppler power relative to material emission is required because the census particles have equal lab weights.
- `sample_moving_volume_source` extends the existing multigroup Planck helper with rejection sampling proportional to the piecewise-constant Fleck absorption opacity. At zero velocity, group probability is `sigma_a,f,g b_g / sum_g(sigma_a,f,g b_g)`. The lab source energy is `gamma` times the summed fluid source energy, directions are sampled proportional to `D_F`, and birth position/time are uniform in the lab cell and time interval.
- `init_simulation` now builds the equilibrium census and derives cellwise lab and fluid radiation energy/momentum. Fluid radiation temperature uses the Lorentz-transformed energy divided by proper cell volume `gamma dx`.
- Source batches expose exact cellwise lab energy and sampled three-component momentum. Source debits to the material are intentionally deferred to Phase 3, where the transport step will own the combined material exchange tallies.
- Sampling inputs now reject invalid targets, negative temperatures, non-finite or negative time steps, invalid finite energy grids, negative opacities, and superluminal velocity.

Verification command:

```text
/usr/local/bin/python3.13 -m pytest -q MG_IMC/fleck_cummings/tests/test_material_motion_kinematics.py MG_IMC/fleck_cummings/tests/test_material_motion_sources.py
```

Result: `23 passed in 2.42s`. The source tests used three fixed seeds with 30,000 particles for stationary three-group opacity-weighted emission, four seeds with 60,000 particles for moving gray emission, and four seeds with 60,000 particles for moving equilibrium at `beta = (0.2,-0.3,0.45)`. Total energies were checked to floating-point roundoff. Group counts used componentwise six-standard-deviation binomial bands; momentum used the conservative componentwise bound `6 E_L/(c sqrt(N))`, which follows from the maximum variance of a unit-direction component. All repeated seeds passed. The initialization test also recovered the prescribed fluid radiation temperature within the momentum-sampling error propagated through the Lorentz energy transform.

`py_compile` passed for both moving-material source modules, and `git diff --check` reported no whitespace errors. A broad `pytest MG_IMC/fleck_cummings/tests` invocation was not treated as a regression result: that directory contains publication scripts that execute large simulations during collection, including 200,000-particle configurations, and the run was stopped after more than four minutes. No pass or failure claim is made for that unbounded script collection.

#### Phase 3: transport and exchange tallies - implemented 2026-09-24

Implemented:

- `transport_particles` recomputes `E_F = gamma D_L E_L` and the fluid interaction group before every segment. It uses `sigma_L = gamma D_L sigma_F`, continuous implicit capture `f sigma_L`, and stochastic effective scattering `(1-f) sigma_L`.
- Effective-scattering outcomes reuse the opacity-weighted moving thermal kernel: a fluid photon energy is sampled proportional to `sigma_a,g b_g`, a fluid direction is sampled proportional to `D_F`, and both are transformed to the lab. Lab packet weight is unchanged, while the material receives `W(Omega_in-Omega_out)/c`.
- `MovingTransportResult` reports per-cell lab material energy and three-component momentum exchange, track-length energy organized by fluid interaction group, left/right boundary energy and momentum loss, reflecting-wall momentum, and event counts.
- The Phase 3 `step` computes the cellwise Planck opacity and `f = 1/(1 + theta gamma beta_FC c sigma_P Delta t)`, samples the Phase 2 volume source, combines its negative material energy/momentum with capture and scattering tallies, updates internal energy by the lab exchange per lab cell width at fixed velocity, and exposes separate energy and momentum residuals.
- Boundary losses and specular reflection bookkeeping are present so a closed transport step can be verified. Moving thermal face injection and prescribed external sources remain Phase 4 work. Population control remains Phase 5 work.

Verification command:

```text
/usr/local/bin/python3.13 -m pytest -q MG_IMC/fleck_cummings/tests/test_material_motion_kinematics.py MG_IMC/fleck_cummings/tests/test_material_motion_sources.py MG_IMC/fleck_cummings/tests/test_material_motion_transport.py
```

Result: `28 passed in 3.81s` on the focused Python 3.13 moving-material suite. The five Phase 3 tests check: analytic attenuation and momentum deposition for one segment at `beta_x = 0.3`; a `4 keV` lab photon changing from fluid group 1 to group 0 across a `0.5 c` velocity discontinuity without changing lab energy/direction; four seeded effective scatterings whose momentum transfers telescope to `W(Omega_initial-Omega_final)/c`; exact vacuum boundary energy/momentum loss; and a closed reflected moving step at transverse speed `0.6 c`, including the gamma-corrected Fleck factor and combined source/transport conservation. The closed-step energy residual was below `5e-13 GJ` and each lab momentum-residual component was below `5e-15 GJ ns/cm`, the asserted deterministic floating-point tolerances.

An additional manual two-cell, two-group, two-step reflected run used 3,000 initial particles and 2,000 volume-source target particles per step, with cell velocities `(0.2,0,0)c` and `(-0.15,0.1,0)c`. Both steps reported exactly zero energy residual at printed precision; maximum absolute momentum residuals were `5.25e-20` and `9.83e-20 GJ ns/cm`. This smoke run is supplementary and is not a replacement for the focused regression tests.

#### Phase 4: moving face sources - implemented 2026-09-24

Implemented:

- `sample_moving_face_source` samples the paper's joint lab density `mu/D_L^4` in face-local coordinates, with `mu` along the inward normal and `phi = 0` along the tangential material velocity. Left and right faces use the velocity of their adjacent material cells.
- `FaceAngularTable` uses a quartic endpoint-clustered `mu` grid and uniform `phi` grid to build a marginal `mu` CDF and conditional `phi` CDFs. Production defaults are 1,025 `mu` points and 2,049 `phi` points. A four-entry least-recently-used cache bounds memory while reusing tables for recurring boundary velocities.
- Each face particle receives equal lab weight from the analytic energy `E_face,L = (a c T^4/4) gamma^2 F(v) Delta t`. Fluid Planck photon energy is transformed to the lab using the sampled direction, and the full lab direction, continuous energy, boundary position, birth time, and adjacent cell are retained.
- The published flux polynomial is evaluated in the algebraically equivalent form `F = q(1+x)^3(3-x)/3`, where `q = sqrt(1-beta_t^2)` and `x = beta_n/q`. This avoids subtractive cancellation for material moving almost directly away from the face.
- `step` accepts independent left/right temperatures and particle targets, adds their sampled energy and momentum as external boundary injection, and includes injection, escape, and reflecting-wall terms with the correct signs in the separate conservation residuals. Prescribed nonthermal external sources remain outside the current moving solver.

Verification command:

```text
/usr/local/bin/python3.13 -m pytest -q MG_IMC/fleck_cummings/tests/test_material_motion_kinematics.py MG_IMC/fleck_cummings/tests/test_material_motion_sources.py MG_IMC/fleck_cummings/tests/test_material_motion_transport.py MG_IMC/fleck_cummings/tests/test_material_motion_boundaries.py
```

Result: `41 passed in 3.57s` on the focused Python 3.13 moving-material suite. The 13 Phase 4 cases include three 30,000-particle stationary seeds, a 60,000-particle mixed case with `(beta_n,beta_t) = (0.4,0.3)` checked against independent Gauss-Legendre angular quadrature, right-face orientation at global velocity `(0.2,0.3,0)c`, and a 4,000-particle face-injection conservation step. Total face energy is deterministic because particles have equal lab weight; statistical angular checks use six-standard-error bands.

The numerical CDF normalization was compared with `pi gamma^6 F(v)` for seven configurations: stationary; `(beta_t,beta_n) = (0.3,0.4)`, `(0.9,0)`, `(0,0.9)`, `(0,0.999)`, `(0,-0.999)`; and a mixed direction of total speed `0.999 c` with `beta_t = 0.6`. All passed the asserted `2.5e-4` relative tolerance with the production table. The full published face-flux velocity grid and paper-scale particle count have not yet been run; those remain Phase 6 validation rather than being implied by the component sampler tests.

#### Phase 5: population control and diagnostics - implemented 2026-09-25

Implemented:

- `population_control` performs systematic resampling independently within each energetic cell. Target counts are allocated by cell radiation energy with at least one representative per energetic cell; a target smaller than the number of energetic cells is rejected rather than silently deleting a cell's radiation.
- Every selected particle is copied as a complete record: all three lab direction components, continuous lab photon energy, position, birth time, and cell. Only packet weight is replaced, with equal weights inside each cell and a final floating-point correction that retains the cell energy to its accumulation roundoff. Diagnostic lab group is recomputed from the retained continuous energy and is never used as interaction truth.
- Population control does not force momentum conservation because doing so would alter sampled directions. `PopulationControlResult` therefore records global and per-cell lab momentum changes alongside count and energy changes. The step reports both raw residuals including resampling and physical residuals with the measured population-control perturbation removed.
- `step(population_target=N)` leaves an under-target census unchanged and resamples an over-target census to `N`. Diagnostics now include labeled event counts; cellwise and global lab radiation energy/momentum; cellwise fluid radiation energy/momentum and their sums; source, material, boundary, wall, and population-control exchanges; and separate energy and momentum residuals.

Verification command:

```text
/usr/local/bin/python3.13 -m pytest -q MG_IMC/fleck_cummings/tests/test_material_motion_kinematics.py MG_IMC/fleck_cummings/tests/test_material_motion_sources.py MG_IMC/fleck_cummings/tests/test_material_motion_transport.py MG_IMC/fleck_cummings/tests/test_material_motion_boundaries.py MG_IMC/fleck_cummings/tests/test_material_motion_population.py
```

Result: `45 passed in 3.61s` on the focused Python 3.13 moving-material suite. The four Phase 5 tests verify two-cell energy preservation and complete-record copying when 100 particles are reduced to 20, no expansion of a 12-particle under-target census, rejection when one target particle cannot represent two energetic cells, and an integrated moving step reduced from more than 250 particles to exactly 250 while retaining closed physical energy/momentum diagnostics.

A supplementary five-step, two-cell/two-group reflected run used 1,200 initial particles, 800 target volume-source particles per step, a population target of 1,000, and velocities `(0.2,0,0)c` and `(-0.15,0.1,0)c`. Pre-comb counts were 2,002 on the first step and 1,801 thereafter; every post-comb count was 1,000. Across those five steps, the largest absolute population energy change was `1.36e-16 GJ`, the largest absolute physical energy residual was `7.15e-15 GJ`, and the largest physical momentum-residual component was `1.02e-19 GJ ns/cm`. The largest explicitly reported stochastic population-control momentum change was `7.85e-6 GJ ns/cm`; it is sampling perturbation, not a hidden material exchange.

#### Phase 6a: deterministic validation - completed 2026-09-25

The first validation tier is complete and recorded in [Moving-Material IMC Deterministic Validation](Moving-Material-IMC-Deterministic-Validation). At main commit `eb5d206`, the dedicated deterministic corpus passed all `31` tests in `2.62s` under Python 3.13. The full focused moving-material suite passed all `59` tests in `4.24s`.

This tier extends the earlier phase tests with structured ultra-relativistic frame round trips through `0.999999 c`, analytic equilibrium moment transformations, exact specular-wall momentum balance, and cancellation-resistant face-flux special cases. Phase 6 still requires statistical source-sampler convergence, stationary-solver regression, and reproduction of the published equilibrium, face-flux, and Fleck-factor stability problems.

#### Phase 6b: statistical source validation - completed 2026-09-25

The repeated-seed results are recorded in [Moving-Material IMC Statistical Validation](Moving-Material-IMC-Statistical-Validation). At main commit `ac2636a`, all `7` statistical tests passed in `3.81s`, and the complete focused moving-material suite passed all `66` tests in `4.69s` under Python 3.13.

Twelve-seed ensembles with `12,000` particles per seed verify stationary and moving volume moments, moving-equilibrium moments, stationary multigroup emission fractions, and stationary/moving face moments with a simultaneous `99.9%` Bonferroni band. A `3,000`-versus-`12,000` comparison verifies Monte Carlo error reduction. This work also found and fixed a reproducibility gap between Python and Numba random streams by adding the synchronized `seed_moving_imc_random` entry point and an exact full-particle-record replay test.

Phase 6 still requires stationary-solver regression and reproduction of the published equilibrium, face-flux, and Fleck-factor stability problems.

#### Phase 6c: stationary-limit regression - completed 2026-09-25

The zero-velocity results are recorded in [Moving-Material IMC Stationary Regression](Moving-Material-IMC-Stationary-Regression). At main commit `43386a8`, all `4` stationary-regression tests passed in `12.58s`, and the complete focused moving-material suite passed all `70` tests in `8.52s` under Python 3.13.

The moving solver matches the stationary gray slab transport kernel and high-level step for prescribed zero-velocity particles, including temperature, radiation energy, leakage, and energy residual. Its zero-velocity equilibrium, volume, and face source energies also match the gray samplers. A unit-volume comparison with the stationary spherical multigroup emission kernel verifies total and groupwise source energy without conflating slab and spherical trajectories.

Phase 6 now requires reproduction of the published equilibrium, face-flux, and Fleck-factor stability problems. Their source targets and future measurements are organized in the [published-problem comparison scoreboard](Moving-Material-IMC-Published-Problem-Comparisons).

#### Phase 6d: published-problem driver and reduced equilibrium - completed 2026-09-25

Commit `55b6ed1` adds `MG_IMC/fleck_cummings/problems/run_moving_material_published.py` with reduced and paper equilibrium presets, self-describing result artifacts, velocity/seed/particle overrides, and the physical-to-normalized mapping. It also adds a default-on `include_gamma_in_fleck` switch for future original-versus-corrected stability runs and a well-conditioned exchange-form energy residual for the paper's enormous heat capacity.

The first [reduced equilibrium reproduction](Moving-Equilibrium-Reduced-Reproduction) used five velocities, three seeds, five steps, and 5,000 particles per step. The path-length estimator's maximum seed-mean fractional error was `0.018581`; the census estimator's was `0.303112`, so census and fluid-temperature agreement remain under-resolved rather than validated. All `72` focused moving-material tests passed in `9.74s` under Python 3.13.

#### Phase 6e: equilibrium convergence and resumable paper run - active 2026-09-25

Commit `313a7d1` adds cellwise result arrays, a particle-count sweep, atomic artifact replacement after every seed/velocity case, and `--resume` validation. The `5,000`-, `20,000`-, and `80,000`-particle reduced corpus produced census-noise slopes from `-0.422` to `-0.572`, with median `-0.474`; maximum path RMS decreased from `0.032203` to `0.006433`. All `73` focused moving-material tests passed in `8.97s` under Python 3.13.

At the paper configuration's `10,000` particles per zone, extrapolation from the measured slopes predicts `2.23%` to `8.56%` per-zone census noise across the tested velocities. This is an untested projection, not a validation result. The full 100-zone, 10-step, `10^6`-particle, 12-velocity equilibrium preset was launched as a resumable background run; measured paper-scale results remain pending.

### Test plan

#### Deterministic unit tests

- Lorentz frequency/direction round trips over representative velocity vectors, including transverse components.
- Direction norm, positive Doppler factors, `v = 0` identity, and rejection of `|v| >= c`.
- Fluid-group remap for a fixed lab-energy photon crossing a velocity discontinuity while lab energy and direction remain unchanged.
- Path attenuation and deposited energy/momentum against a one-segment analytic result.
- Effective-scattering momentum transfer `W(Omega_in-Omega_out)/c` with zero lab-energy transfer.
- Comb preservation of total packet energy, continuous photon energies, and all direction components.

#### Statistical sampler tests

- Volume-source total lab energy equals `gamma` times the fluid-frame total within a confidence interval established from repeated seeds.
- Sampled volume-source radiation momentum has the Lorentz-transformed direction and magnitude within repeated-seed uncertainty.
- Face-source density normalizes to Eq. 32; sampled angular moments agree with numerical quadrature.
- Zero-velocity volume and face samplers recover isotropic and cosine distributions.
- Multigroup emission recovers stationary opacity-weighted group fractions at `v = 0`.

#### Solver regression tests

- In the gray-opacity limit, a zero-velocity run agrees statistically with the slab path in `IMC/fleck_cummings/src/IMC1D.py` for material temperature, radiation energy, leakage, and energy residual.
- A zero-velocity multigroup run agrees with analytic or infinite-medium spectral results and, where boundary conditions permit, a one-row Cartesian `MG_IMC2D.py` calculation with reflecting transverse boundaries.
- A velocity discontinuity changes only the fluid-frame interaction group during free streaming.
- Energy and all three momentum components close when material, radiation, and boundary terms are combined.

#### Paper-reproduction tests

- Moving equilibrium and the analytic lab-energy curve.
- Moving blackbody face flux for selected normal/tangential velocity pairs in continuous integration and the full published velocity grid as a slow benchmark.
- Original-versus-gamma-corrected Fleck-factor stability at `0.9 c` transverse velocity.

Deterministic tests should use tight floating-point tolerances. Monte Carlo acceptance bands will be set from repeated-seed convergence studies and recorded with particle count and confidence method; no single-run arbitrary percentage will be treated as verification.

### Planned files

- `MG_IMC/fleck_cummings/src/MG_IMC1DMoving.py`
- `MG_IMC/fleck_cummings/src/material_motion.py`
- `MG_IMC/fleck_cummings/tests/test_material_motion_kinematics.py`
- `MG_IMC/fleck_cummings/tests/test_material_motion_sources.py`
- `MG_IMC/fleck_cummings/tests/test_material_motion_transport.py`
- `MG_IMC/fleck_cummings/tests/test_material_motion_boundaries.py`
- `MG_IMC/fleck_cummings/tests/test_material_motion_population.py`
- `MG_IMC/fleck_cummings/tests/test_material_motion_deterministic_validation.py`
- `MG_IMC/fleck_cummings/tests/test_material_motion_statistical_validation.py`
- `MG_IMC/fleck_cummings/tests/test_material_motion_stationary_regression.py`
- `MG_IMC/fleck_cummings/tests/test_material_motion_published_driver.py`
- `MG_IMC/fleck_cummings/problems/run_moving_material_published.py`
- `MG_IMC/fleck_cummings/tests/test_material_motion_conservation.py`
- `MG_IMC/fleck_cummings/tests/test_material_motion_paper_problems.py`

## Rejected alternatives

Modifying the spherical solver in place is rejected for the first implementation because it obscures slab validation and risks existing features. A gray-first branch is rejected because continuous photon energy and fluid-frame group remapping are central to the desired result. A 2-D spatial solver is deferred because full three-dimensional angle and velocity can be represented in a one-dimensional slab without adding spatial complexity.

## Revisit triggers

- The moving slab solver passes all paper-reproduction tests and its duplicated stationary utilities become a maintenance burden; then extract shared multigroup utilities.
- Hydrodynamic coupling is introduced; then revisit state ownership of velocity and the operator-split internal/kinetic energy update.
- True scattering, Compton, or Kompaneets physics is added; then derive frame-correct redistribution and energy-momentum exchange separately from Fleck effective scattering.
- Spherical material motion is required; then derive the symmetry restrictions and moving-boundary treatment rather than reusing the slab face logic.
- The conditional face-source CDF is inaccurate or inefficient near light speed; then replace it with a more specialized sampler while keeping the same verified distribution.

See also: [Material-motion IMC](Material-Motion-Corrections-for-IMC), [frame handling](Lab-and-Fluid-Frame-IMC), [moving thermal sources](Moving-Material-Thermal-Sources), [operator splitting](Operator-Split-Radiation-Hydrodynamics-Coupling), [moving Fleck factor](Moving-Material-Fleck-Factor), [validation problems](Moving-Material-IMC-Validation-Problems), [published-problem comparisons](Moving-Material-IMC-Published-Problem-Comparisons), [reduced equilibrium reproduction](Moving-Equilibrium-Reduced-Reproduction), [deterministic validation](Moving-Material-IMC-Deterministic-Validation), [statistical validation](Moving-Material-IMC-Statistical-Validation), and [stationary regression](Moving-Material-IMC-Stationary-Regression).
