---
title: "Where Thermal-Cycling Stress Concentrates, and Why Si3N4 Is Chosen Over Al2O3 and AlN"
type: synthesis
tags: [amb, reliability, stress-concentration, si3n4, fracture-toughness, query]
sources: [effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates, improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4, effects-of-brazing-parameters-on-brazed-cu-si3n4-using-ag-cu-ti-filler-alloy, active-brazing-filler-metal-products-tanaka, active-metal-brazing-rogers-corporation, dcb-and-amb-substrates-for-power-modules-market-research-report-2034, advanced-packaging-designs-keystone-project-1-publications-nlr, amb-ceramic-substrate-market-2026-to-2034-intel-market-research, active-metal-brazed-amb-substrates-market-research-report-2034, silicon-nitride-substrates-for-improved-performance-in-power-electronics, effectsofmetallizationthicknessofceramicsubstrates-pdf]
last_updated: 2026-10-03
---
170
## Question
1. Where, physically, does thermal-cycling stress concentrate on an AMB substrate?
2. Why is Si3N4 chosen for heavy-copper, high-reliability AMB applications over Al2O3 (and AlN), given fracture toughness?

*Sourcing note: cited points come from that wiki page. "Background" marks standard materials/mechanics knowledge that no ingested source states. This page was refined after a review that corrected the original Part 2 framing (see "Review notes").*

## Answer

### 1. Stress locus
- **At the perimeter of the copper plate, worst at its corners, in the ceramic directly beneath.** Cracks initiate under the copper corner (acoustic microscopy, 0.30 mm Cu, after 100 cycles at -40 to 250 °C) ([[effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates]]). FEM of a Si3N4-Cu 0.15 mm substrate puts peak residual stress just below the copper corner with a tilted direction, and crack propagation is attributed to that maximum ([[improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4]]).
- **Not uniform across the bond.** (Background) Away from the edge the ceramic constrains the copper on both sides and the mismatch strain is spread out; at a free edge the constraint is lost and shear/peel stress piles up in a small zone, worst at corners where two free edges meet. Thicker copper enlarges the zone and raises the peak.
- **The ceramic cracks because the copper can yield and it can't.** (Background) Copper relieves stress plastically; the brittle ceramic does not.
- **Failure is in the ceramic, not the braze, for well-processed joints.** TANAKA's four-point bend tests fractured in the base material ([[active-brazing-filler-metal-products-tanaka]]), and peeled AlN-AMB copper carried a ceramic remnant. This should not be stated as universal: with off-window brazing (930 °C, long holds, over-thick reaction layers) the Cu/Si3N4 study reports brittle interfacial phases and higher interfacial stress, though its preview does not say where those joints fractured ([[effects-of-brazing-parameters-on-brazed-cu-si3n4-using-ag-cu-ti-filler-alloy]]).

### 2. Ceramic choice
Toughness is the deciding property, not a smaller expansion mismatch with copper.

|                                      | Al2O3                              | AlN                                                                        | Si3N4                                                                                             |
| ------------------------------------ | ---------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Thermal conductivity (W/m·K)         | 24 ([[PowerElectronicsPackaging]]) | ~170-200                                                                   | ~70-90 (Rogers: 90); lab material 140                                                             |
| Fracture toughness (MPa·m^0.5)       | ~3.5                               | ~3.5                                                                       | ~6-7; lab material 10.5                                                                           |
| CTE (ppm/K)                          | 7.1                                | 4.7                                                                        | 2.6 (Rogers) / ~3.0 (market report)                                                               |
| Usual bonding                        | DBC                                | DBC or AMB                                                                 | AMB                                                                                               |
| Thermal-cycling evidence in the wiki | none direct                        | Cu delamination in 7-50 cycles, -50% strength in 10 cycles (-40 to 250 °C) | no visible delamination in 1000 cycles; cracks under Cu corner with 0.30 mm Cu or lower toughness |

