# Wiki Log

Append-only chronological record of all operations.

Format: `## [YYYY-MM-DD] <operation> | <title>`

Parse recent entries: `grep "^## \[" wiki/log.md | tail -10`

---

## [2026-08-13] query | Top 3 AMB Suppliers & Competitive Position vs. Heraeus
Answered "who are the top 3 leading AMB suppliers and what are their competitive advantages especially against Heraeus?" using [[source]], both AMB market-research reports, and the vendor factories roundup. Saved to wiki/syntheses/top-3-amb-suppliers-vs-heraeus.md. Noted a data gap: no source directly benchmarks Heraeus's specs against Rogers's curamik figures.

## [2026-08-13] ingest | Advanced Packaging Designs (Keystone Project 1)
Added source page, 2 entity pages (NREL, DuPont), 4 concept pages (AMB, DBC, ODBC, Power Electronics Packaging). Updated index.md and overview.md.

## [2026-09-05] query | Why Ti fixes Cu/Ag-Cu non-wetting on nitride ceramics
Answered "why does plain Cu/Ag-Cu fail to wet AlN/Si3N4, and why does adding Ti fix it?" from materials-science domain knowledge (not from an ingested source — no raw doc in this wiki covers the wetting-mechanism/contact-angle chemistry). Filed directly into [[ActiveMetalBrazing]] as a new "Why Titanium Is Needed: The Wetting Mechanism" section rather than a separate synthesis page, since it deepens an existing concept-page claim ("via the active metal interlayer") rather than answering a standalone query.

## [2026-09-06] query | Effects of too much/too little Ti in the active braze alloy
Answered "what happens when Ti composition is too much or too little?" from materials-science domain knowledge (same caveat as above — not sourced from an ingested doc). Filed into [[ActiveMetalBrazing]] as a new "Ti Content Is a Narrow Window, Not 'More Is Better'" subsection under the wetting-mechanism section: too little → discontinuous reaction layer, interfacial delamination; too much → brittle overgrown TiN layer, Cu-Ti intermetallics in the bulk braze, lower thermal/electrical conductivity, silicide/porosity byproducts.

## [2026-08-13] ingest | AMB Ceramic Substrate Market 2026 to 2034 (Intel Market Research)
Added source page, 5 entity pages (Rogers Corporation, Ferrotec, Denka, NGK Electronics Devices, BYD). Updated index.md and overview.md. Flagged internal market-size inconsistency ($1,801M-by-2034 vs $1.2B-by-2028) and outlook contrast vs. Keystone Project 1 source.

## [2026-08-13] ingest | AMB Ceramic Substrate Market Report: Dynamics, Growth Drivers & Future Outlook (2025–2033)
Added source page, 3 entity pages (Kyocera, CeramTec, CoorsTek), updated Rogers Corporation entity. Updated index.md and overview.md. Flagged major market-size contradiction vs. Intel Market Research source (~4.5x gap in 2025 base-year sizing).

## [2026-08-13] ingest | DCB and AMB Substrate Market Size & Share, Report to 2035
Added source page, 3 entity pages (Mitsubishi Materials, Heraeus Electronics, DOWA METALTECH). Updated index.md and overview.md. Flagged that combined DCB+AMB total ($2.1B) is smaller than a prior source's AMB-only total ($2.43B) — a three-way market-sizing inconsistency across sources ingested so far. Also flagged a plausible (unconfirmed) material-type reconciliation: alumina dominates combined market vs. Si3N4 dominating AMB-only market.

