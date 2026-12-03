

**Detailed Project Outline**

**How Air Quality Affects the Nose's Microbial Community**

\[Adanna Chiori — capstone team project (team of five); full final report available on request \]  \|  \[BIOT 670I\]

University of Maryland Global Campus  •  Project Mentor: faculty mentor  •  9/1/2026

# **1\. Project Goal and Objectives**

The goal of this project is to investigate whether and how ambient air quality shapes the composition and diversity of the human nasal microbial community. The nasal cavity is the first point of contact between inhaled air and the respiratory tract's microbiome, making it a sensitive and biologically meaningful site for studying environmental exposure effects. This project is designed to characterize nasal bacterial community structure across varying air quality conditions and to determine whether specific pollutant exposures (e.g., particulate matter, nitrogen dioxide, ozone, or volatile organic compounds) are associated with measurable shifts in microbial diversity or the relative abundance of specific bacterial taxa.

The team's specific objectives are to:

* Characterise the baseline composition of the nasal microbiome across a defined study population using 16S rRNA gene sequencing.

* Pair individual or regional nasal microbiome samples with corresponding short-term and/or seasonal air quality exposure data.

* Statistically evaluate associations between air quality metrics and nasal microbial alpha diversity (richness/evenness) and beta diversity (community composition).

* Identify specific bacterial genera whose relative abundance shifts in association with air pollutant exposure and relate these findings to prior literature on respiratory health outcomes.

* Summarise the implications of any observed relationships for respiratory health monitoring or future intervention research.

# **2\. Project Background**

Prior research demonstrates active, ongoing interest in the air quality–nasal microbiome relationship. A 2024 randomised crossover trial found that short-term traffic-related air pollution exposure significantly increased nasal microbial richness and diversity in healthy young adults, with enrichment of Firmicutes, Bacteroidota, and Actinobacteriota. A nasal microbiome-wide association study of adolescents (Project Viva cohort) linked short- and medium-term PM2.5, NO2, and temperature exposure to shifts in over a dozen bacterial genera, several also tied to wheezing, hay fever, and lung function; NO2 was negatively associated with Staphylococcus and Corynebacterium abundance. A Milan-based pediatric study (MAPS MI) similarly found that seasonal black carbon and VOC exposure reshaped children's nasal microbiota, with winter exposure reducing diversity and favoring Moraxella dominance.

Collectively, this work establishes that the nasal microbiome is environmentally responsive and may serve as an early biomarker of pollution exposure and a possible mediator of pollution-related respiratory disease risk. This project fits into the mentor's broader research strategy of characterizing environment–microbiome–health interactions, contributing exploratory, hypothesis-generating data toward larger, longitudinal studies on air quality and respiratory microbiome health.

# **3\. Updated Objectives, Research Approach, Tools, and Anticipated Challenges**

***Updated Objectives***

Following the Kickoff Meeting, the team refined its objectives toward a feasible, well-scoped pilot study: comparing nasal microbiome composition across two or more defined air quality exposure groups (e.g., high-traffic urban vs. low-traffic/green-space locations, or seasonal high- vs. low-pollution periods) rather than a full longitudinal cohort design, given the team's timeline. This mirrors the crossover and cohort designs used in the literature above.

***Research Required and Methodology***

* Recruit or identify a study population (subject to any human-subjects/IRB requirements applicable to the course) and obtain nasal swab samples, or identify an existing de-identified/public microbiome dataset paired with geographic or temporal metadata suitable for secondary analysis.

* Obtain matched air quality data (PM2.5, NO2, O3, and/or VOC indices) from a public monitoring source such as the U.S. EPA AirNow network or a comparable regional monitoring authority.

* Extract and sequence the 16S rRNA gene (V1–V3 or V3–V4 region) from nasal samples, or process existing sequence data if using a secondary dataset.

* Process sequencing output using a standard bioinformatics pipeline (e.g., QIIME2 or DADA2) to generate taxonomic assignments and diversity metrics.

