# Charge-Packet Inchworm Electrosorption Stack for Short-Chain PFAS Focusing and On-Site Destruction

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Nanomaterials](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=nanomaterials)

---

### Why We Invented This Technology
About 197 million Americans have PFAS in their tap water (EWG tally, November 2026), and many more people worldwide do too. PFAS exposure is linked to kidney and testicular cancer, weakened vaccine response and raised cholesterol. Short-chain PFAS are the weak spot of the granular and block carbon filters most households and small utilities can afford, leaving costly, water-wasting reverse osmosis as the main alternative. If nothing changes, low-income households and small rural systems stay exposed for decades while the spent filter media becomes a second waste problem. Two 2026 advances open a window: a Flinders University molecular nano-cage that traps short-chain PFAS by making them cluster inside its cavity (Angewandte Chemie International Edition, February 2026; 98% removal in model tap water, lab only, on a silica composite that is only about 1% cage), and a 'concentrate-and-destroy' engineered carbon-felt sorbent paired with photochemical degradation (Advanced Science, June 2026; over 96% removal across 27 PFAS in real wastewater, surface water and groundwater, not yet drinking water). Neither has been shown as a cheap, regenerable drinking-water device, so that gap is the problem to solve.

### The Innovation
## Abstract
A point-of-use polishing cartridge is disclosed in which a stack of electrically isolated activated-carbon-felt layers captures short-chain and ultrashort-chain PFAS passively during tap use. During idle hours a single cathodic "charge packet" is stepped layer to layer under a trickle flow, like an inchworm robot's gait. Each step releases PFAS from one layer and re-adsorbs it on the next, so the whole bed's load is focused onto a small terminal trap. The trap then serves as the cathode of a thin-gap boron-doped-diamond cell, and the same current releases, transports and oxidises the PFAS. Selectivity comes from wave speed, not sorbent chemistry, and daily cycling makes weak affinity sufficient.

## Background & Prior Work
Granular carbon and carbon-block filters lose trifluoroacetate (TFA), PFPrA and PFBA within hundreds to a few thousand bed volumes. Ion-exchange cartridges only relocate PFAS into waste.

The closest prior work is electrosorption on activated carbon felt (ACF) from the UFZ group. Saeidi et al. (2021) showed potential-dependent PFAS sorption. Zhou et al. (2022) reported TFA Kd of 840 ± 80 L/kg in tap water on defunctionalised ACF, with at least 87% electro-assisted desorption below 1.1 V. A 2026 UFZ study coupled whole-bed electrosorption of PFBA (enrichment factor 14.2) with separate BDD oxidation. Su's group paired redox-copolymer electrodes with BDD counter electrodes, and combined redox-electrodialysis with electrosorption.

All of these swing the entire bed at once, so enrichment is limited to roughly one bed void volume per cycle. Travelling-wave cycling-zone adsorption (thermal or pH waves) and Oren and Soffer's electrochemical parametric pumping are old principles. The search found neither applied as an electrode-addressed sorption wave for PFAS.

## Competitive Landscape & Strategic Edge
Under-sink reverse osmosis dominates short-chain removal, but it wastes water, strips minerals and sends PFAS to the sewer. Selective resins (Purolite, DuPont), cyclodextrin sorbents (Cyclopure) and carbon blocks are single-use for ultrashort chains. Electrochemical destruction vendors target concentrated industrial streams at plant scale.

The shared blind spot is the assumption that a cartridge must have high affinity and long life. Inverting it changes the design problem: with daily regeneration, a sorbent needs to hold only about one day of water, which unmodified carbon felt can already do for TFA according to the Zhou data. The second blind spot is treating regeneration as a whole-bed event. A moving, localised regeneration zone concentrates far more strongly than a whole-bed swing and needs no eluent, pump or membrane.

## Core Concept
**Architecture.** The cartridge sits downstream of a standard carbon block, which removes chlorine, natural organic matter and long-chain PFAS. All components are existing materials.

