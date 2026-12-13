---
title: "Pressureless Silver Sintering Property of SiC Device and ZTA AMB Substrate for Power Module (KETI, 2019)"
type: source
tags: [paper, korean, die-attach, silver-sintering, zta, amb, thermal-cycling, high-temperature-storage]
date: 2019-04-19
source_file: raw/pressureless-silver-sintering-property-of-sic-device-and-zta-amb-substrate-for-power-module-journal-.md
---

## Summary
Peer-reviewed open-access paper (Kim, Oh, Hong; Korea Electronics Technology Institute; Journal of Welding and Joining 37(2), 2019; mostly in Korean; full text captured). SiC dummy dies were attached to **zirconia-toughened alumina (ZTA) AMB** substrates with a commercial Kyocera Ag paste, sintered without pressure. Voids, shear strength and microstructure were measured before and after thermal cycling and high-temperature storage. Thermal cycling cut joint strength by about 30%, with cracks running along the Cu/Ag-sinter interface. High-temperature storage raised strength by about 50% through Cu-Ag interdiffusion.

## Key Claims
- **Why not Sn solder:** Sn-based solders melt around 230 °C, which the authors call very weak for SiC modules. They say SiC junction temperatures can rise above 300 °C (their framing). Alternatives named: Au-based high-temperature solder and Ag sintering. Commercial Ag pastes process at about 250 °C and do not remelt above 300 °C.
- **Ceramic table** (thermal conductivity W/m·K / bending strength MPa / fracture toughness MPa·m^0.5): Al2O3 24 / 450 / 3.8–4.2; AlN 180 / 450 / 3–3.4; **ZTA 28 / 700 / 4.5–5**; Si3N4 90 / 650 / 6.5–7.
- **Build:** ZTA AMB, Cu surface with an **OSP** (organic solderability preservative) finish. SiC dummy die 4.04 × 6.44 mm, 180 µm thick (same size as a Cree live chip), Al top and Ni/Ag backside. Kyocera CT-2700R7S Ag paste.
- **Process:** stencil printed with 80, 120 or 150 µm masks. Pressureless sintering under vacuum then N2 flow, 250 °C peak, 165 min.
- **Voids:** a thicker mask gives fewer voids; 150 µm gave the lowest, about 2.15%. Voids formed during printing (uneven paste thickness) grew during sintering, and the 80 µm mask was judged unsuitable.
- **Thermal cycling (−50/150 °C, 10 min dwell, 500 cycles):** shear strength fell from 27.7 to 19.7 MPa (about 0.7×). Cracks started at the edge of the Ag joint and ran along the **Cu AMB / sintered-Ag interface**. Microcracks formed where Ag particle networking was poor. Void content did not change.
- **High-temperature storage (200 °C, 500 h):** strength rose to 41.4 MPa (about 1.5×) as the sinter densified and a thin Cu-Ag alloy layer formed at the AMB-Cu/Ag interface. The Cu surface oxidized, and the die-top Al film delaminated.

## Key Quotes
> "열사이클시험 후 Ag 소결 접합부에서 발생된 crack은 ZTA AMB와 소결된 Ag 계면을 따라 접합부 내부로 진전되며 균열을 유발" ("After thermal cycling, cracks in the Ag sintered joint propagated along the ZTA AMB / sintered Ag interface into the joint") — Conclusion 2

## Connections
- [[DieAttach]] — pressureless Ag sinter on bare (OSP) AMB copper; interface is the weak point under cycling
- [[ActiveMetalBrazing]] — ZTA as an AMB ceramic, between Al2O3 and Si3N4 in toughness
- [[Kyocera]] — supplier of the Ag sinter paste used
- [[ThermalCyclingReliability]] — joint-level (not substrate-level) cycling result
- [[dbc-to-amb-die-attach-impact]] — evidence that the joint on AMB copper depends on surface finish and interface quality

## Contradictions
- Ceramic properties agree with existing wiki figures (Al2O3 24, AlN ~180, Si3N4 90 W/m·K; Si3N4 toughness 6.5–7) ([[stress-localization-and-why-si3n4-over-al2o3]]). **New:** ZTA is the first wiki data on this ceramic.
- "SiC junction temperature above 300 °C" is far above the 175–200 °C in [[advanced-interconnection-technologies-in-power-electronics-for-improved-reliability-and-performance-]] and [[sintered-copper-paste-resonac-asia-pacific]]. Treat it as the material's potential, not normal module operation.
