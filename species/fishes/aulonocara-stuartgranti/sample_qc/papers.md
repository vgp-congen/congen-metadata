# *Aulonocara stuartgranti* · Source papers

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB1254 1](#prjeb1254-1) | 3 | Malinsky et al. 2018, Nature Ecology &amp; Evolution |
| [PRJEB1254 2](#prjeb1254-2) | 3 | Malinsky et al. 2018, Nature Ecology &amp; Evolution |
| [PRJEB21343](#prjeb21343) | 5 | Blumer et al. 2025, Science |
| [PRJEB48145](#prjeb48145) | 24 | Unpublished (stated by the BioProject) |

## PRJEB1254 1

[PRJEB1254](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB1254/) · Cichlid_diversity_sequencing___WTMGM_student_project · 3 samples · part of the project, assigned by sample

**P1** · [Malinsky M, Svardal H, Tyers AM, Miska EA, Genner MJ, Turner GF, Durbin R (2018). Whole genome sequences of Malawi cichlids reveal multiple radiations interconnected by gene flow. Nature Ecology &amp; Evolution 2(12):1940-1955](https://doi.org/10.1038/s41559-018-0717-x)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data statement: "Raw data have been deposited at the NCBI Sequence Read Archive under BioProject PRJEB1254; sample accessions are listed in Supplementary Table 4" [P1:Supplementary Methods, DNA extraction and sequencing]; Table S4 lists "Lake Malawi trios SAMEA1920096-SAMEA1920098 A. stuartgranti" [P1:Supplementary Table 4]. P1 describes generating them: "we reared offspring of three species ... We sequenced both parents and one offspring of each to high coverage (40x)" [P1:Results, Low per-generation mutation rate]; "The nine trio samples were multiplexed across eight lanes using the v3 chemistry" (100 bp reads) [P1:Supplementary Methods, DNA extraction and sequencing]. The sheet runs match: 6-7 HiSeq 2000 runs of 200 bp read pairs per sample from one library each [RUN(SAMEA1920096):LibraryName="6813806"] [RUN(SAMEA1920097):LibraryName="6813818"] [RUN(SAMEA1920098):LibraryName="6813830"] [RUN(SAMEA1920096):Model="Illumina HiSeq 2000"]; ENA holds nine runs per sample (eight lanes plus one), and the sheet uses six or seven of them [D2].

</details>

<details>
<summary>Other candidates considered</summary>

P2 reuses them ("118 samples were already sequenced as part of our earlier study (31)", ref 31 = P1) [P2:Supplementary Materials, Sample collection for short-read sequencing]; P3 reuses them from the P2 callset [P3:Materials and methods, Cross design]; P4 reuses PRJEB1254 Diplotaxodon data only [P4:Data Availability]. Other PMC full-text hits for PRJEB1254, read 2026-12-21 and all reuse or other species: 10.1186/s13059-025-03475-z and its preprint 10.1101/2024.04.01.587621 (transposable elements; "available on SRA (BioProjects PRJEB1254, ...)", samples in a supplement), 10.1016/j.isci.2023.108669 (A. calliptera VCF), 10.1186/s12859-023-05169-4 (PSReliP; "we selected BioSample accessions from BioProject PRJEB1254"), 10.1038/s41467-021-26166-2 (methylomes; variant calls "downloaded from NCBI Short Read Archive BioProjects PRJEB1254"), 10.1080/23802359.2016.1222252, 10.1080/23802359.2016.1222253 and 10.1080/23802359.2016.1176876 (mitogenomes of other species), 10.1002/evl3.20 ("We downloaded data ... PRJEB1254"), 10.1126/science.aac9927 (Lake Massoko A. calliptera)

</details>

## PRJEB1254 2

[PRJEB1254](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB1254/) · Cichlid_diversity_sequencing___WTMGM_student_project · 3 samples · part of the project, assigned by sample

**P1** · [Malinsky M, Svardal H, Tyers AM, Miska EA, Genner MJ, Turner GF, Durbin R (2018). Whole genome sequences of Malawi cichlids reveal multiple radiations interconnected by gene flow. Nature Ecology &amp; Evolution 2(12):1940-1955](https://doi.org/10.1038/s41559-018-0717-x)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P2, written by the same group, lists all three with BioProject PRJEB1254 in its Table S1 (specimens 430, EM7, EM19) [P2:Table S1] and states that its 118 PRJEB1254 samples "were already sequenced as part of our earlier study (31)", ref 31 being P1 [P2:Supplementary Materials, Sample collection for short-read sequencing]. P1 deposited its data in PRJEB1254 [P1:Supplementary Methods, DNA extraction and sequencing] and sequenced on HiSeq 2000 with "v3 chemistry (generating 100bp paired-end reads) or Illumina HiSeq v4 reagents (125bp paired-end reads)" [P1:Supplementary Methods, DNA extraction and sequencing]; the sheet runs match: SAMEA1877489 three HiSeq 2000 runs of 200 bp read pairs released 2013 [RUN(SAMEA1877489):Model="Illumina HiSeq 2000"] [RUN(SAMEA1877489):avgLength="200"], SAMEA2661292 and SAMEA2661294 one run each of 250 bp read pairs released 2015 [RUN(SAMEA2661292):avgLength="250"] [RUN(SAMEA2661294):avgLength="250"], all from the Sanger centre [RUN(SAMEA1877489):CenterName="SC"]. Against: P1 Supplementary Table 4 does not list these BioSamples and P1 does not describe them [P1:Supplementary Table 4]; they were sequenced in P1's project and period but not used there. Inference explained in calls.md (DEC14).

</details>

<details>
<summary>Other candidates considered</summary>

P2 is not the source: it says these were already sequenced for P1. P3 reuses them from the P2 callset [P3:Table S1]. Other PMC full-text hits for PRJEB1254, read 2026-12-21 and all reuse or other species: 10.1186/s13059-025-03475-z and its preprint 10.1101/2024.04.01.587621 (transposable elements; "available on SRA (BioProjects PRJEB1254, ...)", samples in a supplement), 10.1016/j.isci.2023.108669 (A. calliptera VCF), 10.1186/s12859-023-05169-4 (PSReliP; "we selected BioSample accessions from BioProject PRJEB1254"), 10.1038/s41467-021-26166-2 (methylomes; variant calls "downloaded from NCBI Short Read Archive BioProjects PRJEB1254"), 10.1080/23802359.2016.1222252, 10.1080/23802359.2016.1222253 and 10.1080/23802359.2016.1176876 (mitogenomes of other species), 10.1002/evl3.20 ("We downloaded data ... PRJEB1254"), 10.1126/science.aac9927 (Lake Massoko A. calliptera)

</details>

## PRJEB21343

[PRJEB21343](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB21343/) · Whole_genome_sequences_of_Lake_Malawi_haplochromine_cichlid_fish · 5 samples

**P2** · [Blumer LM, Burskaia V, Artiushin I, Saha J, Camacho Garcia J, et al., Durbin R, Svardal H (2025). Introgression dynamics of sex-linked chromosomal inversions shape the Malawi cichlid radiation. Science 388(6752):eadr9961](https://doi.org/10.1126/science.adr9961)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 data statement: "Accession numbers of raw sequencing data are given in Table S1" [P2:Data and materials availability]; Table S1 lists all five BioSamples with BioProject PRJEB21343 (cichlid6993906, cichlid6993969, cichlid6993970, cichlid7020364, cichlid7050633) [P2:Table S1]. P2 generated them: "the majority of remaining samples derive from specimens collected in the wild in Malawi during field trips in 2016 and 2017. Four samples were acquired in the UK through the aquarium trade" and libraries were "standard IHTP WGS NEB UltraII", sequenced on HiSeq platforms [P2:Supplementary Materials, Sample collection for short-read sequencing; Short read sequencing]. Per-sample depths in Table S1 (16.25, 17.06, 17.48, 16.58, 17.17) track the sheet run bases at a constant ratio of 1.05 depth per Gb [RUN(SAMEA117805487):bases="15489322998"] [RUN(SAMEA117805548):bases="16632667214"]; HiSeq X Ten runs [RUN(SAMEA117805487):Model="HiSeq X Ten"].

</details>

<details>
<summary>Other candidates considered</summary>

P4 reuses PRJEB21343 for Diplotaxodon ("Raw whole-genome sequencing reads for Diplotaxodon samples published in previous studies are available ... under BioProjects PRJEB1254, PRJEB15289, and PRJEB21343") [P4:Data Availability]; P3 reuses the P2 callset [P3:Table S1].

</details>

## PRJEB48145

[PRJEB48145](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB48145/) · WGS_from_laboratory_crosses_of_cichlid_fish · 24 samples

**Unpublished (stated by the BioProject)**

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject says "This data is part of a pre-publication release" [BP(PRJEB48145)] and no paper reports these 24 A. stuartgranti. They are standard WGS libraries of fin clips collected 2024-07-17 at the Cambridge aquaria [R(SAMEA115844138):collection date="2024-07-17"], submitted together in ERA31204796 with 38 A. calliptera and 133 hybrid samples [D4]. P3, the only paper citing PRJEB48145, sequenced "only the male founder and the F1, F2, and F3 adult males" of an A. stuartgranti x A. calliptera cross [P3:Materials and methods, Cross design] and its Table S1 of 25 Aulonocara contains none of these BioSamples [P3:Table S1]; these 24 include 12 females [R(SAMEA115844140):sex="FEMALE"]. P2 Table S5 lists one A. stuartgranti G0 male at 21.1x whose BioSample was "&lt;added_before_publication&gt;" [P2:Table S5]; whether it is one of these 24 cannot be established (DEC15).

</details>

<details>
<summary>Other candidates considered</summary>

P3 (cross hybrids and founder only; none of these BioSamples in its Table S1). P2 (Table S5 cross samples; Table S1 does not list these BioSamples).

</details>

## Other papers in the review

**P3** · [Morris J, Rivas-Sanchez DF, Elkin J, Hickey A, Fischer B, Marconi A, Durbin R, Turner GF, Santos ME, Montgomery SH, Peichel C (2026). Genetic architecture of cichlid brain morphology. Genetics 234(4):iyag300](https://doi.org/10.1093/genetics/iyag300)

**P4** · [Camacho Garcia JI, Malinsky M, Joyce DA, Santos ME, Vernaz G, Ngochera MJ, Svardal H, Chang B (2025). Widespread genetic signals of visual system adaptation in deepwater cichlid fishes. Molecular Biology and Evolution 42(7):msaf147](https://doi.org/10.1093/molbev/msaf147)
