# *Trachurus trachurus* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA957442](#prjna957442) | 11 | Fuentes-Pardo et al. 2023, Evolutionary Applications |
| [PRJEB42236](#prjeb42236) | 1 | Genner et al. 2022, Wellcome Open Research |

## PRJNA957442

[PRJNA957442](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA957442/) · The genomic basis and environmental correlates of local adaptation in the Atlantic horse mackerel (Trachurus trachurus) · 11 samples

**P1** · [Fuentes-Pardo AP, Farrell ED, Pettersson ME, Sprehn CG, Andersson L (2023) The genomic basis and environmental correlates of local adaptation in the Atlantic horse mackerel (Trachurus trachurus). Evolutionary Applications 16(6):1201-1219](https://doi.org/10.1111/eva.13559)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data statement: 'Sequence data generated in this study are available in the NCBI Short Read Archive (SRA) under BioProject PRJNA957442' [P1:Data availability statement]. P1 describes generating pooled whole-genome sequence data of 11 pools [P1:2.2 Pool library preparation and sequencing]; its Table 1 pool IDs (WIE1, WIE2, NOS1, NOS2, NPT1, SPT1, NPT2, SPT2, NAF, NES, MED), years, coordinates and sample sizes match the BioSample names, collection dates, lat_lon and number_of_individuals of all 11 sheet samples, e.g. [R(SAMN34252018):name="WIE1"] [R(SAMN34252018):number_of_individuals="51"] and [R(SAMN34252028):name="MED"] [R(SAMN34252028):number_of_individuals="49"] [P1:Table 1]. Read totals in P1 Table S6 (e.g. WIE1 496,686,692) agree within about 1-6% with twice the SRA spots of each sheet run (WIE1 [RUN(SAMN34252018):spots="245969474"]) [P1:Table S6]. Submitter [RUN(SAMN34252018):CenterName="UPPSALA UNIVERSITY"] is the last author's institution. The BioProject title is P1's title [BP(PRJNA957442)].

</details>

<details>
<summary>Other candidates considered</summary>

10.1186/s13100-024-00323-y (Europe PMC hit for GCA_905171665; reuses the assembly, generates no reads of this project). Europe PMC searches for SRP433413, SRR24216799, SRR24216789 and SAMN34252018 returned no hits.

</details>

## PRJEB42236

[PRJEB42236](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB42236/) · Trachurus trachurus (Atlantic horse mackerel), genomic and transcriptomic data · 1 sample

**P2** · [Genner M, Collins R, Wellcome Sanger Institute Tree of Life programme, Wellcome Sanger Institute Scientific Operations: DNA Pipelines collective, Tree of Life Core Informatics collective, Darwin Tree of Life Consortium (2022) The genome sequence of the Atlantic horse mackerel, Trachurus trachurus (Linnaeus 1758). Wellcome Open Research 7:118](https://doi.org/10.12688/wellcomeopenres.17813.1)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 data statement: 'European Nucleotide Archive: Trachurus trachurus (Atlantic horse mackerel). Accession number PRJEB42240' and 'Raw data and assembly accession identifiers are reported in Table 1' [P2:Data availability]; P2 Table 1 lists the sheet run's experiment ERX5643310 under '10X Genomics Illumina' raw data [P2:Table 1]. ERR6002554 is the run of ERX5643310 [D1:ERR6002554 experiment_accession]. Hierarchy verified: the NCBI BioProject record of PRJEB42236 links it as a member of umbrella PRJEB42240 [D3]. P2 describes generating the 10X Genomics read-cloud data from this specimen's muscle [P2:Methods]; the sheet sample is fTraTra1 muscle derived from the reference BioSample [R(SAMEA7524436):sample derived from="SAMEA7524396"] [R(SAMEA7524436):tolid="fTraTra1"]. [BP(PRJEB42236)] describes the project as 'genomic and transcriptomic data generated for Trachurus trachurus ... as part of the Darwin Tree of Life Project'.

</details>

<details>
<summary>Other candidates considered</summary>

P3 (10.1093/g3journal/jkaf061): reuses fTraTra1 data to assemble a Kudoa parasite and reports new HiFi runs ERR13510304 and ERR13510305 of the same specimen, not the sheet run [P3:Data availability]. 10.1186/s13100-024-00323-y: reuses the assembly only. 10.21203/rs.3.rs-8406555/v1 (preprint) and 10.46471/gigabyte.67 (Caranx ignobilis genome): incidental Europe PMC hits for fTraTra1, not read.

</details>

## Other papers in the review

**P3** · [Weber CC, Paulini M, Blaxter ML (2025) Myxozoan parasite genomes assembled from contaminated host data reveal extensive gene order conservation and rapid sequence evolution. G3 Genes&#124;Genomes&#124;Genetics jkaf061 (PMC12239612; preprint 10.1101/2024.11.01.621499)](https://doi.org/10.1093/g3journal/jkaf061)
