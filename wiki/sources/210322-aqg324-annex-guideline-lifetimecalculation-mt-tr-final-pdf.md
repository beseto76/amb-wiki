---
title: "Guideline for Lifetime Calculation of Power Modules (Annex AQG 324)"
type: source
tags: [standard, aqg-324, lifetime-model, mission-profile, rainflow, power-cycling, infineon]
date: 2021-03-22
source_file: raw/210322-aqg324-annex-guideline-lifetimecalculation-mt-tr-final-pdf.md
---

## Summary
AQG 324 annex (M. Thoben, FH Dortmund; T. Reiter, Infineon; dated 22 March 2021 per the filename; full text captured). It explains how to turn a vehicle mission profile into power-module lifetime consumption: losses → thermal model → junction-temperature profile → Rainflow counting → lifetime model fitted to PCsec/PCmin tests → Miner-rule summation. The same text appears as Annex II.D of [[https-ecpe-org-index-php-eid-dumpfile-f-30359-t-f-token-cbab0d6a7844bb815684bcae699892313b924ddb]].

## Key Claims
- Power-cycling tests per AQG 324 **verify a lifetime model supplied by the module maker**. The OEM or Tier-1 runs the mission-profile simulation against it.
- **Losses:** a 1st-order linearized conduction and switching model is enough for lifetime work, because high-ΔT events dominate. Switching losses depend on the gate driver and inverter design; Eon can differ by up to 100% with the same module and gate resistors.
- **Module stacks:**
  - Assembly 1: Al2O3 DCB, indirect cooling, up to about 10 kW (e.g. EasyPACK).
  - Assembly 2: Cu baseplate, up to about 60 kW (mild HEV).
  - Assembly 3: pin-fin baseplate, direct cooling, up to about 140 kW (e.g. HybridPACK 2, BMW i3/i8).
  - A baseplate-less module on a fluid cooler runs 40–50 K hotter than a direct-cooled one, which cuts lifetime by **more than 10×** at the same power-cycling capability.
- **Use typical Rth (before stress), not datasheet max.** Datasheet maxima already include degradation, and AQG 324 tests already include Rth drift.
- **Rainflow counting** (ASTM E1049-85, built into MATLAB from 2017b) extracts ΔT, ton and Tvj; an ECPE round-robin agreed across makers. Passive loads (cold start, coolant warm-up, climate) must also be included. Swings with ton under 100 ms can usually be ignored.
- **Wear-out mechanisms:** PCsec (ton under 5 s): wire-bond lift-off, chip-metallization degradation, die-attach solder degradation. PCmin (ton over 15 s): solder joints including **substrate/baseplate** solder. Both are needed to verify a package technology.
- **Lifetime models:** LESIT (Coffin-Manson in ΔTj plus Arrhenius in Tj,mean), the extended Bayerer model (ton, current, voltage, wire diameter), and Scheuermann's model for **sintered chips**. Curves are given at a survival probability, e.g. 95%.
- **Sensitivity:** a 10% change in a parameter matters a lot. **Cutting Rth by 10% raises lifetime by about 40%**; conduction losses and current have similar effects. Adding about 20% safety margin roughly halves power density and doubles lifetime. Use a typical, not worst-case, profile.

## Key Quotes
> "For example, a reduction of Rth by 10% is increasing the lifetime by approx. 40%." — Life Time Calculation and Influence of Application Parameter

## Connections
- [[AQG324]] — lifetime-calculation method under the guideline
- [[PowerCycling]] — PCsec vs PCmin mechanisms; lifetime models including sintered chips
- [[Infineon]] — co-author's company; EasyPACK / HybridPACK examples
- [[ECPE]] — guideline owner
- [[dbc-to-amb-die-attach-impact]] — quantifies why a lower-Rth substrate (Si3N4 AMB) extends die-attach life if the customer doesn't spend the margin

## Contradictions
- None. Note: duplicated inside the ECPE AQG 324 release as Annex II.D, so this is not an independent second source.