- **Stack:** N = 20 ACF felt discs, about 5 g each (about 250 g/m², 2–3 mm thick, 200 cm² face area), separated by 1 mm polypropylene mesh. Pitch δ ≈ 4 mm; total 100 g carbon; pore volume V_p ≈ 60 mL per pitch, 1.2 L in all.
- **Wiring:** each disc has a graphite-foil or titanium lead to a MOSFET half-bridge, which connects it to a common rail, a negative rail (ΔV = 0.6–1.0 V below common), or leaves it floating.
- **Flow path:** water passes through the discs in series. A product tee follows disc 20. A drain branch off the tee holds the trap (two 5 g ACF discs), a capillary restrictor and one solenoid valve.
- **Destruction cell:** the trap faces a 10 cm² BDD-on-niobium mesh anode (or Magnéli-phase Ti4O7) across a 2 mm gap.
- **Electronics:** a microcontroller, per-layer current sensing and one turbine flow sensor.

**Service (passive).** All discs sit on the common rail, unpolarised. Solute retardation is R = 1 + ρ_b·K/ε, with ρ_b ≈ 0.083 kg/L and ε ≈ 0.9. Taking K_hold = 840 L/kg for TFA (the Zhou et al. value at mg/L; trace-level K must be measured) gives R_hold ≈ 78. A 20 L/day draw is 16.7 pore volumes, so the TFA front advances about 21% of the bed (about 4 discs) per day. Inorganic anions saturate their sites and pass, so minerals are retained in the water.

**Idle sweep (inchworm gait).** When flow has been zero for a set period, the controller opens the drain solenoid. Line pressure drives a sweep flow Q_s of 10–20 mL/min through the restrictor. One disc at a time is switched to the negative rail, a "one-cold" pattern.

- The cathodic disc drops below its point of zero charge, and local oxygen reduction raises pH. Anion affinity collapses to K_low (design target ≤ 11–30 L/kg, R_low ≈ 2–4).
- The other 19 discs act as the counter electrode, each shifting only about +ΔV/19 ≈ +30 mV. No membrane or dedicated counter electrode is needed.
- Released PFAS is carried one pitch downstream and re-adsorbs on the next disc, which is still in the hold state. Péclet number u·δ/D ≈ (8×10⁻⁶ m/s × 4×10⁻³ m)/10⁻⁹ m²/s ≈ 33, so back-diffusion is negligible.
- The packet then hands off. Disc i+1 goes negative as disc i returns to common. The charge Q* = m·C·ΔV ≈ 5 g × 70 F/g × 0.6 V ≈ 210 C (2.2 meq) moves through the driver, and the compensating cations shuttle one pitch through the pore water. After a one-time priming (about 0.45 L of 5 meq/L water) the wave therefore needs no net salt supply.

**Kinematic selectivity.** Each step is gated on sweep volume, V_step = β·R_low·V_p with β ≈ 1.5. The wave therefore travels slower than a species in the release state and faster than one in the hold state:

u/R_hold < u_wave < u/R_low.

- Species meeting this condition (short-chain PFAS, and partly nitrate) pile up at the wave front and arrive at the trap.
- Salts, with R ≈ 1 in both states, outrun the wave and leave unconcentrated.
- Organic matter and long-chain PFAS, strongly sorbed in both states, are left behind.

For R_low = 2, V_step = 180 mL. Twenty steps use 3.6 L, taking 3–6 h. Recovery is about 85%, and the drain water ahead of the band carries no focused PFAS. One day's 20 L is focused into the trap's roughly 50–100 mL void, a volumetric factor of about 200–400, against 14–45 reported for whole-bed swings.

**Proprioceptive control.**
1. Coulomb-count each hand-off, and advance only when at least 0.9 Q* has transferred and V_step has passed. This is stance confirmation before the next stride.
2. If the faucet opens, close the drain, freeze the packet, and dead-reckon band position as Δx = V_service/(R_hold·V_p) discs.
3. Guard-zone rule: no band may remain within G = 6 discs of the product tee when the sweep ends. Otherwise the sweep resumes at the next idle period.
4. Track each disc's hand-off charge and time constant as a fouling and scaling indicator, and signal replacement when capacitance falls 30%.

