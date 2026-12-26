# *Balaenoptera physalus* · Source papers

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA740292](#prjna740292) | 38 | Wolf M, de Jong M, Halldórsson SD, Árnason Ú, Janke A. 2022. |
| [PRJNA938516](#prjna938516) | 50 | Nigenda-Morales SF, Lin M, Nuñez-Valencia PG, Kyriazis CC, B |
| [PRJNA1268741](#prjna1268741) | 7 | Biello R, Iannucci A, Fuselli S, Desiato E, Urbán R. J, Foss |
| [PRJNA72723 1](#prjna72723-1) | 1 | Yim HS, Cho YS, Guang X, Kang SG, Jeong JY, Cha SS, Oh HM, L |
| [PRJNA72723 2](#prjna72723-2) | 1 | Nam K, Lee KW, Chung O, Yim HS, Cha SS, Lee SW, Jun J, Cho Y |
| [PRJNA389516](#prjna389516) | 1 | Árnason Ú, Lammers F, Kumar V, Nilsson MA, Janke A. 2018. Wh |
| [PRJNA512907](#prjna512907) | 1 | No source paper found |

## PRJNA740292

[PRJNA740292](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA740292/) · Genomic impact of whaling in North Atlantic fin whales. · 38 samples

**P1** · [Wolf M, de Jong M, Halldórsson SD, Árnason Ú, Janke A. 2022. Genomic impact of whaling in North Atlantic fin whales. Molecular Biology and Evolution 39(5):msac094](https://doi.org/10.1093/molbev/msac094)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Data Availability: "Raw sequencing reads have been deposited at the National Center for Biotechnology Information under the BioProject PRJNA740292" [P1:Data Availability]; the BioProject also links PMID 35512360 [BP(PRJNA740292)]. P1 describes generating these data: 51 tissue samples "collected during fisheries operations in Icelandic waters in 1989, 2009, and 2018", libraries by SciLifeLab (thruPLEX) or Novogene (NEB), NovaSeq 6000 150 bp paired-end, about 10-fold coverage [P1:Sampling, DNA Isolation, and Sequencing]. Every sheet sample matches a row of P1 Table S1 by name (two-digit 1989 BioSample names such as F8901 are P1 F89001), with identical catch date, sex and latitude/longitude, e.g. [R(SAMN20133646):isolate="F8901"] [R(SAMN20133646):lat_lon="63.6 N 26.2 W"] = P1 F89001 f 63.6 26.2 19 Jun 89 [P1:Table S1]. Discrepancy: ten 1989 samples were deposited as single runs of 86-104 Gb with three-digit names (e.g. [RUN(SAMN20133633):bases="94797540582"], [RUN(SAMN20133633):LibraryName="EDSW100007416-1A"]), far above the about 24 Gbp per individual P1 describes; two of them share a library name with a two-digit record of the same Table S1 whale ([RUN(SAMN27398039):LibraryName="EDSW100007416-1A"] for F8918 = P1 F89018). P1 does not describe these runs; they are attributed to P1 through the project and specimen names (calls.md, DNA quality).

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Biello et al. 2026) downloaded the 2018 Icelandic runs (e.g. SRR14979159 of SAMN19945396) and lists them under "Wolf et al., 2022" [P3:Table S3]: reuse.

</details>

## PRJNA938516

[PRJNA938516](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA938516/) · Fin whale whole genome resequencing · 50 samples

**P2** · [Nigenda-Morales SF, Lin M, Nuñez-Valencia PG, Kyriazis CC, Beichman AC, Robinson JA, Ragsdale AP, Urbán R. J, Archer FI, Viloria-Gómora L, Pérez-Álvarez MJ, Poulin E, Lohmueller KE, Moreno-Estrada A, Wayne RK. 2023. The genomic footprint of whaling and isolation in fin whale populations. Nature Communications 14:5465](https://doi.org/10.1038/s41467-023-40052-z)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 Data availability: "The raw sequence data generated in this study are deposited in NCBI's Sequence Read Archive (SRA) database under accession numbers SRR23615109 - SRR23615158 (BioSample SAMN33439338 - SAMN33439387; BioProject PRJNA938516; see Table S1 for details)" [P2:Data availability]. P2 describes biopsy sampling of 50 free-ranging fin whales (30 Eastern North Pacific, 20 Gulf of California), TruSeq PCR-free libraries and HiSeq X or NovaSeq 6000 150 bp paired-end sequencing [P2:Samples and sequencing]. P2 Table S1 gives each isolate (ENPAK19 ... GOC125) with its SRA run; every run matches the sheet, and the published read counts equal twice the run spots (ratio 1.998-2.002 for all 50; e.g. ENPAK19 4.36E+08 reads, [RUN(SAMN33439338):spots="218173807"]) [P2:Table S1].

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Biello et al. 2026) downloaded 14 of these samples (ENPAK22-28, ENPWA14, ENPOR13, GOC086, GOC091, GOC112, GOC116, GOC125), listed under "Nigenda-Morales et al., 2023" [P3:Table S3]: reuse.

</details>

## PRJNA1268741

[PRJNA1268741](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1268741/) · Balaenoptera physalus Genome sequencing and assembly · 7 samples

**P3** · [Biello R, Iannucci A, Fuselli S, Desiato E, Urbán R. J, Fossi MC, Panti C, Mancia A. 2026. One sea, different whales: genomics sheds light on a small population of fin whales. Genome Biology and Evolution 18:evag084](https://doi.org/10.1093/gbe/evag084)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 Data Availability: "The genome assembly and the Illumina reads of samples sequenced in this study were deposited in the National Center for Biotechnology Information (NCBI) with BioProject number PRJNA1268741" [P3:Data Availability]. P3 describes generating these data: skin biopsies of free-ranging Mediterranean fin whales collected by remote dart sampling in 2018-2019 and "Additional individuals sampled in the Sea of Cortez were sequenced in this study (SOC, N = 7; Table S2)" [P3:Sampling, DNA Isolation and Sequencing]. The sheet samples match P3 Table S2 by name (MED02, MED03, MED05, MED08, MED10, MED11, SOC01), with matching sex and sampling date, e.g. [R(SAMN48763568):isolate="SOC01"] [R(SAMN48763568):collection date="2018-05-13"] = SOC01, Female, 13 May 2018 [P3:Table S2]. The BioProject description is the P3 abstract [BP(PRJNA1268741)].

</details>

## PRJNA72723 1

[PRJNA72723](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA72723/) · Cetacea Genome sequencing and assembly · 1 sample · part of the project, assigned by sample

**P4** · [Yim HS, Cho YS, Guang X, Kang SG, Jeong JY, Cha SS, Oh HM, Lee JH, Yang EC, Kwon KK, et al. 2014. Minke whale genome and aquatic adaptation in cetaceans. Nature Genetics 46:88-92](https://doi.org/10.1038/ng.2835)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 data statement: "Raw DNA and RNA sequencing reads have been submitted to the NCBI Sequence Read Archive database (SRA090057 and SRA091100)" [P4:Accession codes]; the sheet run SRR935201 belongs to submission SRA090057 [D4]. The BioProject links PMID 24270359 (P4) [BP(PRJNA72723)]. P4 resequenced "one fin whale" with a 400-bp insert library at TBI [P4:Online Methods], matching [RUN(SAMN02192672):LibraryName="Genome_of_Insert_Size_400bp"]; P4 Supplementary Table 2 gives 578,742,088 proper read pairs for the fin whale, equal to [RUN(SAMN02192672):spots="578742088"]. The BioSample says the sample "is denoted as Fin whale in the manuscript" [R(SAMN02192672):description].

</details>

<details>
<summary>Other candidates considered</summary>

P7 (Westbury et al. 2019) downloaded SRR935201 from ENA ("utilising only publically available data") [P7:Methods]: reuse. Phylogenomics paper 10.1093/sysbio/syae049 found by run accession search: reuse (not read).

</details>

## PRJNA72723 2

[PRJNA72723](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA72723/) · Cetacea Genome sequencing and assembly · 1 sample · part of the project, assigned by sample

**P5** · [Nam K, Lee KW, Chung O, Yim HS, Cha SS, Lee SW, Jun J, Cho YS, Bhak J, de Magalhães JP, Lee JH, Jeong JY. 2017. Analysis of the FGF gene family provides insights into aquatic adaptation in cetaceans. Scientific Reports 7:40233](https://doi.org/10.1038/srep40233)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P5 Methods: the fin whale genome "was sequenced to 60x average read depth using Illumina HiSeq2000 with a 400 bp insert library at Theragen BiO Institute (TBI); sequence data have been deposited in GenBank (SRA346104)" [P5:Methods]; the sheet run SRR3161874 belongs to submission SRA346104 [D4] and holds 151.1 Gb (about 63-fold of a 2.4 Gb genome) [RUN(SAMN04486080):bases="151097504400"]. Minor discrepancy: the run record gives [RUN(SAMN04486080):Model="Illumina HiSeq 2500"] where P5 says HiSeq2000.

</details>

## PRJNA389516

[PRJNA389516](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA389516/) · Baleen whale resequencing · 1 sample

**P6** · [Árnason Ú, Lammers F, Kumar V, Nilsson MA, Janke A. 2018. Whole-genome sequencing of the blue whale and other rorquals finds signatures for introgressive gene flow. Science Advances 4(4):eaap9873](https://doi.org/10.1126/sciadv.aap9873)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P6 Data and materials availability: "Raw sequencing reads for the baleen whales and the hippopotamus have been deposited at the National Center for Biotechnology Information under BioProjects PRJNA389516 and PRJNA389773, respectively" [P6:Data and materials availability]. P6 sequenced DNA from cell cultures "established by the first author, 1969 to 1974", with 300-500 bp inserts on Illumina HiSeq [P6:Materials and Methods]. The only fin whale in P6 table S1 is Bph03 (415,640,907 reads, insert 294, read length 100, 10.7x) [P6:table S1]; the sheet run [RUN(SAMN07201755):LibraryName="Bph_4966_PE300_1"] has 205,033,479 spots of 2 x 100 bp (410,066,958 reads, 1.4% fewer than P6 reports) and pipeline depth 11.3. The BioSample says [R(SAMN07201755):tissue="cell culture"].

</details>

<details>
<summary>Other candidates considered</summary>

P2 (Nigenda-Morales et al. 2023) downloaded other species from this project (SRR5665640, SRR5665644, SRR5665639), not the fin whale [P2:Data availability].

</details>

## PRJNA512907

[PRJNA512907](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA512907/) · DNA Zoo · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

The sheet run SRR16970345 is the DNA Zoo whole-genome library DNA716 of Sample2549 [D6] [RUN(SAMN23245407):LibraryName="DNA716"]; the DNA Zoo record names the source as The Marine Mammal Center [D7]. The BioProject is the consortium umbrella and links no paper describing these fin whale data [BP(PRJNA512907)]. P2 used the DNA Zoo fin whale assembly "with permission" and repeats the collection note [P2:Acknowledgements], but did not generate the reads. No paper reporting the generation of SRR16970345 was found; the project does not call the data unpublished, so the status is none found.

</details>

<details>
<summary>Other candidates considered</summary>

P2 (Nigenda-Morales et al. 2023): uses the DNA Zoo fin whale assembly, does not generate the reads.

</details>

## Other papers in the review

**P7** · [Westbury MV, Petersen B, Lorenzen ED. 2019. Genomic analyses reveal an absence of contemporary introgressive admixture between fin whales and blue whales, despite known hybrids. PLoS ONE 14(9):e0222004](https://doi.org/10.1371/journal.pone.0222004)
