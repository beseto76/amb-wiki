---
title: "Power Cycling"
type: concept
tags: [reliability, power-cycling, die-attach, wire-bond, sic]
sources: [advanced-interconnection-technologies-in-power-electronics-for-improved-reliability-and-performance-, sintered-copper-paste-resonac-asia-pacific, chen-ieee-transaction-on-power-electronics-pdf, cu-ag-composite-pdf, https-ecpe-org-index-php-eid-dumpfile-f-30359-t-f-token-cbab0d6a7844bb815684bcae699892313b924ddb, 210322-aqg324-annex-guideline-lifetimecalculation-mt-tr-final-pdf, https-arxiv-org-pdf-2608-08363, https-arxiv-org-pdf-2608-08365, ufad043-pdf]
last_updated: 2026-10-03
---

## Summary
Power cycling switches load current through the device itself, so heat comes from inside the die and the temperature gradient runs from the die down through die attach and substrate. Passive thermal cycling or shock, by contrast, heats the whole part from outside (see [[ThermalCyclingReliability]]). Power cycling mainly stresses the **die attach and the top-side interconnect** (bond wires, ribbons, clips). Results are reported against junction temperature swing (ΔTj) and maximum junction temperature (Tj,max).

## Standard Definition (AQG 324)
- **PCsec** (ton under 5 s) targets chip-near interconnects: die attach and top-side contacts.
- **PCmin** (ton over 15 s) adds chip-remote interconnects (system solder, substrate-to-baseplate) and mimics cold start.
- EOL: forward voltage +5% or Rth +20%. Results go on the maker's lifetime curve Nf = f(ΔTvj, Tvj,max, ton) at a stated failure probability ([[https-ecpe-org-index-php-eid-dumpfile-f-30359-t-f-token-cbab0d6a7844bb815684bcae699892313b924ddb]]).
- Lifetime models: LESIT (Coffin-Manson in ΔTj plus Arrhenius in Tj,mean), Bayerer (adds ton, current, voltage, wire diameter), and Scheuermann for sintered chips. 10% lower Rth gives about 40% longer life ([[210322-aqg324-annex-guideline-lifetimecalculation-mt-tr-final-pdf]]). See [[AQG324]].

## Evidence in the Wiki

| Structure | Conditions | Result | Source |
|---|---|---|---|
| SnAg solder + 400 µm Al wire vs Ag sinter + 400 µm Cu wire | not captured | Sinter + Cu wire: more than 60× the cycles | [[advanced-interconnection-technologies-in-power-electronics-for-improved-reliability-and-performance-]] (vendor) |
| High-lead solder vs sintered Ag vs sintered Cu | Tj,max 175 °C | Cu about 40× high-lead, about 5× Ag (Weibull characteristic life) | [[sintered-copper-paste-resonac-asia-pacific]] (vendor) |
| SiC SBD, pressureless Ag sinter on Si3N4 AMB, Al ribbons | ΔTj 150 °C, 2 s / 30 s | VF +20% at 5,123 cycles; **Al ribbon lift-off**, Ag sinter undamaged | [[chen-ieee-transaction-on-power-electronics-pdf]] |
| Infineon 1.2 kV SiC half-bridges, sintered Ag die attach (24 DUTs) | Tvj,max ≈ 175 °C, theat 1.5 / 30 s, AQG 324 EOL | Wire-bond / bond-pad metallization fatigue; no solder fatigue; cycle counts withheld | [[https-arxiv-org-pdf-2608-08363]] |
| Infineon SiC half-bridges, solder vs sintered campaigns | PCsec 1.5 s / PCmin 60 s (solder); 1.5 / 30 s (sinter) | Solder → solder fatigue (smooth VDS rise); sinter → wire lift-off (VDS steps) | [[https-arxiv-org-pdf-2608-08365]] |
| Si MOSFET SOT-227, SAC305 die attach on Al2O3 (FEM + test fit) | ΔTj ≈ 100 °C, Tj ≈ 166 °C | Strain peaks at die-corner chip/solder interface; life ranked by power > coolant T > chip thickness > solder thickness | [[ufad043-pdf]] |
| SiC SBD, Cu-Ag composite sinter on bare-Cu AMB, Al wires | Tj,max 200 °C, ΔTj 175 °C, 2.5 s / 12.5 s | 10,000 cycles; Rth change below 10%, no obvious delamination | [[cu-ag-composite-pdf]] |

## Patterns
- **The weakest link moves.** With a robust die attach (sinter) on a robust substrate (Si3N4 AMB), failure shifts to the top-side interconnect: Al ribbons in [[chen-ieee-transaction-on-power-electronics-pdf]]. With DTS and Cu wire, it moves further, into the chip's Al metallization ([[advanced-interconnection-technologies-in-power-electronics-for-improved-reliability-and-performance-]]).
- **Industrial confirmation.** Infineon's automotive SiC datasets show the same shift: sintering removes solder fatigue and leaves wire-bond fatigue ([[https-arxiv-org-pdf-2608-08363]], [[https-arxiv-org-pdf-2608-08365]]).
- **Precursor monitoring lags.** Forward voltage rose only at final lift-off, while acoustic emission tracked crack initiation and growth. Cracking happened mostly during the cooling phase ([[chen-ieee-transaction-on-power-electronics-pdf]]).
- **Not comparable across sources.** The vendor multipliers come without stated ΔTj, on-time or failure criterion, and the lab tests use discrete diodes, not full modules.

## Open Items
- AQG 324 procedure is now covered, but no AQG-criterion cycle counts are published in the wiki (the Infineon datasets hide them).
- No power-cycling result that compares DCB and AMB substrates with the same die attach.

## Connections
- [[DieAttach]] — the joint power cycling most directly stresses
- [[ThermalCyclingReliability]] — passive cycling of the substrate itself
- [[ActiveMetalBrazing]] — substrate in both lab tests
- [[dbc-to-amb-die-attach-impact]] — customer-question synthesis
- [[AQG324]] — standard PCsec / PCmin definitions
- [[Infineon]] — industrial SiC power-cycling datasets
