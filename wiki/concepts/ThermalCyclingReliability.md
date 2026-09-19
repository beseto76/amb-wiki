---
title: "Thermal Cycling Reliability of Metallized Ceramic Substrates"
type: concept
tags: [reliability, thermal-cycling, substrate, si3n4, aln, failure-analysis]
sources: [effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates, improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4, dcb-and-amb-substrates-for-power-modules-market-research-report-2034, active-metal-brazed-amb-substrates-market-research-report-2034, advanced-packaging-designs-keystone-project-1-publications-nlr, active-brazing-filler-metal-products-tanaka, effects-of-brazing-parameters-on-brazed-cu-si3n4-using-ag-cu-ti-filler-alloy]
last_updated: 2026-09-19
---

## Summary
How copper-on-ceramic power substrates (AMB and DBC) fail under repeated temperature swings, and which variables set their life. Evidence in the wiki comes from two peer-reviewed lab studies (abstract-level only) plus market-report cycle-count claims that are not comparable to them.

## Failure Mode
- The copper layer and the ceramic expand by different amounts, so each temperature swing loads the joint. Both Miyazaki papers say this CTE mismatch produces repeated large thermal stresses that eventually crack the ceramic or spall the copper ([[effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates]], [[improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4]]).
- Damage starts in the **ceramic directly beneath the corner of the copper plate**. FEM of a Si3N4-Cu 0.15 mm AMB substrate puts peak residual stress just below the corner, with a tilted stress direction, and crack propagation is attributed to that maximum ([[improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4]]).
- Cracks grow with cycling and erode the ceramic's residual bending strength. In AlN-AMB, the peeled copper plate carries a remnant of ceramic, i.e. the fracture runs inside the ceramic, not along the braze interface. This is consistent with [[active-brazing-filler-metal-products-tanaka]], where bond-strength tests fractured in the base ceramic.

## Evidence Table (-40 to 250 °C, 290 K swing)
| Substrate | Cu thickness | Result |
|---|---|---|
| Si3N4-AMB | 0.30 mm | Subsurface cracks under Cu corner after 100 cycles; bending strength 78% after 10 cycles, ~65% after 1000; no visible delamination at 1000 |
| Si3N4-AMB | 0.15 mm | No cracks after 1000 cycles; gentler strength loss |
| AlN-AMB | 0.15 mm | Visible Cu detachment after 50 cycles; strength -50% within 10 cycles |
| AlN-AMB | 0.30 mm | Visible delamination after 7 cycles; strength -50% within 10 cycles |
| Tough, high-conductivity Si3N4 (140 W/m·K, K_IC 10.5) | not stated in captured text | Almost no cracks after 1000 cycles; negligible strength loss |
| Lower-toughness Si3N4 | not stated in captured text | Crack initiation under Cu corner; gradual strength loss |

Sources: 2017 paper for the first four rows; 2018 paper for the last two. Both are abstract-level captures.

## What Governs Life (per these sources)
1. **Ceramic fracture toughness.** The dominant lever in the 2018 study: 10.5 MPa·m^0.5 Si3N4 stays crack-free while lower-toughness Si3N4 cracks. Crack growth is much slower in Si3N4 than in AlN, which explains AlN's rapid strength loss.
2. **Copper thickness.** In the 2017 study, 0.30 mm Cu cracked Si3N4 at 100 cycles where 0.15 mm did not crack in 1000. Untested at the 0.5 and 0.8 mm options that the wiki lists as commercial.
3. **Temperature swing.** These tests use a 290 K swing for SiC (250 °C junction). The wiki's automotive spec is -40 to 125 °C ([[active-metal-brazed-amb-substrates-market-research-report-2034]]), so results do not transfer directly.
4. **Braze quality.** A separate, braze-side contribution: over-thick reaction layers and brittle phases raise interfacial stress ([[effects-of-brazing-parameters-on-brazed-cu-si3n4-using-ag-cu-ti-filler-alloy]]).
5. **Thermal conductivity need not be sacrificed.** The 2018 study gets 140 W/m·K with the high toughness, so Si3N4's usual conductivity gap versus AlN is not fixed. The lab ceramic is not necessarily commercially available.

## Inspection Method Changes the Answer
The 2017 authors argue that visual/optical inspection sees only apparent delamination and can miss subsurface cracks, which acoustic scanning microscopy (ASM) reveals. Earlier optical studies they cite reported no delamination after 600 cycles (-55 to 250 °C) and 3,000 cycles (-40 to 300 °C); an ASM study reported no cracks after 6,400 cycles at a milder -55 to 150 °C. Cycle counts from different inspection methods and swings are therefore not comparable.

## Cycle-Count Claims Elsewhere in the Wiki
- AMB withstands 3,000+ thermal-shock cycles (ΔT > 100 K) "without delamination failure" vs ~1,500-2,000 for DCB/AlN ([[dcb-and-amb-substrates-for-power-modules-market-research-report-2034]]) — a visible-delamination criterion, which the 2017 paper says can miss subsurface cracks.
- Automotive specs call for 1,000+ cycles from -40 to +125 °C ([[active-metal-brazed-amb-substrates-market-research-report-2034]]).
- ODBC "maintained electrical and thermal performance after 5,000 thermal shock cycles" ([[advanced-packaging-designs-keystone-project-1-publications-nlr]]).

These do not state copper thickness, swing-specific inspection method or a crack-vs-delamination criterion, so they cannot be reconciled with the table above.

## Open Items
- Full texts of the two Miyazaki papers (Cu thickness for each ceramic in the 2018 study, crack-initiation conclusions, the thermal-shock-damage-resistance analysis).
- Data at 0.5 and 0.8 mm copper and at automotive-range swings.
- Results of TANAKA's 0.8 / 0.32 / 0.8 mm heat-cycle test structure.
- Mitigation practices (copper edge geometry, symmetry) are not covered by any ingested source.

## Connections
- [[ActiveMetalBrazing]] — the process and material system whose life this page describes
- [[DirectBondCopper]] — the DBC alternative; the Miyazaki papers frame DBC as problematic at SiC junction temperatures
- [[PowerElectronicsPackaging]] — module context
- [[heavy-copper-on-thin-ceramic-benefits-and-cycling-risk]] — the benefits-vs-risk synthesis this evidence informs
