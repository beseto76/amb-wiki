---
title: "Effects of brazing parameters on interfacial reaction layer characteristics and mechanical performance of brazed Cu/Si3N4 using Ag-Cu-Ti filler alloy"
type: source
tags: [academic-paper, peer-reviewed, active-metal-brazing, si3n4, interfacial-microstructure, primary-research]
date: 2025-07-01
source_file: raw/effects-of-brazing-parameters-on-brazed-cu-si3n4-using-ag-cu-ti-filler-alloy.md
---

## Summary
Peer-reviewed lab study (Wang Yao et al., *Materials Science and Engineering: A* vol. 936, 2025, DOI 10.1016/j.msea.2025.148400) that brazes Cu to Si3N4 with home-made Ag-Cu-Ti fillers and varies Ti content, brazing temperature and holding time. It maps the resulting interfacial layer stack and shows that joint shear strength peaks at a moderate reaction-layer thickness, then falls. Best joint: AgCu-2Ti filler, 840 °C, 10 min hold, 37 MPa maximum shear strength. This is the wiki's first academic (non-vendor, non-market-research) source and the first with direct microstructural evidence for the Ti–ceramic and Cu–braze interfaces.

## Source Coverage
The full text is paywalled. Only the abstract, keywords, introduction, experimental snippets and the first conclusion item were captured (see the capture note in the raw file). Claims below come from those parts only. Results sections, figures, tables, the shear-test method, failure-location data and conclusions 2+ were **not read**.

## Key Claims
- Typical joint stack: Cu / Cu(Ag) solid solution / Ag-Cu eutectic with CuTi precipitates / Ti5Si3 / TiN / β-Si3N4.
- Formation sequence at the ceramic: a continuous TiN layer forms first; Ti5Si3 then nucleates on the TiN as discrete clusters that eventually join into a near-continuous layer.
- Raising brazing temperature and Ti content first thickens the reaction layer and improves shear strength, then the layer thickness saturates and strength declines — a process window, not "more is better".
- Ti-promoted interdiffusion between the Ag-Cu filler and the Cu substrate accelerates loss of plasticity in the filler.
- At 930 °C a brittle CuTi/Ag composite layer forms and further reduces strength.
- Long hold times degrade strength by over-thickening the reaction layer and creating an extended "penetration zone", both of which raise interfacial stress.
- Optimum reported: AgCu-2Ti filler, 840 °C, 10 min hold → 37 MPa maximum shear strength.
- Experimental details: filler made by ball-milling AgCu eutectic powder with TiH2 (→ AgCu-2Ti), melting at ~775 °C by DSC; Si3N4 hot-pressed with Al2O3/Y2O3 sintering additives; Cu 99.9 wt%; small coupons (10×10×0.4 mm Si3N4, 5×5×0.4 mm Cu).
- Claims the paper attributes to prior work (from its introduction): Si3N4's poor wettability makes metallization hard; Ti, Zr and V are the standard active metals; a commercial 63Ag-35.25Cu-1.75Ti filler gave better shear strength with a smoother Cu surface and lighter load; a higher Ag:Cu ratio raised strength and rod-like Ti5Si3 may relieve residual stress on the Si3N4 side.
- The authors note that active-braze reaction layers add thermal resistance (multilayer interfaces), so bond-strength optimisation trades against heat dissipation.

## Key Quotes
> "Optimal joint performance was achieved at 840 °C using AgCu-2Ti filler with a 10 min holding time, resulting in a maximum shear strength of 37 MPa through balanced interfacial reaction control and minimal formation of detrimental phases." — abstract

> "Ti5Si3 nucleated on TiN before developing into discrete clusters that eventually connected to create a near-continuous layer." — abstract

## Connections
- [[ActiveMetalBrazing]] — supplies the first empirical (peer-reviewed) evidence for the Ti-content window, the Cu-side Cu(Ag) layer and CuTi precipitates, and the Ti5Si3 + TiN reaction stack described there
- [[active-brazing-filler-metal-products-tanaka]] — commercial TKC-661 (66Ag/29.5Cu/1.5Ti, solidus 745 °C, liquidus 780 °C) is the same alloy class as this paper's lab AgCu-2Ti (melts ~775 °C); the Ti levels (1.5% vs 2%) are close
- [[active-metal-brazing-rogers-corporation]] — curamik AMB (Cu on Si3N4) is the commercial product family this process chemistry underlies
- [[advanced-packaging-designs-keystone-project-1-publications-nlr]] — its 850 °C vacuum AMB process is close to this paper's 840 °C optimum
- [[PowerElectronicsPackaging]] — IGBT substrate context the paper opens with

## Contradictions
- No hard contradiction with existing wiki content, but three points need care:
  - **Reaction-product identity.** [[ActiveMetalBrazing]] described the ceramic-side product as "TiN (or Ti-Si-N / Ti-oxide)" with Si released. This paper specifically identifies Ti5Si3 sitting on TiN in Si3N4 joints. Treat as a refinement; the concept page has been updated.
  - **"Too little Ti → discontinuous TiN."** [[ActiveMetalBrazing]] says low Ti gives a thin, discontinuous TiN layer. The preview instead says a *continuous* TiN layer forms first and the *Ti5Si3* is what starts discrete. Low-Ti behaviour is not covered in the captured text, so the wiki claim is neither confirmed nor refuted.
  - **Strength scale.** [[active-brazing-filler-metal-products-tanaka]] reports bends fracturing in the base ceramic (alumina-based test), implying the braze bond exceeds ceramic strength. This paper's best is 37 MPa shear on small Si3N4/Cu coupons, and the preview does not say where it fractured or how the shear test was run, so the two are not comparable. Check the full text before drawing a link.