## [2026-08-13] ingest | DCB and AMB Substrates - Global Market Share and Ranking, Overall Sales and Demand Forecast 2025-2031
Added source page, 2 entity pages (KCC, Shengda Tech). Updated index.md and overview.md. Flagged a fourth mutually-inconsistent market-sizing figure ($996M combined DCB+AMB in 2024, vs. TMR's $2.1B for the same combined market/year). Also flagged that this source shares identical production-share and top-8-player-share figures with the Intel Market Research source, suggesting shared data lineage rather than independent corroboration.

## [2026-08-13] ingest | NGK decides to increase Production Capacity of AMB substrates for Power Semiconductor Modules by approximately 2.5 times
Added source page (primary-source NGK press release). Updated NGK Electronics Devices entity page with parent/subsidiary corporate structure and capacity-expansion details. Updated index.md and overview.md. No contradictions — corroborates prior market-research claims about NGK's Malaysia AMB expansion.

## [2026-08-13] ingest | 전력반도체 방열기판 AMB Substrate: 글로벌 시장 전망 및 국내 유망 기업 (QYResearch Korea)
Added source page (Korean-language, translated/summarized), 2 entity pages (Amogreentech, LX Semicon), updated KCC entity. Updated index.md and overview.md. Flagged a fifth, distinct AMB market-size trajectory ($376M 2022e → $2,563M 2029f, 26.0% CAGR) inconsistent with all four prior market-sizing figures, including the other QYResearch-attributed source.

## [2026-08-13] ingest | Top 10 Factories for Metallized Ceramic Components
Added source page (flagged as vendor/self-promotional content), 5 entity pages (Meetcera, Jiangsu Fulehua Semiconductor, Maruwa, Guoci Materials, Zhejiang Jingci Semiconductor), updated Heraeus Electronics entity with parent company detail. Updated index.md and overview.md — this was the final queued source; overview.md now includes a full cross-source synthesis and source-quality notes. No new factual contradictions; flagged self-promotional bias caveat instead.

## [2026-08-13] graph | Knowledge graph rebuilt

36 nodes, 140 edges (140 extracted, 0 inferred).

## [2026-08-13] lint | Fixed stale pages and missing entities from lint report
Updated 4 stale entity pages (Rogers Corporation, CoorsTek, Kyocera, NGK Electronics Devices) with detail from [[top-10-factories-for-metallized-ceramic-components]] that was missed during that ingest. Added 2 missing entity pages (Toshiba Materials, Proterial) for companies named in 3+ sources without their own page, and linked them from the 4 source pages that mention each. Updated index.md and overview.md.

## [2026-08-13] graph | Knowledge graph rebuilt

38 nodes, 150 edges (150 extracted, 0 inferred).

## [2026-08-13] ingest | amb-ceramic-substrate-market-2026-to-2034.md (skipped — duplicate)
raw/amb-ceramic-substrate-market-2026-to-2034.md is byte-for-byte identical to raw/amb-ceramic-substrate-market-2026-to-2034-intel-market-research.md, already ingested as [[amb-ceramic-substrate-market-2026-to-2034-intel-market-research]]. No new source page, entity, or concept created to avoid a duplicate wiki entry. index.md and overview.md unchanged.

## [2026-08-13] ingest | AMB Substrate Market Size, Sustainable Insights and Growth Report 2033
Added source page. Updated 8 entity pages (Rogers Corporation, Heraeus Electronics, Kyocera, NGK Electronics Devices, Toshiba Materials, Denka, DOWA METALTECH, Ferrotec, BYD) with new source connections — no new entities created, all named players already had pages. Updated index.md and overview.md. Flagged a sixth, distinct AMB market-sizing figure ($1.43B 2025 → $2.10B 2033, 4.9% CAGR) — base-year size plausible relative to existing range, but its CAGR is the most conservative seen so far by a wide margin.

## [2026-08-13] ingest | curamik® Metallized Ceramic Substrates
Added source page (second primary company source in the wiki, alongside the NGK press release). Updated Rogers Corporation entity page with curamik's six product lines and the clarification that curamik spans both AMB and DBC substrates, not AMB alone. Updated ActiveMetalBrazing and DirectBondCopper concept pages with cross-links. Updated index.md and overview.md. No contradictions — corroborates existing Rogers/curamik positioning; adds a technical scope clarification (curamik = AMB + DBC, not AMB-only).

## [2026-08-13] graph | Knowledge graph rebuilt

40 nodes, 179 edges (169 extracted, 7 inferred, 3 ambiguous). networkx unavailable so Louvain community detection was skipped (all nodes group=-1); litellm unavailable so Pass 2 semantic inference was done manually — 16 inferred/ambiguous edges written directly to graph/.inferred_edges.jsonl covering the market-sizing contradiction cluster (6 sources, 10 edges) plus 6 other cross-entity relationships (Malaysia capacity overlap, shared "data gap" companies, a missed supplier link, and regional-peer pairs).

## [2026-08-13] query | Rogers vs. Heraeus AMB product comparison
Answered "how is Heraeus AMB different from Rogers Corporation's one?" using [[RogersCorporation]], [[HeraeusElectronics]], [[curamik-metallized-ceramic-substrates]], and [[top-10-factories-for-metallized-ceramic-components]]. Updated the existing [[top-3-amb-suppliers-vs-heraeus]] synthesis with a new "Rogers vs. Heraeus: product-level comparison" subsection covering market position, product specificity (curamik's named six-line, AMB+DBC-spanning brand vs. Heraeus's unspecified product line), capacity expansion, and shared automotive-reliability positioning.

## [2026-09-05] ingest | Active Metal Brazed (AMB) Substrates Market Research Report 2034
Added source page. A seventh AMB-only market-size estimate ($372M 2025 → $968M 2034, 11.2% CAGR) — the lowest base-year figure of all sources ingested. Updated Rogers, Kyocera, Heraeus, NGK, Mitsubishi Materials, Denka, DOWA METALTECH entity pages with revenue-share rankings (Kyocera #1 18.2%, Rogers #2 14.7%, Heraeus #3 12.3%, NGK #4 9.8%, Mitsubishi #5 8.6%, DOWA #6 7.2%). Updated ActiveMetalBrazing concept with AlN/Si3N4/Al2O3 material-share data. Updated index.md and overview.md.

## [2026-09-05] ingest | Ceramic Substrate Market Research Report 2033
Added source page for the broader (non-AMB-specific) ceramic substrate market ($8.7B 2025 → $14.2B 2033, 6.8% CAGR). Created new entity page Murata Manufacturing. Updated Kyocera, CeramTec, CoorsTek, Maruwa entity pages and DirectBondCopper concept page with broader-market context. Flagged scope difference vs. AMB-only figures to prevent future confusion. Updated index.md and overview.md.

## [2026-09-05] ingest | DCB and AMB Substrates for Power Modules Market Research Report 2034
Added source page. A third distinct combined DCB+AMB market-size estimate ($1.8B 2025 → $3.6B 2034, 8.1% CAGR). Updated ActiveMetalBrazing and DirectBondCopper concept pages with detailed AMB-vs-DCB reliability/cost/material comparison (thermal cycling, CTE, fracture toughness). Updated Rogers, Mitsubishi Materials, NGK, Heraeus, Denka, DOWA METALTECH entity pages. Updated index.md and overview.md.

## [2026-09-05] ingest | Active Brazing Filler Metal | Products | TANAKA
Added source page (primary vendor source) and new entity page TANAKA Precious Metal Group — the first upstream materials-supplier entity in the wiki (Ag-Cu-Ti braze alloy, TKC-661, used in AMB bonding). Updated ActiveMetalBrazing concept page with braze-alloy specs and four-point-bend test findings. Updated index.md and overview.md.

## [2026-09-05] ingest | Active Metal Brazing | Rogers Corporation
Added source page (second Rogers primary source) with Si3N4 material specs (90 W/m·K, CTE 2.6 ppm/K) and CTE comparison across Al2O3/Si3N4/AlN. Updated Rogers Corporation and ActiveMetalBrazing pages. Updated index.md and overview.md.

## [2026-09-05] ingest | AMB陶瓷基板的全球市場:2030年前的預測 (Global AMB Ceramic Substrate Market Insights, Forecast to 2030)
Added source page. An eighth AMB-only market-size estimate ($443.46M 2024 → $1,307M 2030, 19.74% CAGR) — a different QYResearch edition than the existing Korea briefing, with non-matching figures despite the same research house. First source to report market overcapacity and price declines, contrasting with the uniformly bullish tone elsewhere. Updated Rogers, Ferrotec, Denka, BYD, NGK, Toshiba Materials, Proterial entity pages. Updated index.md and overview.md.

## [2026-09-05] ingest | Ferrotec Holdings Corporation: Update of the Mid-Term Management Plan
Added source page (primary investor-relations source) — closed the "named but undifferentiated" data gap for Ferrotec with FY3/22 financials (net sales +46.6% YoY, record highs), China factory detail (Dongtai AMB/DCB lines), and mid-term/long-term revenue targets (¥500B by FY2030). Updated Ferrotec entity page substantially. Updated index.md and overview.md.

## [2026-09-05] ingest | Global AMB Ceramic Substrate Industry Report 2026: Market Share, Competitive Landscape, and 17.2% Growth Rate Analysis
Added source page. A ninth AMB-only market-size estimate ($639M 2025 → $2,033M 2032, 17.2% CAGR) — a third non-matching QYResearch-lineage figure. Notably ranks Jiangsu Fulehua Semiconductor #1 by revenue share, an outlier vs. every other source's "Top 3 = Denka/Rogers/Ferrotec" narrative. Raised an unresolved NGK Corporation vs. "Niterra Materials" naming question. Updated NGK, Heraeus, Ferrotec, Jiangsu Fulehua, BYD, DOWA METALTECH entity pages with April 2025-March 2026 company developments (Ferrotec Malaysia plant, NGK PCIM Europe 2025, Heraeus CIPS 2026 reliability model). Updated index.md and overview.md.

## [2026-09-05] lint | Wiki health check
Structural checks: 0 broken links, 0 strict orphans (3 near-orphans traced to a missing-wikilink bug in top-10-factories-for-metallized-ceramic-components.md's Connections section). Missing entity pages: Zhejiang TC Ceramic Electronic and Tong Hsing Electronic Industries (each named in 3+ sources). Semantic: found a new same-publisher (Dataintelo) inconsistency on who leads the AMB market (Rogers vs Kyocera, depending on report scope); flagged syntheses/top-3-amb-suppliers-vs-heraeus.md as stale against today's Ferrotec/Heraeus ingests; catalogued 6 open data gaps. Saved to wiki/lint-report.md.

## [2026-09-05] graph | Knowledge graph rebuilt

50 nodes, 267 edges (248 extracted, 19 inferred).

## [2026-09-05] graph | Knowledge graph rebuilt

50 nodes, 267 edges (248 extracted, 11 inferred, 8 ambiguous). Installed networkx this run, enabling Louvain community detection (previously skipped). litellm remained unavailable, so Pass 2 semantic inference for the 10 pages added since the last graph build (8 new sources + Murata Manufacturing + TANAKA Precious Metal Group) was done manually and appended to graph/.inferred_edges.jsonl — 19 new inferred/ambiguous edges covering the Dataintelo same-publisher leadership contradiction, three-way QYResearch edition drift, the TANAKA/Rogers braze-supply-chain link, and two links flagging the top-3-amb-suppliers-vs-heraeus synthesis as stale.

## [2026-09-19] ingest | Effects of brazing parameters on interfacial reaction layer characteristics and mechanical performance of brazed Cu/Si3N4 using Ag-Cu-Ti filler alloy
Added source page for a peer-reviewed Cu/Si3N4 active-brazing study (Wang Yao et al., Mater. Sci. Eng. A 936, 2025) — the wiki's first academic source. Full text is paywalled, so only the abstract, keywords, introduction, experimental snippets and first conclusion were captured to raw/; the source page states this limitation. Key findings: joint stack Cu/Cu(Ag)/eutectic+CuTi/Ti5Si3/TiN/Si3N4; joint strength peaks then falls as Ti content, temperature and hold time rise; brittle CuTi/Ag layer at 930 °C; best result 840 °C / AgCu-2Ti / 10 min / 37 MPa shear. Updated ActiveMetalBrazing.md (new process-window section, Ti5Si3 refinement, Copper Side note now cites this source), index.md and overview.md. No entity pages created (authors/lab suppliers are not wiki-relevant entities). No hard contradictions; three caveats recorded on the source page (Ti5Si3 vs generic "Ti-Si-N", low-Ti behaviour not covered, shear strength not comparable to TANAKA's bend test).

## [2026-09-19] query | Heavy copper on thin ceramic: benefits and thermal-cycling risk
Answered why AMB substrates pair up to 800 µm copper with a 0.25–0.32 mm ceramic and what that does to thermal-cycling reliability; filed as syntheses/heavy-copper-on-thin-ceramic-benefits-and-cycling-risk.md. Wiki-sourced: Rogers/curamik ampacity and heat-spreading claims, thickness options, Si3N4 toughness/CTE, 3,000+ vs 1,500-2,000 cycle figures, the new Cu/Si3N4 brazing paper's interfacial-stress findings. Background (not in any source): copper CTE ~17 ppm/K and the edge-shear mechanics. Data gaps recorded: no source ties cycle life to copper thickness; TANAKA's 0.8/0.32/0.8 mm heat-cycle structure has no recorded results; Miyazaki 2017/2018 papers (cited in the Cu/Si3N4 paper's references) are unread leads. Updated index.md and ActiveMetalBrazing.md.

## [2026-09-19] ingest | Effect of high temperature cycling on both crack formation in ceramics and delamination of copper layers in silicon nitride active metal brazing substrates
Added source page for Miyazaki et al. (Ceram. Int. 43(6), 2017). Abstract-level only (full text paywalled; stated on the page). Key findings at -40 to 250 °C: Si3N4-AMB with 0.30 mm Cu shows subsurface cracks under the copper corner after 100 cycles while 0.15 mm Cu shows none in 1000; residual bending strength 78% after 10 cycles and ~65% after 1000 (0.30 mm Cu); AlN-AMB loses 50% strength in 10 cycles and delaminates in 7-50 cycles; visual inspection misses cracks that acoustic scanning microscopy finds. First quantitative copper-thickness evidence in the wiki; closes part of the gap flagged in the heavy-copper synthesis. Created concept page ThermalCyclingReliability.md. Updated ActiveMetalBrazing.md, the heavy-copper synthesis, index.md and overview.md. Flagged that market-report cycle counts (3,000+ AMB, 1,500-2,000 DCB/AlN) are not comparable to these results (different swing, damage criterion, unspecified copper thickness).

## [2026-09-19] ingest | Improved resistance to thermal fatigue of active metal brazing substrates for silicon carbide power modules using tough silicon nitrides with high thermal conductivity
Added source page for Miyazaki et al. (Ceram. Int. 44(8), 2018), the same group's follow-up. Abstract-level only (full text paywalled; stated on the page). Lab-developed Si3N4 with 140 W/m·K and 10.5 MPa·m^0.5 fracture toughness shows almost no cracking and negligible strength loss after 1000 cycles at -40 to 250 °C, while lower-toughness Si3N4 cracks beneath the copper corner; FEM puts peak stress just below the copper corner. Ceramic fracture toughness is the governing lever, and it need not be traded against thermal conductivity. Scope difference flagged versus the wiki's ~70-90 W/m·K, ~6-7 MPa·m^0.5 typical Si3N4 figures (lab ceramic, not necessarily commercial). No entity pages created (authors and NEDO/SIP funding are not wiki-relevant entities).

## [2026-09-19] query | Stress localization on AMB substrates and why Si3N4 over Al2O3/AlN
Filed as syntheses/stress-localization-and-why-si3n4-over-al2o3.md after a user review that corrected the original framing: toughness (not CTE or thickness) is the deciding Si3N4 property; against AlN, AlN wins on conductivity at equal thickness; "fracture consistently in the ceramic" holds for the captured tests, not as a universal law (off-window braze conditions degrade the interface). Resolved the "~3.5 MPa·m^0.5" flag: the Dataintelo raw source uses ~3.5 for both AlN and Al2O3 in different passages, so no page was misattributed; clarified on the source page. Also noted the source's 3,000-cycle claim is "without delamination failure" (visible criterion) on the source page and ThermalCyclingReliability.md. Updated index.md.

## [2026-10-01] query | Switching from Al2O3 DBC to Si3N4 AMB: die-attach solder impact
Answered a customer scenario (traction inverter moving from alumina DBC to Si3N4 AMB: "do we need to change our die-attach paste?") as what changes for the joint plus the questions to ask the customer; filed as syntheses/dbc-to-amb-die-attach-impact.md. Wiki-sourced: Si3N4/Al2O3 conductivity, CTE values, toughness, AMB thickness options, substrate-level crack mode. Background (not in any source): solder homologous temperature, effective CTE vs copper thickness, baseplate-solder mismatch, reflow/finish effects. Data gaps recorded: no sources on die-attach alloys, power cycling/AQG 324, AMB surface finishes or silver sintering. Updated index.md.

## [2026-10-03] ingest | Design to Cost Ag-Free Silicon Nitride AMB Substrate for Automotive Power Module Applications
Heraeus vendor paper on condura®.ultra (Ag-free, non-vacuum-brazed Si3N4 AMB). Thermal shock 8,000 cycles at −55/+150 °C with no SAM-visible delamination; PD <1 pC; Rth stable after 1,000 h at 175 °C; 132 N/cm peel. Updated HeraeusElectronics, ActiveMetalBrazing (Ag-free / non-vacuum section), ThermalCyclingReliability, DirectBondCopper. Flagged: the delamination criterion may miss subsurface cracks (per Miyazaki 2017); the swing is milder.

## [2026-10-03] ingest | Advanced Interconnection Technologies in Power Electronics for Improved Reliability and Performance (Heraeus, APEC 2022)
Vendor slide deck: solder vs Ag-sinter property table, mAgic pastes, sintering on Ag/NiAu/bare-Cu AMB, >60× power-cycling life for sinter + Cu wire vs solder + Al wire, DTS®, "present" DCB/solder vs "future" AMB/sinter stack. Created DieAttach and PowerCycling concepts. Flagged: "5× thermal conductivity" Si3N4 vs Al2O3 vs ~3.75× from Rogers figures; high-lead solder 25 vs 30 W/m·K (Resonac).

## [2026-10-03] ingest | Sintered Copper Paste (Resonac Asia Pacific)
Vendor page: sintered Cu die attach, ~40× high-lead solder and ~5× sintered Ag power-cycling life at Tj,max 175 °C; 300 W/m·K; large-area grade for package-to-cooler. Created Resonac entity. Flagged tension: Resonac calls sintered Ag fatigue-prone, while the Choe/Chen TPEL paper found Ag sinter on Si3N4 AMB undamaged.

## [2026-10-03] ingest | Pressureless Silver Sintering Property of SiC Device and ZTA AMB Substrate for Power Module (KETI, 2019)
KETI 2019 (Korean, full text). Kyocera Ag paste on OSP-finished ZTA AMB; 150 µm stencil gives ~2.15% voids; thermal cycling (−50/150 °C × 500) cut shear strength 27.7 → 19.7 MPa with cracks along the AMB-Cu/Ag interface; 200 °C × 500 h storage raised it to 41.4 MPa (Cu-Ag interdiffusion). First ZTA data in the wiki. Updated Kyocera, ActiveMetalBrazing, PowerElectronicsPackaging. Flagged: "SiC Tj >300 °C" framing.

## [2026-10-03] ingest | Current-Assisted Low-Temperature Silver Sinter Bonding to Silicon Carbide by Utilizing Ion Migration
Osaka 2025 (Materials & Design, full text). DC current drives Ag-ion migration to bond bare SiC at room temperature (~20 MPa) and 150 °C, >70 MPa at higher Ag2O. Lab process work on a plated Cu disk; no AMB and no reliability testing. Created OsakaUniversity entity.

## [2026-10-03] ingest | Real-Time Acoustic Emission Monitoring of Wear-Out Failure in SiC Power Electronic Devices During Power Cycling Tests
Choe/Chen et al., IEEE TPEL 2020 (full text; filename says "chen" but first author is Choe). SiC SBD Ag-sintered on Si3N4 AMB (0.32 mm ceramic, 0.30 mm Cu), ΔTj 150 °C: VF +20% at 5,123 cycles from Al ribbon lift-off; Ag sinter undamaged. AE tracks crack stages; cracking mostly during cooling.

## [2026-10-03] ingest | Micron-Sized Cu-Ag Composite Paste for Oxidation-Free Bare Cu Bonding in Air (Chen et al., 2023)
Chen et al., JMRT 2023 (full text). 45.3 MPa Cu-Cu at 300 °C / 1 MPa in air; 114 W/m·K; >30 MPa after 250 °C × 500 h; SiC SBD on unmetallized AMB survives 10,000 power cycles (Tj,max 200 °C, ΔTj 175 °C, Rth <10% change). Flagged: "surpasses sintered Ag" claim vs higher vendor Ag/Cu sinter conductivities.

## [2026-10-03] ingest | Confocal Raman Evaluation of Interfacial Residual Stress and Warpage with Sintered Cu Nanoparticle Interconnects (Yan et al., 2026)
Yan et al., Applied Thermal Engineering 2026 (Fudan / TU Delft, full text). SiC / sintered Cu NP / Si3N4 AMB: about −335 MPa compressive at chip centre (abstract −334 vs conclusion −336); warpage flattens at 250 °C and reverses above it; analytical model within 5% once the sintering temperature is used as the stress-free reference. Flagged a garbled Si3N4 CTE value in the captured table. Batch also updated overview.md, index.md and the dbc-to-amb-die-attach-impact synthesis (several background points now sourced). Skipped raw/high-pressure-assisted-large-area-2400-mm2-… (captcha page, no content).

## [2026-10-03] ingest | Silicon Nitride Substrates for Improved Performance in Power Electronics
Rogers (M. Goetz) EEPower 2018. Same-layout −55/+150 °C cycling, 0.3 mm Cu, no dimples: AlN DBC 35, Al2O3 DBC 55, ZTA DBC 110, Si3N4 AMB no failure at 5,000. Rth: 0.32 mm Si3N4 AMB ≈ 0.63 mm AlN DBC. Updated RogersCorporation, ThermalCyclingReliability, ActiveMetalBrazing, DirectBondCopper, both substrate syntheses. Flagged: internal 45× vs 50×; 35 cycles vs the market report's 1,500–2,000 for DCB/AlN; Heraeus's '50×' likely shares this origin.

## [2026-10-03] ingest | Effects of Metallization Thickness of Ceramic Substrates on the Reliability of Power Assemblies under High Temperature Cycling
Dupont et al., Microelectronics Reliability 2006. AlN DBC at −30/180 °C: thicker Cu fractures the ceramic sooner; thicker backside Cu shortens AlSiC-baseplate solder life; dimples, Si3N4 AMB and DAB survive 800 cycles. Flagged: sample A/B thickness swap in the text; tensile vs bending strength.

## [2026-10-03] ingest | Die Attach of Power Devices Using Silver Sintering – Bonding Process Optimisation and Characterization
Buttay et al. (INSA Lyon / Nottingham, about 2011). Homologous-temperature rule (≥0.8); nano-Ag sinter on Curamik DBC and NiAu Denka Si3N4; roughness drives reproducibility; Ag doesn't bond to bare Ni; 52.3 MPa best on Si3N4. Updated Denka, DieAttach. Flagged: bare-Cu sintering contradicts Heraeus/Chen claims, likely paste-dependent.

## [2026-10-03] ingest | Increasing Power Electronics Reliability With Solder Preform Technology
Indium (J. Hertline), EEPower 2024. SAC-In preform (190–205 °C) for package-to-cooler attach; SnSb needs >240 °C peak, which can exceed mold Tg; −40/+125 °C × 1,000 on DBC + Ni-Cu baseplate comparable to SAC305/SnSb; SnAgIn cracked. Created IndiumCorporation entity.

## [2026-10-03] ingest | Study of Thermal Stress Fluctuations at the Die-Attach Solder Interface Using the Finite Element Method
USTB, Electronics 2022 (published Dec 2021). FEM of SiC / SAC405 / AlN DBC at 25–150 °C; effective DBC CTE formula (~6.5 ppm/K); interface stress rises with substrate CTE (recovery peak +302% from 8.5 to 26.5 ppm/K). Flagged garbled units (ppm/K for MPa).

## [2026-10-03] ingest | Solder Die Attach Lifetime Characterization of SOT-227 Power MOSFET Module in a 3-Phase Inverter under Power Cycling
Cheng & Hsu, Journal of Mechanics 2023. SAC305 die-attach life in SOT-227 Si MOSFET modules under power cycling (CFD + Anand FEM + Coffin-Manson); strain peaks at the die-corner interface; thicker solder (0.19 mm) extends life.

## [2026-10-03] ingest | ECPE Guideline AQG 324: Qualification of Power Modules for Use in Power Electronics Converter Units in Motor Vehicles (Release 03.1/2021)
ECPE AQG 324 Release 03.1/2021 (full text; delta matrix columns garbled). TST −40/+125 °C ≥1,000 cycles (Rth +20%); PCsec ton <5 s (chip-near), PCmin ton >15 s (chip-remote too); EOL VF +5% / Rth +20%; HTS 1,000 h; substrate and die-attach changes trigger delta qualification. Created AQG324 concept and ECPE entity. Confirms the market-report '1,000+ cycles −40/+125 °C' spec.

## [2026-10-03] ingest | Guideline for Lifetime Calculation of Power Modules (Annex AQG 324)
Thoben (FH Dortmund) & Reiter (Infineon), 2021. Mission profile → Rainflow → lifetime model → Miner; 10% lower Rth ≈ +40% life; baseplate-less vs direct-cooled 40–50 K hotter, >10× shorter life. Same text as AQG 324 Annex II.D (not independent). Created Infineon entity.

## [2026-10-03] ingest | Physics-Informed Condition Monitoring of SiC Power Modules
Scarpa et al. (Padova / Infineon), PHM 2026 preprint. Infineon 1.2 kV SiC modules with sintered Ag die attach: solder fatigue suppressed; wire-bond / bond-pad metallization fatigue dominates; Tvj,max ≈ 175 °C; AQG 324 EOL; cycle counts withheld.

## [2026-10-03] ingest | Failure-Mechanism Transferability of Cumulative-Damage Features for Health State Estimation of SiC Power Modules
Scarpa et al., IECON 2026 preprint. Infineon solder vs sintered SiC campaigns: solder → solder fatigue, sinter → wire lift-off; health estimators benchmarked across both. Batch also updated overview.md, index.md, DieAttach, PowerCycling and the dbc-to-amb-die-attach-impact synthesis (second evidence section). Skipped the byte-identical duplicate raw/amb-ceramic-substrate-market-2026-to-2034.md and the captcha file raw/high-pressure-assisted-large-area-2400-mm2-….

## [2026-10-03] lint | Wiki health check
Full lint over 85 pages (39 sources, 28 entities, 9 concepts, 4 syntheses plus index/overview/log). No broken links. One orphan (top-3-amb-suppliers-vs-heraeus, also still stale from the 2026-09-05 lint). Five low-inbound pages. Missing entity pages: Tong Hsing, Zhejiang TC Ceramic (both carried over from the last lint), plus Tesla, KETI and NGK/Niterra naming. Stale passages: overview intro and primary-source paragraphs, the overview's "nine-way" sizing claim (only seven bullets listed), the AMB "missing datum: copper CTE" note (now sourced in the Heraeus deck), the mitigation gaps in two syntheses (dimples now sourced), and (background) labels in the dbc-to-amb synthesis body that later sections now source. Contradictions reconfirmed (AlN DBC 35 vs 1,500–2,000 cycles; sintered-Ag fatigue; bare-Cu sintering; conductivity values). Carried over unfixed from the last lint: the top-10 vendor listicle still has no wikilinks to three entities it names. Report not yet saved.

## [2026-10-03] query | AlN AMB vs Si3N4 AMB for a High-Power SiC Module
Answered a customer scenario (thermal engineer wants AlN, reliability engineer wants Si3N4); filed as syntheses/aln-vs-si3n4-amb-for-high-power-sic.md. Wiki-sourced: conductivity and toughness figures, AlN/Si3N4 cycling data (Miyazaki, Rogers), 0.32 mm Si3N4 ≈ 0.63 mm AlN Rth parity, 10% Rth ≈ 40% life, PD at 0.32 mm. Background: share of module Rth from the ceramic layer; thinner tile = less insulation margin. Gaps recorded: no equal-thickness AlN AMB vs Si3N4 AMB comparison; Rth parity is vs AlN DBC. Linked from index.md, ActiveMetalBrazing and the stress-localization synthesis.

## [2026-10-03] query | Copper thickness and die-attach mismatch (one-sentence summary)
Added a one-sentence summary to point 1b of syntheses/dbc-to-amb-die-attach-impact.md: thicker copper outweighs the ceramic and the restraint fades with distance from the bonded interface, so the die-attach joint sees nearly free copper (17 vs 4 ppm/K) rather than 2.6 vs 4. The "outweighs" half is sourced (effective-CTE formula, USTB FEM); the distance-gradient half is marked background.

## [2026-11-28] fact-check | AlN AMB vs Si3N4 AMB for a High-Power SiC Module
Checked every claim in syntheses/aln-vs-si3n4-amb-for-high-power-sic.md against the raw sources and web-checked the headline figures. Confirmed: Rogers/Goetz cycling (35 vs 5,000) and Rth parity, Miyazaki 2017 (7 / 50 cycles, 50% strength in 10 cycles) and 2018 (140 W/m·K, 10.5), Rogers 0.8 mm Cu, AQG 324 annex 10% Rth ≈ 40% life, Heraeus <1 pC vs 4 pC, AQG 324 TST/PCmin definitions. Fixed: the 170–200 / 70–90 ranges were cited to technical sources that give only 180 / 90; now cited to the two market reports (one gives Si3N4 80–120). The ZTA paper's property table reprints the Rogers table (not independent). Added from the web check: Proterial 130 W/m·K, 6.5 MPa·m^0.5 commercial Si3N4 (search summaries only; verify against a current datasheet), Maruwa AlN grades 180→230 W/m·K with toughness 3.0→2.4 (IF method), 0.32 mm at 130 W/m·K ≈ 30% below 0.63 mm AlN (calculated). Split the AQG 324 point: TST loads the ceramic, PCmin the system solder and die attach. Noted the Heraeus PD test voltage is not in the captured text.

## [2026-11-28] review | AlN AMB vs Si3N4 AMB for a High-Power SiC Module
Checked an external reviewer's verification summary against the raw sources, Proterial's product page, the Heraeus IMAPS 2022 PDF (Figure 3 read from the PDF image) and the IEC 60270:2025 webstore abstract. Applied: "2× toughness" not "resists cracking 2× better" (cycling gap far larger: 35 vs 0/5,000); Maruwa conductivity–toughness trend limited to Maruwa and marked as reasoning; dropped "thin AlN is exactly the design that cracks" (AlN failed fast as 0.30 mm AMB and 0.63 mm DBC); "typical failure in temperature cycling" in place of "not by overheating"; total Rth "less than half, depends on ceramic share"; units mm²·K/W on the t/k table plus a 0.32 mm AlN row; PD explainer now uses apparent charge (IEC 60270:2025); Heraeus PD conditions added (IEC 61287 profile, 6 kV ramp, 10 pC inception threshold, 3.5 kV plateau, FC-770); "almost always" reworded as engineering judgment. Proterial 130 W/m·K now confirmed on its own page; 6.5 MPa·m^0.5 and AMB/0.32 mm availability still unconfirmed. Added the reviewer's omission: Miyazaki 2017 Si3N4 with 0.30 mm Cu cracked at 100 cycles (ASM), strength ~65% after 1,000; 0.15 mm Cu uncracked. Already done before review: 10% Rth ≈ 40% life scope note.
