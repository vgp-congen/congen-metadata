# *Grus americana* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB80530](#prjeb80530) | 53 | Fontsere et al. 2025, Molecular Ecology |
| [PRJNA545868](#prjna545868) | 1 | Feng et al. 2020, Nature |
| [PRJNA1008089](#prjna1008089) | 1 | Fontsere et al. 2025, Molecular Ecology |
| [PRJNA1219299](#prjna1219299) | 1 | Fontsere et al. 2025, Molecular Ecology |
| [PRJNA1219300](#prjna1219300) | 1 | Fontsere et al. 2025, Molecular Ecology |

## PRJEB80530

[PRJEB80530](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB80530/) · Persistent genomic erosion in whooping cranes despite demographic recovery · 53 samples

**P1** · [Fontsere C, Speak SA, Caven AJ, Rodríguez JA, Wang X, Pacheco C, Cassatt-Johnstone M, Femerling G, Maloney B, Balacco J, Collins J, Sims Y, Abueg L, Fedrigo O, Jarvis ED, Hartup BK, Shapiro B, Gilbert MTP, van Oosterhout C, Morales HE (2025). Persistent genomic erosion in whooping cranes despite demographic recovery. Molecular Ecology 34(23):e70088](https://doi.org/10.1111/mec.70088)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Data Availability Statement: "All raw data generated in this study has been uploaded to the European Nucleotide Archive (ENA; Accession no. PRJEB80530). The metadata of these samples can be found in Table S2" [P1:Data Availability]. All 53 sheet samples match P1 Table S2 rows by sample name (37 modern EB birds, 16 KU/MCZ museum specimens) [P1:Table S2]; the 95 sheet runs are all the runs of the project [D1:filereport_PRJEB80530]. Seven museum specimens have extra _L1/_L3 runs, matching P1 "We increased the sequencing effort for seven of the historical samples" [P1:Methods 2.2.2]. BioProject title and description match the paper [BP(PRJEB80530)].

</details>

<details>
<summary>Other candidates considered</summary>

doi 10.1101/2024.12.12.628160: bioRxiv preprint of the same study (P1 is the published version)

</details>

## PRJNA545868

[PRJNA545868](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA545868/) · Bird 10,000 Genomes (B10K) Project - Family phase · 1 sample

**P2** · [Feng S, Stiller J, Deng Y, Armstrong J, Fang Q, Reeve AH, et al. (2020). Dense sampling of bird diversity increases power of comparative genomics. Nature 587:252-257](https://doi.org/10.1038/s41586-020-2873-9)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 Data availability: the "genome assemblies and annotations of 267 species generated in this study have been deposited in the NCBI SRA and GenBank under accession PRJNA545868" [P2:Data availability]; P2 Supplementary Table 1 row B10K-DU-012-65 lists PRJNA545868, BioSample SAMN12253918 and the four sheet runs SRR9947097, SRR9946407, SRR9946602, SRR9946476 [P2:Supplementary Table 1]; the BioProject links PMID 33177665 [BP(PRJNA545868)].

</details>

## PRJNA1008089

[PRJNA1008089](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008089/) · Grus americana (whooping crane) genome, bGruAme1, sequence data. · 1 sample

**P1** · [Fontsere C, Speak SA, Caven AJ, Rodríguez JA, Wang X, Pacheco C, Cassatt-Johnstone M, Femerling G, Maloney B, Balacco J, Collins J, Sims Y, Abueg L, Fedrigo O, Jarvis ED, Hartup BK, Shapiro B, Gilbert MTP, van Oosterhout C, Morales HE (2025). Persistent genomic erosion in whooping cranes despite demographic recovery. Molecular Ecology 34(23):e70088](https://doi.org/10.1111/mec.70088)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Methods 2.1 describes generating the reference genome "from two parents and a male offspring collected at the International Crane Foundation (ICF) in 2019", scaffolded "with 10× Genomics (111×)" and deposited as GCA_028858705.1 [P1:Methods 2.1]; that assembly was built from SAMN32775697 [R(SAMN32775697):isolate="bGruAme1"], whose single sheet run is the 10x library bGruAme1_10X_1 [RUN(SAMN32775697):LibraryName="bGruAme1_10X_1"] [D1:SRX21452201 TITLE]; P1 Table S1 lists the 10X linked-read kits [P1:Table S1]. The BioProject names the same trio and ICF [BP(PRJNA1219299)]. P1's data statement names only PRJEB80530, so the link is inferred (DEC18). Volume: 106.8 Gb in the sheet run vs 111x stated by P1 (about 140 Gb at 1.26 Gb); no other 10x run exists in the project [D1:filereport_PRJNA1008089].

</details>

## PRJNA1219299

[PRJNA1219299](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1219299/) · Grus americana (whooping crane) genome, bGruAme2, sequence data · 1 sample

**P1** · [Fontsere C, Speak SA, Caven AJ, Rodríguez JA, Wang X, Pacheco C, Cassatt-Johnstone M, Femerling G, Maloney B, Balacco J, Collins J, Sims Y, Abueg L, Fedrigo O, Jarvis ED, Hartup BK, Shapiro B, Gilbert MTP, van Oosterhout C, Morales HE (2025). Persistent genomic erosion in whooping cranes despite demographic recovery. Molecular Ecology 34(23):e70088](https://doi.org/10.1111/mec.70088)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject describes bGruAme2 as the mother of the trio used "for a trio-based high-quality reference genome", coordinated by H. E. Morales and T. Gilbert [BP(PRJNA1219299)], who are P1 authors; P1 Methods 2.1: "For each parent, we generated Illumina PE 150 bp (88×)" [P1:Methods 2.1] [P1:Table S1]. The sheet run bGruAme2_Illumina_1 holds 87.3 Gb (about 69x of 1.26 Gb) [RUN(SAMN32775744):LibraryName="bGruAme2_Illumina_1"]; P1's data statement names only PRJEB80530 (DEC18).

</details>

## PRJNA1219300

[PRJNA1219300](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1219300/) · Grus americana (whooping crane) genome, bGruAme3, sequence data · 1 sample

**P1** · [Fontsere C, Speak SA, Caven AJ, Rodríguez JA, Wang X, Pacheco C, Cassatt-Johnstone M, Femerling G, Maloney B, Balacco J, Collins J, Sims Y, Abueg L, Fedrigo O, Jarvis ED, Hartup BK, Shapiro B, Gilbert MTP, van Oosterhout C, Morales HE (2025). Persistent genomic erosion in whooping cranes despite demographic recovery. Molecular Ecology 34(23):e70088](https://doi.org/10.1111/mec.70088)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject describes bGruAme3 as the father of the same trio [BP(PRJNA1219300)]; P1 Methods 2.1: "For each parent, we generated Illumina PE 150 bp (88×)" [P1:Methods 2.1] [P1:Table S1]. The sheet run bGruAme3_Illumina_1 holds 87.5 Gb [RUN(SAMN32775745):LibraryName="bGruAme3_Illumina_1"]; P1's data statement names only PRJEB80530 (DEC18).

</details>

## Other papers in the review

**P3** · [Thompson HL, Caven AJ, Gordon NM (2025). Renesting propensity of reintroduced Eastern Migratory whooping cranes. Wild 2:19](https://doi.org/10.3390/wild2020019)
