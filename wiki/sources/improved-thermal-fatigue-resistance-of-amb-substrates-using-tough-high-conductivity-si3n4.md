---
title: "Improved resistance to thermal fatigue of active metal brazing substrates for silicon carbide power modules using tough silicon nitrides with high thermal conductivity"
type: source
tags: [academic-paper, peer-reviewed, thermal-cycling, reliability, si3n4, fracture-toughness, primary-research]
date: 2018-06-01
source_file: raw/improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4.md
---

## Summary
Peer-reviewed follow-up (Miyazaki et al., *Ceramics International* 44(8), 8870-8876, 2018, DOI 10.1016/j.ceramint.2018.02.072) to the same group's 2017 paper. It cycles AMB substrates between -40 and 250 °C using a newly developed Si3N4 that combines 140 W/m·K thermal conductivity with 10.5 MPa·m^0.5 fracture toughness, and compares it against lower-toughness Si3N4 and AlN. The tough, high-conductivity Si3N4 shows almost no cracking and negligible strength loss after 1000 cycles, whereas lower-toughness Si3N4 develops cracks under the copper corner. Conclusion: ceramic fracture toughness is the lever that determines thermal-fatigue life, and it need not be traded against thermal conductivity.

## Source Coverage
The full text is paywalled. Only the abstract, keywords, introduction, experimental/results/discussion/conclusion snippets and reference preview were captured (see the capture note in the raw file). Full results, the Cu thicknesses used for each ceramic, the property table, the FEM mechanism argument and the thermal-shock-damage-resistance analysis were **not read**.

## Key Claims
- Test condition: -40 to 250 °C temperature cycling, 1000 cycles, aimed at SiC power modules.
- The new Si3N4 (SN-1, developed in the authors' lab): thermal conductivity 140 W/m·K and fracture toughness 10.5 MPa·m^0.5. Commercial-type high-strength Si3N4 (SN-2, SN-3; bearing-ball grade) has lower thermal conductivity and lower toughness.
- Result: SN-1 AMB substrates showed almost no cracks (visual and ASM) after 1000 cycles and negligible bending-strength loss. Lower-toughness Si3N4-AMB substrates showed crack initiation beneath the corner of the copper plate, and their bending strength declined gradually with cycling.
- No visual Cu delamination on any Si3N4-AMB substrate after 1000 cycles; the AlN-AMB substrate (from the previous study) delaminated after 50 cycles.
- FEM of residual thermal stress (Si3N4-Cu 0.15 mm AMB): stress peaks just below the corner of the copper plate with a tilted stress direction; the AlN-Cu 0.15 mm case looks almost the same. Crack propagation during cycling was attributed to this maximum stress.
- The authors frame the fracture-toughness/strength effect through the "thermal-shock-damage-resistance parameter" (detail not captured).
- Context claimed: Si3N4 with 154 W/m·K and K_IC ~10.7 MPa·m^0.5 had been developed earlier by sintering-process optimization, with strength comparable to commercial Si3N4 substrates. Typical Si3N4 substrates are ~90 W/m·K.
- Rationale: higher thermal conductivity and higher reliability are both needed to exploit SiC at higher power density.

## Key Quotes
> "The endurance of the AMB substrates to thermal fatigue could be improved significantly by employing the new tough Si3N4 with high thermal conductivity." — abstract

> "In contrast, the Si3N4-AMB substrates with lower fracture toughness experienced crack initiation beneath the corner of the copper plate." — abstract

## Connections
- [[ThermalCyclingReliability]] — fracture toughness as the governing ceramic property is developed there
- [[ActiveMetalBrazing]] — adds a lab-scale ceramic (140 W/m·K, 10.5 MPa·m^0.5) beyond the ~70-90 W/m·K, ~6-7 MPa·m^0.5 typical Si3N4 figures on that page
- [[effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates]] — the same group's 2017 paper whose data this one reuses for comparison
- [[heavy-copper-on-thin-ceramic-benefits-and-cycling-risk]] — supports its point that thin, tough ceramic is what makes heavy copper viable, and refines the thermal-conductivity trade-off
- [[dcb-and-amb-substrates-for-power-modules-market-research-report-2034]] — source of the ~90 W/m·K and ~6-7 MPa·m^0.5 typical-Si3N4 figures this paper improves on
- [[active-metal-brazing-rogers-corporation]] — Rogers cites 90 W/m·K for its commercial Si3N4

## Contradictions
- **Property ranges differ from the wiki's Si3N4 figures.** [[ActiveMetalBrazing]] and [[dcb-and-amb-substrates-for-power-modules-market-research-report-2034]] cite Si3N4 at ~70-90 W/m·K and ~6-7 MPa·m^0.5. This paper's 140 W/m·K and 10.5 MPa·m^0.5 (154 / 10.7 in the earlier development it cites) are lab-developed ceramics, not necessarily commercial products, so this is a scope difference, not a conflict. It does undercut the wiki's framing of Si3N4 as inherently lower-conductivity than AlN (~170-200): the gap can narrow while toughness stays high.
- **Not directly comparable to market-report cycle counts** for the same reasons as the 2017 paper (290 K swing, ASM-based damage criterion); see [[effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates]].
- **Minor internal ambiguity in the captured text:** the abstract gives 140 W/m·K and 10.5 MPa·m^0.5 for the substrates tested, while the introduction cites 154 W/m·K and 10.7 MPa·m^0.5 for the group's earlier ceramic; treated here as two different materials, pending the full text.
