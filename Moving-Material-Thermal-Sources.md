---
type: concept
up: "[[Material-Motion-Corrections-for-IMC]]"
tags: [imc, thermal-emission, boundary-source, sampling]
source: /Users/ryanmcclarren/Downloads/48031827.pdf
dependsOn: "[[Lab-and-Fluid-Frame-IMC]]"
---

# Moving-Material Thermal Sources

Relativistic IMC thermal sources require motion-dependent total energy and angular sampling while retaining equal lab-frame particle weights for Monte Carlo efficiency.

## Volume emission

For a zone with constant velocity during a time step, the total thermal energy emitted in the lab frame is

```text
E_e,L = gamma a c sigma_P T^4 dV_L dt_L
```

(Gentile and Morel Eq. 22). The factor `gamma` follows from transforming the isotropic fluid-frame emitted four-momentum and using invariance of `dV dt`.

For `N` equal-weight particles, use `W_L = E_e,L/N`. Sample:

1. lab-frame position uniformly in the zone and lab-frame birth time uniformly in the time step;
2. fluid-frame direction with density proportional to `D_F = 1 + Omega_F . v/c`;
3. fluid-frame frequency `nu_F` from the normalized Planck spectrum `b(nu_F,T)`;
4. lab-frame frequency and direction using the [Lorentz transformations](Lab-and-Fluid-Frame-IMC).

The direction must be available before computing the Doppler-shifted `nu_L = gamma D_F nu_F`.

## Equal-weight equilibrium census

The RadTranBook moving solver distinguishes thermal emission during a time step from sampling a pre-existing moving blackbody census. For equal lab-frame particle weights, a fluid-frame equilibrium direction is sampled with density proportional to `D_F^2`, not the volume-emission density proportional to `D_F`. The cell-integrated lab energy and expected lab momentum on a unit-area slab are

```text
E_r,L = a T_r^4 gamma^2 (1 + beta^2/3) dx,
p_r,L = (4/3) a T_r^4 gamma^2 beta_vec dx / c.
```

This implementation choice recovers the Lorentz-transformed equilibrium stress-energy moments while retaining equal lab weights. Transforming the sampled lab energy-momentum back to the fluid frame and dividing by the proper volume `gamma dx` recovers `a T_r^4`; consequently the radiation-temperature diagnostic remains `T_r` up to Monte Carlo momentum error. This is distinct from the `D_F` volume-emission law above.

## Face emission

A stationary face in the lab frame sees both the usual one-sided cosine factor and relativistic beaming. In face coordinates, take `z_f` along the inward normal, `x_f` along the tangential projection of velocity, and `beta_y = 0`. Then

```text
D_L = 1 - beta_x sqrt(1-mu^2) cos(phi) - beta_z mu.
```

After integrating over frequency, the joint angular density has the form

```text
P_face(mu,phi) = mu / [pi gamma^6 F(v) D_L^4],
```

for `0 <= mu <= 1` and `-pi <= phi <= pi` (Eqs. 33-34), where

```text
F(v) = sqrt(1-beta_x^2) + (8/3) beta_z
       + 2 beta_z^2/sqrt(1-beta_x^2)
       - beta_z^4/[3(1-beta_x^2)^(3/2)].
```

For numerical evaluation, let `q = sqrt(1-beta_x^2)` and `x = beta_z/q`. The same expression factors as

```text
F(v) = q (1+x)^3 (3-x) / 3.
```

The factored form avoids cancellation as `x -> -1`, when material moves almost directly away from the emitting face.

The one-sided flux is `(a c T^4/4) gamma^2 F(v)` (Eq. 32). At zero velocity this reduces to the stationary blackbody flux and cosine angular law.

## Numerical considerations

The angular density becomes sharply peaked at high velocity. The paper's face-flux test shows increased Monte Carlo error when the material moves rapidly away from the face, leaving few crossing particles, or when the total speed is close to `c`, where beaming is strongest. Source sampling should therefore be tested for normalization and may need rejection, tabulation, or inversion methods whose efficiency is monitored as `beta -> 1`.

The RadTranBook Phase 4 implementation uses a reusable numerical inverse CDF rather than rejection. It tabulates the marginal `mu` distribution and a conditional `phi` CDF at each `mu` node. The `mu` grid is quartically clustered at both endpoints to resolve the normal beam near `beta_n = 0.999`; `phi` remains uniform to resolve tangential beaming around `phi = 0`. Tables are cached by local normal/tangential velocity and resolution with a bounded four-table cache.

## Repository implications

The new 1-D moving multigroup solver implements the generalized face law in `sample_moving_face_source`; the current gray 1-D solver retains its stationary half-Lambertian `create_boundary`. The 2-D boundary samplers already establish face-local normal and tangential directions, but remain stationary. Any later generalization should consume the same velocity and transformation helpers used by transport in [material-motion IMC](Material-Motion-Corrections-for-IMC).

The source energy and angular laws are separately checked by the [equilibrium and face-flux validation problems](Moving-Material-IMC-Validation-Problems).

See also: [Gentile and Morel 2011](Gentile-Morel-2011-Material-Motion-Corrections), [frame handling](Lab-and-Fluid-Frame-IMC), [material-motion IMC](Material-Motion-Corrections-for-IMC), and [validation problems](Moving-Material-IMC-Validation-Problems).
