---
title: "Sintered Copper Paste (Resonac Asia Pacific)"
type: source
tags: [vendor-page, resonac, die-attach, copper-sintering, power-cycling, sic]
date: 2026-10-03
source_file: raw/sintered-copper-paste-resonac-asia-pacific.md
---

## Summary
Resonac's product page for sintered copper die-bonding paste (developing products). It pitches sintered Cu as the next step after sintered Ag for SiC power modules. Its argument is that Cu's higher yield stress and lower CTE keep thermal strain elastic, where soft silver accumulates fatigue. A second large-area grade targets the package-to-cooler joint.

## Key Claims
- SiC die bonding has moved from high-lead solder to sintered Ag. Resonac says sintered Ag raises a reliability concern for smaller, higher-output modules because soft silver accumulates fatigue strain.
- Sintered Cu: higher elasticity and yield stress and lower CTE than Ag, so thermal strain stays within elastic deformation.
- **Power cycling at Tj,max = 175 °C:** sintered Cu has a characteristic (Weibull) life about **40× high-lead solder** and about **5× sintered Ag**. Representative, not guaranteed values.
- **Thermal conductivity:** sintered Cu 300 W/m·K ("equivalent to sintered silver"); high-lead solder 30 W/m·K, which makes the die bond a heat-dissipation bottleneck.
- Two grades: die bonding (5–13 mm squares) and large area (30–50 mm squares) for package-to-cooler bonding. The large-area grade needs a lower thermo-compression pressure than sintered Ag.
- For large-area bonding, high-lead solder is a thermal bottleneck, and sintered Ag accumulates more stress over a large area than at die scale.

## Key Quotes
> "A power cycle test at Tj,max= 175℃ reveals that sintered copper has a characteristic life approximately 40 times higher than high-lead solder, and approximately five times higher than sintered silver." — Product Features

## Connections
- [[Resonac]] — publisher
- [[DieAttach]] — sintered Cu as a die-attach option; high-lead solder and sintered Ag comparison
- [[PowerCycling]] — Tj,max 175 °C Weibull comparison
- [[cu-ag-composite-pdf]] — another Cu-based sinter route (Cu + Ag-amino complex, in air)
- [[1-s2-0-s1359431125033885-main-pdf]] — residual stress of sintered Cu NP die attach on AMB

## Contradictions
- **Sintered Ag reliability.** Resonac frames sintered Ag as fatigue-prone under power cycling. [[chen-ieee-transaction-on-power-electronics-pdf]] found no damage in an Ag sinter joint on Si3N4 AMB after a ΔTj = 150 °C test (the Al ribbons failed first). Heraeus reports more than 60× life for sinter + Cu wire over solder + Al wire ([[advanced-interconnection-technologies-in-power-electronics-for-improved-reliability-and-performance-]]). These are not strictly contradictory, because the structures, failure criteria and swings differ, but the vendor framing is not backed by independent data in the wiki.
- **Sintered Ag thermal conductivity.** Resonac says "equivalent" to its 300 W/m·K Cu. Heraeus gives >150 (generic Ag sinter) or >200 (mAgic) W/m·K. Values depend on porosity.
- **High-lead solder conductivity:** 30 W/m·K here vs 25 in the Heraeus table.
