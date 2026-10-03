---
title: "Solder Die Attach Lifetime Characterization of SOT-227 Power MOSFET Module in a 3-Phase Inverter under Power Cycling"
type: source
tags: [paper, power-cycling, solder, die-attach, fem, coffin-manson, sac305, al2o3]
date: 2023-12-20
source_file: raw/ufad043-pdf.md
---

## Summary
Peer-reviewed open-access paper (H.-C. Cheng, C.-W. Hsu; Feng Chia University, Taiwan; Journal of Mechanics, 2023, DOI 10.1093/jom/ufad043; full text captured, but its numbered figures and tables are partly garbled). It predicts **SAC305 solder die-attach life under power cycling** for Si MOSFETs in water-cooled SOT-227 modules, using thermal CFD coupled to a viscoplastic (Anand) FEM model and a strain-based Coffin-Manson law fitted to tests. A parametric and Taguchi study ranks the design levers.

## Key Claims
- **Module:** three parallel Si MOSFET chips, SAC305 die attach, Al2O3 insulator, Cu baseplate, Al bond wires; water-cooled three-phase bridge.
- **Thermal:** chips peak at about 166 °C in the ON state, above the 150 °C Si MOSFET rating. ΔTj is about 100 °C during the power-cycling test.
- **Strain location:** maximum viscoplastic strain is at the **chip/solder interface at the die corner**. The strain increment converges by the 4th cycle.
- **Life model:** strain-based Coffin-Manson fitted to two power-cycling conditions.
- **Ranking of levers on solder life:** dissipated power > coolant inlet temperature > chip thickness > **solder thickness** > on/off time > coolant flow. Lower power, cooler coolant, thinner chips, shorter cycles, higher flow and **thicker solder** all extend life.
- **Solder thickness:** thicker solder barely raises Tj but adds compliance, so strain falls and life rises. The best level tested was 0.19 mm (of 0.15–0.19).
- The Taguchi optimum (275 W, 45 °C inlet, 0.23 mm chip, 0.19 mm solder, 1 min on/off, 6 L/min) cuts the strain increment by more than 50%.

## Key Quotes
> "an increasing solder die attach thickness results in a higher bending compliance, thereby leading to a smaller strain, and so a larger lifetime." — §6.3

## Connections
- [[PowerCycling]] — solder die-attach wear-out under power cycling
- [[DieAttach]] — SAC305 strain at the die corner; bond-line thickness as a design lever
- [[dbc-to-amb-die-attach-impact]] — bond-line thickness is a question to ask; the corner-strain location informs FA

## Contradictions
- None. Scope: a Si MOSFET discrete-style module on Al2O3 at Tj ≈ 166 °C; no SiC, AMB or sinter.
