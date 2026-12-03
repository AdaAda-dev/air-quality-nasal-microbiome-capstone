# My Sub-Project: Laboratory Coordination & Dataset Management

*Adanna Chiori — component write-up for "How Air Quality Affects the Nose's Microbial Community," BIOT 670I capstone, University of Maryland Global Campus, September 2026. Team: Adanna Chiori, Ayodapo Shodiya, Benjamin Hays, Luxurie Mills, Madji Lodoumgoto. Mentor: Dr. Jabbour.*

*This write-up is drawn from the team's Detailed Project Outline (see `project-outline.md` in this repository), which assigns me the Laboratory Coordination & Dataset Management sub-project.*

## Why this component matters

The nasal microbiome is only as informative as the samples and metadata used to characterise it. Before any diversity metric or taxonomic association can be computed, a project must establish that its specimens were collected consistently, sequenced by a qualified partner, and traceable from collection through analysis. My component exists to make that true — and to deliver a cleaned, merge-ready dataset that can be joined to the air-quality exposure data assembled by the Air Quality Data Sourcing sub-project.

This work is foundational rather than incidental. Errors introduced at the point of collection or in sample record-keeping propagate through every later stage: a mislabelled swab, an undocumented storage lapse, or an incomplete exposure timestamp cannot be corrected once sequencing has occurred. The standards set here determine whether the associations the team ultimately reports can be trusted.

## What the component covers

**Nasal-swab collection protocol.** Where primary collection is used, a standardised protocol is finalised and documented before any specimens are gathered: swab type and collection technique (for comparable sampling depth and anatomical site), storage and transport conditions (temperature, medium, maximum holding time before extraction), and a consistent labelling convention that encodes participant or site identifiers without exposing personally identifying information. If the team instead adopts an existing de-identified or public dataset — the option the team favoured, given the course timeline — the original collection protocol behind that dataset is documented in detail instead, because differences in swab type, collection site, or storage can introduce technical variation that is hard to distinguish from true biological variation.

**Sequencing partner coordination and 16S rRNA methodology.** Identifying and liaising with a sequencing lab or partner able to process the 16S rRNA gene (V1–V3 or V3–V4 regions, consistent with the Project Viva study and the traffic-pollution crossover trial the team reviewed). Coordination covers turnaround time (which drives the buffer built into the team schedule), sample submission requirements (minimum input material, packaging, chain-of-custody documentation on receipt), and the format in which sequence data will be delivered, so the Bioinformatics Processing sub-project can plan around a known data structure. For a secondary dataset, the role shifts to identifying the sequencing methodology already applied and confirming the raw or processed files are accessible in an ingestible format.

**Chain-of-custody and data integrity.** A chain-of-custody log for every sample or dataset record: collection date and location (or, for secondary data, acquisition date and source), who or what process handled the sample at each stage, and the storage conditions before sequencing. The log is both an audit trail — reviewable if unexpected results arise downstream — and the source of the structured metadata (particularly collection date and location) that the Air Quality Data Sourcing sub-project needs to match each sample to the correct exposure window.

**Secondary dataset identification and cleaning.** Candidate nasal-microbiome datasets from public repositories or prior lab collections are evaluated against set criteria: completeness of geographic and temporal metadata (without which samples cannot be paired with exposure data), sequencing region and depth, and availability of raw or minimally processed files rather than pre-aggregated summaries. Once a dataset is selected, sample identifiers are cleaned and standardised — inconsistent naming corrected, duplicate or incomplete records removed, date and location fields harmonised — so each microbiome record can be joined directly to its air-quality record on a shared key. This cleaned dataset is the direct input to both the Bioinformatics Processing and the Statistical Analysis sub-projects.

## Anticipated challenges

- **Sample size and access:** securing enough nasal samples — or an adequate secondary dataset — within the course timeline may be difficult; contingency options (a smaller comparison design, or a fully secondary-data approach) are to be discussed with Dr. Jabbour.
- **Confounding:** smoking status, recent respiratory illness, indoor air quality, and seasonal allergies can independently shift nasal microbial composition, and must be documented for every record so they can be adjusted for statistically.
- **Sequencing turnaround:** external lab timelines introduce schedule risk; buffer time is built into the project schedule.
- **Ethics and privacy:** any collection of biological samples or personal exposure data must follow applicable ethical guidelines and course human-subjects requirements before collection begins.

## How it connects

This component produces no final result on its own — it determines whether every later result can be trusted. A verified sample set or cleaned secondary dataset, a confirmed sequencing partner, and a complete chain-of-custody record feed the Bioinformatics Processing sub-project, and from there the Statistical Analysis & Visualisation work. The shared sample identifiers and metadata established here are what allow the microbiome and air-quality datasets to be merged at the team's integration checkpoint — making this coordination work a prerequisite, not a parallel track, for the rest of the analysis.
