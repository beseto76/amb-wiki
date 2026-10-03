---
title: "Advanced Interconnection Technologies in Power Electronics for Improved Reliability and Performance (Heraeus, APEC 2022)"
type: source
tags: [vendor-presentation, heraeus, die-attach, silver-sintering, copper-wire, si3n4, amb, power-cycling]
date: 2022-03-01
source_file: raw/advanced-interconnection-technologies-in-power-electronics-for-improved-reliability-and-performance-.md
---

## Summary
Heraeus Electronics slide deck (A. Syed-Khaja, H. Mustain; PSMA Packaging Industry Session, APEC 2022). It argues that SiC at junction temperatures above 175 °C has outgrown the "traditional" module stack (Si die, DCB, solder, Al wire, at up to 150 °C). The proposed replacement is silver-sintered die attach, the Die Top System (DTS®) with Cu wire bonding, and Si3N4 AMB substrates. Slide-level data only; most charts were not captured as numbers.

## Key Claims
- **Module transition.** Present: Si die / DCB / solder / Al bond wire, Tj up to 150 °C. Future: SiC die / AMB / sinter / DTS + Cu bond wire, Tj above 175 °C.
- **Die-attach property table** (from Peiner 2013):

| | Lead-free solder Sn96.5Ag3.5 | High-lead solder Pb92.5Sn5Ag2.5 | Silver sinter |
|---|---|---|---|
| Max operating temp (°C) | 220 | 296 | >380 |
| Thermal conductivity (W/m·K) | 60 | 25 | >150 |
| Electrical conductivity (MS/m) | 8 | 5 | 40 |
| CTE (ppm/K) | 25 | 29 | 20 |
| Young's modulus (GPa) | 30 | 23.5 | 40–55 |

- **mAgic® pressure-sinter pastes** (ASP043-04, PE338, PE338 F1510): >200 W/m·K, CTE 15–19 ppm/K. Workable surfaces Ag, Au, Cu (varies by paste). Porosity falls as sintering pressure rises (5→25 MPa at 250 °C).
- **Sintering on AMB surfaces.** PE338 was sintered onto Ag, NiAu and bare-Cu AMB substrates (10 × 10 mm die with Ag backside, 230 °C / 10 MPa / 3 min). The joints were checked by C-SAM after 1,000 and 2,000 thermal cycles (−40/+150 °C), and die shear was measured on 4 × 4 mm dies before and after cycling. The results were images or charts and were not captured.
- **Power cycling.** Ag sinter + 400 µm Cu wire gives **more than 60×** the cycles of SnAg solder + 400 µm Al wire. With DTS, failure moves out of the sinter layer into the chip's Al metallization (Danfoss cross-sections).
- **DTS®:** a Cu foil sintered on each die top. It protects the die so thick Cu wire can be bonded, spreads current, acts as a heat spreader, raises die current capability by more than 50% vs Al wire, and enables Tj above 200 °C.
- **Si3N4 AMB vs Al2O3:** "5 times better thermal conductivity", "factor of 3 reduced thermal expansion" (matching semiconductors), "50 times better reliability" in thermal shock tests, "3 times thicker copper layers".
- **Yield / process.** Pre-applied sinter paste on the substrate removes printing and drying (50% fewer die-assembly steps). Printed-paste volume/shape variation and substrate-surface variation are named causes of low die-attach strength and yield loss.
- Heraeus history: solder/die-attach pastes since the 1990s (Umicore business acquired 2009), DCB launch, then AMB production launch (2010s).

## Key Quotes
> "Transformation to high-temperature interconnects from state-of-the-art soldering and wire bonding solutions is imminent" — Conclusion slide

## Connections
- [[HeraeusElectronics]] — publisher; sinter pastes, DTS, AMB substrates
- [[DieAttach]] — solder vs sinter property table; sintering on bare Cu / NiAu / Ag AMB surfaces
- [[PowerCycling]] — the >60× sinter + Cu wire vs solder + Al wire claim
- [[ActiveMetalBrazing]] — Si3N4 AMB positioned as the substrate of the high-Tj stack
- [[DirectBondCopper]] — the "present" Al2O3 DCB stack
- [[dbc-to-amb-die-attach-impact]] — directly relevant to the DCB→AMB die-attach question

## Contradictions
- **Si3N4 vs Al2O3 conductivity ratio.** The "5×" claim implies ~120 W/m·K against Al2O3's 24. The wiki's figures (Rogers 90 W/m·K; Al2O3 24) give about 3.75× ([[active-metal-brazing-rogers-corporation]]). Probably a vendor rounding or a higher-grade Si3N4; flagged.
- **CTE ratio** ("factor of 3") is consistent with Rogers' 7.1 vs 2.6 ppm/K (2.7×).
- **High-lead solder thermal conductivity:** 25 W/m·K here vs 30 W/m·K in [[sintered-copper-paste-resonac-asia-pacific]]. Minor.
- "50 times better reliability" in thermal shock is a vendor claim with no stated swing or criterion; not comparable to [[ThermalCyclingReliability]] data.
