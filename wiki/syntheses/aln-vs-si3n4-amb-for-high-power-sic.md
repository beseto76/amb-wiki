---
title: "AlN AMB vs Si3N4 AMB for a High-Power SiC Module"
type: synthesis
tags: [amb, aln, si3n4, thermal-resistance, fracture-toughness, ceramic-thickness, mission-profile, query]
sources: [silicon-nitride-substrates-for-improved-performance-in-power-electronics, pressureless-silver-sintering-property-of-sic-device-and-zta-amb-substrate-for-power-module-journal-, active-metal-brazing-rogers-corporation, improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4, effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates, 210322-aqg324-annex-guideline-lifetimecalculation-mt-tr-final-pdf, design-to-cost-ag-free-silicon-nitride-amb-substrate-for-automotive-power-module-applications-imapso, https-ecpe-org-index-php-eid-dumpfile-f-30359-t-f-token-cbab0d6a7844bb815684bcae699892313b924ddb]
last_updated: 2026-10-04
---

## Question
A customer designing a high-power SiC module can't choose between AlN AMB and Si3N4 AMB. Their thermal engineer wants AlN; their reliability engineer wants Si3N4.
1. What is the core tradeoff in numbers (thermal conductivity and fracture toughness)?
2. The thermal engineer says AlN's conductivity is about twice Si3N4's, so AlN gives lower Rth, "end of story". Is the Rth advantage really that big, and what design variable closes the gap with Si3N4?
3. What one question about the mission profile should decide it?

*Sourcing note: points with a wikilink come from the wiki. "(Background)" marks standard engineering knowledge that no ingested source states.*

## Answer
**Recommendation:** Si3N4, unless the module will see only rare, small temperature swings over its life. AlN's 2× conductivity advantage is real for the ceramic layer alone, but Si3N4's toughness allows a thinner tile, which cancels most of it.

### 1. The core tradeoff in numbers
| | AlN | Si3N4 |
|---|---|---|
| Thermal conductivity (W/m·K) | **170–200** (180 in most sources) | **90** (market range 70–90; a lab material reaches 140) |
| Fracture toughness (MPa·m^0.5) | **3–3.4** | **6.5–7** (lab material: 10.5) |

Sources: [[silicon-nitride-substrates-for-improved-performance-in-power-electronics]], [[pressureless-silver-sintering-property-of-sic-device-and-zta-amb-substrate-for-power-module-journal-]], [[active-metal-brazing-rogers-corporation]], [[improved-thermal-fatigue-resistance-of-amb-substrates-using-tough-high-conductivity-si3n4]].

The two ratios mirror each other: AlN conducts heat about 2× better, Si3N4 resists cracking about 2× better. Toughness matters because substrates fail by the ceramic cracking under the copper corner, not by overheating ([[ThermalCyclingReliability]]). The cycling data:
- **AlN AMB at −40/250 °C:** delaminated after 7 cycles with 0.30 mm Cu and 50 cycles with 0.15 mm, and lost half its strength within 10 cycles ([[effect-of-high-temperature-cycling-on-crack-formation-and-cu-delamination-in-si3n4-amb-substrates]]).
- **Same layout at −55/+150 °C:** AlN DBC failed at 35 cycles; Si3N4 AMB had no failure at 5,000 ([[silicon-nitride-substrates-for-improved-performance-in-power-electronics]]).

### 2. Is the Rth advantage really "2×"?
No, for two reasons.

**(a) The ceramic is only one layer.** At the same thickness, AlN's double conductivity cuts the ceramic layer's thermal resistance in half. But that is only one layer. On its way from the chip to the coolant, heat also passes through the die attach, both copper layers, the system solder or sinter, the TIM and the cooler. AlN does not change those layers. So the module's total thermal resistance (junction to coolant) drops by much less than half (background; the wiki has no layer-by-layer breakdown of Rth).

**(b) Si3N4 can be thinner.** A layer's thermal resistance scales with thickness divided by conductivity, and Si3N4's toughness allows a thin tile:

| | Thickness ÷ conductivity |
|---|---|
| AlN, 0.63 mm | 0.63 / 180 ≈ 3.5 |
| Si3N4, 0.32 mm | 0.32 / 90 ≈ 3.6 |

