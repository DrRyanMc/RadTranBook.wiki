---
type: concept
up: "[[Material-Motion-Corrections-for-IMC]]"
tags: [radiation-hydrodynamics, operator-splitting, energy-momentum]
source: /Users/ryanmcclarren/Downloads/48031827.pdf
dependsOn: "[[Lab-and-Fluid-Frame-IMC]]"
---

# Operator-Split Radiation-Hydrodynamics Coupling

Gentile and Morel couple moving-material IMC to non-relativistic hydrodynamics by holding density and velocity fixed during transport and passing radiation energy and momentum changes between split substeps.

## Conserved exchanges

The radiation calculation supplies a net material energy change `Delta E_r` and momentum change `Delta M_r`. The physically correct internal-energy change separates work that becomes kinetic energy, schematically through `Delta E_r - v . Delta M_r`. The paper's common operator split instead updates the transport substep as

```text
epsilon^(n+1) = epsilon^n + Delta E_r/rho,
```

so all radiation energy is provisionally applied to internal energy. A later hydrodynamics substep updates momentum and total energy, correcting the kinetic/internal partition. This choice avoids having the transport package move mesh nodes or update velocity.

The split is non-relativistic and is accurate only through first order in `v/c` at the hydrodynamics level, even though the [transport corrections](Material-Motion-Corrections-for-IMC) are all-orders in local `v/c`.

## Transport substep assumptions

During transport:

- `rho` is constant;
- material velocity is constant;
- geometry is treated in the lab frame;
- energy and momentum exchange are tallied over every particle path;
- the lab opacity depends on each path through direction, local velocity, and fluid-frame frequency.

These assumptions lead directly to the [gamma-modified Fleck factor](Moving-Material-Fleck-Factor), because thermal emission in the lab frame contains `gamma` while the material update places the full absorbed lab energy in internal energy.

## Implementation consequences

The existing RadTranBook IMC step already updates material internal energy from deposited minus emitted radiation energy. Moving-material support also needs:

- a per-cell vector momentum-deposition tally alongside energy deposition and scalar intensity;
- a documented convention for whether the solver returns lab-frame or fluid-frame exchanges;
- an interface capable of handing `Delta E_r` and `Delta M_r` to a future hydrodynamics update;
- tests that distinguish radiation-energy conservation from the internal/kinetic energy partition.

For an initial prescribed-velocity implementation, the momentum tally can be computed and validated without yet advancing material velocity. It should not be silently discarded, because [fluid-frame radiation energy](Lab-and-Fluid-Frame-IMC) also requires radiation momentum.

## RadTranBook Phase 3 implementation

The [moving multigroup solver](Moving-Material-Multigroup-IMC-Implementation) now returns lab-frame material energy and three-component momentum exchange separately for volume emission, implicit capture, and effective scattering. The transport `step` combines those exchanges, applies the lab energy change to internal energy per lab cell width while velocity remains fixed, and returns momentum for a future hydrodynamics update without altering the prescribed velocity.

The same step reports boundary radiation losses, reflecting-wall momentum, and residuals. Its momentum residual is formed from the change in lab radiation momentum plus material, escaped-radiation, and wall gains; energy and momentum therefore remain separate diagnostics rather than being collapsed into a scalar conservation check.

## Limitation to retain explicitly

The paper identifies more accurate operator splitting as future work, specifically splits that do not assume all absorbed radiation energy is first applied to internal energy. The gamma correction to the Fleck factor belongs to this particular split and should not be transplanted unchanged into a different coupling derivation.

See also: [Gentile and Morel 2011](Gentile-Morel-2011-Material-Motion-Corrections), [material-motion IMC](Material-Motion-Corrections-for-IMC), [frame handling](Lab-and-Fluid-Frame-IMC), and [moving-material Fleck factor](Moving-Material-Fleck-Factor).
