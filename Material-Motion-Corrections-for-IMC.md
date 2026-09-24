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

The adopted [moving-material multigroup implementation plan](Moving-Material-Multigroup-IMC-Implementation) creates a new slab solver at `MG_IMC/fleck_cummings/src/MG_IMC1DMoving.py` and preserves the existing spherical `MG_IMC1D.py` as a stationary reference. Even in one spatial dimension, particles retain a full three-dimensional lab direction so normal and tangential material velocities are both supported.

Continuous lab-frame photon energy is authoritative. The fluid-frame opacity group is recomputed on every path segment after Doppler transformation. Version 1 adds per-cell three-component velocity, material energy and momentum exchange, moving volume and face sources, path-dependent opacity, gamma-corrected effective scattering, and lab/fluid radiation diagnostics. Hydrodynamic velocity updates and additional scattering physics remain outside the first milestone.

## Definition of done for the first integration

- Stationary limit reproduces current IMC results when `v = 0`.
- Fluid-frame equilibrium remains at `T_r = T` for prescribed velocities through the tested range.
- Lab-frame equilibrium energy follows the dimensionless form of Eq. 60, with the equation's printed extra `/c^2` documented as a likely typo.
- Moving face flux follows Eq. 32 within Monte Carlo uncertainty.
- The `0.9 c` Fleck-factor stability problem distinguishes the original and corrected factors.
- Energy and momentum bookkeeping are reported separately, and any non-relativistic operator-split approximation is explicit.

See also: [Gentile and Morel 2011](Gentile-Morel-2011-Material-Motion-Corrections), [frame handling](Lab-and-Fluid-Frame-IMC), [moving thermal sources](Moving-Material-Thermal-Sources), [coupling](Operator-Split-Radiation-Hydrodynamics-Coupling), [Fleck factor](Moving-Material-Fleck-Factor), and [validation](Moving-Material-IMC-Validation-Problems).
