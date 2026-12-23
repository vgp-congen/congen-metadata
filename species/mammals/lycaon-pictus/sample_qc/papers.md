# *Lycaon pictus* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA304992](#prjna304992) | 2 | Campana et al. 2016, BMC Genomics |
| [PRJNA488046](#prjna488046) | 3 | Armstrong et al. 2019, GigaScience |
| [PRJNA488093](#prjna488093) | 1 | Chavez et al. 2019, Scientific Reports |
| [PRJNA648123](#prjna648123) | 2 | No source paper found |
| [PRJNA1313134](#prjna1313134) | 20 | Tensen et al. 2026, Molecular Ecology |

## PRJNA304992

[PRJNA304992](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA304992/) · Lycaon pictus Genome sequencing and assembly · 2 samples

**P1** · [Campana MG, Parker LD, Hawkins MTR, Young HS, Helgen KM, Szykman Gunther M, Woodroffe R, Maldonado JE, Fleischer RC (2016). Genome sequence, population history, and pelage genetics of the endangered African wild dog (Lycaon pictus). BMC Genomics 17:1013](https://doi.org/10.1186/s12864-016-3368-9)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "The data sets supporting the results of this article are available in the Sequence Read Archive and GenBank repositories, (BioProject PRJNA304992" [P1:Availability of data and materials]. The BioProject links PMID 27938335, this paper [BP(PRJNA304992)]. The paper sequenced two blood samples, a female from Laikipia County, Kenya, and a male from Hluhluwe-Imfolozi Park, South Africa, with KAPA libraries, 2 x 250 bp on a HiSeq 2500 [P1:Methods]; the records are a female Kenyan and a male South African sample [R(SAMN04312209):sex="female"] [R(SAMN04312208):sex="male"] and the runs are HiSeq 2500 [RUN(SAMN04312208):Model="Illumina HiSeq 2500"]. Read pairs match: the paper gives 63,766,266 for the South African sample, equal to [RUN(SAMN04312208):spots="63766266"]; it gives 75,651,396 for the Kenyan sample against [RUN(SAMN04312209):spots="74651396"], a difference of exactly one million that looks like a typing slip.

</details>

<details>
<summary>Other candidates considered</summary>

P2 reuses these reads ("We further downloaded the read data of Campana et al. (2016)" [P2:Supplementary Appendix S1]); P3 lists SAMN04312208 and SAMN04312209 as data from previous studies [P3:Table S1].

</details>

## PRJNA488046

[PRJNA488046](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA488046/) · Lycaon pictus Genome sequencing and assembly · 3 samples

**P2** · [Armstrong EE, Taylor RW, Prost S, Blinston P, van der Meer E, Madzikanda H, Mufute O, Mandisodza-Chikerema R, Stuelpnagel J, Sillero-Zubiri C, Petrov D (2019). Cost-effective assembly of the African wild dog (Lycaon pictus) genome using linked reads. GigaScience 8(2):giy124](https://doi.org/10.1093/gigascience/giy124)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "Genomic and read data are available in the National Center for Biotechnology Information database under project accession PRJNA488046." [P2:Availability of supporting data]. The BioProject links PMID 30346553, this paper [BP(PRJNA488046)]. The paper made one 10x Genomics Chromium library for each of Sister 1, Sister 2 and Eureka, sequenced on HiSeq X (Sister 2, Eureka) or HiSeq 4000 (Sister 1) [P2:Methods]; the runs match [RUN(SAMN09917439):Model="Illumina HiSeq 4000"] [RUN(SAMN09917479):Model="HiSeq X Ten"] [RUN(SAMN09917480):Model="HiSeq X Ten"] and the record names are Sister 1, Sister 2 and Eureka [R(SAMN09917439):name="Sister 1"] [R(SAMN09917479):name="Sister 2"] [R(SAMN09917480):name="Eureka"]. The supplement gives 801.56 million reads for Sister 2 and 427.6 million for Eureka, equal to twice [RUN(SAMN09917479):spots="400782258"] and [RUN(SAMN09917480):spots="213799002"]; it gives 1,200 million read pairs for Sister 1 against [RUN(SAMN09917439):spots="724398217"], an unexplained difference [P2:Supplementary Appendix S1]. Secondary BioProject IDs PRJNA488047 and PRJNA488048 resolve to this project [D3].

</details>

<details>
<summary>Other candidates considered</summary>

P3 lists SAMN09917439, SAMN09917479 and SAMN09917480 as data from a previous study (its reference 21) [P3:Table S1]: reuse.

</details>

## PRJNA488093

[PRJNA488093](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA488093/) · African wild dog (Lycaon pictus) whole genome raw sequence reads. · 1 sample

**P3** · [Chavez DE, Gronau I, Hains T, Kliver S, Koepfli KP, Wayne RK (2019). Comparative genomics provides new insights into the remarkable adaptations of the African wild dog (Lycaon pictus). Scientific Reports 9:8329](https://doi.org/10.1038/s41598-019-44772-5)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links no paper [BP(PRJNA488093)] and Europe PMC finds neither PRJNA488093 nor SRP158944. P3 Table S1 lists SAMN09924608 with reference "This Study", 27.93x mean depth and 65 Gbp [P3:Table S1], and its Data Availability says the sequencing reads are listed in Table S1 [P3:Data Availability]. Methods: "Genomic DNA from a female African wild dog (LPI_RKW 4881) was pair-end sequenced (100 bp) to &#126;27.9X coverage using an Illumina HiSeq2000", library and sequencing by the Vincent J. Coates Genomics Sequencing Laboratory at UC Berkeley, from an individual of the Skukuza pack in Kruger National Park originally identified as SF581 [P3:Methods]. Independent matches: the record is a female of the Skukuza pack [R(SAMN09924608):isolate="subordinate female in the Skukuza pack"] [R(SAMN09924608):sex="female"]; the BioProject target is "Subordinate female (SF5) in the Skukuza pack in the Kruger Park population." with the Berkeley laboratory as participant [D3]; the run is HiSeq 2000 with library name naming the Berkeley lab (UCB) [RUN(SAMN09924608):Model="Illumina HiSeq 2000"] [RUN(SAMN09924608):LibraryName="Lpic_RKW481_UCB_Lib1"]; the submitter [RUN(SAMN09924608):CenterName="UNIVERSITY OF CALIFORNIA AT LOS ANGELES"] is the first author's institution (UCLA Department of Ecology and Evolutionary Biology) [P3:affiliations]. Discrepancies: the paper writes the ID as "LPI_RKW 4881" and "SF581" where the record has RKW481_SF5, and its 65 Gbp corresponds to the two libraries of this BioSample (SRR7759802 and SRR7759803, 76.5 Gb raw [D2]) whereas the sheet uses only SRR7759802. See calls.md, PRJNA488093.

</details>

## PRJNA648123

[PRJNA648123](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA648123/) · Phase One Resequencing for 10,000 Dog Genome Consortium · 2 samples

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links no paper and its description repeats the title [BP(PRJNA648123)] [D3]. The Dog10K paper P4 names PRJNA648123 in its data statement but says the raw data "are listed in Additional file 1: Table S1" [P4:Availability of data and materials]; Table S1 does not list SAMN19522958, SAMN19522959, their runs, their names (LPIC000001, LPIC000002, PIC006558, PIC006566) or any Lycaon, and its categories are breed dogs, village dogs, wolves, coyotes and mixed/other [P4:Table S1]. The two runs were released in 2021 [RUN(SAMN19522958):ReleaseDate="2021-06-08 11:49:23"] with accessions inside the range of Rennes breed-dog runs that P4 Table S1 does list (for example SRR14750362 and SRR14750378). No paper describing the generation of these two wild dog genomes was found.

</details>

<details>
<summary>Other candidates considered</summary>

P4: names PRJNA648123 in its data statement but its sample table excludes these two samples and it describes no Lycaon. 10.1093/nsr/nwz049 (Dog10K consortium announcement, 2019, before these runs were released): incidental hit, describes no data. 10.1073/pnas.2421768122 (2025, reuses public canid genomes; no Lycaon, wild dog or PRJNA648123 in its full text): incidental hit.

</details>

## PRJNA1313134

[PRJNA1313134](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1313134/) · Genome-wide assessment of African wild dog populations · 20 samples

**P5** · [Tensen L, Wang X, Watermeyer J, du Plessis C (2026). Reduced Genetic Load and Inbreeding in Reintroduced African Wild Dogs Reflect the Benefits of Admixture. Molecular Ecology 35:e70424](https://doi.org/10.1111/mec.70424)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "The datasets generated during the current study have been made available on NCBI Genbank under the project PRJNA1313134." [P5:Data Availability Statement]. The BioProject describes the same design: "We resequenced twenty genomes of African wild dog populations: one free-roaming population in northern South Africa and southern Zimbabwe, and one originating from reintroductions in private reserves in South Africa." [BP(PRJNA1313134)], and its DFG grant TE 1502/1-1 is the paper's funding [D3] [P5:Funding]. The paper sequenced 10 MTP and 10 FRM wild dogs on a HiSeq 2500, 2 x 150 bp [P5:Methods]; the sheet has 20 samples titled MTP01-MTP10 and FRM01-FRM10 [R(SAMN50885739):title="MTP01"] [R(SAMN50885758):title="FRM10"] on HiSeq 2500 runs [RUN(SAMN50885739):Model="Illumina HiSeq 2500"], and the paper refers to individuals as MTP1, MTP4, FRM1 and so on [P5:Results]. The paper's Table S1 was not obtained [P6]. The same research group also submitted 12 of these animals to ENA under PRJEB93976 with different BioSamples [D4]; those runs are not on the sheet.

</details>

<details>
<summary>Other candidates considered</summary>

10.1080/24701394.2025.2558612 (Tensen et al. 2025, mitogenomes of 20 wild dogs from South Africa and Zimbabwe; not obtained, Cloudflare bot check): by its abstract a mitochondrial study, not the source of these whole-genome runs.

</details>

## Other papers in the review

**P4** · [Meadows JRS, Kidd JM, Wang GD, Parker HG, Schall PZ, Bianchi M, et al. (2023). Genome sequencing of 2000 canids by the Dog10K consortium advances the understanding of demography, genome function and architecture. Genome Biology 24:187](https://doi.org/10.1186/s13059-023-03023-7)
