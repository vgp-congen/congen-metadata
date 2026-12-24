# *Archocentrus centrarchus* · Source papers

Prepared by AI review agents on 2026-12-22 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA376394](#prjna376394) | 3 | Franchini P, Monné Parera D, Kautt AF, Meyer A. 2017. quaddR |
| [PRJNA682377](#prjna682377) | 1 | Xiong P, Hulsey CD, Fruciano C, Wong WY, Nater A, Kautt AF, |
| [PRJNA682530](#prjna682530) | 20 | Xiong P, Hulsey CD, Fruciano C, Wong WY, Nater A, Kautt AF, |

## PRJNA376394

[PRJNA376394](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA376394/) · quaddRAD protocol · 3 samples

**P2** · [Franchini P, Monné Parera D, Kautt AF, Meyer A. 2017. quaddRAD: a new high-multiplexing and PCR duplicate removal ddRAD protocol produces novel evolutionary insights in a nonradiating cichlid lineage. Molecular Ecology 26(10):2783-2795](https://doi.org/10.1111/mec.14077)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

No data statement found in the archived published copy of P2 and the BioProject links no publication [D4]; the match rests on several independent details. (1) The BioProject description is P2's title verbatim: "quaddRAD: A new high-multiplexing and PCR duplicate removal ddRAD protocol produces novel evolutionary insights in a non-radiating cichlid lineage" [BP(PRJNA376394)], and so is the ENA experiment title (alias quaddRAD_2) [D3]. (2) Design: P2 describes a technical data set of six subpools A-F of one A. citrinellus and a biological data set of six A. centrarchus pools ("six pools (10 individuals each) for the technical data set and six pools for the biological one (five pools with 12 individuals and 1 pool with 9)" [P2:Results]); the project holds exactly pool_A-pool_F (Amphilophus citrinellus) and pool_1-pool_6 (Archocentrus centrarchus) [D3]. (3) Sequencing: P2 used "Paired-end Illumina next-generation sequencing (2 × 151 bp) ... in two HiSeq 2500 lanes" [P2:Materials and methods]; the runs are Illumina HiSeq 2500 with 302-base spots [RUN(SAMN06379698):Model="Illumina HiSeq 2500"] [RUN(SAMN06379698):avgLength="302"], restriction-digest selection [RUN(SAMN06379698):LibrarySelection="Restriction Digest"]. (4) Volume: the 12 runs total 250.8 M spots (501.5 M reads), P2 reports "a total of 502 million (M) paired sequences" [P2:Results]. (5) Submitter and timing: University of Konstanz [RUN(SAMN06379698):CenterName="UNIVERSITY KONSTANZ"], the authors' institution, released 2017-02 [RUN(SAMN06379698):ReleaseDate="2017-02-23 00:00:27"], P2 published 2017. The three sheet samples are pool_2, pool_4 and pool_5 [R(SAMN06379698):name="pool_2"] [R(SAMN06379700):name="pool_4"] [R(SAMN06379701):name="pool_5"]. See calls.md (PRJNA376394).

</details>

<details>
<summary>Other candidates considered</summary>

None read and rejected. Europe PMC full-text searches for PRJNA376394, SRP100526, SRR5278303 and SAMN06379698 returned no paper.

</details>

## PRJNA682377

[PRJNA682377](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA682377/) · Amphilophus citrinellus and Archocentrus centrarchus de novo genome sequencing · 1 sample

**P1** · [Xiong P, Hulsey CD, Fruciano C, Wong WY, Nater A, Kautt AF, Simakov O, Pippel M, Kuraku S, Meyer A, Franchini P. 2021. The comparative genomic landscape of adaptive radiation in crater lake cichlid fishes. Molecular Ecology 30(4):955-972. Supporting information MEC-30-955-s002.xlsx (Tables S1-S15) cited as P1:Table S1 etc.](https://doi.org/10.1111/mec.15774)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Data availability: "Raw Illumina sequences were deposited in the NCBI's Sequence Read Archive (SRA): de novo genome assembly (PRJNA682377); whole-genome resequencing (PRJEB38173, PRJNA682530)" [P1:Data availability statement]. The sheet run is P1's mate-pair library of the Ar. centrarchus assembly female: [RUN(SAMN16988351):LibraryName="ArcCen.MP.225"] with [RUN(SAMN16988351):spots="70338055"], exactly the 70,338,055 raw reads P1 lists for ArcCen.MP.225 (HiSeq1500, RIKEN Kobe) [P1:Table S1]; HiSeq 1500 [RUN(SAMN16988351):Model="Illumina HiSeq 1500"]. Methods describe generating it: "a mate-pair library with a mate distance of 7-10 Kb was prepared ... (Tatsumi et al., 2015)" [P1:Methods, Reference genome sequencing and de novo genome assembly].

</details>

<details>
<summary>Other candidates considered</summary>

None.

</details>

## PRJNA682530

[PRJNA682530](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA682530/) · Archocentrus centrarchus demographic analysis · 20 samples

**P1** · [Xiong P, Hulsey CD, Fruciano C, Wong WY, Nater A, Kautt AF, Simakov O, Pippel M, Kuraku S, Meyer A, Franchini P. 2021. The comparative genomic landscape of adaptive radiation in crater lake cichlid fishes. Molecular Ecology 30(4):955-972. Supporting information MEC-30-955-s002.xlsx (Tables S1-S15) cited as P1:Table S1 etc.](https://doi.org/10.1111/mec.15774)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Data availability names "whole-genome resequencing (PRJEB38173, PRJNA682530)" [P1:Data availability statement], and its methods describe generating these data: "20 Ar. centrarchus (10 individuals for each lake) ... Genomic libraries were prepared using an Illumina TruSeq DNA Nano kit ... paired-end sequenced (2 × 150 bp) on HiSeq X-Ten Illumina platforms at BGI" [P1:Methods, Whole-genome resequencing and demographic history inference]. The project holds exactly 20 A. centrarchus runs, 10 titled "from Lake Managua" and 10 "from crater Lake Xiloa" [D2], HiSeq X Ten [RUN(SAMN16993257):Model="HiSeq X Ten"], and its description matches the study aim: "20 individual genomes of the Flyer cichlid Archocentrus centrarchus were sequenced in order to estimate the colonization time of the crater Lake Xiloa from source Lake Managua" [BP(PRJNA682530)].

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Kautt et al. 2020, Nature) used "five A. centrarchus individuals from GL Managua" as an outgroup [P3:Methods], but its data statement names only PRJEB38173 for "all 453 samples" [P3:Data availability], which holds 453 Amphilophus citrinellus runs and no A. centrarchus [D6]; it names no accession for the outgroup, and PRJNA682530 was released at the end of 2020 [RUN(SAMN16993257):ReleaseDate="2020-12-31 00:11:30"] with P1. P3 may have used five of these Managua genomes, but it is not their source.

</details>

## Other papers in the review

**P3** · [Kautt AF, Kratochwil CF, Nater A, Machado-Schiaffino G, Olave M, Henning F, Torres-Dowdall J, Härer A, Hulsey CD, Franchini P, Pippel M, Myers EW, Meyer A. 2020. Contrasting signatures of genomic divergence during sympatric speciation. Nature 588:106-111](https://doi.org/10.1038/s41586-020-2845-0)
