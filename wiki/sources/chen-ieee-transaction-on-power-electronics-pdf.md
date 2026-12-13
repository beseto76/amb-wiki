---
title: "Real-Time Acoustic Emission Monitoring of Wear-Out Failure in SiC Power Electronic Devices During Power Cycling Tests"
type: source
tags: [paper, ieee, power-cycling, acoustic-emission, silver-sintering, si3n4, amb, wire-bond]
date: 2020-09-18
source_file: raw/chen-ieee-transaction-on-power-electronics-pdf.md
---

## Summary
Peer-reviewed paper (Choe, Chen, Nagao, Suganuma; Osaka University SANKEN; IEEE Transactions on Power Electronics, 2020, DOI 10.1109/TPEL.2020.3024986; full text captured). Acoustic emission (AE) monitoring tracked wear-out in real time during power cycling of a discrete SiC Schottky diode. The diode was Ag-sinter-attached to a Si3N4 AMB substrate and interconnected with Al ribbons. The **Ag sinter joint showed no damage**; the Al ribbons failed by fatigue lift-off. AE gave an early warning that the forward-voltage precursor did not.

## Key Claims
- **Build:** 1200 V / 50 A SiC SBD on **Si3N4 AMB (0.32 mm Si3N4, 0.30 mm Cu each side)**. Si3N4 was chosen for "the highest thermal damage resistance" among Al2O3, AlN and Si3N4. Die backside and AMB top were metallized with 100 nm Ti + 2 µm Ag. Micron Ag paste printed 100 µm and sintered pressureless at 250 °C for 1 h. Two Al ribbons (1.5 × 0.2 mm).
- **Power cycling:** 45 A, 2 s on / 30 s off, initial **ΔTj = 150 °C**, air-cooled heatsink at about 25 °C. Failure criterion: VF +20%.
- **Life:** VF jumped after 4,060 cycles and reached +20% at 5,123 cycles.
- **Failure analysis:** Al ribbon fatigue crack and lift-off (ratchet and striation marks). Ag sinter joint: voids unchanged on X-ray, and no delamination at the sinter/substrate or sinter/die interfaces. The authors credit about 40 MPa die shear strength.
- In SiC devices, wear-out is mainly a packaging failure: bond-wire lift-off, substrate delamination, die-attach cracks.
- **AE method:** a 100 kHz high-pass filter plus a 30 dB threshold removes cable, fan and switching-EMI noise (all below 87 kHz). AE count rate shows three stages: initiation, propagation, then catastrophic lift-off. Cracking happens mostly during the cooling part of each cycle.
- Limitation: sensor coupling and cost. The authors propose building piezo elements into the module.

## Key Quotes
> "the initiation and propagation of fatigue cracks in Al ribbons bonding were observed although thermal damage was absent in Ag sinter joints." — Conclusion

## Connections
- [[PowerCycling]] — ΔTj 150 °C result; failure moves to the interconnect when die attach and substrate are robust
- [[DieAttach]] — pressureless micron-Ag sinter on Ti/Ag-metallized Si3N4 AMB survived
- [[ActiveMetalBrazing]] — Si3N4 AMB chosen for thermal-damage resistance
- [[OsakaUniversity]] — Suganuma group, SANKEN
- [[dbc-to-amb-die-attach-impact]] — supports "once the substrate stops being the weak link, wire bonds or die attach decide life"

## Contradictions
- Contrasts with [[sintered-copper-paste-resonac-asia-pacific]], which says sintered Ag accumulates fatigue. Here Ag sinter on AMB was undamaged at failure, though the Al ribbons failed first and capped the test. Different structure; not a direct contradiction.
- Filename says "chen" but the first author is C. Choe; C. Chen is the corresponding author.
