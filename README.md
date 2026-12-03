# How Air Quality Affects the Nose's Microbial Community

**Capstone project (BIOT 670I), M.S. Biotechnology (Bioinformatics), University of Maryland Global Campus — September 2026.**

A team research-design project investigating whether ambient air quality shapes the composition and diversity of the human nasal microbial community — and whether specific pollutant exposures (particulate matter, nitrogen dioxide, ozone, volatile organic compounds) are associated with measurable shifts in microbial diversity or in the relative abundance of particular bacterial genera.

## The project

The nasal cavity is the first point of contact between inhaled air and the respiratory tract's microbiome, which makes it a sensitive site for studying environmental exposure. Building on published work — including a randomised crossover trial of traffic-related pollution exposure and the Project Viva nasal microbiome-wide association study — the team designed a feasible pilot study: comparing nasal microbiome composition across defined air-quality exposure groups, pairing 16S rRNA microbiome data with matched air-quality exposure data, and testing associations with alpha diversity, beta diversity, and genus-level abundance.

## Team

Adanna Chiori — capstone team project (team of five), BIOT 670I, University of Maryland Global Campus.

*The team's full final report is available on request.*

Work was divided into sub-projects: literature review; air quality data sourcing (EPA AQS/AirData retrieval and exposure matching); laboratory coordination & dataset management; bioinformatics processing; and statistical analysis & visualisation — with client coordination and final reporting shared by all five members.

## My component

My sub-project was **Laboratory Coordination & Dataset Management**: the sample-handling and data-integrity foundation the rest of the analysis depends on — nasal-swab collection protocol, sequencing-partner coordination, chain-of-custody records, and identification, cleaning, and standardisation of the sequencing dataset so it could be merged with the air-quality data. It is written up in [`adanna-subproject.md`](adanna-subproject.md), drawn from the project outline in this repository ([`project-outline.md`](project-outline.md)).

## Status and honesty notes

- **The project is complete.** The team's final report is dated 27 October 2026. As executed, the study pivoted from primary sample collection to a **secondary-data study**: nasal microbiome data from NCBI BioProject PRJNA605856 (194 anterior-nares samples from Division I collegiate athletes) paired with U.S. EPA air-quality data (PM2.5, PM10, NO2; 2017–2018), analysed across same-day, 7-day and 30-day exposure windows.
- **Headline result, as the report states it:** across the 170 samples in the final analysis, no statistically supported association was found between thirty-day air quality and nasal microbial diversity or composition. Staphylococcus (29.9%) and Corynebacterium (19.9%) were the dominant genera.
- The bioinformatics-processing sub-project **did run** QIIME 2 with DADA2 (7,744 ASVs) — executed by the team's bioinformatics lead; statistical modelling was done in Python by the statistics lead. Those tools are the **team's** work, credited as such — **they are not presented as my hands-on skills**. phyloseq, named in the original plan, was not used in the final analysis.
- This repository holds the team's **detailed project outline** (design and plan, dated 1 September 2026) and my sub-project write-up. The final report itself is a team course document and is not reproduced here.
- This is a group project; the outline is a team document, co-authored by all five team members under faculty mentorship, and is shared here as coursework.

## About me

Adanna Chiori — bioinformatics and health data professional, PMP®-certified, based in London, Ontario, Canada.

- Portfolio: https://adanna-chiori.intentcycle1.chatgpt.site/
- LinkedIn: https://www.linkedin.com/in/adannachiori
