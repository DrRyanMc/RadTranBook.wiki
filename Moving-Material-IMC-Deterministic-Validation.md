---
type: synthesis
up: "[[Moving-Material-IMC-Validation-Problems]]"
tags: [imc, validation, deterministic-tests, material-motion]
supports: "[[Moving-Material-Multigroup-IMC-Implementation]]"
---

# Moving-Material IMC Deterministic Validation

The Phase 6 deterministic corpus verifies the moving-material solver's exact frame, transport, boundary, conservation, and population-control contracts before statistical and paper-scale validation.

## Configuration

The recorded result is for RadTranBook main commit `eb5d206` on 2026-09-25 using `/usr/local/bin/python3.13`.

```text
/usr/local/bin/python3.13 -m pytest -q \
  MG_IMC/fleck_cummings/tests/test_material_motion_deterministic_validation.py \
  MG_IMC/fleck_cummings/tests/test_material_motion_kinematics.py \
  MG_IMC/fleck_cummings/tests/test_material_motion_transport.py \
  MG_IMC/fleck_cummings/tests/test_material_motion_population.py
```

Observed result: `31 passed in 2.62s`. The complete focused moving-material suite, including the source and boundary sampler tests, also passed: `59 passed in 4.24s`.

## Deterministic coverage

| Contract | Cases and acceptance |
|---|---|
| Lorentz identity and round trip | Existing `512` seeded combinations through `0.99 c`, plus `20` structured velocity-direction combinations through `0.999999 c`; lab energy round-trip relative tolerance `3e-10` and direction absolute tolerance `5e-10` in the ultra-relativistic cases |
| Doppler factors | Positivity, unit-vector preservation, analytic transverse aberration, and reciprocal identity `gamma^2 D_L D_F = 1` with absolute tolerance `3e-10` through `0.999999 c` |
| Equilibrium moments | Analytic lab-to-fluid cell energy and three-component momentum transformation at speeds `0`, `0.6 c`, and `0.99 c` |
| Fluid interaction groups | A fixed `4 keV` lab photon crosses a `0.5 c` velocity discontinuity, changing only its fluid-frame group |
| Segment transport | Transformed opacity, attenuation, capture energy, and momentum deposition agree with a one-segment analytic calculation |
| Effective scattering | Packet weight is unchanged and four sampled momentum transfers telescope exactly to `W(Omega_initial-Omega_final)/c` within floating-point tolerance |
| Boundaries | Vacuum loss accounting and specular reflection preserve packet energy; reflected particle plus wall momentum equals incident momentum to absolute tolerance `2e-17` |
| Moving face energy | The cancellation-resistant normal-velocity flux factor agrees with a 50-digit decimal evaluation through `beta_n = +/-0.999999`; pure tangential motion equals `1/gamma` through `beta_t = 0.999999` |
| Population control | Per-cell energy is preserved, complete continuous-energy particle records are copied, under-target populations remain unchanged, and stochastic momentum perturbations are reported explicitly |

The effective-scattering and population-control cases use fixed random seeds to select outcomes, but their acceptance conditions are algebraic invariants of the selected outcome. They are not statistical goodness-of-fit claims.

## Harness correction

The first run exposed a reference-construction error in the new near-light-speed face-factor test: `Decimal(str(beta))` compared the binary floating-point solver input with an ideal decimal value. The reference was corrected to `Decimal.from_float(beta)` so both calculations use the same input. No solver code changed, and the corrected corpus passed.

## Limits of this result

This tier does not establish convergence of the volume or face angular samplers, agreement with the stationary IMC implementations, or reproduction of the three [source validation problems](Moving-Material-IMC-Validation-Problems). Those require repeated-seed statistical bands, cross-solver comparisons, and slow paper-scale runs respectively.

## Conclusion

The deterministic implementation contracts in the [moving-material multigroup decision](Moving-Material-Multigroup-IMC-Implementation) are satisfied at commit `eb5d206`. The subsequent [repeated-seed statistical tier](Moving-Material-IMC-Statistical-Validation) is also complete; stationary regression and the published equilibrium, face-flux, and stability problems remain open.

See also: [Statistical validation](Moving-Material-IMC-Statistical-Validation), [validation problems](Moving-Material-IMC-Validation-Problems), [implementation decision](Moving-Material-Multigroup-IMC-Implementation), [frame handling](Lab-and-Fluid-Frame-IMC), [moving thermal sources](Moving-Material-Thermal-Sources), and [moving Fleck factor](Moving-Material-Fleck-Factor).
