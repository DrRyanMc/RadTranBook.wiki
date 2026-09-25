---
type: source-summary
up: "[[Material-Motion-Corrections-for-IMC]]"
tags: [imc, material-motion, special-relativity, radiation-hydrodynamics]
source: /Users/ryanmcclarren/Downloads/48031827.pdf
concept:
  - "[[Material-Motion-Corrections-for-IMC]]"
  - "[[Lab-and-Fluid-Frame-IMC]]"
  - "[[Moving-Material-Thermal-Sources]]"
  - "[[Operator-Split-Radiation-Hydrodynamics-Coupling]]"
  - "[[Moving-Material-Fleck-Factor]]"
---

# Gentile and Morel 2011: Material Motion Corrections for IMC

Gentile and Morel develop an Implicit Monte Carlo formulation with material-motion corrections valid to all orders in `v/c` under a global Lorentz frame and one constant material velocity per zone.

## Bibliographic record

- N. A. Gentile and Jim E. Morel, "Material Motion Corrections for Implicit Monte Carlo Radiation Transport."
- International Conference on Mathematics and Computational Methods Applied to Nuclear Science and Engineering (M&C 2011), Rio de Janeiro, Brazil, May 8-12, 2011.
- ISBN 978-85-63688-00-2.

## Contribution

The paper formulates [material-motion corrections for IMC](Material-Motion-Corrections-for-IMC) by tracking particles in the lab frame while evaluating thermodynamic quantities and opacities in local fluid frames. It gives exact Lorentz transformations for particle frequency, direction, weight, and absorption opacity; derives equal-weight thermal volume and face sources; couples transport to non-relativistic hydrodynamics by operator splitting; and derives a [moving-material Fleck factor](Moving-Material-Fleck-Factor) containing the Lorentz factor `gamma`.

The formulation excludes general-relativistic curvature and assumes a single velocity in each spatial zone. It is all-orders in local `v/c`, but the piecewise-constant velocity model leaves a spatial discretization error of order `(dv/dx) Delta x / c` (pp. 2-3).

## Methods and arguments

- [Lab and fluid frames](Lab-and-Fluid-Frame-IMC): geometry, time, trajectories, particle energy, and particle direction are stored in the lab frame; material temperature, equation-of-state quantities, and opacity lookup are evaluated in the fluid frame.
- [Moving thermal sources](Moving-Material-Thermal-Sources): thermal volume emission in the lab frame has total energy `E_e,L = gamma a c sigma_P T^4 dV_L dt_L` (Eq. 22). Equal-weight particles sample fluid-frame frequency from the normalized Planck spectrum and direction from the motion-biased angular distribution before transformation to the lab frame.
- Face sources: the paper derives the lab-frame one-sided flux and a joint angular density that combines the usual cosine factor with relativistic beaming (Eqs. 29-34).
- [Operator-split coupling](Operator-Split-Radiation-Hydrodynamics-Coupling): during the transport substep, density and velocity are held fixed and all net radiation energy is provisionally applied to material internal energy; the hydrodynamics substep later accounts for momentum and kinetic-energy effects.
- [Effective scattering](Moving-Material-Fleck-Factor): the semi-implicit linearization gives `f = 1 / (1 + gamma beta_FC c sigma_P Delta t)` (Eq. 54), increasing effective scattering relative to the stationary expression when `gamma > 1`.

## Validation evidence

The paper reports three [validation problems](Moving-Material-IMC-Validation-Problems):

1. A 100-zone equilibrium problem with velocities from `0` through `0.999 c` preserves fluid-frame `T_r = T = 1` and reproduces the analytic lab-frame energy-density curve (pp. 15-16, Eq. 60 and Fig. 1). Eq. 60 prints `a T^4 gamma^2 (1 + beta^2/(3 c^2))`; because Eq. 6 already defines `beta = v/c`, the trailing `/c^2` appears to be a dimensional typo. In the test units `c = 1`, the printed and dimensionless form `a T^4 gamma^2 (1 + beta^2/3)` coincide.
2. A 100-zone face-flux problem using `10^7` particles tests normal and tangential velocity components with magnitudes through `0.999 c`; its fractional error is about `O(0.01)` except where relativistic beaming produces poor Monte Carlo statistics (pp. 16-18, Figs. 2-3).
3. A one-zone slab at `0.9 c`, with `sigma_F = 100`, `c_v = rho = 1`, `Delta t = 1`, and `10^6` particles, is unstable with the original Fleck factor for implicitness parameter `alpha <= 1/2` but remains stable with Eq. 54 (pp. 17-19, Fig. 4).

These are reported paper results, not yet reproduced in the RadTranBook code. Their configurations and future measured comparisons are tracked in the [published-problem comparison scoreboard](Moving-Material-IMC-Published-Problem-Comparisons).

## Intersection with RadTranBook

The repository already separates Fleck-factor calculation, material emission, boundary emission, particle transport, energy deposition, and path-length tallies in `IMC/fleck_cummings/src/IMC1D.py` and `IMC/fleck_cummings/src/IMC2D.py`. The multigroup solvers additionally carry photon energy and group. The central [implementation map](Material-Motion-Corrections-for-IMC#repository-integration-map) records how those surfaces can be extended and which missing quantities must be added.

## Quote worth keeping

> "The only difference is that the 'Fleck factor' defined by Eq.(54) now contains a factor of gamma." (p. 14)

## Source

Local PDF: `/Users/ryanmcclarren/Downloads/48031827.pdf`.

See also: [Published-problem comparisons](Moving-Material-IMC-Published-Problem-Comparisons), [Material-motion IMC](Material-Motion-Corrections-for-IMC), [frame handling](Lab-and-Fluid-Frame-IMC), [thermal sources](Moving-Material-Thermal-Sources), [operator splitting](Operator-Split-Radiation-Hydrodynamics-Coupling), [Fleck factor](Moving-Material-Fleck-Factor), and [validation problems](Moving-Material-IMC-Validation-Problems).
