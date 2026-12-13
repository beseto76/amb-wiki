---
title: "Micron-Sized Cu-Ag Composite Paste for Oxidation-Free Bare Cu Bonding in Air (Chen et al., 2023)"
type: source
tags: [paper, die-attach, copper-sintering, cu-ag, amb, power-cycling, bare-copper]
date: 2023-05-18
source_file: raw/cu-ag-composite-pdf.md
---

## Summary
Peer-reviewed open-access paper (C. Chen et al.; Osaka University SANKEN with KITECH, Toppan Forms, NWPU, Loughborough; Journal of Materials Research and Technology, 2023, DOI 10.1016/j.jmrt.2023.05.104; full text captured). A paste of micron Cu particles plus an Ag-amino complex sinters **in air** at 300 °C / 1 MPa onto **bare (unmetallized) Cu**. The Ag-amino complex decomposes into Ag nanoparticles that coat and bridge the Cu particles and keep them from oxidizing. A SiC diode attached to an AMB substrate this way survived 10,000 power cycles at Tj = 200 °C (ΔTj 175 °C) with less than 10% change in thermal resistance.

## Key Claims
- **Motivation:** Ag nanoparticle paste works (above 40 MPa at 300 °C / 1 MPa) but is costly and prone to electromigration and sulfurization. Cu is cheaper, and Cu sinter pastes bond well to DBC/AMB copper, but Cu oxidizes and needs a protective atmosphere. Micron particles normally need more than 40 MPa.
- **Joint:** Cu-Cu shear strength **45.3 MPa** at 300 °C, 1 MPa, in air. Thermal conductivity **114 W/m·K**; electrical resistivity 75.1 µΩ·cm (as captured).
- **High-temperature storage:** 250 °C in air for 500 h; shear stays above 30 MPa.
- **Power cycling:** 4.7 × 4.7 mm Rohm SiC SBD (NiP/Au finish) on a 22 × 20 mm AMB substrate with **no metallization on the AMB copper**. Paste printed 100 µm, sintered 300 °C / 60 min / 1 MPa in air, seven Al wires. 175 W, 2.5 s on / 12.5 s off, Tj,max 200 °C, cooling at 25 °C, **ΔTj = 175 °C**. After 10,000 cycles Rth changed by less than 10%, with no obvious delamination.
- **Cost case:** cheaper materials, plus no need to metallize the Cu substrate for sintering.

## Key Quotes
> "The cost savings can be achieved through not only the better uses of materials and paste formulation, but also the removal of a need for Cu metallization for the sintering process." — Conclusions

## Connections
- [[DieAttach]] — Cu-Ag composite sinter; sintering directly on bare AMB copper
- [[PowerCycling]] — 10,000 cycles at ΔTj 175 °C
- [[OsakaUniversity]] — Suganuma/Chen group, SANKEN
- [[sintered-copper-paste-resonac-asia-pacific]] — commercial sintered-Cu route
- [[ActiveMetalBrazing]] — substrate used (ceramic type not stated in captured text)

## Contradictions
- The paper says its properties "surpassed" traditional sintered Ag. Its 114 W/m·K is below the >150–300 W/m·K that vendors quote for sintered Ag/Cu ([[advanced-interconnection-technologies-in-power-electronics-for-improved-reliability-and-performance-]], [[sintered-copper-paste-resonac-asia-pacific]]). Flagged; the comparison depends on which Ag baseline is used.
- The AMB ceramic type and Cu thickness are not given in the captured text.
