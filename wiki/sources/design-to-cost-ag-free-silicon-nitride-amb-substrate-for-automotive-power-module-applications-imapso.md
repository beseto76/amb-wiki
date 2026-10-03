---
title: "Design to Cost Ag-Free Silicon Nitride AMB Substrate for Automotive Power Module Applications"
type: source
tags: [vendor-paper, heraeus, amb, si3n4, ag-free, cost, thermal-shock, partial-discharge]
date: 2026-10-03
source_file: raw/design-to-cost-ag-free-silicon-nitride-amb-substrate-for-automotive-power-module-applications-imapso.md
---

## Summary
Heraeus conference paper (IMAPSource; authors H. Mustain et al., Heraeus US / Heraeus Deutschland; no year in the captured text) introducing condura®.ultra, a silver-free AMB process for Si3N4. It targets the cost gap between Si3N4 AMB and Al2O3 DCB: automotive OEMs want a "good enough" substrate for standard EVs rather than the most reliable, most expensive one. The paper reports thermal shock, partial discharge, thermal resistance after high-temperature storage, and peel strength, all in-house vendor data.

## Key Claims
- **Cost lever.** Cost reduction comes from an Ag-free braze paste plus an efficient, **non-vacuum** brazing process (conventional AMB brazes in vacuum; see [[ActiveMetalBrazing]]).
- **Bonding mechanism.** Ti reacts with Si3N4 to form a TiN layer, as in standard AMB; with no Ag there are no Ag-rich/Cu-rich phases in the braze.
- **Thermal shock.** Test layout 30 × 29 mm², 0.5 mm Cu on 0.32 mm Si3N4, liquid-to-liquid −55/+150 °C, 3 min dwell. Scanning acoustic microscopy (SAM) after 3,000, 5,000 and 8,000 cycles shows no broadening of the etched isolation grooves, i.e. no Cu/braze/ceramic delamination (20 samples).
- **Partial discharge.** No PD detected (<1 pC; typical requirement <4 pC) for standard AMB 0.3 mm Cu and condura.ultra at 0.3 / 0.5 / 0.8 mm Cu, all on 0.32 mm Si3N4 (IEC 61287 voltage profile; measured at Fraunhofer IISB).
- **Thermal resistance.** No change in Rth (transient dual-interface method) after 1,000 h at 175 °C storage; braze judged stable.
- **Peel strength.** 132 N/cm average over 25 strips (0.5 mm OFE Cu on 0.32 mm Si3N4).
- Rth of the substrate is driven by Cu thickness, ceramic type and ceramic thickness.

## Key Quotes
> "OEM manufacturers want to have a 'good enough' performing substrate instead of a more expensive, highly reliable and better performing substrate to assemble the power module cost-effectively for standard electric vehicle applications." — Introduction

## Connections
- [[HeraeusElectronics]] — publisher; condura®.ultra product line
- [[ActiveMetalBrazing]] — an Ag-free variant of the Ag-Cu-Ti braze system, brazed without vacuum
- [[active-brazing-filler-metal-products-tanaka]] — the conventional Ag-Cu-Ti filler this process removes the Ag from
- [[ThermalCyclingReliability]] — adds an 8,000-cycle, −55/+150 °C data point
- [[DirectBondCopper]] — the cheaper Al2O3 DCB this product is positioned against

## Contradictions
- No direct contradiction. **Comparability caveat:** the damage criterion is SAM-visible groove broadening (delamination), the kind of check [[effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates]] says can miss subsurface ceramic cracks. The swing (205 K) is also much milder than Miyazaki's 290 K. The 8,000-cycle result and Miyazaki's 100-cycle cracking at 0.30 mm Cu therefore do not conflict.
- No numbers are given for the standard-AMB thermal-shock comparison or for the Rth values themselves (figures not captured).
