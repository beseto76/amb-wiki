---
title: "Study of Thermal Stress Fluctuations at the Die-Attach Solder Interface Using the Finite Element Method"
type: source
tags: [paper, fem, die-attach, solder, cte, dbc, aln, sic]
date: 2021-12-25
source_file: raw/study-of-thermal-stress-fluctuations-at-the-die-attach-solder-interface-using-the-finite-element-met.md
---

## Summary
Peer-reviewed open-access FEM paper (University of Science and Technology Beijing; Electronics 11(1), 62, 2022, published 25 Dec 2021; full text captured from the MDPI web page). It models a SiC chip on SAC405 solder on an AlN DBC under 25–150 °C cycling, at three modeling scopes. The result: **the substrate under the solder, though not bonded to the chip, changes the chip/solder interface stress**. Interface stress rises with the substrate's effective CTE, and the ceramic restrains the top copper, lowering the peak. The paper gives the rule-of-mixtures formula for a DBC's effective CTE.

## Key Claims
- **Models:** I = chip + solder; II = chip + solder + Cu layer; III = chip + solder + whole DBC (AlN with Cu both sides). SAC405 is treated as temperature-dependent elastic-plastic. Thermal cycle 25–150 °C.
- **Effective substrate CTE:**
  α_DBC = α_ceramic + (α_Cu − α_ceramic) · E_Cu·d_Cu / (E_Cu·d_Cu + E_ceramic·d_ceramic).
  For their AlN DBC it is **about 6.5 ppm/K**. Thicker or stiffer copper pulls the effective CTE toward copper's.
- **Ceramic restraint:** the DBC (copper bonded to AlN) limits solder deformation more than free copper, so the peak chip/solder stress in model III is lower than in model II.
- **Stress vs substrate CTE** (model II, substrate CTE swept 8.5 → 26.5 ppm/K): the main stress peak rises from 37.5 to 43.6 MPa (+16%). A secondary "stress recovery peak" during heat-up rises from 4.6 to 18.5 MPa (+302%). The recovery peak comes from the solder/substrate CTE mismatch.
- The highest stresses inside the DBC are at the corners of the Cu/AlN interface, matching [[ThermalCyclingReliability]].
- Material data: SAC405 CTE 26 ppm/K; AlN CTE 4.5 ppm/K, 170 W/m·K.

## Key Quotes
> "The magnitude of the stress recovery peak will increase with the degree of CTE mismatch between the solder layer and the DBC substrate." — Conclusions

## Connections
- [[DieAttach]] — first sourced mechanism linking substrate stack (ceramic + Cu thickness) to die-attach solder stress
- [[DirectBondCopper]] — AlN DBC model
- [[dbc-to-amb-die-attach-impact]] — sources point 1b (copper thickness sets the effective CTE the solder sees)
- [[heavy-copper-on-thin-ceramic-benefits-and-cycling-risk]] — the formula shows why heavy Cu on thin ceramic behaves closer to plain copper

## Contradictions
- **Units garbled in the capture:** the recovery peaks are given as "1.7 ppm/K" and "11.7 ppm/K" in §3.3, but the stress elsewhere is in MPa (11.7 MPa in §3.2). Read as MPa.
- FEM only, simplified (elastic-plastic solder, no creep); no experiment. Direction of effect only, not life.