* Apply statistical models (e.g., regression adjusted for confounders, false-discovery-rate correction) to test associations between air quality exposure and alpha/beta diversity and genus-level abundance, following the analytic approach used in the Project Viva nasal microbiome study.


***Tools and Resources***

* 16S rRNA sequencing services (university lab or external sequencing partner)

* Bioinformatics software: QIIME2 or DADA2 for sequence processing; R or Python (with packages such as phyloseq, vegan, or scikit-bio) for statistical analysis and visualization

* Public air quality data sources: U.S. EPA AirNow, local/regional air monitoring agencies

* Reference literature and prior datasets (e.g., Project Viva, MAPS MI) to benchmark methodology and interpret findings

* UMGC library databases and the mentor's guidance for methodological and domain expertise

***Anticipated Problems***

* Sample size/access: securing enough nasal samples (or an adequate secondary dataset) in time may be difficult; contingency options will be discussed with the mentor.

* Confounding variables: smoking status, recent illness, indoor air quality, and seasonal allergies can independently affect the nasal microbiome and must be documented.

* Timeline risk: external sequencing turnaround can cause delays; buffer time is built into the schedule below.

* Ethics/privacy: any biological sample or personal exposure data collection must follow applicable ethical guidelines and course requirements before collection begins.

# **4\. Team Roles and Work Distribution**

Project work has been divided into three sub-projects reflecting distinct skill areas, with all team members sharing responsibility for client coordination and final reporting so that involvement remains equitable across the team.

| Team Member | Sub-Project / Component | Key Tasks |
| :---- | :---- | :---- |
| Team member | Literature Review  | Review existing nasal microbiome/air pollution studies; identify and validate air quality data sources (PM2.5, NO2, O3, VOC indices); draft background section |
| Team member |  Air Quality Data Sourcing | Retrieve historical PM2.5, PM10, and NO2 data from EPA AQS/AirData; clean monitoring records; define exposure windows; match pollution measurements to sample locations and dates |
| Adanna | Laboratory Coordination & Data set Management | Coordinate nasal swab collection protocol; liaise with sequencing lab/partner; manage chain-of-custody for samples; draft methods section identify the sequencing datasets, clean it, and prepare it to be integrated with the air quality data |
| Team member | Bioinformatics Processing  | Process 16S rRNA sequencing output; run diversity and compositional analyses; correlate microbial community shifts with air quality categories; draft results section |
| Team member | Statistical Analysis and Visualization | Run alpha/beta diversity and genus-level abundance models against air quality exposure; produce figures/tables; draft results section. |
| All Team Members | Client Coordination & Reporting | Attend mentor meetings with the mentor; maintain shared documentation; co-author final report, conclusions, and presentation |

# **5\. Timeline**

| Week | Course milestone | Planned project activities and deliverables |
| :---- | :---- | :---- |
| Week 1 | Project Selection and Kickoff Preparation | Review the project requirements, select a project of choice, and prepare questions for the mentor. |
| Week 2 | Kickoff Meeting and Capstone Planning | Meet with the mentor to confirm the project scope, research goals, data sources, methods, and team responsibilities. |
| Week 3 | Detailed Project Outline | Complete and submit the Detailed Project Outline. Begin searching for nasal microbiome and air-quality data. |
| Week 4 | Dataset Evaluation and Preliminary Data Acquisition | Review available microbiome datasets and select the most suitable one. Begin collecting PM2.5, PM10, and NO2 data. |
| Week 5 | Project Status Presentation | Present the team's progress, selected datasets, proposed methods, challenges, and next steps. Use feedback to update the project plan. |
| Week 6 | Data Collection and Processing | Download and clean the microbiome and air-quality data. Begin matching samples with pollution measurements by location and date. |
| Week 7 | Bioinformatics and Data Integration | Process the sequencing data using QIIME 2\. Perform quality control, denoising, chimera removal, and taxonomic classification. |
| Week 8 | Individual Contributions | Submit the Individual Contribution assignment. Complete data processing and begin exploring microbial diversity and pollution patterns. |
| Week 9 | Statistical Analysis and Report Integration | Combine the team's work and analyze alpha diversity, beta diversity, community composition, and pollution-associated taxa. |
| Week 10 | Results Interpretation and Final Report Drafting | Complete the analysis, create figures and tables, interpret the results, and continue writing the final report. |
| Week 11 | Final Report Submission and Presentation Preparation | Review, edit, and submit the Final Report. Complete the presentation slides and practice the team presentation. |
| Week 12 | Final Project Presentation | Present the project's background, methods, results, limitations, and conclusions. Submit the final presentation and peer evaluations. |

