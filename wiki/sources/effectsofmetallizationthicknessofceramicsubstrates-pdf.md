---
title: "Effects of Metallization Thickness of Ceramic Substrates on the Reliability of Power Assemblies under High Temperature Cycling"
type: source
tags: [paper, thermal-cycling, copper-thickness, dbc, aln, si3n4, solder, baseplate, dimples]
date: 2006-07-01
source_file: raw/effectsofmetallizationthicknessofceramicsubstrates-pdf.md
---

## Summary
Peer-reviewed paper (Dupont, Khatir, Lefebvre, Bontemps; INRETS / SATIE / Microsemi; Microelectronics Reliability 46, 2006, 1766–1771; full text captured). AlN DBC substrates with 127, 200 and 300 µm copper, soldered to AlSiC baseplates, were cycled from −30 to 180 °C. Thicker copper fractured the ceramic sooner, and **thicker backside copper also shortened the life of the substrate-to-baseplate solder**. Dimples, Si3N4 AMB and Al metallization (DAB) all avoided ceramic fracture to 800 cycles. Avionics-oriented, but the mechanisms apply to automotive.

## Key Claims
- **Test vehicles:** 635 µm AlN DBC with Cu 127 / 200 / 300 µm, plus a DAB with 400 µm Al. 380 µm Al2O3 DBC with 300 µm Cu, with and without dimples. All soldered with high-temperature solder to 3 mm AlSiC baseplates, no dies. Cycle −30/180 °C, 35 min dwells, about 13 °C/min, 2 h 20 min per cycle.
- **Two failure modes:** ceramic fracture under the metallization (detected by capacitance change), and **delamination of the DBC-to-baseplate solder** (acoustic scan). The authors call the latter "the main mode of failure of the power modules".
- **Ceramic fracture vs Cu thickness:** thick copper fails sooner, regardless of metallization area. Sample B (200 µm) fractured by 90 cycles; sample A (127 µm) failed between 301 and 500. FEM puts the peak stress **in the ceramic at the metallization corner**. Copper's strain hardening ratchets ceramic stress up each cycle: the initial stress is 140 MPa at 100 µm Cu vs 200 MPa at 310 µm.
- **Fixes, each with no ceramic failure after 800 cycles:** thinner copper (as thin as current rating allows), **dimples** at the copper edge (a local thickness reduction), **Si3N4 AMB** (tensile strength 800 MPa vs 270 MPa for AlN), and **DAB**. Al's low yield (20 vs 70 MPa) and lack of hardening protect the ceramic, but its 24 ppm/K CTE cracked the Ni plating, a possible attach and corrosion problem.
- **Backside Cu vs solder life (stated as new):** thinner backside copper gives longer solder life. 200 µm showed solder cracks after 140 cycles; 127 µm had no cracks after 300. Cumulative plastic work density at the solder corner rises with Cu thickness. Backside dimples: no solder cracks after 780 cycles, vs cracks at 140 without. Valid for AlSiC baseplates only.

## Key Quotes
> "The thickness of metallizations of the back side also has a very significant effect over the lifespan of solder between ceramic material and base plate. This point is very important because the delamination of this solder is the main mode of failure of the power modules." — Conclusion

## Connections
- [[ThermalCyclingReliability]] — copper-thickness evidence on DBC, plus mitigations (dimples, Si3N4, DAB)
- [[DieAttach]] — first sourced evidence that substrate copper thickness changes **solder** life (system solder here, not die attach)
- [[DirectBondCopper]] — AlN and Al2O3 DBC results
- [[ActiveMetalBrazing]] — Si3N4 AMB sample with no fracture at 800 cycles
- [[heavy-copper-on-thin-ceramic-benefits-and-cycling-risk]] — corroborates the copper-thickness risk; adds dimples as a mitigation (previously an open item)
- [[dbc-to-amb-die-attach-impact]] — supports points 1b and 1d

## Contradictions
- **Internal:** Table 1 lists sample A = 127 µm and B = 200 µm, but the text comparing figures 10 and 11 swaps them once ("sample B (127 µm…)"). The figure captions (B = 200 µm, cracks at 140 cycles; A = 127 µm, none at 300) are taken as correct.
- **Strength metric:** Si3N4 is cited as 800 MPa *tensile* strength vs 270 MPa for AlN, while other wiki sources give *bending* strength (650 vs 450 MPa; [[silicon-nitride-substrates-for-improved-performance-in-power-electronics]]). These are different properties, not a contradiction, but neither should be quoted as "strength" without saying which.
- Agrees with Miyazaki 2017 (thicker Cu cracks the ceramic sooner, at the copper corner) on a different ceramic and swing.
