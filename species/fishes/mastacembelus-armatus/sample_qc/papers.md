# *Mastacembelus armatus* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB19273](#prjeb19273) | 1 | Rhie A, McCarthy SA, Fedrigo O, et al. 2021. Towards complet |
| [PRJNA608290](#prjna608290) | 21 | Xue L, Gao Y, Wu M, Tian T, Fan H, Huang Y, Huang Z, Li D, X |
| [PRJNA902934](#prjna902934) | 6 | Qin W, Han C, Yang J, Yu Z, Feng Y, Wu Y, Lu B, Cui M, Shu H |

## PRJEB19273

[PRJEB19273](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB19273/) · Vertebrate_Genome_Project_FISH · 1 sample

**P3** · [Rhie A, McCarthy SA, Fedrigo O, et al. 2021. Towards complete and error-free genome assemblies of all vertebrate species. Nature 592:737-746](https://doi.org/10.1038/s41586-021-03451-0)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

The run is the Wellcome Sanger Institute Chromium library of fMasArm1: [RUN(SAMEA104026378):CenterName="THE WELLCOME TRUST SANGER INSTITUTE"], ENA protocol "Chromium genome" [D1:ERR2204259 library_construction_protocol]. [BP(PRJEB19273)] says "Part of the Vertebrate Genome Project, fish study. This data is part of a pre-publication release". P3 lists this BioSample and specimen ("SAMEA104026378", "fMasArm1", provider IMCB Singapore) [P3:Supplementary Table 8], its data types including "Chromium* (147.88x)" linked reads [P3:Supplementary Table 9] and the resulting assembly fMasArm1.2 GCA_900324485.2 [P3:Supplementary Table 10], which the mapped assembly GCA_900324485.3 updates. P3 states "All raw data ... archived on NCBI/EBI BioProject under accession PRJNA489243" [P3:Data availability], but the cached ENA record of PRJEB19273 (api/ena/PRJEB19273.xml) shows no parent link, so the umbrella chain is unverified and the link rests on the specimen, method and centre matching (DEC11). The first fMasArm1 row of P3 Supplementary Table 9 shows N/A for linked reads; its continuation row gives the Chromium data

</details>

<details>
<summary>Other candidates considered</summary>

No separate genome note for fMasArm1 found

</details>

## PRJNA608290

[PRJNA608290](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA608290/) · Mastacembelus armatus breed:fujian Genome sequencing and assembly · 21 samples

**P1** · [Xue L, Gao Y, Wu M, Tian T, Fan H, Huang Y, Huang Z, Li D, Xu L. 2021. Telomere-to-telomere assembly of a fish Y chromosome reveals the origin of a young sex chromosome pair. Genome Biology 22:203](https://doi.org/10.1186/s13059-021-02430-y)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

BioProject linked publication [BP(PRJNA608290)] is P1. P1: "The raw data is available from the SRA under the accession PRJNA608290 [89]. A full list of accession IDs is available in the Additional file 9: Table S8" [P1:Availability of data and materials]. Table S8 lists all 21 sheet runs: SRR11741519 as "Hi-C" and the other 20 as "resequencing" [P1:Additional file 9 Table S8], matching P1's "ten males and ten females" [P1:Methods, Analyses of sex-linked regions] and the BioSample sexes of X1-X10 and C1-C10 except X9 (see DEC12). P1 gives no per-sample yields; runs matched by accession. ENA: 55 runs in the project including PacBio, RNA-seq and CUT&amp;Tag not on the sheet [D2]

</details>

<details>
<summary>Other candidates considered</summary>

bioRxiv preprint 10.1101/2021.03.01.433482 is an earlier version of P1 (same data statement), not a separate source

</details>

## PRJNA902934

[PRJNA902934](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA902934/) · genome sequencing of zig-zag eel · 6 samples

**P2** · [Qin W, Han C, Yang J, Yu Z, Feng Y, Wu Y, Lu B, Cui M, Shu H. 2023. Development of genetic sex markers of zig-zag eel (Mastacembelus armatus) by a NGS method. Aquaculture 571:739498](https://doi.org/10.1016/j.aquaculture.2023.739498)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

[BP(PRJNA902934)] title and description are only "genome sequencing of zig-zag eel" and the BioProject lists no publication or grant [D5]. P2 (abstract only; full text not obtained): "Twelve potential male-specific sequences were first obtained by whole genome re-sequencing analysis of three males and three females" [P2:Abstract], matching three females and three males here ([R(SAMN31779408):sex="female"], [R(SAMN31779411):sex="male"]). The BioSample contact Chong Han [D6] is a P2 author and both come from Guangzhou University [RUN(SAMN31779408):CenterName="GUANGZHOU UNIVERSITY"]; the runs were released [RUN(SAMN31779408):ReleaseDate="2023-02-23 23:38:18"] and P2 appeared in 2023. P2's data statement, sample IDs and Methods could not be checked; moderate confidence (DEC10)

</details>

<details>
<summary>Other candidates considered</summary>

Han C et al. 2025 Marine Biotechnology 10.1007/s10126-025-10510-4: growth GWAS of 175 eels, not three plus three. P8 (Yang 2024): 3-month-old juveniles, data under PRJNA1053665. P5 (Chen 2025): hybrid offspring, data under PRJNA1348105. P7 (Zhang 2026): M. favus, data on request. P6 (Xue X 2024): diet trial, data on request. Lin T et al. 2023 Research Square 10.21203/rs.3.rs-3134387/v1: microsatellites in 188 fish. Wang Y et al. 2025 10.1016/j.cbpa.2025.111804: a different group (Mu X), matched "Zengcheng" in Europe PMC search, not open access, not examined further

</details>

## Other papers in the review

**P4** · [Xue L, Jia D, Xu L, Huang Z, Fan H, Chen B, Yang L, Wang Z, Li D, Gao Y. 2021. Bulk and single-cell RNA-seq reveal the sexually dimorphic expression pattern of dmrtb1 in zig-zag eel (Mastacembelus armatus). Aquaculture 545:737194](https://doi.org/10.1016/j.aquaculture.2021.737194)

**P5** · [Chen Y, Zhang L, Lin X, Sheng H, Chen W, Cui M, Han C, Shu H. 2025. Growth performance, digestive capacity, and transcriptomic analysis of the hybrid offspring of Mastacembelus armatus x Mastacembelus favus. Animals 16:11](https://doi.org/10.3390/ani16010011)

**P6** · [Xue X, Chen Y, Yu Z, Feng Y, Zhang L, Han C, Yin X, Lu B, Shu H. 2024. Effects of diet supplemented with hydrolyzable tannin on the growth performance, antioxidant capacity, and muscle nutritional quality of juvenile Mastacembelus armatus. Aquaculture Nutrition 2024:8266189](https://doi.org/10.1155/2024/8266189)

**P7** · [Zhang L, Chen Y, Zhu W, Sheng H, Chen W, Li H, Cui M, Han C, Shu H. 2026. Sex-specific marker development and identification of an XY sex determination system in the tire track eel (Mastacembelus favus) via whole-genome resequencing. Animals 16:605](https://doi.org/10.3390/ani16040605)

**P8** · [Yang J, Lu B, Yu Z, Zhang L, Chen Y, Chen Z, Han C, Shu H. 2024. Multiple tissues transcriptome of zig-zag eel (Mastacembelus armatus) with different growth rates. Animals 14:248](https://doi.org/10.3390/ani14020248)