Measured results agree: 0.32 mm Si3N4 AMB had about the same Rth as 0.63 mm AlN DBC ([[silicon-nitride-substrates-for-improved-performance-in-power-electronics]]). This is the same thin-tile point raised in [[dbc-to-amb-die-attach-impact]] (AMB tiles are 0.25–0.32 mm).

A second lever comes from the same toughness. Si3N4 can carry copper up to 0.8 mm thick ([[active-metal-brazing-rogers-corporation]]), which spreads heat sideways before it reaches the ceramic ([[heavy-copper-on-thin-ceramic-benefits-and-cycling-risk]]).

**Points to concede to the thermal engineer:**
- **At equal thickness, AlN conducts twice as well.** AlN AMB can be thin too (0.30 mm in the Miyazaki study), so a thin AlN tile beats a thin Si3N4 tile on Rth. But thin AlN is exactly the design that cracks.
- **The Rogers Rth comparison is a vendor test against AlN *DBC*, not AlN AMB.** The thickness argument holds, but the evidence is one-sided.
- **Rth also affects reliability.** 10% lower Rth gives about 40% longer power-cycling life ([[210322-aqg324-annex-guideline-lifetimecalculation-mt-tr-final-pdf]]). The thermal engineer's lower Rth protects the die attach; the reliability engineer's tougher ceramic protects the substrate. The real question is which part fails first.
- **A thinner tile has less insulation margin.** At high voltage, check it against partial-discharge limits. Heraeus reports 0.32 mm Si3N4 passing at under 1 pC, against a typical limit of 4 pC ([[design-to-cost-ag-free-silicon-nitride-amb-substrate-for-automotive-power-module-applications-imapso]]); the general thinner-tile point is background.
  - *What pC means:* partial discharges are tiny sparks inside small voids in the insulation, such as in the ceramic or the braze layer. They don't break through the tile, but over time they wear the insulation down. A partial-discharge test measures the electric charge each spark moves, in picocoulombs (pC, 10⁻¹² coulomb). A smaller number means smaller sparks. Heraeus says its under-1 pC samples showed no detectable partial discharge (this definition is background; the 4 pC limit and the "none detected" result come from the Heraeus source).

### 3. The deciding mission-profile question
**"Over the product's life, how many large temperature swings does the substrate see, and how big are they?"**

That means the count and depth of passive and long-pulse cycles: cold starts from −40 °C, coolant warm-up, sustained full-power events. These are what AQG 324's thermal shock and PCmin tests represent ([[AQG324]], [[https-ecpe-org-index-php-eid-dumpfile-f-30359-t-f-token-cbab0d6a7844bb815684bcae699892313b924ddb]]).
- **Many deep swings** (traction: daily cold starts, aggressive drive cycles, especially with heavy copper): AlN's toughness is the binding limit. **Choose Si3N4**, and make it thin. Thick copper makes AlN's risk sharply worse.
- **Few, shallow swings** (steady load, controlled coolant, thin copper): the ceramic is unlikely to crack, so **AlN's conductivity can win**.

For a high-power SiC traction module the answer is almost always "many deep swings", so Si3N4.

## Caveats and gaps
- No source compares **AlN AMB and Si3N4 AMB at equal and optimized thicknesses** on both Rth and cycling life. The Rth parity datum is Rogers' Si3N4 AMB vs AlN *DBC*.
- No full module Rth breakdown, so the share of total Rth from the ceramic layer isn't sourced.
- No partial-discharge or insulation data for AlN AMB at reduced thickness.
- The 140 W/m·K, 10.5 MPa·m^0.5 Si3N4 is a lab material, not necessarily commercial. If it were available, it would weaken the thermal engineer's case further.

## Connections
- [[ActiveMetalBrazing]] — both options are AMB substrates
- [[ThermalCyclingReliability]] — cracking failure mode and cycling data
- [[stress-localization-and-why-si3n4-over-al2o3]] — companion synthesis on why toughness decides
- [[heavy-copper-on-thin-ceramic-benefits-and-cycling-risk]] — thin-ceramic and heavy-copper levers
- [[dbc-to-amb-die-attach-impact]] — earlier customer synthesis; thin-tile point
- [[AQG324]] — the tests that represent the mission-profile swings