- **Toughness vs conductivity.** AlN conducts about twice as well as Si3N4, so on thermal performance alone AlN would win. Si3N4 has nearly double the toughness, and crack initiation at copper-edge stress concentrations is the dominant thermal-cycling failure mode, so for heavy thermal cycling with thick copper reliability wins the trade ([[ThermalCyclingReliability]]). Crack growth is much slower in Si3N4 than in AlN.
- **CTE.** Copper is ~17 ppm/K (background), so Al2O3 (7.1) has the smaller mismatch to copper than Si3N4 (2.6). Si3N4's CTE matches the die (SiC 3.7, Si ~4) ([[active-metal-brazing-rogers-corporation]]), and its toughness lets it survive the copper-side mismatch.
- **Versus Al2O3 specifically.** Si3N4 wins on both conductivity (~90 vs 24 W/m·K) and toughness, at the cost of needing AMB (Ti active braze; 2-3x price premium) instead of cheap oxide-bonded DBC ([[DirectBondCopper]], [[dcb-and-amb-substrates-for-power-modules-market-research-report-2034]]). DBC/Al2O3 remains the cost-driven majority (62.4% share).
- **The trade-off is not fixed.** A lab Si3N4 reaches 140 W/m·K with 10.5 MPa·m^0.5, narrowing the AlN conductivity gap ([[improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4]]); not necessarily commercial.

### Review notes (corrections folded in)
- The original answer compared Si3N4 with Al2O3, and said the Si3N4 choice was about toughness and strength; a supporting point that a tough ceramic can be a thinner tile was an inference, not a sourced claim. The wiki has no AlN thickness data, and the Miyazaki test pieces were similar (Si3N4 0.34 mm, AlN 0.30 mm), so "Si3N4 can be thinner" is a plausible industry rationale, not evidence-backed here. Against AlN the thermal comparison favours AlN at equal thickness.
- "Fracture consistently occurs in the ceramic" is supported for the tests captured, not as a universal law.
- The "~3.5 MPa·m^0.5" ambiguity: the Dataintelo report gives ~3.5 for both AlN (vs ~7 for Si3N4) and Al2O3 (vs ~6-7) in different passages, so no page was misattributed; the report is loose. Both ceramics are plausibly near that value.

## Update 2026-10-03
- **Toughness thesis directly tested:** Rogers' same-layout test (−55/+150 °C, 0.3 mm Cu) gives Si3N4 AMB no failure at 5,000 cycles, against 110 for ZTA DBC, which has the *highest* bending strength (700 MPa), and 55 for Al2O3 and 35 for AlN DBC. The author concludes fracture toughness, not bending strength, predicts life ([[silicon-nitride-substrates-for-improved-performance-in-power-electronics]]).
- **"Si3N4 can be thinner" is now evidenced:** 0.32 mm Si3N4 AMB matches 0.63 mm AlN DBC on Rth ([[silicon-nitride-substrates-for-improved-performance-in-power-electronics]]).
- **Stress locus confirmed on DBC:** FEM puts peak stress in the ceramic at the metallization corner ([[effectsofmetallizationthicknessofceramicsubstrates-pdf]]).
- This partly closes the first caveat below: Al2O3 DBC now has a cycling datum (55 cycles).

## Caveats and gaps
- No ingested source tests Al2O3 under thermal cycling; its rating here rests on its lower toughness and conductivity.
- The market report's "3,000+ cycles" is stated as "without delamination failure", i.e. a visible-delamination criterion, which the 2017 paper says can miss subsurface cracks ([[ThermalCyclingReliability]]).
- "Si3N4 dominates AMB" is source-dependent: Intel/QYResearch-lineage reports put Si3N4 above 95% of AMB-only ([[amb-ceramic-substrate-market-2026-to-2034-intel-market-research]]) while Dataintelo puts AlN as the largest material at 58.2% ([[active-metal-brazed-amb-substrates-market-research-report-2034]]); unresolved.
- Copper edge-shaping and other mitigations are not covered by any ingested source.

## Connections
- [[ActiveMetalBrazing]] — process and material properties
- [[ThermalCyclingReliability]] — failure mode and evidence table
- [[DirectBondCopper]] — Al2O3/DBC alternative
- [[heavy-copper-on-thin-ceramic-benefits-and-cycling-risk]] — companion synthesis on what heavy copper buys
- [[silicon-nitride-substrates-for-improved-performance-in-power-electronics]] — same-layout ceramic comparison
- [[aln-vs-si3n4-amb-for-high-power-sic]] — customer synthesis: AlN AMB vs Si3N4 AMB tradeoff and the deciding mission-profile question
