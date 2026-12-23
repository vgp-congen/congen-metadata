# *Cyclopterus lumpus* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1218516](#prjna1218516) | 64 | Horaud et al. 2025, Ecology and Evolution |
| [PRJNA1462766](#prjna1462766) | 1 | Holborn et al. 2022, Molecular Ecology Resources |
| [PRJNA781657](#prjna781657) | 1 | No source paper found |

## PRJNA1218516

[PRJNA1218516](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1218516/) · ALLOCHRONY IN ATLANTIC LUMPFISH: GENOMIC AND OTOLITH SHAPE DIVERGENCE BETWEEN SPRING AND AUTUMN SPAWNERS · 64 samples

**P1** · [Horaud M, Raventós N, Præbel K, Galià-Camps C, Pegueroles C, Carreras C, Pascual M, Tuset VM, Bhat S, Lynghammar A (2025). Allochrony in Atlantic Lumpfish: Genomic and Otolith Shape Divergence Between Spring and Autumn Spawners. Ecology and Evolution 15(2):e70946](https://doi.org/10.1002/ece3.70946)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "The raw short-read sequences utilized for all bioinformatics analyses in this study have been deposited in the National Center for Biotechnology Information Sequence Read Archive under BioProject ID: PRJNA1218516" [P1:Data Availability Statement]; the BioProject record links the paper (DOI 10.1002/ece3.70946) [BP(PRJNA1218516)] [D9]. P1 generated the data: fin-clip DNA from 64 gillnetted mature females, Novogene 150 bp paired-end NovaSeq 6000 libraries [P1:Methods 2.1, 2.3]. All 64 sheet samples are named as the 64 fish of [P1:Table S1] (N21F, N22S, S21F, S21S and S22S codes; counts 18, 10, 18, 8, 10 as in [P1:Table 1]), and every run spot count matches the fish's read count in [P1:Table S2] within 0.05 million (e.g. N21F01 25.6 M, [RUN(SAMN46524662):spots="25560882"]); submitter UiT The Arctic University of Norway, release 2025-02-18 [D1].

</details>

<details>
<summary>Other candidates considered</summary>

none: the only accession hit was P1

</details>

## PRJNA1462766

[PRJNA1462766](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1462766/) · Cyclopterus lumpus (lumpfish) genome, fCycLum1, sequence data · 1 sample

**P2** · [Holborn MK, Einfeldt AL, Kess T, Duffy SJ, Messmer AM, Langille BL, Brachmann MK, Gauthier J, Bentzen P, Knutsen TM, Kent M, Boyce D, Bradbury IR (2022). Reference genome of lumpfish Cyclopterus lumpus Linnaeus provides evidence of male heterogametic sex determination through the AMH pathway. Molecular Ecology Resources 22(4):1427-1439](https://doi.org/10.1111/1755-0998.13565)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links Rhie et al. 2021 [BP(PRJNA1462766)] [D9], but that paper does not cover lumpfish (P4, rejected). Holborn et al. 2022 reports generating the reference: "A single adult male Lumpfish from the OSC was selected for sequencing to assemble a reference genome as part of the Vertebrate Genomes Project (VGP)", using "PacBio continuous long reads, 10x-Genomics linked reads, Arima Genomics Hi-C chromatin conformation capture, and Bionano Genomics DLS optical mapping" [P3:Methods 2.2], and gives the assembly as GCA_009769545.1 [P3:Results 3.1], which NCBI lists as built from SAMN12629502 [D7]. Independent matches: VGP isolate [R(SAMN12629502):isolate="fCycLum1"], one male [R(SAMN12629502):sex="male"], heart muscle ("Muscle tissue from the heart was flash frozen", [R(SAMN12629502):tissue="muscle/heart"]), and the sheet runs are 10X linked-read libraries [D4]. The paper names no BioProject or run accession (its data statement points to GenBank, ENA and GenomeArk for the assembly), and these runs were released in 2023 [RUN(SAMN12629502):ReleaseDate="2023-07-21 12:21:00"], after publication, under a later data project; so the link to these runs is inferred (calls.md). Parent: TopAdmin PRJNA562201 [D9]. Read in the accepted manuscript P3; the published version P2 was not obtained.

</details>

<details>
<summary>Other candidates considered</summary>

P4 (Rhie et al. 2021, Nature; linked from the BioProject): describes the VGP pipeline; lumpfish absent from its text and Supplementary Tables ST8 and ST9, so it did not report these data. 10.3897/zookeys.1129.91543 (Europe PMC hit for SAMN12629502): a phylogenomic survey reusing VGP assemblies. 10.3390/genes14101870 (hit for umbrella PRJNA562003): a lumpfish population genomics paper mapping to the reference; reuse.

</details>

## PRJNA781657

[PRJNA781657](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA781657/) · Cyclopterus lumpus isolate:Atl_lumpfish Genome sequencing and assembly · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

No paper found that reports generating these data. The BioProject record gives no publication; its grant is "Whole Genome Sequencing and Transcriptome Profiling in Response to Vaccination of Cleaner Fish Cyclopterus lumpus and Tautogolabrus adsperus" (Genome Canada and partners) [D9]. The GenBank WGS master record of the assembly built from these data (lmpF_NL, GCA_021186565.1) cites "Atlantic Lumpfish genome", JOURNAL "Unpublished" (Segovia, Santander, Swanson and Boyce, Memorial University of Newfoundland) [D6]; the BioProject itself does not say unpublished [BP(PRJNA781657)], so the status is "none found". Sheet run SRR17386253 is one of three Illumina runs of the project (PacBio Sequel II runs also present) [D3].

</details>

<details>
<summary>Other candidates considered</summary>

P5 (Chakraborty et al. 2022, Biology; Santander and Boyce co-authors): small-RNA study of JBARB lumpfish mapped to "the lumpfish reference genome"; does not describe this genome or animal. P6 (Chakraborty et al. 2022, Microorganisms; Segovia, Santander and Boyce co-authors): RNA-seq infection study of JBARB juveniles; does not describe this genome or animal.

</details>

## Other papers in the review

**P3** · [Holborn MK, Einfeldt AL, Kess T, et al. (2022). Reference genome of lumpfish Cyclopterus lumpus Linnaeus provides evidence of male heterogametic sex determination through the AMH pathway. Accepted manuscript of Molecular Ecology Resources 22(4):1427-1439, deposited in NMBU Brage and NVA](https://doi.org/10.1111/1755-0998.13565)

**P4** · [Rhie A, McCarthy SA, Fedrigo O, et al. (2021). Towards complete and error-free genome assemblies of all vertebrate species. Nature 592:737-746](https://doi.org/10.1038/s41586-021-03451-0)

**P5** · [Chakraborty S, Woldemariam NT, Visnovska T, Rise ML, Boyce D, Santander J, Andreassen R (2022). Characterization of miRNAs in Embryonic, Larval, and Adult Lumpfish Provides a Reference miRNAome for Cyclopterus lumpus. Biology 11(1):130](https://doi.org/10.3390/biology11010130)

**P6** · [Chakraborty S, Hossain A, Cao T, Gnanagobal H, Segovia C, Hill S, Monk J, Porter J, Boyce D, Hall JR, Bindea G, Kumar S, Santander J (2022). Multi-Organ Transcriptome Response of Lumpfish (Cyclopterus lumpus) to Aeromonas salmonicida Subspecies salmonicida Systemic Infection. Microorganisms 10(11):2113](https://doi.org/10.3390/microorganisms10112113)
