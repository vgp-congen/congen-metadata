# *Acridotheres tristis* · Source papers

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1054049 1](#prjna1054049-1) | 30 | Stuart et al. 2024, DNA Research |
| [PRJNA1054049 2](#prjna1054049-2) | 52 | Atsawawaranunt et al. 2025, Molecular Ecology |
| [PRJNA928557](#prjna928557) | 1 | Stuart et al. 2024, DNA Research |
| [PRJNA830721](#prjna830721) | 1 | Ray et al. 2023, Biologia |

## PRJNA1054049 1

[PRJNA1054049](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1054049/) · Whole genome resequencing of common myna (Acridotheres tristis) · 30 samples · part of the project, assigned by sample

**P1** · [Stuart KC, Johnson RN, Major RE, Atsawawaranunt K, Ewart KM, Rollins LA, Santure AW, Whibley A (2024) The genome of a globally invasive passerine, the common myna, Acridotheres tristis. DNA Research 31(2):dsae005](https://doi.org/10.1093/dnares/dsae005)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data statement: "The Illumina whole genome resequencing data is available under the BioProject accession number PRJNA1054049"; its methods: "representative common myna individuals from globally distributed native and invasive populations were whole genome resequenced (WGR) using short-read sequencing on the Illumina Novaseq platform (150 bp paired-end reads) with sequencing brokered by Custom Science, Australasia (Supplementary Table S1)" [P1:2.1] [P1:Data availability]. Its Table S1 lists exactly these 30 BioSamples with the bird IDs J718-J797 that are the run sample names [P1:Table S1] [RUN(SAMN38881494):SampleName="J753"]. The BioProject links P1 [BP(PRJNA1054049)]. These runs were released 2023-12-18, before P1 (February 2024). P2 later describes the same sequencing of all 82 birds and says "Some WGS samples (n = 30) were used in a previous study (Stuart et al. 2024)" [P2:2.1]; its Table S1.2 marks these 30 with Stuart_et_al_2024 = Yes [P2:Table S1.2, J753].

</details>

<details>
<summary>Other candidates considered</summary>

P2 (10.1111/mec.17607): describes the same sequencing effort but reports these 30 birds as used in P1 first; it is the source of the other 52 (next row). P7 (10.1111/mec.70211): reanalysis of the published WGS data ("All data analysed in this study have been previously published"). P3 (10.1038/s41437-023-00621-w) and P6 (10.1111/jbi.13473): DArTseq studies of the same specimens, not these WGS reads.

</details>

## PRJNA1054049 2

[PRJNA1054049](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1054049/) · Whole genome resequencing of common myna (Acridotheres tristis) · 52 samples · part of the project, assigned by sample

**P2** · [Atsawawaranunt K, Stuart KC, Whibley A, Ewart KM, Major RE, Johnson RN, Santure AW (2025) Parallel signatures of diet adaptation in the invasive common myna genome. Molecular Ecology 34(2):e17607](https://doi.org/10.1111/mec.17607)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 data statement: "All raw Illumina WGS reads used in this study are available on NCBI (NCBI BioProject accession number PRJNA1054049)"; methods: "Myna samples (n = 82) that had been previously extracted and sequenced using DArTseq ... were whole- genome resequenced (WGS) with 150 bp paired end reads on the Illumina NovaSeq platform, targeting 20× coverage ... all 82 samples are available under the BioProject accession number PRJNA1054049" [P2:2.1] [P2:Data Availability Statement]. Its Table S1.2 lists these 52 birds by the IDs used as run sample names (J726-J800), with accession "pending" and Stuart_et_al_2024 = No [P2:Table S1.2, J726] [RUN(SAMN43980009):SampleName="J726"]. The runs were released 2024-12-06, alongside P2 (2025, volume 34 issue 2). Per-bird depths in Table S1.2 track the pipeline mean depths (papers_notes.md).

</details>

<details>
<summary>Other candidates considered</summary>

P7 (10.1111/mec.70211): reuse of these data. P1 (10.1093/dnares/dsae005): does not list these 52 BioSamples in its Table S1. P3 and P6: DArTseq studies of the same specimens.

</details>

## PRJNA928557

[PRJNA928557](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA928557/) · Acridotheres tristis isolate:AcTrisAU Genome sequencing and assembly · 1 sample

**P1** · [Stuart KC, Johnson RN, Major RE, Atsawawaranunt K, Ewart KM, Rollins LA, Santure AW, Whibley A (2024) The genome of a globally invasive passerine, the common myna, Acridotheres tristis. DNA Research 31(2):dsae005](https://doi.org/10.1093/dnares/dsae005)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data statement: "The sequencing data used to create the genome assembly and annotation (10x Chromium linked-read, MinION Oxford Nanopore Technologies (ONT) long-read, and short-read cDNA) is available under the BioProject accession number PRJNA928557" [P1:Data availability]; the BioProject links P1 (PMID 38366840) and describes "the genome assembly of an Australian individual" [BP(PRJNA928557)]. The sheet run is the 10x linked-read experiment of that bird [RUN(SAMN32935147):LibraryName="AcTrisAU"] [D1]; P1 Table 1 gives 369,166,113 reads, the run's spot count. Only this run is on the sheet; the ONT and RNA-seq runs of the project [D2] are not.

</details>

## PRJNA830721

[PRJNA830721](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA830721/) · Sturnus tristis_CM2_WGS_Mt · 1 sample

**P4** · [Ray SD, Dey P, Sarkar I, Sharma SK, Quadros G, Pramod P, Kochiganti VHS, Singh RP (2023) Complete mitogenome of common myna (Acridotheres tristis) - characterization and phylogenetic implications. Biologia 78:1079-1091](https://doi.org/10.1007/s11756-023-01327-4)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 data statement: "All the sequences generated and utilized in this study are associated in the Accession numbers: BioProject, BioSample and SRA numbers are PRJNA830721, SAMN27737813 and SRR18885543. Mitogenome is submitted under accession no. OK542103" [P4:Data availability]; its methods describe the TruSeq PCR-free library of this road-killed bird sequenced on a NextSeq550 at SACON [P4:Methods]; the submitting centre is the Salim Ali Centre [RUN(SAMN27737813):CenterName="SALIM ALI CENTRE FOR ORNITHOLOGY AND NATURAL HISTORY"]. The BioProject itself links no paper [BP(PRJNA830721)].

</details>

## Other papers in the review

**P3** · [Atsawawaranunt K, Ewart KM, Major RE, Johnson RN, Santure AW, Whibley A (2023) Tracing the introduction of the invasive common myna using population genomics. Heredity 131(1):56-67](https://doi.org/10.1038/s41437-023-00621-w)

**P5** · [Baker AJ, Moeed A (1987) Rapid genetic differentiation and founder effect in colonizing populations of common mynas (Acridotheres tristis). Evolution 41(3):525-538](https://doi.org/10.1111/j.1558-5646.1987.tb05823.x)

**P6** · [Ewart KM, Griffin AS, Johnson RN, Kark S, Magory Cohen T, Lo N, Major RE (2019) Two speed invasion: assisted and intrinsic dispersal of common mynas over 150 years of colonization. Journal of Biogeography 46(1):45-57](https://doi.org/10.1111/jbi.13473)

**P7** · [Atsawawaranunt K, Stuart KC, Whibley A, Ewart KM, Rollins LA, Johnson RN, Santure AW (2026) Missing or mis-telling the story? Trade-offs for restriction-site associated compared to whole genome sequencing. Molecular Ecology e70211](https://doi.org/10.1111/mec.70211)