**Trap destruction.** After the sweep the drain closes, leaving the trap stagnant. A DC current of 0.1–0.2 A (10–20 mA/cm²) is driven between the BDD anode and the trap, which is now the cathode.

- Cathodic polarisation releases the PFAS anions.
- The field in the 2 mm gap moves them towards the anode. The diffusion time, δ²/2D, is about 30 min.
- Direct anodic electron transfer mineralises them to CO2 and fluoride.

A mass-transfer-limited estimate gives k ≈ k_m·A/V ≈ 10⁻⁵ m/s × 10⁻³ m² / 5×10⁻⁵ m³ ≈ 2×10⁻⁴ s⁻¹, a half-life of about 1 h. TFA will be slower, so 8–12 h daily is allotted. Gases (about 45 mL/h H2 and 23 mL/h O2 at 0.1 A) leave through a hydrophobic vent with a carbon plug. Before the next sweep, 100 mL is purged to drain while the trap is still cathodic, removing fluoride and co-focused nitrate. Energy is under 20 Wh/day (estimate).

**Optional embodiments.**
- A multi-night conveyor, with several packets spaced at least 6 discs apart, for sorbents with a smaller switch ratio.
- A reverse-flow sweep to an inlet-side trap using a small product accumulator. This shortens band travel but adds a tank and a valve.

## Physics & Logical Feasibility
The mechanism uses only established physics:
- potential-dependent sorption of anionic PFAS on carbon (reported by UFZ);
- capacitive charging within the water stability window, at 1.0 V or less across carbon pairs;
- the travelling-wave focusing criterion of cycling-zone adsorption;
- direct anodic oxidation of perfluorocarboxylates on BDD (reported, including for short chains).

Charge and mass balance close. The PFAS load is about 20 µg/day at 1 µg/L, which needs well under 1 C of faradaic charge against more than 3,000 C applied. Wave energy is at most Q*·ΔV per step, about 1 Wh per sweep.

Critical assumptions, all unverified at trace level:
- K_hold/K_low of at least about 30 for TFA at ng–µg/L in real tap water;
- hand-off times of 5–15 min, which depend on the transient rise in pore conductivity;
- adequate TFA oxidation kinetics in the stagnant gap.

If the switch ratio is lower, the focusing condition still holds, but the wave is slower and the conveyor mode is needed.

## Implementation Readiness & Key Constraints
- **Phase 1 (6–9 months):** measure K(E) for TFA, PFPrA, PFBA and PFBS at 0.1–10 µg/L on commercial and hydrogen-defunctionalised ACF in hard, soft and nitrate-rich tap waters. Measure hand-off kinetics on a 3-disc cell.
- **Phase 2 (9–12 months):** build a 5–10 disc rig. Verify band focusing by sectioning and extracting discs with LC-MS/MS. Close the fluorine balance (fluoride plus residual PFAS) on the trap cell.
- **Phase 3 (12–18 months):** build 20-disc prototypes, run 6–12 month endurance tests, and pursue NSF/ANSI 53-type PFAS-reduction certification.

Dependencies are ACF felt lot consistency, small BDD or Ti4O7 anodes, and low-cost multi-channel drivers. Estimated cost to a certified pilot is $5–15 million, far below the ceiling. Small systems scale by paralleling modules or enlarging face area, since sweep time depends on carbon mass per unit area.

## Utility & Purpose
The device gives households, schools, clinics and small utilities a non-RO polishing stage for the PFAS fraction that carbon filters miss. That fraction is rising fastest in tap water, TFA above all. Consumables are limited to an occasional carbon stack, which is swept daily and so should carry little short-chain PFAS at disposal. The short-chain PFAS itself is mineralised on site instead of being landfilled, incinerated or sent to sewers as RO reject. The product water keeps its minerals, about 85% of feed is recovered, and no reagents are stored. Beneficiaries include private-well owners near fluorochemical or agricultural sources and small systems facing short-chain limits without capital for centralised treatment.

