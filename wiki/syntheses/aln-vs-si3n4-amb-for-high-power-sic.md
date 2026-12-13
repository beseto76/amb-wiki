---
title: "AlN AMB vs Si3N4 AMB for a High-Power SiC Module"
type: synthesis
tags: [amb, aln, si3n4, thermal-resistance, fracture-toughness, ceramic-thickness, mission-profile, query]
sources: [silicon-nitride-substrates-for-improved-performance-in-power-electronics, pressureless-silver-sintering-property-of-sic-device-and-zta-amb-substrate-for-power-module-journal-, active-metal-brazing-rogers-corporation, improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4, effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates, 210322-aqg324-annex-guideline-lifetimecalculation-mt-tr-final-pdf, design-to-cost-ag-free-silicon-nitride-amb-substrate-for-automotive-power-module-applications-imapso, https-ecpe-org-index-php-eid-dumpfile-f-30359-t-f-token-cbab0d6a7844bb815684bcae699892313b924ddb, active-metal-brazed-amb-substrates-market-research-report-2034, dcb-and-amb-substrates-for-power-modules-market-research-report-2034]
last_updated: 2026-11-28
---

## Question
A customer designing a high-power SiC module can't choose between AlN AMB and Si3N4 AMB. Their thermal engineer wants AlN; their reliability engineer wants Si3N4.
1. What is the core tradeoff in numbers (thermal conductivity and fracture toughness)?
2. The thermal engineer says AlN's conductivity is about twice Si3N4's, so AlN gives lower Rth, "end of story". Is the Rth advantage really that big, and what design variable closes the gap with Si3N4?
3. What one question about the mission profile should decide it?

*Sourcing note: points with a wikilink come from the wiki. "(Background)" marks standard engineering knowledge that no ingested source states. "(Web check)" marks manufacturer figures found in a web check on 2026-11-28; those sources are not ingested in the wiki. "(Calculated)" marks arithmetic on sourced figures.*

## Answer
**Recommendation:** Si3N4, unless the module will see only rare, small temperature swings over its life. AlN's conductivity advantage is real for the ceramic layer alone: 2× against standard 90 W/m·K Si3N4, about 1.4× against a 130 W/m·K grade. But Si3N4's toughness allows a thinner tile, which cancels most or all of it.

### 1. The core tradeoff in numbers
| | AlN | Si3N4 |
|---|---|---|
| Thermal conductivity (W/m·K) | **180** in the technical sources. Market reports: 170–200. Datasheet grades go up to 230 (web check) | **90** standard. Market reports: 70–90 or 80–120. Commercial high-conductivity grade: 130 (web check). Lab material: 140 |
| Fracture toughness (MPa·m^0.5) | **3–3.4**. 2.4 for a 230 W/m·K grade (web check) | **6.5–7**. 130 W/m·K grade: 6.5 (unconfirmed; see Caveats). Lab material: 10.5 |

