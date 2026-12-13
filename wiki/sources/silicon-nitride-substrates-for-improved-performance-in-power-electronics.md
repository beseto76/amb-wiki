---
title: "Silicon Nitride Substrates for Improved Performance in Power Electronics"
type: source
tags: [vendor-article, rogers, si3n4, amb, dbc, zta, aln, thermal-cycling, thermal-resistance]
date: 2018-05-09
source_file: raw/Silicon Nitride Substrates for Improved Performance in Power Electronics.md
---

## Summary
EEPower article by Manfred Goetz, Global Marketing Manager at Rogers Germany (2018). It compares Al2O3, AlN, ZTA (HPS 9%) and Si3N4 metallized substrates using a same-layout passive thermal-cycling test and a thermal-resistance comparison. Si3N4 AMB survived 5,000 cycles with no failure, against 35–110 cycles for the DBC variants, and it matched AlN DBC's thermal resistance at half the ceramic thickness. The article's conclusion is that **fracture toughness, not bending strength, predicts substrate reliability**. Vendor-authored, but it publishes the full test conditions.

## Key Claims
- **Drivers for Si3N4:** raising chip temperature from 150 to 200 °C cuts xEV switching losses by 10%. Wind turbines need 15-year life. SiC modules cut losses 40–70% but need new packaging. Solder-free and wire-bond-free modules are "making the current substrates the weak link".
- **Ceramic table** (W/m·K / bending MPa / K_IC MPa·m^0.5): Al2O3 96% 24 / 450 / 3.8–4.2; AlN 180 / 450 / 3–3.4; ZTA 9% 28 / 700 / 4.5–5; Si3N4 90 / 650 / 6.5–7.
- **Passive thermal cycling:** −55/+150 °C (ΔT 205 K), two-chamber, 15 min exposure, ramp under 10 s. Same layout throughout, 0.3 mm Cu both sides, **no dimples or step etching**. Ultrasonic inspection every 5 cycles for DBC and every 50 for AMB.

| Substrate | Ceramic (mm) | Cycles to failure |
|---|---|---|
| Al2O3 DBC | 0.38 | 55 |
| HPS 9% (ZTA) DBC | 0.32 | 110 |
| AlN DBC | 0.63 | 35 |
| **Si3N4 AMB** | 0.32 | **5,000, no failure** |

- **Failure mode:** conchoidal fracture inside the ceramic (DBC samples), caused by the Cu/ceramic CTE mismatch. ZTA has the highest bending strength (700 MPa) but still fails, so bending strength is not the key; toughness is.
- **Thermal resistance** (0.3 mm Cu both sides): 0.63 mm Al2O3 is highest. 0.32 mm ZTA and 0.32 mm Al2O3 are about equal. AlN DBC at 0.63 mm is lowest, and **Si3N4 AMB at 0.32 mm gives a similar Rth to AlN DBC at 0.63 mm**, half the thickness at half the conductivity.

## Key Quotes
> "These results highlight that the bending strength of ceramics used to build metalized substrates is not key to the lifetime of the substrate. The physical property of the ceramic that is most important to predict reliability appears to be fracture toughness." — Reliability of Metalized Substrates

## Connections
- [[RogersCorporation]] — author's employer
- [[ThermalCyclingReliability]] — the first same-layout DBC-vs-AMB cycling comparison in the wiki
- [[ActiveMetalBrazing]] — Si3N4 AMB result and the thin-ceramic Rth argument
- [[DirectBondCopper]] — Al2O3, ZTA and AlN DBC results
- [[stress-localization-and-why-si3n4-over-al2o3]] — directly supports its "toughness, not CTE or strength" conclusion
- [[heavy-copper-on-thin-ceramic-benefits-and-cycling-risk]] — first sourced backing for "a tough ceramic can be thinner and still match AlN's Rth"

## Contradictions
- **Internal:** the gain over HPS 9% DBC is stated as "45×" in one paragraph and "a factor of 50" in the conclusion; 5,000 / 110 = 45.
- **Versus market reports:** [[dcb-and-amb-substrates-for-power-modules-market-research-report-2034]] cites about 1,500–2,000 cycles for optimized DCB/AlN, against 35 cycles here. That is not reconcilable without swing, copper design (no dimples here) and criterion; the gap is very large.
- **Versus Miyazaki 2017:** 0.30 mm Cu on Si3N4 cracked by 100 cycles at −40/250 °C (290 K) ([[effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates]]), while it survived 5,000 cycles here at 205 K. The swing differs, so this is consistent with swing dependence rather than a contradiction.
- Agrees with the KETI ceramic table ([[pressureless-silver-sintering-property-of-sic-device-and-zta-amb-substrate-for-power-module-journal-]]); the values are identical, suggesting a shared origin.
- Heraeus's "50 times better reliability" claim ([[advanced-interconnection-technologies-in-power-electronics-for-improved-reliability-and-performance-]]) matches this Rogers figure. The likely common origin means the two are not independent corroboration.