## Potential Applications & Impact
Direct uses:
- under-sink and countertop polishers;
- skid-mounted modules for systems of 10–500 m³/day;
- polishing after existing GAC or ion-exchange contactors;
- treatment of RO reject before discharge.

The velocity-band-pass principle is generic. Any ionisable micropollutant whose sorption switches with potential (haloacetic acids, perchlorate, some pharmaceuticals) can be selected by tuning wave speed, with no new sorbent chemistry.

As an enabling technology, the electrode-addressed sorption wave offers researchers a membrane-free, valve-free analogue of simulated-moving-bed chromatography, buildable from carbon felt and microcontrollers. It could lower the cost of trace-analyte preconcentration for monitoring. It also shifts sorbent development from maximising affinity towards maximising switchability, a different and potentially cheaper design target.

## Market/Adoption Feasibility (If Applicable)
Estimated bill of materials for a household unit is $80–150:
- 100–110 g ACF felt: $10–20;
- 10 cm² BDD mesh: $20–60 (Ti4O7 is cheaper);
- microcontroller and 22 half-bridges: about $10;
- solenoid, flow sensor, housing and power supply: about $40.

Electricity is under 10 kWh/year (estimate). Construction resembles commercial capacitive-deionisation stacks, so existing lamination and potting lines apply. The barriers are certification of destruction performance, consumer trust in an unfamiliar mechanism, and the lack of an inline PFAS sensor to prove performance. Adoption is helped by tightening short-chain and TFA limits in the EU and US and by growing restrictions on spent-cartridge disposal.

## Risk & Counterarguments
- **Switch ratio:** trace-level TFA ratios may be smaller than mg/L data suggest, which would slow the wave.
- **Scaling:** cathodic pH rise can precipitate CaCO3 in hard water. Mitigations are limited ΔV, brief anodic pulses, or anti-scalant-free softening upstream.
- **Trap loading:** nitrate co-focuses and loads the trap.
- **By-products:** BDD converts chloride to chlorate and perchlorate. The stagnant gap bounds this at a few milligrams per day to drain (worst-case estimate), but it must be measured and may favour Ti4O7.
- **Incomplete oxidation:** shorter intermediates or volatile fluorocarbons could form, so fluorine-balance closure is mandatory.
- **Carbon ageing:** oxidative ageing lowers affinity over time.
- **Interrupted sweeps:** heavy night use can interrupt sweeps, which the guard-zone rule handles.
- **Hydrogen:** venting is minor but needs certification.

## Open Questions & Future Research Directions
- What are K(E) surfaces for C2–C4 PFAS at ng/L with competing nitrate, sulfate and bicarbonate?
- How do the transient salt bolus and pH excursion in the active disc alter K_low?
- Can two packets of different speed fractionate C2, C3 and C4 species to separate traps?
- Does the trap need anodic bias during sweeps?
- Which anode minimises perchlorate while still oxidising TFA?
- Can impedance signatures of each disc infer organic loading, giving indirect breakthrough assurance?
- How does ACF lifetime depend on cycle count?

Future variants include spiral-wound stacks for municipal modules, redox-polymer-coated felts for higher switch ratios, and solar-powered units for off-grid wells.

## Novelty Threshold Justification
**Medium Novelty**: a cross-domain synthesis whose components are all known. Zhou et al. (2022) and the 2026 UFZ two-step process swing an entire ACF bed and oxidise the eluate separately. Su's group integrates redox-polymer electrosorption with BDD. US 4,900,414 steps electrode connections to make an electrophoretic travelling wave, without sorption.

