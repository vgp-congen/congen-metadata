# *Balaenoptera acutorostrata* · Source papers

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA72723](#prjna72723) | 3 | Yim et al. 2014, Nature Genetics |
| [PRJNA274879](#prjna274879) | 4 | Park et al. 2015, BMC Genomics |
| [PRJNA335553](#prjna335553) | 2 | Malde et al. 2017, BMC Genomics |
| [PRJNA1018098](#prjna1018098) | 1 | No source paper found |

## PRJNA72723

[PRJNA72723](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA72723/) · Cetacea Genome sequencing and assembly · 3 samples

**P1** · [Yim HS, Cho YS, Guang X, Kang SG, Jeong JY, Cha SS, et al. (2014). Minke whale genome and aquatic adaptation in cetaceans. Nature Genetics 46(1):88-92](https://doi.org/10.1038/ng.2835)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement [P1:Accession codes] "Raw DNA and RNA sequencing reads have been submitted to the NCBI Sequence Read Archive database (SRA090057 and SRA091100)." The four sheet runs are in submission SRA090057 [D1]; the BioProject links PMID 24270359, this paper [BP(PRJNA72723)]. Per-sample yields match the supplement exactly: SRR924087 516,266,141 spots = Minke whale01 proper read pairs [P1:Supplementary Table 2] [RUN(SAMN02192644):spots="516266141"]; SRR926179 413,853,352 = Minke whale03 [RUN(SAMN02192670):spots="413853352"]; SRR896642 and SRR901891 (24.61 and 65.56 Gb) = the genome animal's 500 bp and 800 bp libraries [P1:Supplementary Table 4] [RUN(SAMN02192642):LibraryName="Genome_of_Insert_Size_500bp"]. The BioSample descriptions name the manuscript labels [R(SAMN02192670):description="Its PGI sample id is MinkeWhale-04, and it is denoted as Minke whale03 in the manuscript."]. Minor discrepancy: the paper gives a 400 bp insert for the resequenced whales, the run names 450 bp and 350 bp (papers_notes.md).

</details>

<details>
<summary>Other candidates considered</summary>

P4 (Westbury et al. 2019, linked from the BioProject): reuse; downloads fin whale reads and uses the minke assembly GCA_000493695.1 as a reference, generates no minke runs.

</details>

## PRJNA274879

[PRJNA274879](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA274879/) · Cetacea Genome sequencing · 4 samples

**P2** · [Park JY, An YR, Kanda N, An CM, An HS, Kang JH, et al. (2015). Cetaceans evolution: insights from the genome sequences of common minke whales. BMC Genomics 16:13](https://doi.org/10.1186/s12864-015-1213-1)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

No data statement or accession in P2, and the BioProject (submitted 2015-02-09, after P2's 2015-01-22 e-publication) links no paper [D6]. Several independent details match: the four sample numbers (S30, S34, S35, S37 [P2:Methods] = MW30, MW34, MW35, MW37 [R(SAMN03339797):name="MW30"]); per-sample total bases identical to the base [P2:Additional file 1 Table S11] (S30 51,959,636,648 = [RUN(SAMN03339797):bases="51959636648"]; S34 40,610,199,180 = [RUN(SAMN03339798):bases="40610199180"]; S35 47,488,854,074 = [RUN(SAMN03339799):bases="47488854074"]; S37 40,666,301,650 = [RUN(SAMN03339800):bases="40666301650"]); submitter Seoul National University [RUN(SAMN03339797):CenterName="SEOUL NATIONAL UNIVERSITY"], an author affiliation; HiSeq 2000 with 101-cycle paired reads [P2:Methods] = [RUN(SAMN03339797):avgLength="202"]. See calls.md (PRJNA274879 source).

</details>

## PRJNA335553

[PRJNA335553](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA335553/) · Pooled sequencing of minke populations for genetic marker development · 2 samples

**P3** · [Malde K, Seliussen BB, Quintela M, Dahle G, Besnier F, Skaug HJ, et al. (2017). Whole genome resequencing reveals diagnostic markers for investigating global migration and hybridization between minke whale species. BMC Genomics 18:76](https://doi.org/10.1186/s12864-016-3416-5)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement [P3:Availability of data and materials] "Sequencing data is available from the Sequencing Read Archive as BioProject PRJNA335553." The sheet runs are the pools AT1, AT2, PA1 and PA2 of [P3:Table 2] by library name [RUN(SAMN05447714):LibraryName="AT1"] [RUN(SAMN05447716):LibraryName="PA1"]; read counts match Table 2 for AT2, PA1 and PA2 (AT1 differs by 10.2 M reads, papers_notes.md). The project's B. bonaerensis pools AN1 and AN2 are not on the sheet [D3].

</details>

## PRJNA1018098

[PRJNA1018098](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1018098/) · Highly amplified KRTAP hair genes have been repurposed as 'baleen genes' in filter-feeding mysticete whales · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

No paper or preprint found for this project. The BioProject links none and does not say the data are unpublished [D6]; it is a five-species mysticete WGS submission by University of California Riverside under NSF grant DEB-1457735, runs released 2024-10-31 [D4]. Searches below found no article citing its accessions or title.

</details>

<details>
<summary>Other candidates considered</summary>

Incidental hits, none generating these runs: doi 10.1186/s12862-023-02107-z (ancient KRTAP lineages), PMID 33798433 (Springer et al. 2021 skin comparisons, older and not citing PRJNA1018098), Genes 2026 odontocete anosmia paper (doi 10.3390/genes17060651); PMC 7650863 and nuccore Z30011.1 are false hits on the string Z30011.

</details>

## Other papers in the review

**P4** · [Westbury MV, Petersen B, Lorenzen ED (2019). Genomic analyses reveal an absence of contemporary introgressive admixture between fin whales and blue whales, despite known hybrids. PLoS One 14(9):e0222004](https://doi.org/10.1371/journal.pone.0222004)
