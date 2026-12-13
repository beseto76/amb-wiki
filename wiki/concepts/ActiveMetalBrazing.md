---
title: "Active Metal Brazing (AMB)"
type: concept
tags: [substrate, power-electronics, ceramics]
sources: [advanced-packaging-designs-keystone-project-1-publications-nlr, curamik-metallized-ceramic-substrates, active-brazing-filler-metal-products-tanaka, active-metal-brazing-rogers-corporation, dcb-and-amb-substrates-for-power-modules-market-research-report-2034, active-metal-brazed-amb-substrates-market-research-report-2034, effects-of-brazing-parameters-on-brazed-cu-si3n4-using-ag-cu-ti-filler-alloy, effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates, improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4, design-to-cost-ag-free-silicon-nitride-amb-substrate-for-automotive-power-module-applications-imapso, advanced-interconnection-technologies-in-power-electronics-for-improved-reliability-and-performance-, pressureless-silver-sintering-property-of-sic-device-and-zta-amb-substrate-for-power-module-journal-, chen-ieee-transaction-on-power-electronics-pdf, cu-ag-composite-pdf, 1-s2-0-s1359431125033885-main-pdf, silicon-nitride-substrates-for-improved-performance-in-power-electronics, effectsofmetallizationthicknessofceramicsubstrates-pdf, article-pdf]
last_updated: 2026-10-03
---

## Summary
AMB is a ceramic substrate bonding technology used in power semiconductor modules. It brazes copper to a ceramic base using a silver-copper-titanium active metal alloy (Ag-Cu-Ti paste), forming a buffer layer at the bond interface that improves thermal reliability compared to direct copper bonding.

