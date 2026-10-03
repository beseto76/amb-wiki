---
title: "Increasing Power Electronics Reliability With Solder Preform Technology"
type: source
tags: [vendor-article, indium, solder, preform, package-attach, sac-in, snsb, dbc]
date: 2024-12-03
source_file: raw/Increasing Power Electronics Reliability With Solder Preform Technology.md
---

## Summary
EEPower / Bodo's Power Systems article (Joseph Hertline, Indium Corporation, 2024). It proposes solder preforms in place of thermal interface materials (TIMs) for the **package-to-cooler** joint. A SAC-In alloy melting at 190–205 °C avoids the more than 240 °C peaks that SnSb needs, which can exceed the glass transition temperature (Tg) of SiC mold epoxies. Thermal shock on DBC + Ni-Cu baseplate assemblies matched SAC305 and SnSb. Vendor article; thermal shock only, no power cycling yet.

## Key Claims
- Organic, silicone and carbon TIMs suffer from low z-axis conductivity or poor long-term stability, and need mechanical fastening.
- **SnSb needs a peak soldering temperature above 240 °C**, which can exceed mold-epoxy Tg in SiC modules, causing delamination and thermomechanical stress.
- **SAC-In** (Sn-Ag-Cu with indium), Pb-free, melts at 190–205 °C. Claimed to wet many finishes, have good thermal-shock durability, and cost less than sintering.
- **Test:** representative package-attach on a **DBC substrate with a Ni-Cu baseplate**, vacuum / formic-acid batch reflow. Thermal shock −40/+125 °C, 1,000 cycles (the AQG 324 TST range). SAC-In was comparable to SAC305 and SnSb with no significant degradation or delamination on SAM. A **SnAgIn** comparison alloy showed significant cracking.
- Next steps named: other metallization sets, flux-assisted formic acid and conventional reflow, and **power cycling** (not yet done).

## Key Quotes
> "conventional soldering alloys like SnSb (tin-antimony) necessitate high peak soldering temperatures, often exceeding 240 °C. Such high temperatures can exceed the glass transition temperature (Tg) of mold epoxies in the SiC power module packaging" — Solder as a Thermal Interface Material

## Connections
- [[IndiumCorporation]] — author's company
- [[DieAttach]] — solder alloys (SnSb, SAC305, SAC-In) and the package-attach joint
- [[AQG324]] — the −40/+125 °C × 1,000 thermal-shock profile matches AQG 324 QE-01
- [[DirectBondCopper]] — DBC test substrate
- [[dbc-to-amb-die-attach-impact]] — first wiki source on SnSb (process temperature)

## Contradictions
- None. Scope note: this is the **package-to-cooler** joint, not die attach, and only on DBC; no AMB data.
