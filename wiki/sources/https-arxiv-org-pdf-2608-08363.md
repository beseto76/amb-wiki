---
title: "Physics-Informed Condition Monitoring of SiC Power Modules"
type: source
tags: [paper, arxiv, condition-monitoring, power-cycling, sic, silver-sintering, wire-bond, infineon, aqg-324]
date: 2026-08-01
source_file: raw/https-arxiv-org-pdf-2608-08363.md
---

## Summary
arXiv preprint (Scarpa, Kusmenko, Toso, Bruschetta, Carli, Achatz; University of Padova / Infineon / Newtwen; accepted at PHM 2026; full text captured). It builds a physics-informed neural health-state estimator on an **Infineon power-cycling dataset of 1.2 kV automotive SiC half-bridges with sintered silver die attach**. Sintering removes solder fatigue as a failure mode, so the modules wear out by **bond-pad metallization cracking and wire lift-off**. That changes the VDS degradation signature. The paper's contribution is the monitoring method; the reliability facts are context.

## Key Claims
- **Mechanism shift:** in solder-attached modules, VDS rises smoothly and quasi-exponentially from progressive solder delamination. With **sintered die attach this mechanism is suppressed**: VDS drifts with bond-pad metallization cracking and jumps abruptly at each wire lift-off. 19 of 24 DUTs had at least one lift-off transient (27 events).
- **Dataset:** 24 DUTs in 4 groups (heating 1.5 s or 30 s, four load-current levels). Coolant temperature is trimmed so **Tvj,max ≈ 175 °C**. AQG 324 EOL: VDS +5% or Rth +20%; VDS was the primary trigger, and Rth stayed bounded.
- A Norris-Landzberg / Coffin-Manson fit plus Miner's rule gives global damage D = 1.052 at observed EOL, but with a per-group coefficient of variation of 13–38%.
- Cumulative physics features (∫Tj, ∫ΔTj, Miner damage) plus a monotonicity penalty and a Student-t output head cut lifetime-estimate MAE by about 60–70% against a baseline using current and VDS only.
- AQG 324 has no consolidated approach for in-field health estimation of SiC.

## Key Quotes
> "Its sintered silver die-attach removes solder fatigue at the chip–substrate interface as a failure mode, leaving wirebond fatigue at the chip-side bond pads as the dominant package-level mechanism." — §2.1

## Connections
- [[PowerCycling]] — industrial SiC power-cycling dataset; failure moves to wire bonds with sinter
- [[DieAttach]] — sintered Ag removes die-attach fatigue in this module
- [[Infineon]] — data source
- [[AQG324]] — EOL criteria used
- [[https-arxiv-org-pdf-2608-08365]] — companion paper comparing solder vs sinter campaigns
- [[chen-ieee-transaction-on-power-electronics-pdf]] — same pattern in a lab discrete (sinter survives, Al ribbons fail)

## Contradictions
- None. It independently (industrially) supports the "failure moves to the wire bonds once die attach is sintered" pattern already on [[PowerCycling]]. Substrate type is not stated.
- Cycle counts are intentionally hidden (no axis labels), so no lifetime numbers can be taken from it.