## Details
- Brazing process runs at 850°C in vacuum using a Ag-Cu alloy between copper and ceramic (per [[advanced-packaging-designs-keystone-project-1-publications-nlr]]).
- Requires more processing steps and is more expensive than DBC.
- Typically used with silicon nitride (Si3N4) and aluminum nitride (AlN) ceramics; unlike DBC, AMB can bond copper to ceramics that don't natively oxidize-bond, via the active metal interlayer.
- The active metal braze layer at the bond interface acts as a buffer, improving thermal/mechanical reliability.
- Applications: electric vehicles, rail, renewable energy, military/aerospace, and industrial power modules — driven by demand for higher voltage, higher temperature, higher vibration tolerance.
- Being evaluated against a ceramic-free alternative, ODBC, in ongoing DOE-funded R&D — see [[OrganicDirectBondCopper]].
- The active braze alloy itself is typically Ag-Cu-Ti (e.g. TANAKA's TKC-661: 66% Ag / 29.5% Cu / 1.5% Ti, solidus 745°C, thermal conductivity 102 W/m·K); four-point bend testing shows bonds made this way fracture in the base ceramic rather than at the interface, i.e. the braze bond is stronger than the ceramic ([[active-brazing-filler-metal-products-tanaka]]).
- Material comparison: Si3N4 AMB substrates offer thermal conductivity ~70-90 W/m·K (Rogers cites 90 W/m·K for curamik) and CTE ~2.6-3.0 ppm/K (closely matching SiC's 3.7 ppm/K and silicon's ~4 ppm/K); AlN AMB offers higher thermal conductivity (~170-200 W/m·K) but lower fracture toughness (~3.5 MPa·m^0.5 vs. Si3N4's ~6-7 MPa·m^0.5; a lab-developed Si3N4 reaches 140 W/m·K with 10.5 MPa·m^0.5 per [[improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4]], not necessarily commercial) ([[active-metal-brazing-rogers-corporation]], [[dcb-and-amb-substrates-for-power-modules-market-research-report-2034]]).
- Reliability advantage over DBC: AMB substrates withstand 3,000+ thermal shock cycles (ΔT>100K) vs. ~1,500-2,000 for optimized DCB/AlN — the basis for AMB's growing preference in automotive SiC traction inverters despite a 2-3x price premium over DCB/Al2O3. Caveat: these cycle counts are not thickness- or method-specific and are not comparable to lab results such as 0.30 mm Cu cracking Si3N4 by 100 cycles at a 290 K swing; see [[ThermalCyclingReliability]].
- Material-type share varies sharply by source scope: Si3N4 AMB is >95% of the AMB-only segment per QYResearch-lineage reports, but AlN is the single largest material (58.2%) per Dataintelo's AMB report — a scope/methodology difference worth treating as unreconciled rather than contradictory, since "largest material type" and "fastest-growing"/dominant-by-count framings differ across sources.

## Why Titanium Is Needed: The Wetting Mechanism
- Plain Cu or a plain Ag-Cu eutectic does not wet Si3N4/AlN: these ceramics are covalent/ionic compounds with fully saturated bonds, and Cu/Ag are chemically inert toward nitrides at brazing temperatures (~850°C) — no reaction, no dissolution of nitrogen, nothing to bond to. Without a chemical reaction, contact angle stays high (often cited ~130-150°), i.e. non-wetting — the molten filler beads up rather than spreading.
- Adding a small amount of Ti (~1-5 wt%, e.g. TANAKA TKC-661's 1.5%) fixes this via reactive wetting, not surfactant action:
  - Ti is a strong nitride former — thermodynamically it reacts with the ceramic itself: Ti + Si3N4 → TiN + Si, or Ti + AlN → TiN + Al (or reduces oxide where present). In Cu/Si3N4 joints the released Si is found as Ti5Si3, which nucleates on an already-continuous TiN layer as discrete clusters that eventually join up ([[effects-of-brazing-parameters-on-brazed-cu-si3n4-using-ag-cu-ti-filler-alloy]]).
  - Ti is drawn to the braze/ceramic interface because the reaction there consumes it and keeps pulling more in from the liquid, concentrating it at the interface despite its low bulk %. (Earlier drafts attributed this to segregation at the liquid's free surface; the interfacial reaction is the more plausible driver.)
  - The resulting thin TiN (or Ti-Si-N / Ti-oxide) reaction layer is chemically bonded into the ceramic lattice while also being metallic enough to bond with the Ag-Cu liquid above it — a chemical bridge between an ionic/covalent solid and a metallic liquid that Cu/Ag alone cannot form.
  - Wetting improves progressively as the Ti-ceramic reaction proceeds, with contact angle dropping from non-wetting (>130°) to well under 30° once the TiN layer establishes — the classic signature of reactive wetting vs. inert-liquid-metal non-wetting.
- This reactive interlayer is also why AMB joints in four-point bend testing fracture in the base ceramic rather than at the interface — the Ti reaction layer becomes stronger than the ceramic's own fracture toughness, so the interface stops being the weak point (see the TANAKA bend-test finding above).

### Ti Content Is a Narrow Window, Not "More Is Better"
- **Too little Ti:** insufficient Ti reaches/reacts across the whole interface before being consumed, leaving a thin, discontinuous TiN reaction layer instead of a continuous film. Result: patchy wetting, voids, unbonded islands, high scatter in bond strength — and joints that fail *at the interface* (delamination) rather than in the ceramic, losing the fracture-in-ceramic reliability signature that makes AMB valuable over DBC.
- **Too much Ti:**
  - The reaction layer overgrows into a thick TiN/Ti-Si-N zone. TiN is itself a hard, ceramic-like phase with its own CTE, distinct from both the Ag-Cu matrix and the Si3N4/AlN base — past some thickness this reaction layer becomes its own crack-prone, CTE-mismatched weak point, undoing the benefit of pushing failure into the ceramic.
  - Ti left unreacted once the ceramic-side reaction saturates forms brittle Cu-Ti intermetallics (e.g. CuTi, Cu4Ti) in the bulk braze, stiffening/embrittling the joint and reducing its ability to absorb thermal-cycling stress.
  - Thermal/electrical conductivity drops further — Ti conducts far worse than Ag/Cu, so excess Ti trades away conductivity for no added bonding benefit once the interface is already saturated (why TKC-661 keeps Ti at only 1.5% while still reaching 102 W/m·K).
  - Faster/more extensive reaction releases more free Si (from Si3N4) or Al (from AlN) into the matrix, which can seed brittle silicide phases and interfacial porosity/voids from reaction byproducts.
  - Net effect: commercial active braze alloys cluster tightly around 1-5 wt% Ti because the goal is *just enough* Ti to fully wet and form a thin, continuous reactive interlayer — not to maximize active-metal content.

## Process Window: Ti Content, Temperature and Hold Time
*Source: [[effects-of-brazing-parameters-on-brazed-cu-si3n4-using-ag-cu-ti-filler-alloy]] — a lab study of Ag-Cu-Ti on Si3N4/Cu. Captured at abstract level only (full text paywalled), so there are no quantitative curves here.*

- **Rise then fall.** Raising Ti content or brazing temperature first thickens the reaction layer and improves shear strength; then the layer thickness saturates and strength declines. This is the empirical basis for the "narrow window" logic above.
- **Temperature.** At 930 °C a brittle CuTi/Ag composite layer formed and reduced strength; the best joint was made at 840 °C, close to the ~850 °C vacuum process cited from [[advanced-packaging-designs-keystone-project-1-publications-nlr]].
- **Time.** Long holds over-thicken the reaction layer and create an extended "penetration zone", both raising interfacial stress and lowering strength.
- **Filler plasticity.** Ti speeds Ag–Cu interdiffusion between filler and copper, which accelerates the loss of filler plasticity — the joint is less able to absorb thermal-cycling strain.
- **Best reported condition:** AgCu-2Ti filler, 840 °C, 10 min hold, 37 MPa maximum shear strength (small lab coupons; not a commercial peel-strength or thermal-cycling metric).
- **Strength vs. heat flow.** The authors note reaction layers add thermal resistance, so the strength optimum is not automatically the thermal optimum.
- **Scope limits.** The 2 wt% Ti optimum (home-made filler from AgCu eutectic + TiH2) sits inside the 1–5 wt% window and near TKC-661's 1.5%, but it is one system (Si3N4/Cu); AlN behaviour is not covered.

## Copper Side: Metal-to-Metal Bonding
*Note: the ingested sources cover only the Ti–ceramic side. Apart from the TKC-661 composition and the BAg-8 comparison, this section is standard brazing metallurgy, not directly cited from a raw source. It was cross-checked on 2026-09-19 against published Si3N4/Cu active-brazing literature at search-summary level (e.g. [Effects of brazing parameters on Cu/Si3N4 brazed with Ag-Cu-Ti](https://www.sciencedirect.com/science/article/abs/pii/S0921509325006240); [Dissolutive wetting of Ag on Cu](https://www.sciencedirect.com/science/article/abs/pii/S1359645405001710)); the Cu/Si3N4 brazing-parameters paper has since been ingested as [[effects-of-brazing-parameters-on-brazed-cu-si3n4-using-ag-cu-ti-filler-alloy]] (abstract-level only; full text paywalled), while the dissolutive-wetting paper is not ingested.*

- **Braze ↔ copper foil interface, in one line:** the braze is itself ~96% Ag-Cu, so molten Ag-Cu simply wets and metallurgically bonds to the solid copper foil on cooling, the same way any braze alloy joins a like metal. The bond needs no exotic compound; Cu-to-Cu joining through the Ag-Cu matrix is ordinary metallurgy. (Caveat: in a Ti-bearing braze, Cu-Ti precipitates often appear next to the copper anyway — see the Ti bullet below — but the bond does not depend on them.)
- **No nitride forms.** Cu₃N is thermodynamically unstable (endothermic formation, decomposes at a few hundred °C, far below the ~850°C braze temperature). Copper has no ceramic-side chemistry available, and it doesn't need any: the Cu bond is metal-to-metal, with no new compound.
- **The braze is essentially the Ag-Cu eutectic plus a little Ti.** TKC-661 (66Ag / 29.5Cu / 1.5Ti, solidus 745°C, liquidus 780°C) sits close to the ~72Ag/28Cu eutectic (780°C), which is what the wiki's comparison alloy BAg-8 is. BAg-8 braze-joins copper routinely, and TANAKA's comparison shows the difficulty is bonding the ceramic, not the copper ([[active-brazing-filler-metal-products-tanaka]]). The liquid braze is ~30% Cu, the foil is 100% Cu: the same metal on both sides of the interface.
- **Wetting is easy on copper.** At ~850°C the braze is ~70°C above its liquidus. Both liquid and solid are metallic, so there is no bond-type mismatch and interfacial energy is low; contact angle approaches zero. The only obstacle is surface oxide on the copper, which vacuum brazing and Ti (an oxygen getter) address.
- **Solidification makes the bond.** The Cu surface dissolves slightly into the liquid and Ag/Cu atoms interdiffuse, leaving a diffuse zone rather than a sharp interface (published micrographs of Ag-Cu-Ti/Cu joints typically show a Cu(Ag) solid-solution layer here). Because Ag has limited solubility in solid Cu, the bond forms mainly by dissolution and re-solidification, not by bulk solid-state diffusion of Ag into the foil. On cooling, the Cu-rich phase of the eutectic grows directly off the existing Cu grains (both FCC, no nucleation barrier), so the lattice continues across the joint. Ag-Cu is a simple eutectic with no intermetallic compounds, so no brittle interfacial phase forms.
- **Ti's flip side at the copper interface.** Ti not consumed at the ceramic can form Cu-Ti intermetallics (e.g. CuTi, Cu4Ti) near the copper side and in the bulk braze — the embrittlement risk described under "Too much Ti" above. In the literature these show up as CuTi/Cu-Ti precipitates in the braze near the copper, not as a continuous layer that the copper bond depends on.
- **Typical full joint stack (Ag-Cu-Ti on Si3N4, per [[effects-of-brazing-parameters-on-brazed-cu-si3n4-using-ag-cu-ti-filler-alloy]]):** Cu foil / Cu(Ag) solid solution / Ag-Cu eutectic with CuTi precipitates / Ti5Si3 (discrete clusters merging into a near-continuous layer) / TiN / Si3N4. The Si released by the Ti–Si3N4 reaction commonly ends up as Ti5Si3 alongside the TiN layer.

| | Copper side | Ceramic side |
|---|---|---|
| Wetting driven by | Metallic bonding on both sides; no reaction needed | Ti reaction product (TiN, or Al-Ti-O on alumina) becomes the new wettable surface |
| What forms | Diffuse dissolution/interdiffusion zone | New phase layer |
| Bond type | Metallurgical (continuous lattice) | Chemical (reaction layer bridging ionic/covalent and metallic) |
| Role of solidification | Ag-Cu grows off existing Cu grains; bond is made as it freezes | Ag-Cu freezes against an already-formed TiN layer |
| Main failure risk | Low, unless excess Ti forms Cu-Ti phases | Thin/patchy layer (too little Ti) or thick, CTE-mismatched layer (too much) |

The hard part of AMB is the ceramic side; the copper side is ordinary silver brazing. Contrast with [[DirectBondCopper]], where the copper itself is oxidized to form a bond to the ceramic with no braze layer at all.

## Copper Thickness and Thermal Cycling
- AMB substrates pair 0.3 / 0.5 / 0.8 mm copper with 0.25 / 0.32 mm Si3N4 (copper up to ~2.5–3x thicker than the ceramic) for ampacity and heat spreading; see [[heavy-copper-on-thin-ceramic-benefits-and-cycling-risk]] for the benefits-vs-risk analysis.
- **Missing datum:** no ingested source states copper's own CTE (~17 ppm/K is standard background; the wiki only lists the ceramics' 2.6 / 4.7 / 7.1 ppm/K and Si's ~4). The CTE mismatch driving edge shear and delamination under cycling therefore rests on unsourced background.
- **Cycle life vs. copper thickness (now partly sourced):** at -40 to 250 °C, 0.30 mm Cu cracked Si3N4 beneath the copper corner by 100 cycles while 0.15 mm showed none in 1000, and AlN-AMB delaminated in 7-50 cycles ([[effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates]]). Untested at 0.5 / 0.8 mm; the market-report 3,000+ cycle figure remains non-thickness-specific. TANAKA's 0.8 / 0.32 / 0.8 mm heat-cycle test structure still has no recorded results ([[active-brazing-filler-metal-products-tanaka]]). Full analysis: [[ThermalCyclingReliability]].
- **Ingested (abstract-level only):** the two Miyazaki papers, [[effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates]] (2017) and [[improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4]] (2018). Damage starts in the ceramic under the copper corner, and ceramic fracture toughness is the dominant lever. Full texts remain unread; see [[ThermalCyclingReliability]].

## Ag-Free and Non-Vacuum Variants
- Heraeus's condura®.ultra removes the Ag from the braze and brazes **without vacuum**, to cut cost. The bond still forms through a Ti–Si3N4 TiN reaction layer, but without the Ag-rich/Cu-rich phases of standard Ag-Cu-Ti braze. Vendor data: no SAM-visible delamination after 8,000 cycles at −55/+150 °C (0.5 mm Cu / 0.32 mm Si3N4), PD below 1 pC at 0.3–0.8 mm Cu, stable Rth after 1,000 h at 175 °C, 132 N/cm peel ([[design-to-cost-ag-free-silicon-nitride-amb-substrate-for-automotive-power-module-applications-imapso]]). This contradicts the general "AMB = vacuum brazing" description above for this product only.
- **ZTA (zirconia-toughened alumina) as an AMB ceramic:** 28 W/m·K, 700 MPa bending strength, 4.5–5 MPa·m^0.5 toughness. That puts it between Al2O3 and Si3N4 in toughness, with conductivity close to alumina ([[pressureless-silver-sintering-property-of-sic-device-and-zta-amb-substrate-for-power-module-journal-]]).

## Reliability and Rth vs DBC (Rogers, Dupont)
- Same layout, −55/+150 °C: Si3N4 AMB showed no failure at 5,000 cycles vs 35–110 for AlN, Al2O3 and ZTA DBC. **0.32 mm Si3N4 AMB matches the Rth of 0.63 mm AlN DBC** ([[silicon-nitride-substrates-for-improved-performance-in-power-electronics]]). This is the first sourced support for "a tough ceramic can be thinner".
- Si3N4 AMB also survived 800 cycles at −30/180 °C where AlN DBC with 200 µm Cu fractured by 90 ([[effectsofmetallizationthicknessofceramicsubstrates-pdf]]).

## The Top Copper as a Die-Attach Surface
The AMB top copper is also the surface the die is bonded to. Sources show sinter die attach on Ag, NiAu and bare-Cu AMB ([[advanced-interconnection-technologies-in-power-electronics-for-improved-reliability-and-performance-]]), OSP-protected Cu ([[pressureless-silver-sintering-property-of-sic-device-and-zta-amb-substrate-for-power-module-journal-]]), Ti/Ag-metallized Si3N4 AMB ([[chen-ieee-transaction-on-power-electronics-pdf]]) and unmetallized AMB Cu ([[cu-ag-composite-pdf]]). Si3N4 AMB is the substrate of Heraeus's "future" high-Tj stack (SiC + sinter + Cu wire) against the "present" DCB + solder + Al wire stack ([[advanced-interconnection-technologies-in-power-electronics-for-improved-reliability-and-performance-]]). A sintered die on Si3N4 AMB carries large residual stress and warpage set at the sintering temperature ([[1-s2-0-s1359431125033885-main-pdf]]). See [[DieAttach]] and [[PowerCycling]].

## Connections
- [[heavy-copper-on-thin-ceramic-benefits-and-cycling-risk]] — synthesis: what heavy copper buys and its thermal-cycling risk
- [[ThermalCyclingReliability]] — concept page: failure mode, copper-thickness and ceramic-toughness effects, cycle-count comparability
- [[effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates]] — Miyazaki 2017: 0.30 vs 0.15 mm Cu, Si3N4 vs AlN under -40 to 250 °C cycling
- [[improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4]] — Miyazaki 2018: tough, high-conductivity Si3N4 stays crack-free through 1000 cycles
- [[advanced-packaging-designs-keystone-project-1-publications-nlr]] — technical comparison of AMB vs. DBC vs. ODBC
- [[DirectBondCopper]] — related/competing ceramic substrate bonding technology
- [[OrganicDirectBondCopper]] — emerging ceramic-free alternative to AMB
- [[PowerElectronicsPackaging]] — broader domain AMB substrates serve
- [[curamik-metallized-ceramic-substrates]] — Rogers' curamik brand covers both brazed (AMB) and bonded (DBC) product lines
- [[RogersCorporation]] — supplier making both AMB and DBC curamik substrates
- [[active-brazing-filler-metal-products-tanaka]] — TANAKA's Ag-Cu-Ti braze alloy specs and bond-strength testing
- [[active-metal-brazing-rogers-corporation]] — Rogers' AMB technical page (Si3N4 CTE/thermal-conductivity data)
- [[dcb-and-amb-substrates-for-power-modules-market-research-report-2034]] — AMB vs. DCB reliability/cost comparison
- [[active-metal-brazed-amb-substrates-market-research-report-2034]] — AlN vs. Si3N4 material-share breakdown
- [[TanakaPreciousMetals]] — upstream braze-alloy supplier
- [[effects-of-brazing-parameters-on-brazed-cu-si3n4-using-ag-cu-ti-filler-alloy]] — peer-reviewed study: Cu/Si3N4 joint stack and Ti/temperature/hold-time process window
- [[design-to-cost-ag-free-silicon-nitride-amb-substrate-for-automotive-power-module-applications-imapso]] — Heraeus Ag-free, non-vacuum Si3N4 AMB (condura®.ultra)
- [[advanced-interconnection-technologies-in-power-electronics-for-improved-reliability-and-performance-]] — Heraeus: Si3N4 AMB vs Al2O3 claims; sintering on AMB surfaces
- [[pressureless-silver-sintering-property-of-sic-device-and-zta-amb-substrate-for-power-module-journal-]] — ZTA AMB with pressureless Ag sinter
- [[DieAttach]] — joints made onto AMB copper
- [[PowerCycling]] — power-cycling tests on AMB
- [[silicon-nitride-substrates-for-improved-performance-in-power-electronics]] — Rogers same-layout cycling and Rth comparison
- [[effectsofmetallizationthicknessofceramicsubstrates-pdf]] — Cu thickness, dimples and Si3N4 under high-temperature cycling
- [[aln-vs-si3n4-amb-for-high-power-sic]] — customer synthesis: AlN AMB vs Si3N4 AMB tradeoff and the deciding mission-profile question
