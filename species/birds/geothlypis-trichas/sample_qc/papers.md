# *Geothlypis trichas* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1320661](#prjna1320661) | 1 | No source paper found |
| [PRJNA734331 1](#prjna734331-1) | 8 | Sly ND, Freeman-Gallant CR, Henschen AE, Minias P, Whittingh |
| [PRJNA734331 2](#prjna734331-2) | 5 | Dunn PO, Sly ND, Freeman-Gallant CR, Henschen AE, Bossu CM, |
| [PRJNA1424374](#prjna1424374) | 11 | Zamudio-Beltrán LE, Bossu CM, Bueno-Hernández AA, Dunn PO, S |

## PRJNA1320661

[PRJNA1320661](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1320661/) · Geothlypis trichas (Common yellowthroat) genome, bGeoTri1, sequence data · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

No paper found that reports generating these 10x runs. PRJNA1320661 is the G10K raw-data project of the VGP genome bGeoTri1 ("sequencing supported by him and by Piotr Minias to generate a high-quality reference genome as part of the G10K-VGP") [BP(PRJNA1320661)]; its record lists no publication and does not call the data unpublished or a pre-publication release, and its parent is the umbrella PRJNA593040, whose other child PRJNA589703 is the assembly GCA_009764595.1 [D6]. The runs were released in 2025 [RUN(SAMN12631222):ReleaseDate="2025-09-05 18:44:15"], six years after the assembly. The only paper NCBI links to the genome is P3, attached to the assembly project PRJNA589703 rather than to this raw-data project [D6]; P3 was not obtained. P1 already described the assembly in 2022 as "constructed by the G10K-Vertebrate Genomes Project (PRJNA589703)" [P2:SI Appendix, Reference genome and annotation], so P3 is unlikely to report generating these reads. No genome note was found for bGeoTri1.

</details>

<details>
<summary>Other candidates considered</summary>

P1: describes and uses the VGP assembly ("was constructed by the G10K-Vertebrate Genomes Project (PRJNA589703) with 52x coverage using PacBio Sequel I CLR, Illumina NovaSeq, Arima Genomics Hi-C and Bionano") [P2:SI Appendix, Reference genome and annotation]; it attributes the sequencing to the VGP and cites neither this project nor its runs: reuse of the assembly. P3: linked by NCBI to the assembly project PRJNA589703, not to these runs [D6]; not obtained; published 2024, after P1 had already used the assembly; treated as a user of the assembly unless its text shows otherwise. P4 and P6 align reads to the assembly ("aligned to the Common Yellowthroat reference genome"; GCA_009764595.1) [P4:Methods] [P6:Methods]: reuse.

</details>

## PRJNA734331 1

[PRJNA734331](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA734331/) · Common yellowthroat Raw sequence reads · 8 samples · part of the project, assigned by sample

**P1** · [Sly ND, Freeman-Gallant CR, Henschen AE, Minias P, Whittingham LA, Dunn PO. 2022. Molecular parallelism in signaling function across different sexually selected ornaments in a warbler. Proceedings of the National Academy of Sciences USA 119(8): e2120482119](https://doi.org/10.1073/pnas.2120482119)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data availability: "Raw sequencing reads from pooled whole-genome and RNA-seq analyses have been deposited in the Sequence Read Archive (https://www.ncbi.nlm.nih.gov/sra) (PRJNA734331)" [P1:Data availability]. P1 describes generating them: "We constructed a total of eight genomic DNA pools for WI and NY yellowthroats", "sequenced to 30x coverage on an Illumina HiSeq by Novogene" [P2:SI Appendix, DNA extraction and pooled sequencing]. These are the eight 2021 WGS samples of the project, submission SRA1244169, each titled "Pool-seq of Geothlypis trichas: adult male DNA" [D2:experiment_title], released before the paper [RUN(SAMN19678190):ReleaseDate="2021-06-12 05:33:42"], with names for the four NY and four WI ornament pools [R(SAMN19678190):name="NYHIBib"] [R(SAMN19678197):name="WILOMask"]. The project grants IOS-1601093 and IOS-1749044 [D6] are P1's. Raw bases (46-57 Gb per pool) fit P1's 30x target and its reported depths of 37.5-46.4x after alignment [P2:Table S1].

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Dunn et al. 2024): later study by the same group whose Dryad data include pool-seq VCFs ("AllPoolseq") and list P1 as a related article [D7]; it may reuse these pools; not obtained. P4 and P6: other data.

</details>

## PRJNA734331 2

[PRJNA734331](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA734331/) · Common yellowthroat Raw sequence reads · 5 samples · part of the project, assigned by sample

**P3** · [Dunn PO, Sly ND, Freeman-Gallant CR, Henschen AE, Bossu CM, Ruegg KC, Minias P, Whittingham LA. 2024. Sexually selected differences in warbler plumage are related to a putative inversion on the Z chromosome. Molecular Ecology 33(21): e17525](https://doi.org/10.1111/mec.17525)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

Inferred, P3 not obtained (calls.md). These five pooled BAM submissions (2024 submission SRA1961733) were registered by the same University of Wisconsin-Milwaukee group as P1 [RUN(SAMN43438091):CenterName="UNIVERSITY OF WISCONSIN-MILWAUKEE"] and released on 2024-09-06 [RUN(SAMN43438091):ReleaseDate="2024-09-06 13:12:46"]. P3 (Dunn, Sly, ... Whittingham) appeared online 2024-09-13, and its Dryad dataset, published 2024-08-28 with P3 as primary article, holds pool-seq VCFs ("AllPoolseq_notZ_ad.maf5.Q30.biAll.numChr.vcf.gz", "AllPoolseq_Zad.numChr.vcf") [D7]. P3 compares Z-chromosome variation "east and west of the Appalachian Mountains" and between "an eastern (New York) and western (Wisconsin) population" [P3:Abstract]; the pools come from New York, Wisconsin (males and, separately, females, as a Z-chromosome study would need), Florida and Arizona [R(SAMN43438094):title="BAM file with alignment of 40 pooled common yellowthroats in New York to GeoTri_VGP_Genbank.fa using bwa (read groups added)"] [R(SAMN43438096):title="BAM file with alignment of 39 female common yellowthroats (pooled) in Wisconsin to GeoTri_VGP_Genbank.fa using bwa (read groups added)"]. Not checked: P3's data statement, methods and pool list. A gray-crowned yellowthroat pool from Belize in the same submission (SAMN43438093) is not on the sheet [D2].

</details>

<details>
<summary>Other candidates considered</summary>

P1: describes only its eight 2021 NY and WI ornament pools of 35-47 males [P2:SI Appendix, DNA extraction and pooled sequencing]; its data statement predates this 2024 submission. P4 and P6: individual low-coverage WGS in another project.

</details>

## PRJNA1424374

[PRJNA1424374](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1424374/) · WGS of Common Yellowthroat (Geothlypis trichas) · 11 samples

**P4** · [Zamudio-Beltrán LE, Bossu CM, Bueno-Hernández AA, Dunn PO, Sly ND, Rayne C, Anderson EC, Hernández-Baños BE, Ruegg KC. 2024. Parallel and convergent evolution in genes underlying seasonal migration. Evolution Letters 9(2): 189-208](https://doi.org/10.1093/evlett/qrae064)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P4's data statement names only Dryad ("Individual genotype data ... are available on Dryad: https://doi.org/10.5061/dryad.4j0zpc8j9") [P4:Data and code availability] and the project links no paper [D6], so the link is a match (calls.md). The project description summarises P4: it uses "genomic data across the breeding range" to study "migratory and resident populations within the eastern and western groups" in "three replicate migratory-resident comparisons" and finds "evidence of parallel evolution at the genic level, particularly in genes linked to biological time keeping" [BP(PRJNA1424374)], as P4 reports "wide-spread support for parallel evolution at the genic level, particularly in genes that mediate biological timekeeping" [P4:Abstract]. Its grants (DEB-1942313, IOS-1749044, WW-202R-17, PAPIIT IN214523, EPM-2022-3) [D6] are those funding P4 [P4:Funding]. All 11 sheet birds are listed by ID in P4's sample table with the same localities, coordinates and migratory phenotypes as their records [P5:Table S1]. Methods match: individual Nextera whole-genome libraries, several lanes merged per bird [P4:Methods]; the sheet birds have two libraries each (Plate2-6 and Plate3-4) except two [RUN(SAMN55383022):LibraryName="17N01020-Plate2-6"] [RUN(SAMN55383022):LibraryName="17N01020-Plate3-4"]. Across the project the median raw yield is 2.87x per bird [D3] against P4's "average coverage of 2.88X"; the 11 sheet birds are the deepest (8-20x). Discrepancies: the project holds 234 BioSamples against P4's 202 birds [D3], and ENA labels the Plate2-6 runs HiSeq 1500 [RUN(SAMN55383022):Model="Illumina HiSeq 1500"] where P4 reports HiSeq4000 lanes [P4:Methods].

</details>

<details>
<summary>Other candidates considered</summary>

P6 (Bobowski et al. 2025): same laboratory and library method, low-coverage WGS of "148 breeding individuals" [P6:Results], but its data statement points to a Dryad share link [P6:Data availability], it lists no individual IDs, and the project description matches P4, not P6; it may share birds with this project but is not the source of these 11.

</details>

## Other papers in the review

**P6** · [Bobowski TJ, Bossu C, Rueda-Hernández R, Schweizer T, Tello-Lopez I, Smith TB, Feldman R, Cohen E, Ruegg K. 2025. Factors underlying migratory timing of a seasonally migrating bird. Scientific Reports 15: 8527](https://doi.org/10.1038/s41598-025-93442-2)
