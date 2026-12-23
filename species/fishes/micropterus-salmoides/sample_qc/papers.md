# *Micropterus salmoides* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1012887](#prjna1012887) | 51 | Zhang et al. 2025, Frontiers in Marine Science |
| [PRJNA1086802](#prjna1086802) | 11 | Liu et al. 2025, Turkish Journal of Fisheries and Aquatic Sciences |
| [PRJNA748185 1](#prjna748185-1) | 3 | Han et al. 2024, Frontiers in Molecular Biosciences |
| [PRJNA748185 2](#prjna748185-2) | 17 | No source paper found |
| [PRJNA785747](#prjna785747) | 1 | No source paper found |
| [PRJNA856472](#prjna856472) | 64 | Sun et al. 2023, Zoological Research |
| [PRJNA858961](#prjna858961) | 3 | Du et al. 2022, Frontiers in Genetics |

## PRJNA1012887

[PRJNA1012887](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1012887/) · Micropterus salmoides breed:JDF Genome sequencing and assembly · 51 samples

**P2** · [Zhang X, Dong J, Ruan Z, Gao F, Zhou W, You X, Chen J, Shi Q, Ye X, Sun C (2025) Identification and characterization of a male-specific region in largemouth bass (Micropterus salmoides) by whole-genome sequencing, resequencing and genomics comparison. Frontiers in Marine Science 12:1586534](https://doi.org/10.3389/fmars.2025.1586534)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 Data availability: 'The raw reads of whole-genome sequencing, resequencing, and transcriptome sequencing were deposited at the USA National Center for Biotechnology Information (NCBI) BioProject database under accession number PRJNA1012887' [P2:Data availability statement]. P2 resequenced '120 adult individuals (58 females ... 62 males ...) from four populations' on 'Illumina NovaSeq 6000 ... (PE150)' [P2:2.1]; the project has exactly 120 WGS resequencing runs, 58 with aliases F1-F58 and 62 with M1-M62 (D2), matching P2's 58 females and 62 males. Each of these runs has read and base counts identical to one PRJNA856472 run (D1, D2), e.g. [RUN(SAMN37286786):bases="11215162200"] = [RUN(SAMN29572937):bases="11215162200"]: the same sequencing of P1's fish was deposited a second time for P2 by an overlapping author group (Sun C, Ye X, Shi Q, Zhang X, Dong J, You X, Gao F); P2 refers to Sun et al. 2023a (P1) for the populations. The data statement covers these runs, so the link is data_availability; the sequencing itself is P1's (calls.md 'Sources').

</details>

<details>
<summary>Other candidates considered</summary>

P7 (Liu et al. 2025, BMC Genomics): its data statement lists six runs of this project (SRR26340594-96, SRR26340608-10) but names other BioProjects as its own, and its text says the resequencing data were 'downloaded from public databases' [P7:Results]: reuse. P1: generated the same reads, deposited under PRJNA856472; credited there.

</details>

## PRJNA1086802

[PRJNA1086802](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1086802/) · Largemouth Black Bass Raw sequence reads · 11 samples

**P4** · [Liu K, Meng Q, Shi W, Xie N (2025) Genetic Diversity and Structure of Largemouth Black Bass in Aquaculture Using Whole-genome SSR and SNP Markers. Turkish Journal of Fisheries and Aquatic Sciences 26(2):TRJFAS27297](https://doi.org/10.4194/TRJFAS27297)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 has no data availability statement or accession (PDF searched). Independent matches: (1) design: P4 compares 'the selectively bred Zhejiang Black Bass No.1 F4 strain (ZL1f4) against two introduced cultured populations (Anhui: AL, Panzhihua: PL)' [P4:Abstract], as the BioProject description does [BP(PRJNA1086802)]; (2) counts: 'ten individuals from each population' [P4:Experimental Samples] = 10 ZL1f4, 10 AL and 10 PL runs in D4; (3) sample codes ZL1f4-n, AL-n, PL-n in the records [R(SAMN40411468):strain="ZL1f4"]; (4) platform: 'Illumina NextSeq 550 platform produced 300 base pair paired-end reads' [P4:Methods] = [RUN(SAMN40411468):Model="NextSeq 550"]; (5) institution: Hangzhou Academy of Agricultural Sciences (submitter, and P4's approving institute); (6) grant: 'Key Scientific and Technological Grant of Zhejiang for Breeding New Agricultural (Aquaculture) Varieties (Grant numbers 2021C02069-2)' [P4:Funding Information] is the grant in the BioProject record (D10); (7) age 'two years old' in P4 and [R(SAMN40411468):age="two years old"]. Per-sample volumes (P4 Supplementary Tables S1-S2) were not obtained. Strong match (calls.md 'Sources').

</details>

## PRJNA748185 1

[PRJNA748185](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA748185/) · largemouth bass genome sequencing · 3 samples · part of the project, assigned by sample

**P3** · [Han W, Qi M, Ye K, He Q, Yekefenhazi D, Xu D, Han F, Li W (2024) Genome-wide association study for growth traits with 1066 individuals in largemouth bass (Micropterus salmoides). Frontiers in Molecular Biosciences 11:1443522](https://doi.org/10.3389/fmolb.2024.1443522)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 Data availability: 'The datasets presented in this study can be found in online repositories. ... https://www.ncbi.nlm.nih.gov/bioproject, PRJNA748185' [P3:Data availability statement]. P3 sequenced '688 individuals of batch 1 and 378 individuals of batch 2' collected 'In October 2020 and November 2021' [P3:Methods]; D3 holds 688 LM runs released 2022-06 and 378 YZ runs released 2022-12, so the three LM sheet samples ([RUN(SAMN20310102):SampleName="LM18"], LM292, LM336) are batch-1 fish. P3 says 'NovaSeq X platform' while the runs say [RUN(SAMN20310102):Model="Illumina NovaSeq 6000"]; and P3's average depth is 6.9x with '10 samples sequenced at 11.1-12.3x' (these three have 10.8-11.9 Gb). P10 (He et al. 2022, abstract only, D9) 're-sequenced' 688 fish from the same group to map the sex region: probably a second account of batch 1, not obtained.

</details>

<details>
<summary>Other candidates considered</summary>

P10 (He et al. 2022, Aquaculture): same research group and the same count of 688 fish; abstract only (D9), names no accession; not the article with this project's data statement.

</details>

## PRJNA748185 2

[PRJNA748185](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA748185/) · largemouth bass genome sequencing · 17 samples · part of the project, assigned by sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

The 17 LM-D samples are a later submission in the same project: BioSamples submitted 2024-01-24 and public 2024-12-30 (D11), runs public 2025-01 on Illumina NovaSeq X Plus [RUN(SAMN39584286):Model="Illumina NovaSeq X Plus"], larvae of strain 'Taiwan' collected 2023-12-04 at Zhangzhou [R(SAMN39584286):collection_date="2023-12-04"]. P3, the only paper naming PRJNA748185, collected adult fish in 2020 and 2021 from Longyan [P3:Methods], so it does not cover them. No paper found; the BioProject does not say the data are unpublished.

</details>

<details>
<summary>Other candidates considered</summary>

P3: names PRJNA748185 but describes only the 2020-2021 batches of adult fish (688 + 378), not these 2023 larvae.

</details>

## PRJNA785747

[PRJNA785747](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA785747/) · Largemouth bass pool sequencing · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

No paper read describes these runs. Leading candidate: P8 (Wen et al. 2022, Aquaculture 559:738375), whose abstract says 'males and females genomic DNA pools were sequenced using a whole genomic sequencing approach' [D8:abstract], matching the BioProject description 'Male DNA pools and female DNA pools were sequenced' [BP(PRJNA785747)] and the project's two runs, Female pool and Male pool (D6); P8 was published in October 2022, before these runs became public in January 2023. P8 itself was not obtained (subscription), so its institution, pool sizes, platform and data statement could not be checked against the record's 'Hunan Normal University' [R(SAMN23555494):isolate="The Protection Station of Polyploid Fish, Hunan Normal University"]; one matching design is not enough for sample_match (calls.md 'Sources').

</details>

## PRJNA856472

[PRJNA856472](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA856472/) · Micropterus salmoides Raw sequence reads · 64 samples

**P1** · [Sun CF, Zhang XH, Dong JJ, You XX, Tian YY, Gao FY, Zhang HT, Shi Q, Ye X (2023) Whole-genome resequencing reveals recent signatures of selection in five populations of largemouth bass (Micropterus salmoides). Zoological Research 44(1):78-89](https://doi.org/10.24272/j.issn.2095-8137.2022.274)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 states no accession and has no data statement (full text and supplement searched). Independent matches: (1) counts and codes: P1 resequenced '149 individuals from one wild (WL; n=29) and four breeding populations (JDF, YL, TL, and TWL; n=30 for each population)' [P1:Results]; D1 has 149 runs whose aliases are WL_1-29 and JDF_, YL_, TL_, TWL_1-30 [RUN(SAMN29572937):SampleName="JDF_1"]; (2) yield: P1 reports '11.2 billion 150 bp paired-end reads (1.68 Tb in total)', and D1's 149 runs total 5.62 billion read pairs and 1.685 Tb; (3) platform: 'Illumina NovaSeq 6000 platform (USA) in paired-end mode (2×150 bp)' [P1:Methods] = [RUN(SAMN29572937):Model="Illumina NovaSeq 6000"]; (4) timing: P1 published January 2023, runs public July 2023; (5) P6 says it downloaded these WL, YL, JDF and TL data, citing P1 [P6:Methods], and P2 (same authors) refers to P1 for the populations and re-deposited the same runs under PRJNA1012887 with a data statement. Strong match (calls.md 'Sources').

</details>

<details>
<summary>Other candidates considered</summary>

P6 (Guan et al. 2024, Genes): reuses these data ('together with the downloaded data of one US-introduced protospecies (WL ...) and three breeding populations' [P6:Methods]); its own data are PRJNA1149185. P2: re-deposited the same reads under PRJNA1012887 (credited there).

</details>

## PRJNA858961

[PRJNA858961](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA858961/) · Whole-genome resequencing of Largemouth bass · 3 samples

**P5** · [Du J, Li S, Shao J, Song H, Jiang P, Lei C, Bai J, Han L (2022) Genetic diversity analysis and development of molecular markers for the identification of largemouth bass (Micropterus salmoides L.) based on whole-genome re-sequencing. Frontiers in Genetics 13:936610](https://doi.org/10.3389/fgene.2022.936610)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P5 Data availability: 'The datasets presented in this study can be found in online repositories. The names of the repository/repositories and accession number(s) can be found at: https://www.ncbi.nlm.nih.gov/, PRJNA858961' [P5:Data availability statement]. P5 resequenced '10 FB ... and 10 NB' [P5:Methods]; D5 has 10 FB and 10 NB runs; the sheet's three NB records carry [R(SAMN29761943):cultivar="Youlu 3"] [R(SAMN29761943):strain="Northern largemouth bass"]. P5 says sequencing was on an 'MGI-SEQ 2000 platform' while the runs say [RUN(SAMN29761943):Model="Illumina NovaSeq 6000"]; D5's 20 runs hold 194.8 Gb of raw bases against P5's 186.2 Gb of clean bases (Table 1).

</details>

## Other papers in the review

**P6** · [Guan W, Jian J, Niu B, Zhang X, Yu J, Xu X (2024) Germplasm Resources Evaluation of Cultured Largemouth Bass (Micropterus salmoides) in China Based on Whole Genome Resequencing. Genes 15(10):1307](https://doi.org/10.3390/genes15101307)

**P7** · [Liu S, Zheng J, Cheng S, Jiang W, Chi M, Zhu C, Peng M, Li F (2025) Gap-Free T2T assemblies of Micropterus salmoides identify a Y-linked SV hotspot underlying sexual dimorphism. BMC Genomics 27:95](https://doi.org/10.1186/s12864-025-12468-y)

**P8** · [Wen M, Zhang Y, Wang S, Hu F, Tang C, Li Q, Qin Q, Tao M, Zhang C, Zhao R, Wang S, Liu Q, Tang C, Liu S (2022) Sex locus and sex markers identification using whole genome pool-sequencing approach in the largemouth bass (Micropterus salmoides L.). Aquaculture 559:738375](https://doi.org/10.1016/j.aquaculture.2022.738375)

**P9** · [Zhu T, Song H, Du J, Lei C, Tian J, Wang C, Dong C, Li S (2025) Draft genome assembly of the largemouth bass (Micropterus salmoides). BMC Genomic Data 26:28](https://doi.org/10.1186/s12863-025-01318-1)

**P10** · [He Q, Ye K, Han W, Yekefenhazi D, Sun S, Xu X, Li W (2022) Mapping sex-determination region and screening DNA markers for genetic sex identification in largemouth bass (Micropterus salmoides). Aquaculture 559:738450](https://doi.org/10.1016/j.aquaculture.2022.738450)
