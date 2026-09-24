---
type: concept
up: "[[Home_RadTranBook]]"
tags: [imc, material-motion, implementation]
source: /Users/ryanmcclarren/Downloads/48031827.pdf
---

# Material Motion Corrections for IMC

Material-motion IMC keeps simple lab-frame particle tracking while transforming interaction physics to a zone-local fluid frame.

## Scope and assumptions

The [Gentile-Morel source](Gentile-Morel-2011-Material-Motion-Corrections) assumes a global Lorentz frame, excluding general-relativistic curvature, and one constant velocity vector per zone. Within each zone the Lorentz transformations are exact to all orders in `v/c`; representing a velocity gradient by zonewise constants introduces error of order `(dv/dx) Delta x / c`.

The main division of responsibility is:

| Quantity or operation | Frame |
|---|---|
| Mesh geometry, time, particle path, census | Lab |
| Particle carried energy, direction, and frequency | Lab |
| Temperature, specific internal energy, equation of state | Fluid |
| Opacity lookup and thermal equilibrium | Fluid |
| Path-dependent interaction opacity | Transform fluid result to lab |

See [Lab-and-Fluid-Frame IMC](Lab-and-Fluid-Frame-IMC) for the transformations.

## Algorithmic changes

1. Add a material velocity vector to every zone and compute `beta = |v|/c` and `gamma = 1/sqrt(1-beta^2)`.
2. For each particle segment, transform lab-frame frequency and direction to the current zone's fluid frame, look up the fluid-frame opacity, and use the lab opacity `sigma_a,L = gamma D_L sigma_a,F`.
3. Generate equal-weight [thermal volume and face sources](Moving-Material-Thermal-Sources) with the motion-dependent energy normalization and angular density.
4. Accumulate both energy and momentum exchange for [operator-split radiation hydrodynamics](Operator-Split-Radiation-Hydrodynamics-Coupling).
5. Replace the stationary Fleck factor by the [gamma-corrected factor](Moving-Material-Fleck-Factor) when using the paper's material-energy split.
6. Reproduce the paper's [equilibrium, face-flux, and stability tests](Moving-Material-IMC-Validation-Problems) before enabling moving material in broader problems.

## Repository integration map

The following is a proposed RadTranBook implementation path inferred from the current code, not a result reported in the paper.

### Phase 1: gray 1-D slab with prescribed velocity

Start in `IMC/fleck_cummings/src/IMC1D.py` because its state and stepping surfaces are compact:

- Extend `SimulationState` with the particle information needed by the selected gray formulation and pass a per-cell velocity array into `step`.
- Modify the Fleck-factor block in `step` to include the cellwise `gamma` multiplier.
- Replace isotropic internal emission in `emitted_particles` and half-Lambertian emission in `create_boundary` with the motion-aware samplers.
- Make `move_particle` compute opacity per segment from direction and local velocity rather than accept only a direction-independent cell opacity.
- Add a momentum-deposition tally beside deposited energy and scalar intensity.

For a fixed mesh with prescribed velocities, this phase can test the transport corrections without yet implementing moving geometry or a hydrodynamics solver.

### Phase 2: multigroup frequency transport

`MG_IMC/fleck_cummings/src/MG_IMC1D.py` already carries particle group and photon energy. Extend it to retain lab-frame photon frequency/energy continuously across a path, Doppler-shift to the fluid frame before group lookup, and remap the fluid-frame frequency to the opacity group. Its Planck-weighted `sigma_P` and groupwise effective opacities are natural insertion points for the paper's frequency-dependent formulation.

### Phase 3: multidimensional velocity and face geometry

Port the validated logic to `IMC/fleck_cummings/src/IMC2D.py` and then the multigroup 2-D solver. The current 2-D state stores two projected direction components; the moving-source and momentum algorithms must consistently represent the full three-dimensional angular direction, including the ignorable component used in Doppler products.

## Definition of done for the first integration

- Stationary limit reproduces current IMC results when `v = 0`.
- Fluid-frame equilibrium remains at `T_r = T` for prescribed velocities through the tested range.
- Lab-frame equilibrium energy follows the dimensionless form of Eq. 60, with the equation's printed extra `/c^2` documented as a likely typo.
- Moving face flux follows Eq. 32 within Monte Carlo uncertainty.
- The `0.9 c` Fleck-factor stability problem distinguishes the original and corrected factors.
- Energy and momentum bookkeeping are reported separately, and any non-relativistic operator-split approximation is explicit.

See also: [Gentile and Morel 2011](Gentile-Morel-2011-Material-Motion-Corrections), [frame handling](Lab-and-Fluid-Frame-IMC), [moving thermal sources](Moving-Material-Thermal-Sources), [coupling](Operator-Split-Radiation-Hydrodynamics-Coupling), [Fleck factor](Moving-Material-Fleck-Factor), and [validation](Moving-Material-IMC-Validation-Problems).