New here:
1. a single conserved charge packet handed between neighbouring flow-through sorbent layers, which serve as each other's counter electrodes;
2. volume-gated wave speed as the selectivity mechanism;
3. daily low-affinity cycling with a dead-reckoned guard zone;
4. a trap that becomes the cathode of the destruction cell.

The three searches found none of these published.

## References & Prior Art Checks
- Zhou et al., J. Hazard. Mater. 436 (2022) 129051: [PubMed](https://pubmed.ncbi.nlm.nih.gov/35580494/)
- Saeidi, Kopinke, Georgi, Chem. Eng. J. 416 (2021) 129070: [ResearchGate](https://www.researchgate.net/publication/349525970_Controlling_adsorption_of_perfluoroalkyl_acids_on_activated_carbon_felt_by_means_of_electrical_potentials)
- UFZ two-step PFBA process (2026): [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S138589472600313X)
- Redox-copolymer/BDD device: [Adv. Funct. Mater.](https://onlinelibrary.wiley.com/doi/am-pdf/10.1002/adfm.202004635)
- Redox-electrodialysis with electrosorption: [Nat. Commun. 2024](https://www.nature.com/articles/s41467-024-52630-w)
- [US 4,900,414](https://patents.google.com/patent/US4900414)
- [Multicomponent cycling zone adsorption](https://www.sciencedirect.com/science/article/abs/pii/000925097687042X)
- Oren and Soffer, electrochemical parametric pumping (1978), from recall; cited in [US 11,261,109](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11261109)

**Prior art searched:**
1. "trifluoroacetic acid activated carbon felt electrosorption electro-assisted desorption potential-dependent Kd Zhou Saeidi Kopinke Georgi". Used: Zhou 2022 and Saeidi 2021. Abstracts only; no TFA Kd-versus-potential values were retrieved.
2. "traveling wave electrosorption segmented electrodes sequential potential switching focusing concentrating adsorbate column 'cycling zone' OR 'parametric pumping' capacitive PFAS". Used: US 4,900,414, US 11,261,109 and the cycling-zone paper. No PFAS or electrosorption-wave hit.
3. "integrated electrosorption and electrochemical oxidation short-chain PFAS capture release destroy single device redox polymer boron-doped diamond counter electrode". Used: the Adv. Funct. Mater., Nat. Commun. 2024 and UFZ 2026 papers.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/charge-packet-inchworm-electrosorption-stack-for-short-chain-pfas-focusing-and-on-site-destruction)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-charge-packet-inchworm-electrosorption-stack-for-short-chain-pfas-focusing-and-on-site-destruction)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-charge-packet-inchworm-electrosorption-stack-for-short-chain-pfas-focusing-and-on-site-destruction)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Charge-Packet-Inchworm-Electrosorption-Stack-for-Short-Chain-PFAS-Focusing-and-On-Site-Destruction.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Charge-Packet-Inchworm-Electrosorption-Stack-for-Short-Chain-PFAS-Focu.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Charge-Packet-Inchworm-Electrosorption-Stack-for-Short-Chain-PFAS-Fo.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/K59ybs1GAiuQwjDR5yXLjtXfIki-wfRAJyfaVnUj4oE)
- [View Implementation Guide on Arweave](https://arweave.net/YQpgUuYNmCs8lc9uZGq_XnunaqnvSHy3UyASZaTNHdA)

**Suggested Citation:**
> Unpatentable.org (2026). *Charge-Packet Inchworm Electrosorption Stack for Short-Chain PFAS Focusing and On-Site Destruction.* Defensive Publication Series.
> https://unpatentable.org/innovation/charge-packet-inchworm-electrosorption-stack-for-short-chain-pfas-focusing-and-on-site-destruction

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Nanomaterials",
  "published": "2026-12-07",
  "arweave_main_tx": "K59ybs1GAiuQwjDR5yXLjtXfIki-wfRAJyfaVnUj4oE",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "YQpgUuYNmCs8lc9uZGq_XnunaqnvSHy3UyASZaTNHdA",
  "value_unlocked": "$38B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
