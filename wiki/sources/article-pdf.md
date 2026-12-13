---
title: "Die Attach of Power Devices Using Silver Sintering – Bonding Process Optimisation and Characterization"
type: source
tags: [paper, die-attach, silver-sintering, homologous-temperature, surface-finish, dbc, si3n4]
date: 2011-01-01
source_file: raw/article-pdf.md
---

## Summary
Conference paper (Buttay, Masson, Li, Johnson, Lazar, Raynaud, Morel; INSA Lyon Laboratoire Ampère / University of Nottingham; undated in the capture, about 2011 judging by its references). It is a practical study of nano-Ag sinter die attach for SiC dummy dies on Curamik Al2O3 DBC and Denka Si3N4 substrates. It explains why solders run out of margin at high temperature (homologous temperature), and finds that **substrate surface roughness and finish** dominate the reproducibility and strength of the joint.

## Key Claims
- **Solder options and melting points:** SAC lead-free just above 200 °C; high-lead HMP about 300 °C; Au-based (AuSn, AuGe, AuSi) up to 362 °C.
- **Homologous-temperature rule:** operating/melting temperature in kelvin is commonly 0.8 or more in electronics. At 200 °C operation a melting point of at least 318 °C is needed; at 300 °C, at least 443 °C. A higher-melting solder means a hotter bonding process and more residual stress.
- **Low-temperature alternatives:** transient liquid phase bonding (Sn or In between Cu or Ag layers) and powder sintering. Ag sinters in air at about 240 °C under pressure (tens of MPa), lower for nanoparticles. About 5 MPa improves quality for large (1 cm²) dies.
- **Build:** NBE Tech nano-Ag paste (8–12 nm). Curamik DBC (635 µm Al2O3, 300 µm Cu), raw or polished (Ra 2.3 µm → 64 nm), or with NiAu finish. **Denka Si3N4 substrate (635 µm Si3N4, 300 µm Cu) with NiAu finish.** SiC dummy dies 2.7 × 2.7 mm with Ag backside.
- **Results:**
  - Only polished DBC (series E, 50 µm paste, 6 MPa) gave reproducible shear strength. On raw DBC the copper roughness is comparable to the joint thickness, which ends up under 10 µm after pressing.
  - Failure was always along the **silver/substrate interface**.
  - Bare copper oxidized deeply. Ag sinter **does not adhere directly to nickel**, so a gold finish is desirable.
  - The best shear strength, **52.3 MPa, was on Au-flash (50 nm) Ni-plated Si3N4** (series D).
- Thicker paste (100 µm) or a two-step print did not help. Lower pressure (0.7 MPa) was less predictable. Large dies (9–12.7 mm) need a soft press interface to avoid thin edges. The sinter is 200–1,000 nm grains with 150–400 nm pores.

## Key Quotes
> "it was shown that the roughness of the substrate has a very significant effect on the reproducibility of the die attach." — Conclusion

## Connections
- [[DieAttach]] — homologous-temperature rule, surface finish and roughness, Ag sinter process
- [[Denka]] — supplier of the Si3N4 substrate that gave the best result
- [[ActiveMetalBrazing]] — Si3N4 metallized substrate as the die-attach surface
- [[DirectBondCopper]] — Curamik Al2O3 DBC surfaces
- [[dbc-to-amb-die-attach-impact]] — sources the homologous-temperature argument (1a) and the surface-finish point (1e)

## Contradictions
- **Bare Cu and Ni as sinter surfaces.** Here, sinter on bare DBC copper oxidized and failed at the interface, and Ag sinter would not bond to Ni without Au. [[advanced-interconnection-technologies-in-power-electronics-for-improved-reliability-and-performance-]] reports sintering on bare-Cu AMB, and [[cu-ag-composite-pdf]] bonds to unmetallized AMB Cu in air. The difference is likely paste chemistry, pressure and atmosphere (a newer pressure-sinter paste, or an anti-oxidation Cu-Ag paste), so "bare Cu works" is paste-specific.
- The Denka substrate is called "Si3N4 with 300 µm copper", and the bonding technology (AMB) is not stated; treated here as metallized Si3N4.
