---
type: concept
up: "[[Material-Motion-Corrections-for-IMC]]"
tags: [imc, lorentz-transform, opacity, particle-transport]
source: /Users/ryanmcclarren/Downloads/48031827.pdf
extends: "[[Material-Motion-Corrections-for-IMC]]"
---

# Lab and Fluid Frame IMC

The moving-material formulation tracks particles in a global lab frame but evaluates equilibrium and interaction data in each zone's local fluid frame.

## Why use both frames

Lab-frame tracking retains the usual straight photon path `x_L(t) = x_L(0) + c Omega_L t_L`, matches the mesh geometry and hydrodynamics time coordinate, and keeps lab frequency constant until an interaction or a zone velocity change. The fluid frame is required because the equation of state defines material temperature there, thermal emission is isotropic there, equilibrium has `T_r = T` there, and absorption and scattering opacities are angle-independent there.

This division is the backbone of [material-motion IMC](Material-Motion-Corrections-for-IMC) and the [Gentile-Morel formulation](Gentile-Morel-2011-Material-Motion-Corrections).

## Per-path transformations

For zone velocity `v`, define

```text
beta = |v|/c
gamma = 1/sqrt(1-beta^2)
D_L = 1 - Omega_L . v/c
D_F = 1 + Omega_F . v/c
```

The frequency transformations are `nu_F = gamma D_L nu_L` and `nu_L = gamma D_F nu_F` (Eqs. 11 and 14). The direction follows from Lorentz transformation of the photon four-momentum (Eq. 12). An IMC particle weight transforms like photon frequency because the represented photon count is invariant:

```text
W_L / W_F = nu_L / nu_F.
```

The absorption opacity used for a lab-frame path is

```text
sigma_a,L = gamma D_L sigma_a,F(nu_F, T).
```

Thus every particle segment requires the lab direction, zone velocity, transformed fluid frequency, fluid-frame opacity lookup, and transformed lab opacity. In multigroup transport, a particle may map to a different opacity group after crossing into a zone with a different velocity even though its lab frequency has not changed.

## Radiation moments and temperature

Energy and momentum are components of a four-vector and must be transformed together. For a cell tally, the paper uses

```text
E_r,F = gamma (E_r,L - v/c . M_r,L).
```

The fluid-frame volume is `V_F = gamma V_L`. Fluid-frame radiation temperature is then defined by `(e_r,F/a)^(1/4)`. Energy alone is insufficient to recover the fluid-frame radiation state; a momentum tally is required.

At equilibrium, Lorentz transformation of the radiation stress-energy tensor gives the dimensionless expression

```text
e_r,L = a T^4 gamma^2 (1 + beta^2/3).
```

The paper's Eq. 60 prints an additional `/c^2` on `beta^2` even though Eq. 6 defines `beta = v/c`; this appears to be a dimensional typo. The paper's test uses `c = 1`, so its results cannot distinguish the printed and dimensionless forms. This is the primary frame-transformation target in the [validation suite](Moving-Material-IMC-Validation-Problems).

## Repository implications

The stationary gray 1-D solver carries lab-like particle weights, directions, positions, and times but no material velocity or momentum tally. The [moving multigroup implementation](Moving-Material-Multigroup-IMC-Implementation) now centralizes the transformations in tested helpers used by thermal sources, segment transport, and diagnostics. Its state retains continuous lab photon energy as authoritative, recomputes the fluid interaction group on every segment, and stores cellwise radiation energy and three-component momentum in both frames.

Population control copies the full lab-frame particle record and then recomputes these moments. It preserves cell energy but introduces a sampled momentum change because selected directions are not altered to enforce momentum. The solver reports that change explicitly and provides both raw conservation residuals and physical residuals with the measured resampling perturbation separated.

See also: [Material-motion IMC](Material-Motion-Corrections-for-IMC), [Gentile and Morel 2011](Gentile-Morel-2011-Material-Motion-Corrections), [moving thermal sources](Moving-Material-Thermal-Sources), [operator-split coupling](Operator-Split-Radiation-Hydrodynamics-Coupling), and [validation problems](Moving-Material-IMC-Validation-Problems).
