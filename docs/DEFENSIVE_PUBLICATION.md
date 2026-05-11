# Defensive Publication — Intact Biogenic Silica Frustule Phononic Metamaterial Composite for Structural Vibration Damping

**Author:** Khai Bustos, Wichita, Kansas
**Original draft date:** April 2026
**Public release date:** May 11, 2026
**Status:** Defensive publication. Not a patent claim. Released under Apache License 2.0.

> This document is the public version of a provisional-patent-style writeup. By publishing it openly, I am establishing it as prior art so the underlying ideas remain available to anyone who wants to build on them.

---

## Title

Intact biogenic silica frustule phononic metamaterial composite for structural vibration damping, with embodiments for lithium-sulfur battery enclosures, electric vehicle drivetrain mounts, airframe skin panels, marine propulsion module housings, and tuned damping elements for rotating machinery.

## Field

This relates to vibration-damping composite materials. More specifically, it relates to a structural composite in which intact biogenic silica frustules, derived from diatom microalgae, are embedded in a polymer matrix, wherein the periodic and hierarchical nanoscale pore architecture of those frustules functions as a phononic metamaterial that attenuates structure-borne vibration over one or more frequency bands. It also relates to embodiments of that composite as an enclosure for electrochemical cells, a drivetrain mount for an electric vehicle, an airframe skin panel, a marine propulsion module housing, and a tuned damping element for rotating machinery.

## Background

Structure-borne vibration degrades the performance and service life of high-energy-density electrochemical cells, rotating machinery, precision instruments, and human-occupied vehicles. Existing vibration-damping approaches include viscoelastic constrained-layer dampers (3M, Sorbothane, LORD LD-400), tuned mass dampers, and active piezoelectric cancellation. Each imposes mass, cost, or complexity penalties.

**Phononic metamaterials** — engineered periodic structures with elastic-wave band gaps — have been extensively studied (Maldovan, *Nature Materials*, 2013; Lu et al., *Materials Today*, 2009; Deymier, *Acoustic Metamaterials and Phononic Crystals*, Springer, 2013). The catch is that synthetic phononic-crystal fabrication at the nm-to-μm scales required to damp across kHz–GHz frequency bands is expensive and does not scale to structural panels.

**Diatom microalgae** deposit silica cell walls — frustules — with species-characteristic, periodic, nanoscale pore arrays. Typical primary pore diameters span 20–500 nm; secondary pores span 2–50 nm. Many species exhibit hierarchical pore-size distributions in a single frustule, which would naturally produce overlapping phononic band gaps across a very wide frequency range.

Prior composite work using diatomaceous earth (Patel et al., 2015) uses crushed frustule fragments and treats the silica purely as an inert reinforcing filler. The intact-vs-crushed distinction is the inventive piece here.

## Summary of the concept

A composite material comprising:

- A polymer matrix.
- A plurality of **intact** biogenic silica frustules from one or more species of diatom microalgae, embedded at a volume fraction of **10–45%**.
- The frustules retain the periodic pore architecture as originally deposited by the diatom.

Predicted property: the composite should exhibit a loss factor (tan δ) at 25 °C that exceeds the loss factor of the neat polymer matrix by at least a factor of 2 over at least one frequency band between 100 Hz and 100 kHz.

### Embodiments

1. **Enclosure for electrochemical cells**, wall thickness 0.5–5 mm. Provides mechanical containment, polysulfide capture (when paired with a Li–S cell), and damping of structure-borne vibration that would otherwise degrade cell interfaces.
2. **Electric-vehicle drive-motor mount**, positioned between the motor housing and the unibody, simultaneously structural (handling ≥50 N·m reaction torque) and damping across the 500 Hz–20 kHz band where electric-motor magnetostrictive noise is most objectionable.
3. **Airframe skin panel** for an aerospace vehicle, with one or more outer fiber-reinforced plies and a frustule-composite core layer.
4. **Marine propulsion module housing**, enclosing electric motors, power electronics, and optionally a Li–S battery pack, in thermal communication with seawater via a sealed conductive interface, with a hot-swap mechanical interface.
5. **Tuned damping element** for wind-turbine nacelle bearings, industrial pumps, or precision optical-equipment isolators, fabricated and tuned to a resonance frequency of the host system.

### Fabrication

1. Cultivate selected diatom species in a photobioreactor under controlled conditions.
2. Harvest biomass.
3. Separate **intact** frustules from fragmented frustules and organic matter by density-gradient centrifugation.
4. Calcine the intact frustules at a ramp rate **not exceeding 5 °C/min** to a peak temperature of **450–600 °C** to remove residual organic content while preserving frustule silica pore geometry.
5. Incorporate calcined intact frustules into a liquid-state polymer resin at 10–45% volume fraction.
6. Cure.

Species selection drives band-gap frequency:

- **1 kHz – 100 kHz damping:** *Coscinodiscus* (primary pores 200–500 nm), *Thalassiosira* (primary pores ~100–200 nm).
- **100 Hz – 1 kHz damping:** larger-frustule species (*Ethmodiscus*, *Arachnoidiscus*) or species blends with hierarchical distributions.

## What I think is the inventive piece

Each individual component above exists somewhere in the literature. The piece I have not been able to find is the **specific combination**:

- (a) **intact** (non-crushed, non-fragmented) frustule geometry as the **functional active element** of a phononic metamaterial composite (not as an inert filler);
- (b) at volume loadings **10–45%**;
- (c) with the calcination process specifically tuned (≤5 °C/min ramp, 450–600 °C peak) to preserve the pore architecture;
- (d) where species selection or species blending is the design parameter for choosing the damping band.

If that combination is already published, this defensive publication is harmless. If it is not, this document keeps it in the open.

## A cheap, falsifiable experiment

DMA (ASTM E756 or ASTM D5992) sweep on:

- a neat epoxy specimen,
- the same epoxy at 25% volume loading with intact *Coscinodiscus* frustules (the easiest species to source intact),
- the same epoxy at 25% volume loading with **crushed** diatomaceous earth at matched mass loading.

If the intact-frustule specimen shows ≥2× loss factor improvement over the neat in any band 100 Hz – 100 kHz, *and* shows a meaningful improvement over the crushed-frustule specimen, the hypothesis has legs. If the intact and crushed specimens look the same, the geometry hypothesis fails and the inventive step collapses.

That experiment is well under $1,000 in consumables at a university with an existing DMA rig.

## Concept-level claim language

For people who want the claim-style version. These are not legal claims; they are how I had written it up.

**Concept 1.** A composite material comprising a polymer matrix and a plurality of intact biogenic silica frustules from one or more species of diatom microalgae, embedded at a volume fraction of 10–45%, wherein said frustules retain the periodic pore architecture as originally deposited by the diatom, and wherein the composite exhibits a loss factor (tan δ) at 25 °C exceeding that of the polymer matrix alone by a factor of at least 2 over at least one frequency band between 100 Hz and 100 kHz.

**Concept 2.** Concept 1, where the frustules are selected from *Coscinodiscus*, *Thalassiosira*, *Aulacoseira*, *Pinnularia*, *Cyclotella*, or combinations, with mean primary pore diameter 20–500 nm.

**Concept 3.** Concept 1, where the frustules exhibit a hierarchical pore architecture: primary pores 50–500 nm and secondary pores 2–50 nm.

**Concept 4.** The intact frustules are produced by photobioreactor cultivation, density-gradient centrifugation separation, and calcination at ≤5 °C/min ramp to 450–600 °C peak.

**Concept 5.** An enclosure for electrochemical cells fabricated from the composite of concept 1.

**Concept 6.** Concept 5 paired with Li–S cells using intact frustule cathode hosts (see KBattery defensive publication), where the enclosure walls provide a secondary polysulfide confinement region.

**Concept 7.** An EV motor mount fabricated from the composite of concept 1, configured for ≥50 N·m reaction torque, damping 500 Hz–20 kHz.

**Concept 8.** A marine propulsion module housing fabricated from the composite, with seawater thermal coupling and a hot-swap mechanical interface.

**Concept 9.** An aerospace airframe panel with outer fiber-reinforced plies and a frustule-composite core layer.

**Concept 10.** A tuned damping element for wind-turbine nacelle bearings, industrial pumps, or precision optical isolators, tuned to a resonance frequency of the host system.

**Concept 11.** A method of damping structure-borne vibration by placing the composite of concept 1 in mechanical contact with a vibrating element, where vibrational energy is attenuated by the phononic band-gap structure arising from the periodic pore architecture of the intact frustules.

**Concept 12.** Concept 1 with additional fiber reinforcements (carbon, aramid, glass, basalt, UHMWPE) embedded in the matrix alongside the frustules.

## Prior art I am aware of

- **Maldovan, *Nature Materials*, 2013** — Sound and heat revolutions in phononics.
- **Lu et al., *Materials Today*, 2009** — Phononic crystals and acoustic metamaterials.
- **Deymier (ed.), Springer, 2013** — *Acoustic Metamaterials and Phononic Crystals*.
- **Patel et al., 2015** — Diatomaceous earth as a structural reinforcing filler in composites. Crushed frustule, treated as inert filler.
- **MIT phononic research group** — synthetic phononic crystals.
- **Sandia 'Megasonic'** patents — phononic-crystal damping.
- Standard viscoelastic-damping references for Sorbothane, LORD LD-400, 3M ISO products.

## Loopholes I did not close

If I had filed this as a real patent, the loopholes a competent examiner or competitor would exploit include:

- The 10–45% volume-fraction range is a typical filler range. Without a tan δ improvement claim tied to a frequency band, the range alone is not novel.
- "Intact frustule" needs a measurable definition. A definition based on aspect ratio preservation or BET pore-size-distribution preservation would be tighter than the qualitative "intact."
- The calcination range (≤5 °C/min, 450–600 °C) is borrowed from existing diatomite calcination practice. A novel piece would be a specific ramp/hold profile producing a measurable difference in pore preservation.

## Related work in my portfolio

- **KBattery** — intact frustule + TiO₂ Li–S cathode host (see [github.com/KhaiB10/KBattery](https://github.com/KhaiB10/KBattery)). The phononic-damping composite of this document and the cathode host of KBattery share the "intact frustule geometry is the functional element" intuition, but address different physics (mechanical damping vs. electrochemical sulfur containment).

## License

Released under the Apache License 2.0. See `LICENSE` in the repo root.

## Citation

If you use this document, please cite as:

> Bustos, K. (2026). *Defensive Publication — Intact Biogenic Silica Frustule Phononic Metamaterial Composite for Structural Vibration Damping.* GitHub: KhaiB10/frustule-phononic-damping. Released under Apache License 2.0.
