---
title: "Failure-Mechanism Transferability of Cumulative-Damage Features for Health State Estimation of SiC Power Modules"
type: source
tags: [paper, arxiv, condition-monitoring, power-cycling, sic, solder, silver-sintering, infineon, aqg-324]
date: 2026-08-01
source_file: raw/https-arxiv-org-pdf-2608-08365.md
---

## Summary
arXiv preprint (same Padova / Infineon / Newtwen team; accepted at IECON 2026; full text captured). It benchmarks health-state estimators on **two Infineon SiC power-cycling campaigns**: solder die attach, which fails by solder fatigue, and sintered die attach, which fails by wire-bond lift-off. All reference methods degrade on the sintered campaign. A neural ODE with cumulative-damage features holds up on both. The paper's contribution is a monitoring method; the reliability facts are context.

## Key Claims
- **Two failure mechanisms from die-attach choice alone:** solder-based modules degrade by solder-layer fatigue (smooth, quasi-exponential VDS rise). Sintered modules degrade by wire-bond lift-off (drift plus step jumps).
- **Solder campaign:** six stress conditions, **PCmin (theat = 60 s) and PCsec (theat = 1.5 s)**.
- **Sintered campaign:** theat 1.5 or 30 s, load 670–775 A, Tj peak about 175 °C.
- EOL for both: AQG 324, VDS +5%.
- Every reference method (parametric fit, DeepCNN, DeepLSTM, SnapshotMLP, PatchTST) loses accuracy on the sintered campaign; the parametric fit drops to about 17% MAE. The neural ODE with cumulative features keeps its solder-campaign accuracy.
- The dominant SiC wear-out mechanisms are named as bond-wire lift-off and die-attach delamination.

## Key Quotes
> "We benchmark five reference methods … on two SiC power-cycling campaigns driven by structurally different failure mechanisms, solder-layer fatigue and wire-bond lift-off" — Abstract

## Connections
- [[PowerCycling]] — solder vs sinter campaigns on the same class of module and bench
- [[DieAttach]] — the die-attach choice sets the failure mechanism
- [[Infineon]] — data source
- [[AQG324]] — PCsec/PCmin protocol and EOL criterion
- [[https-arxiv-org-pdf-2608-08363]] — companion paper on the sintered campaign

## Contradictions
- None. No lifetime numbers or substrate details are given.
