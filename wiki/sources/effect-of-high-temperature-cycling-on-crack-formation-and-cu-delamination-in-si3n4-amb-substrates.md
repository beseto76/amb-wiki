---
title: "Effect of high temperature cycling on both crack formation in ceramics and delamination of copper layers in silicon nitride active metal brazing substrates"
type: source
tags: [academic-paper, peer-reviewed, thermal-cycling, reliability, si3n4, aln, copper-thickness, primary-research]
date: 2017-04-15
source_file: raw/effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates.md
---

## Summary
Peer-reviewed study (Miyazaki et al., *Ceramics International* 43(6), 5080-5088, 2017, DOI 10.1016/j.ceramint.2017.01.020) that cycles Si3N4-AMB and AlN-AMB substrates between -40 and 250 °C and tracks damage with acoustic scanning microscopy (ASM) and residual bending strength. Its headline result is that copper thickness and ceramic type govern life: with 0.30 mm Cu, Si3N4 shows cracks under the copper corner after 100 cycles, while 0.15 mm Cu shows none after 1000; AlN-AMB loses half its strength within 10 cycles and delaminates in 7-50 cycles. This is the wiki's first quantitative evidence linking copper thickness to thermal-cycling damage.

## Source Coverage
The full text is paywalled. Only the abstract, keywords, introduction, experimental/results/conclusion snippets and reference preview were captured (see the capture note in the raw file). Claims below come from those parts only. Full results, figures, tables, the specific crack-initiation description in the conclusions, and the mechanism discussion were **not read**. Copper thicknesses tested were 0.15 and 0.30 mm; nothing was tested at 0.5 or 0.8 mm.

## Key Claims
- Test condition: temperature cycling from -40 to 250 °C (a 290 K swing, aimed at SiC power modules operating up to ~250 °C junction temperature).
- Si3N4-AMB with 0.30 mm Cu: ASM revealed cracks beneath the corner of the copper plate after 100 cycles. With 0.15 mm Cu: no cracks after 1000 cycles.
- Residual bending strength, Si3N4-AMB with 0.30 mm Cu: 78% of the as-received value after 10 cycles, sliding to ~65% after 1000 cycles. The 0.15 mm Cu substrates degraded more gently.
- AlN-AMB (0.15 or 0.30 mm Cu): residual bending strength fell by 50% within only 10 cycles.
- Visual delamination: none on either Si3N4-AMB substrate after 1000 cycles regardless of Cu thickness. AlN-Cu 0.15 mm detached after 50 cycles; AlN-Cu 0.30 mm after only 7 cycles, with a remnant of AlN stuck to the back of the peeled Cu plate (i.e. the fracture ran inside the ceramic).
- Crack-growth rate is much slower in Si3N4-AMB than in AlN-AMB, which the authors offer as the reason for their different strength-degradation behaviour.
- Method claim: visual/optical inspection sees only apparent delamination and can miss subtle cracks beneath the Cu layer; ASM is needed. The authors cite earlier optical studies (Lang: no delamination at -40 to 300 °C after 3000 cycles; Fukumoto: none after 600 cycles at -55 to 250 °C) and an ASM study (Goetz: no cracks in Si3N4-AMB after 6400 cycles at -55 to 150 °C).
- Cited framing: DBC substrates have serious reliability problems at SiC junction temperatures because Cu/ceramic CTE mismatch causes repeated thermal stress that eventually fractures the ceramic; Si3N4 (~90 W/mK, strong and tough) was adopted to overcome this.
- Test pieces for bending: Si3N4 40 x 10 x 0.34 mm; AlN 40 x 10 x 0.30 mm (4-point bending).

## Key Quotes
> "ASM observation of the Si3N4 substrates with 0.30 mm thick Cu layers revealed crack formation beneath the corner of the copper plate after 100 cycles, whereas no cracks were detected on the Si3N4 substrate with a 0.15 mm thick Cu layer, even after 1000 cycles." — abstract

> "The residual bending strength of AlN-AMB substrates with 0.15 mm or 0.30 mm thick Cu layers were reduced by 50% within only 10 thermal cycles." — abstract

## Connections
- [[ThermalCyclingReliability]] — this paper is the main quantitative evidence on that page
- [[ActiveMetalBrazing]] — supplies the copper-thickness and ceramic-type effects on AMB cycle life
- [[improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4]] — the same group's 2018 follow-up; explicitly builds on this paper's data
- [[heavy-copper-on-thin-ceramic-benefits-and-cycling-risk]] — this paper supplies the copper-thickness datum that synthesis flagged as missing
- [[dcb-and-amb-substrates-for-power-modules-market-research-report-2034]] — its cycle-life figures (3,000+ AMB vs 1,500-2,000 DCB/AlN) are not directly comparable to these results
- [[effects-of-brazing-parameters-on-brazed-cu-si3n4-using-ag-cu-ti-filler-alloy]] — braze-side interfacial stress, complementary to this paper's ceramic-side cracking

## Contradictions
- **Cycle-life figures are not portable.** [[dcb-and-amb-substrates-for-power-modules-market-research-report-2034]] says AMB withstands 3,000+ thermal-shock cycles (ΔT > 100 K) and DCB/AlN only 1,500-2,000. This paper finds Si3N4-AMB with 0.30 mm Cu cracking after 100 cycles at a 290 K swing, and AlN-AMB delaminating after 7-50 cycles. Different ΔT, different damage criterion (subsurface cracks via ASM vs visible delamination) and unspecified copper thickness in the market report mean these are not directly contradictory, but they show the market-report cycle counts should not be read as universal or as crack-free lifetimes. The AlN result is far worse than the "1,500-2,000 cycles for DCB/AlN" figure; that comparison is DCB, not AMB, at a smaller ΔT, so it is unreconciled.
- **Corroborates rather than contradicts** the TANAKA finding ([[active-brazing-filler-metal-products-tanaka]]) that failure occurs in the ceramic rather than at the braze interface: cracks here start in the ceramic under the copper corner, and peeled AlN-AMB copper carries a remnant of ceramic.
- **Scope limit vs the wiki's copper range.** [[amb-ceramic-substrate-market-2026-to-2034-intel-market-research]] lists commercial copper at 0.3 / 0.5 / 0.8 mm. The 0.30 mm case here is the thinnest commercial option and already cracked at 100 cycles at this ΔT; the 0.15 mm case is below the commercial range. Extrapolating to 0.5-0.8 mm is untested here. The 250 °C swing is also harsher than the -40 to 125 °C automotive profile cited in [[active-metal-brazed-amb-substrates-market-research-report-2034]].