# 

# **Laboratory Coordination & Dataset Management (In Progress: Subject to Change and Review)**

# **Introduction and Rationale**

# The nasal microbiome is only as informative as the samples and metadata used to characterize it. Before any diversity metric or taxonomic association can be computed, a project must first establish that its specimens were collected consistently, sequenced by a qualified partner, and traceable from collection through analysis. This section describes the laboratory coordination and dataset management component of the project, for which Adanna Chiori is responsible. Its purpose is to ensure that nasal-swab specimens — or, if a primary collection is not feasible within the course timeline, a secondary microbiome dataset selected in their place — arrive at the bioinformatics stage in a form that supports reliable downstream diversity and abundance analysis, and that can be merged cleanly with the air-quality exposure data assembled by the Air Quality Data Sourcing sub-project.

# This work is foundational rather than incidental. Errors introduced at the point of collection or in sample record-keeping propagate through every later stage of the pipeline: a mislabeled swab, an undocumented storage lapse, or an incomplete exposure timestamp cannot be corrected once sequencing has occurred. Consequently, the standards established here directly determine whether the associations the team ultimately reports between air-quality exposure and nasal microbial community structure can be trusted.

# **Nasal-Swab Collection Protocol**

# Where primary sample collection is used, a standardized nasal-swab protocol will be finalized and documented before any specimens are gathered. This includes the swab type and collection technique (to ensure comparable sampling depth and anatomical site across participants), storage and transport conditions (temperature, medium, and maximum holding time before extraction), and a consistent sample-labeling convention that encodes participant or site identifiers without exposing personally identifying information. Standardizing these parameters is consistent with the approach used in prior nasal-microbiome and air-pollution studies, where collection consistency was a precondition for detecting genus-level shifts associated with pollutant exposure.

# If the team instead adopts an existing de-identified or public microbiome dataset for secondary analysis — the option the team is currently favoring, given the timeline constraints of the course — the original collection protocol used to generate that dataset will be documented in detail rather than re-created. This documentation matters because differences in swab type, collection site, or storage conditions between studies can introduce technical variation that is difficult to distinguish from true biological variation driven by air-quality exposure; recording these details allows the team to assess, and where necessary caveat, how directly the secondary dataset's methodology maps onto the study designs described in the literature reviewed for this project.

# **Sequencing Partner Coordination and 16S rRNA Methodology**

# A second core responsibility is identifying and liaising with a sequencing lab or partner capable of processing the 16S rRNA gene, targeting the V1–V3 or V3–V4 hypervariable regions consistent with the methodology used in the Project Viva nasal-microbiome study and the traffic-pollution crossover trial reviewed in the project background. Coordination with this partner involves confirming turnaround time (which directly affects the buffer time built into the team's schedule), sample submission requirements (minimum input material, packaging, and chain-of-custody documentation expected on receipt), and the format in which sequence data will be delivered, so that the Bioinformatics Processing sub-project can plan its QIIME2 or DADA2 workflow around a known data structure. Where a secondary dataset is used in place of new sequencing, this role shifts to identifying the sequencing methodology already applied to that dataset and confirming that raw or processed sequence files are accessible in a format the team's pipeline can ingest.

# **Chain-of-Custody and Data Integrity**

# To support reproducibility and satisfy course expectations around biological sample handling, a chain-of-custody log will be established and maintained for every sample or dataset record. At minimum, this log records the collection date and location (or, for secondary data, the acquisition date and source), the personnel or process responsible for handling the sample at each stage, and the storage conditions under which it was kept prior to sequencing. This record serves two purposes: it provides an audit trail that can be reviewed if unexpected results arise during bioinformatics or statistical analysis, and it generates the structured metadata — particularly collection date and location — that the Air Quality Data Sourcing sub-project needs in order to match each sample to the correct exposure window.

