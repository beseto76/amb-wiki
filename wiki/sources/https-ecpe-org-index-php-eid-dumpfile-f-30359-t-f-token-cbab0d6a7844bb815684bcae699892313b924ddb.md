---
title: "ECPE Guideline AQG 324: Qualification of Power Modules for Use in Power Electronics Converter Units in Motor Vehicles (Release 03.1/2021)"
type: source
tags: [standard, aqg-324, qualification, power-cycling, thermal-shock, automotive, ecpe]
date: 2021-05-31
source_file: raw/https-ecpe-org-index-php-eid-dumpfile-f-30359-t-f-token-cbab0d6a7844bb815684bcae699892313b924ddb.md
---

## Summary
The ECPE automotive power-module qualification guideline, Release 03.1/2021 (71 pages plus annexes; CC BY-ND; full text captured, though the delta-qualification matrix lost its column alignment). It is derived from the German OEM supply specification LV 324. It defines module characterization, environmental tests and lifetime tests, the end-of-life criteria, and which tests a design change triggers. Annex III.A covers SiC modules. Annex II.D is the same lifetime-calculation guideline as [[210322-aqg324-annex-guideline-lifetimecalculation-mt-tr-final-pdf]].

## Key Claims
- **Scope:** the main text targets Si modules. SiC specifics are in Annex III.A (a SiC module is any module with at least one SiC device). Future releases are to address GaN and "novel assembly and interconnection technologies where other failure mechanisms become important".
- **Terms:** *chip-near* interconnect = die attach plus top-side contact (wire, ribbon, Cu clip, sinter…). *Chip-remote* = system solder / substrate attach and thermal interfaces. The module cross-section labels "ceramic insulator (DCB, AMB)".
- **QE-01 Thermal shock (TST):** −40/+125 °C (or datasheet Tstg), more than 15 min dwells, **at least 1,000 cycles without failure**. Failure = Rth up 20%. SAM of the joining layers recommended. Not run to end of life.
- **QL-01 PCsec:** on-time under 5 s, IL above 0.85 × nominal. Stresses the **chip-near** interconnect (die attach, top side).
- **QL-02 PCmin:** on-time over 15 s. Also stresses the **chip-remote** interconnect (system solder) and mimics cold start.
- **Power-cycling EOL criteria:** forward voltage (VCE,sat / VDS / VF) +5%, or Rth +20% (optionally ΔTvj +20%). Results are plotted on the manufacturer's lifetime curve Nf = f(ΔTvj, Tvj,max, ton) at a stated failure probability (e.g. 5%). DUTs with different failure mechanisms must be removed and replaced.
- **QL-03 HTS:** 1,000 h at Tstg,max (at least 125 °C typical).
- **Interconnect inspection:** voids, delamination and cracks in solder, diffusion-solder or sinter layers must be recorded; SAM recommended.
- **Technology / delta qualification (§5.2, Annex I.B):** design and process changes must be reported, and the delta-qualification matrix sets the tests. Rows include **"material or geometry change of substrate"**, **"different or new material for the die attach (solder, sinter material, etc.)"**, **"different or new contact technology for die attach (soldering, sintering, diffusion soldering, etc.)"** and system-solder changes. Each triggers a set of characterization, environmental and lifetime tests; the exact column ticks were not reliably captured.
- The substrate definition (§4.1.10) names Al2O3, AlN and organic materials; Si3N4 is not named.

## Key Quotes
> "By limiting the key parameter ton (on-time of the load current) to a value range of ton < 5 s, the tests exert targeted stress on the chip-near interconnections (die-attach and top-side contacting)." — §9.2.1

## Connections
- [[AQG324]] — concept page summarizing the guideline
- [[ECPE]] — publisher
- [[PowerCycling]] — PCsec/PCmin definitions and EOL criteria
- [[ThermalCyclingReliability]] — the TST profile is the "−40 to 125 °C, 1,000+ cycles" automotive spec cited elsewhere
- [[DieAttach]] — die-attach material or technology change triggers delta qualification
- [[dbc-to-amb-die-attach-impact]] — a DCB→AMB switch is a "substrate material change" under the matrix

## Contradictions
- Confirms [[active-metal-brazed-amb-substrates-market-research-report-2034]]'s "1,000+ cycles from −40 to +125 °C" automotive spec; that figure is AQG 324 QE-01.
- Lifetime-test EOL here is forward voltage +5% / Rth +20%. Lab papers in the wiki used other criteria: VF +20% in [[chen-ieee-transaction-on-power-electronics-pdf]], and Rth change under 10% in [[cu-ag-composite-pdf]]. Their cycle counts are not AQG-comparable.
