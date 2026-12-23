# *Pleuronectes platessa* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB36564](#prjeb36564) | 21 | Weist et al. 2022, Ecology and Evolution |
| [PRJEB36560](#prjeb36560) | 1 | Weist et al. 2022, Ecology and Evolution |

## PRJEB36564

[PRJEB36564](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB36564/) · Low-coverage whole-genome re-sequencing of European plaice (Pleuronectes platessa) · 21 samples

**P1** · [Weist P, Jentoft S, Tørresen OK, Schade FM, Pampoulie C, Krumme U, Hanel R (2022). The role of genomic signatures of directional selection and demographic history in the population structure of a marine teleost with high gene flow. Ecology and Evolution 12: e9602 (PMC9731920, PMID 36514551)](https://doi.org/10.1002/ece3.9602)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "All raw sequences have been deposited in the European Nucleotide Archive (ENA) at EMBL‐EBI under the umbrella project with the accession number PRJEB36682 ... Individual accession numbers for samples are provided in Table S1" [P1:Data availability statement]. The chain is verified in ENA: PRJEB36564 has PARENT_PROJECT PRJEB36682 and PRJEB36682 lists PRJEB36564 as a CHILD_PROJECT [D3]. Table S1 gives the ENA sample accession of every resequenced individual, and all 21 sheet samples appear there with the ERS accession their BioSample carries, e.g. Sample_15_Pp330_21_1015 ERS4284232 [R(SAMEA6519818):SRA accession="ERS4284232"] and Sample_66-A12-plaice8 ERS4284280 [R(SAMEA6519866):SRA accession="ERS4284280"] [P1:Table S1]. Methods describe generating these data: "Each of these 63 individuals was 150 bp paired‐end sequenced (insert size 350 bp) with the Illumina HiSeq 4000 sequencing technology" [P1:Sampling and sequencing], matching the runs [RUN(SAMEA6519818):Model="Illumina HiSeq 4000"] [RUN(SAMEA6519818):InsertSize="350"] [RUN(SAMEA6519818):avgLength="302"] and the 63 samples of the project [D1]. Per-individual depth in Table S5 tracks pipeline depth for all 21 samples (e.g. 11.46x for Sample_15 vs [Q(SAMEA6519818):mean_depth=11.35]; 6.14x for Sample_30 vs [Q(SAMEA6519833):mean_depth=6.60]) [P1:Table S5]; see papers_notes.md

</details>

<details>
<summary>Other candidates considered</summary>

P3 is a reuse: "Previously published short-read resequencing data for plaice in NKB was also downloaded from NCBI (Bioproject PRJEB36564; Weist et al., 2022)" [P3:Materials and Methods]. Le Moan et al. 2019 and 2021 (Heredity, doi 10.1038/s41437-020-00389-3) are earlier RAD-seq studies of plaice in the same region, named by keyword search; not read, they predate the 2023 release of these runs and describe other data

</details>

## PRJEB36560

[PRJEB36560](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB36560/) · Whole-genome assembly of European plaice (Pleuronectes platessa) · 1 sample

**P1** · [Weist P, Jentoft S, Tørresen OK, Schade FM, Pampoulie C, Krumme U, Hanel R (2022). The role of genomic signatures of directional selection and demographic history in the population structure of a marine teleost with high gene flow. Ecology and Evolution 12: e9602 (PMC9731920, PMID 36514551)](https://doi.org/10.1002/ece3.9602)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Same data statement naming umbrella PRJEB36682 [P1:Data availability statement]; PRJEB36560 has PARENT_PROJECT PRJEB36682 [D3]. Table S1 lists the assembly individual Pp450_416 ("De-novo assembly of reference genome", BEL, 4/2016, ENA ERS4282239), which is this BioSample [R(SAMEA6517822):SRA accession="ERS4282239"] [R(SAMEA6517822):name="Pp450_416"] [P1:Table S1]. Methods describe generating the short reads: "Short‐insert (550 bp) libraries were constructed using the TruSeq DNA PCR‐Free LT Library Preparation Kit (Illumina), and libraries were paired‐end sequenced with read lengths of 250 bp ... on an Illumina HiSeq 2500 system" [P1:Sequencing and de novo assembly of a reference genome], matching [RUN(SAMEA6517822):Model="Illumina HiSeq 2500"] [RUN(SAMEA6517822):InsertSize="550"] [RUN(SAMEA6517822):avgLength="502"]. Results give "Short‐ and long‐read sequencing yielded 73 and 20 Gb of raw data for the reference individual" [P1:Results]; the project's four Illumina runs total 73.9 Gb, of which the two sheet runs ERR3899073 and ERR3899075 carry 36.2 Gb [D2]. This assembly is not the one the pipeline mapped to (GCA_947347685.1, [P2])

</details>

<details>
<summary>Other candidates considered</summary>

P2 describes a different assembly (fPlePla1.1, DToL specimen SAMEA13853390) and none of these runs

</details>

## Other papers in the review

**P2** · [Brittain R, Brenen M, McTierney S, Adkins P, Mrowicki R, Harley J, et al. (2023). The genome sequence of the European plaice, Pleuronectes platessa (Linnaeus, 1758). Wellcome Open Research 8: 367 (PMC10997986)](https://doi.org/10.12688/wellcomeopenres.19397.1)

**P3** · [Ciezarek A, Gilbertson R, Bell E, Murray D, Garnacho E, et al. (2026). Genomics reveals population structure despite high connectivity of common sole, Solea solea, and European plaice, Pleuronectes platessa, in the Celtic Sea and western English Channel. bioRxiv preprint](https://doi.org/10.64898/2026.06.10.731368)