# **Secondary Dataset Identification and Cleaning**

# In parallel with laboratory coordination, candidate nasal-microbiome datasets from public repositories or prior lab-generated collections are being evaluated for suitability. Evaluation criteria include the completeness of associated geographic and temporal metadata (without which samples cannot be paired with air-quality exposure data), the sequencing region and depth used, and the availability of raw or minimally processed sequence files rather than pre-aggregated summary statistics. Once a dataset is selected, sample identifiers will be cleaned and standardized — correcting inconsistent naming, removing duplicate or incomplete records, and harmonizing date and location fields — so that each microbiome record can be joined directly to the corresponding air-quality record on a shared key. This cleaned, merge-ready dataset is the direct input to both the Bioinformatics Processing and Statistical Analysis sub-projects.

# **Anticipated Challenges**

# Several challenges are anticipated in this component of the project. Securing an adequate number of nasal samples, or an adequate secondary dataset, within the course timeline may prove difficult, and contingency options — including a smaller comparison design or a fully secondary-data approach — will be discussed with the mentor if recruitment or dataset access falls short. Confounding variables such as smoking status, recent respiratory illness, indoor air quality, and seasonal allergies can independently shift nasal microbial composition and must be documented for every sample or participant record so they can later be adjusted for statistically. External sequencing turnaround time introduces schedule risk, which the team has addressed by building buffer time into the project timeline. Finally, any collection of biological samples or personal exposure data must follow applicable ethical guidelines and course human-subjects requirements before collection begins, and this approval process will be initiated as early as possible to avoid delaying downstream work.

# **Conclusion and Integration with Team Workstreams**

# The laboratory coordination and dataset management component does not produce a final result on its own, but it determines whether every later result the team produces can be trusted. A verified sample set or cleaned secondary dataset, a confirmed sequencing partner, and a complete chain-of-custody record feed directly into the Bioinformatics Processing sub-project, where sequence data is converted into diversity and compositional metrics, and from there into the Statistical Analysis and Visualisation sub-project, where those metrics are tested against air-quality exposure. The shared sample identifiers and metadata established here are what allow the microbiome and air-quality datasets to be merged at the integration checkpoint the team has built into its workflow, making this coordination work a prerequisite — rather than a parallel track — for the rest of the project's analysis.

# 

# **6\. Confidentiality Note**

No commercially sensitive information or materials subject to a CDA/NDA are currently anticipated. Should the mentor identify proprietary data sources or unpublished methods during the project, the team will acknowledge that agreement explicitly here and handle the material accordingly.

# 

# **References**

Mariani, J., Favero, C., Spinazzè, A., Cavallo, D. M., Carugno, M., Motta, V., Bonzini, M., Cattaneo, A., Pesatori, A. C., & Bollati, V. (2020). Nasal microbiota modifies the effects of particulate air pollution on plasma extracellular vesicles. International Journal of Environmental Research and Public Health, 17(2), 611\.

Perez-Garcia, J., Bozack, A. K., Rifas-Shiman, S. L., Zhou, Y., Sordillo, J., Coull, B., Luttmann-Gibson, H., Schwartz, J., Hivert, M.-F., Oken, E., Gold, D. R., & Cardenas, A. (2026). The nasal microbiome and associations with environmental exposures and respiratory health. Allergy. https\://doi.org/10.1111/all.70089

\[Author(s) TBD\]. (2025). Short-term personal exposure to multiple air pollutants affects nasal microbiota in school-age children. Science of the Total Environment. As reported in: Air pollution reshapes children's nasal microbiome and reduces diversity in winter. News-Medical.

\[Author(s) TBD\]. (2025). Effects of short-term traffic-related air pollution exposure on nasal microbiome in young healthy adults: A randomized crossover controlled trial. \[Journal name TBD\].