Sources:
- **Technical (180 and 90, 3–3.4 and 6.5–7):** [[silicon-nitride-substrates-for-improved-performance-in-power-electronics]], [[active-metal-brazing-rogers-corporation]]. [[pressureless-silver-sintering-property-of-sic-device-and-zta-amb-substrate-for-power-module-journal-]] reprints the same property table as the Rogers article, so it is not an independent check.
- **Lab material (140, 10.5):** [[improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4]].
- **Market ranges:** AlN 170–200 and Si3N4 80–120 from [[active-metal-brazed-amb-substrates-market-research-report-2034]]; Si3N4 70–90 and AlN ~170 from [[dcb-and-amb-substrates-for-power-modules-market-research-report-2034]]. Market reports are secondary sources, so the technical figures above take precedence.
- **Web check:** AlN grades from [Maruwa's AlN substrate datasheet](https://www.maruwa-g.com/e/products/ceramic/000314.html). The 130 W/m·K Si3N4 grade is Proterial's (formerly Hitachi Metals): its [product page](https://www.proterial.com/e/products/information/si3n4.html) states 130 W/m·K, also reported in [EE Times Japan (2017)](https://eetimes.itmedia.co.jp/ee/spv/1710/18/news026.html) and the [Hitachi Review (2020)](https://www.hitachi.com/rev/archive/2020/r2020_03/18/index.html); see Caveats.

**In Maruwa's AlN range, more conductivity comes with less toughness.** Its grades go from 180 W/m·K at 3.0 MPa·√m to 230 W/m·K at 2.4 (web check). These are indentation-fracture values, so compare them only with each other, not with other sources' toughness figures, and don't assume every AlN maker's grades follow the same trend. Lower toughness would be expected to raise the cracking risk of a higher-conductivity grade, but that is reasoning: no cycling data in the wiki compare AlN grades.

The two ratios mirror each other: AlN conducts heat about 2× better, and Si3N4 has about 2× the fracture toughness. In the cycling tests the gap in life was far larger than 2× (below). Toughness matters because, in temperature cycling, the typical substrate failure is the ceramic fracturing under the copper corner ([[silicon-nitride-substrates-for-improved-performance-in-power-electronics]], [[ThermalCyclingReliability]]). The cycling data:
- **AlN AMB (0.30 mm tile) at −40/250 °C:** delaminated after 7 cycles with 0.30 mm Cu and 50 cycles with 0.15 mm, and lost half its strength within 10 cycles ([[effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates]]).
- **Si3N4 AMB in the same test:** no visible Cu delamination after 1,000 cycles with either copper. But with 0.30 mm Cu, acoustic scans showed cracks under the copper corner after 100 cycles, and strength fell to 78% after 10 cycles and about 65% after 1,000. With 0.15 mm Cu there were no cracks at 1,000 cycles (same source). Even Si3N4 has a heavy-copper limit.
- **Same layout at −55/+150 °C:** AlN DBC (0.63 mm tile) failed at 35 cycles; Si3N4 AMB (0.32 mm) had no failure at 5,000 ([[silicon-nitride-substrates-for-improved-performance-in-power-electronics]]).

AlN failed fast both as a thin AMB tile and as a thick DBC tile, so the data don't show thin AlN to be the specific problem: AlN's low toughness is.

### 2. Is the Rth advantage really "2×"?
No, for two reasons.

**(a) The ceramic is only one layer.** At the same thickness, AlN's double conductivity cuts the ceramic layer's thermal resistance in half. But that is only one layer. On its way from the chip to the coolant, heat also passes through the die attach, both copper layers, the system solder or sinter, the TIM and the cooler. AlN does not change those layers. So the module's total thermal resistance (junction to coolant) drops by less than half. How much less depends on the ceramic's share of the total, which the wiki doesn't source (background; no layer-by-layer breakdown of Rth).

**(b) Si3N4 can be thinner.** A layer's thermal resistance scales with thickness divided by conductivity, and Si3N4's toughness allows a thin tile:

| | Thickness ÷ conductivity, mm²·K/W (= 10⁻⁶ m²·K/W) |
|---|---|
| AlN, 0.63 mm | 0.63 / 180 ≈ 3.5 |
| Si3N4 (90 W/m·K), 0.32 mm | 0.32 / 90 ≈ 3.6 |
| Si3N4 (130 W/m·K grade), 0.32 mm | 0.32 / 130 ≈ 2.5 |
| AlN, 0.32 mm | 0.32 / 180 ≈ 1.8 |

These are calculated one-dimensional values for the ceramic layer per unit area, not measured module Rth.

Measured results agree for standard Si3N4: 0.32 mm Si3N4 AMB had about the same Rth as 0.63 mm AlN DBC ([[silicon-nitride-substrates-for-improved-performance-in-power-electronics]]). With the 130 W/m·K grade, the thin Si3N4 ceramic layer would have about 30% less resistance than the 0.63 mm AlN (calculated; the wiki has no measured Rth for that grade). This is the same thin-tile point raised in [[dbc-to-amb-die-attach-impact]] (AMB tiles are 0.25–0.32 mm).

A second lever comes from the same toughness. Si3N4 can carry copper up to 0.8 mm thick ([[active-metal-brazing-rogers-corporation]]), which spreads heat sideways before it reaches the ceramic ([[heavy-copper-on-thin-ceramic-benefits-and-cycling-risk]]).

**Points to concede to the thermal engineer:**
- **At equal thickness, AlN conducts better:** twice as well as standard Si3N4, and about 1.4× as well as a 130 W/m·K grade (180 / 130, calculated). AlN AMB can be thin too (0.30 mm in the Miyazaki study), so a thin AlN tile beats a thin Si3N4 tile on Rth (1.8 against 3.6 in the table). But the thin AlN AMB tile in that study delaminated within 7–50 cycles at −40/250 °C.
- **The Rogers Rth comparison is a vendor test against AlN *DBC*, not AlN AMB.** The thickness argument holds, but the evidence is one-sided.
- **Rth also affects reliability.** 10% lower Rth gives about 40% longer power-cycling life, in a lifetime calculation for one simulated 75-minute driving profile ([[210322-aqg324-annex-guideline-lifetimecalculation-mt-tr-final-pdf]]). The thermal engineer's lower Rth protects the die attach; the reliability engineer's tougher ceramic protects the substrate. The real question is which part fails first.
- **A thinner tile has less insulation margin.** At high voltage, check it against partial-discharge limits. Heraeus reports 0.32 mm Si3N4 (with 0.3–0.8 mm Cu) at under 1 pC, against what it calls a typical requirement of below 4 pC ([[design-to-cost-ag-free-silicon-nitride-amb-substrate-for-automotive-power-module-applications-imapso]]). Those numbers hold only for its test conditions: a voltage profile per IEC 61287, ramped to 6 kV (no discharge above 10 pC appeared on the way up), then held at 3.5 kV while partial discharge was measured, with the samples immersed in FC-770 insulating fluid (Figure 3 of the [paper](https://imapsource.org/article/74586.pdf), web check). The general thinner-tile point is background.
  - *What pC means:* partial discharges are tiny sparks inside small voids in the insulation, such as in the ceramic or the braze layer. They don't break through the tile, but over time they wear the insulation down. A standard partial-discharge test does not measure the charge the spark itself moves. It measures the **apparent charge**: the charge that, injected at the test terminals, would give the same reading ([IEC 60270:2025](https://webstore.iec.ch/en/publication/65087)). It is given in picocoulombs (pC, 10⁻¹² coulomb). A smaller number means smaller discharges. Heraeus says its under-1 pC samples showed no detectable partial discharge (the plain-language description is background; the 4 pC requirement and the "none detected" result come from the Heraeus source).

### 3. The deciding mission-profile question
**"Over the product's life, how many large temperature swings does the substrate see, and how big are they?"**

That means the count and depth of passive and long-pulse cycles: cold starts from −40 °C, coolant warm-up, sustained full-power events. AQG 324 has a test for each kind, and the two tests load different parts ([[AQG324]], [[https-ecpe-org-index-php-eid-dumpfile-f-30359-t-f-token-cbab0d6a7844bb815684bcae699892313b924ddb]]):
- **Thermal shock test:** passive temperature changes. This is the test that loads the ceramic, so it is the reliability engineer's test.
- **PCmin:** power cycling with load on-times over 15 s, which AQG 324 says simulates a cold start. It stresses the system solder and the die attach, which lower Rth protects, so it is closer to the thermal engineer's concern.
- **Many deep swings** (traction: daily cold starts, aggressive drive cycles, especially with heavy copper): AlN's toughness is the binding limit. **Choose Si3N4**, and make it thin. Thick copper raises the risk for both ceramics (Miyazaki: 0.30 mm Cu cracked even Si3N4 at −40/250 °C), and AlN has far less margin.
- **Few, shallow swings** (steady load, controlled coolant, thin copper): the ceramic is unlikely to crack, so **AlN's conductivity can win**, provided the substrate still meets the insulation and reliability specs.

A high-power SiC traction module will usually see many deep swings, so Si3N4 is the strong first choice (engineering judgment; the wiki has no traction mission-profile statistics). The final choice still rests on the full substrate construction, Rth, insulation requirements and the customer's actual mission profile.

## Caveats and gaps
- No source compares **AlN AMB and Si3N4 AMB at equal and optimized thicknesses** on both Rth and cycling life. The Rth parity datum is Rogers' Si3N4 AMB vs AlN *DBC*.
- No full module Rth breakdown, so the share of total Rth from the ceramic layer isn't sourced.
- No partial-discharge or insulation data for AlN AMB at reduced thickness.
- The 140 W/m·K, 10.5 MPa·m^0.5 Si3N4 is a lab material. A commercial grade gets close: Proterial's own [product page](https://www.proterial.com/e/products/information/si3n4.html) states 130 W/m·K (read 2026-11-28), and even Rogers, a competitor, says 110–130 W/m·K is feasible in serial production ([Rogers blog, 2021](https://www.rogerscorp.com/blog/2021/lower-your-total-cost-of-ownership-with-high-performance-si3n4-amb-substrates)). This weakens the thermal engineer's case further. Still unconfirmed:
  - **The 6.5 MPa·m^0.5 toughness of the 130 grade.** It comes only from a Proterial catalog copy on a third-party host, seen in a search summary. The product page gives no toughness.
  - **Whether it is sold as a finished 0.32 mm AMB substrate.** The product page gives no thicknesses and doesn't mention AMB.

  Check both against a current Proterial datasheet before quoting them to a customer, and consider ingesting it.
- The 180 / 90 and 3–3.4 / 6.5–7 figures trace to one origin, the Rogers (Goetz) property table; the ZTA paper reprints it.

## Connections
- [[ActiveMetalBrazing]] — both options are AMB substrates
- [[ThermalCyclingReliability]] — cracking failure mode and cycling data
- [[stress-localization-and-why-si3n4-over-al2o3]] — companion synthesis on why toughness decides
- [[heavy-copper-on-thin-ceramic-benefits-and-cycling-risk]] — thin-ceramic and heavy-copper levers
- [[dbc-to-amb-die-attach-impact]] — earlier customer synthesis; thin-tile point
- [[AQG324]] — the tests that represent the mission-profile swings
