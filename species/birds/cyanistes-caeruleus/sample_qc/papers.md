# *Cyanistes caeruleus* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA284903](#prjna284903) | 1 | Mueller et al. 2016, Molecular Ecology Resources |
| [PRJNA759394](#prjna759394) | 75 | Mueller et al. 2022, Molecular Ecology |

## PRJNA284903

[PRJNA284903](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA284903/) · Characterization of the genome and transcriptome of the blue tit Cyanistes caeruleus: polymorphisms, sex-biased expression and selection signals · 1 sample

**P2** · [Mueller JC, Kuhl H, Timmermann B, Kempenaers B (2016) Characterization of the genome and transcriptome of the blue tit Cyanistes caeruleus: polymorphisms, sex-biased expression and selection signals. Molecular Ecology Resources 16(2):549-561](https://doi.org/10.1111/1755-0998.12450)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data accessibility of P2: "The raw sequences are deposited at the NCBI/SRA archive under bioproject no. PRJNA284903" [P2:Data accessibility]. The paper describes generating these genome reads: "The genome of the single male reference blue tit (BT333_1) was sequenced by the Illumina HiSeq 2000 technique using a 500-bp and a 1000-bp insert paired-end library with 101-bp read length" [P2:DNA/RNA extraction and sequencing]. The sheet run SRR2040605 is the 1000-bp library of that bird: library LIB1000, insert 904, HiSeq 2000, 202-base spots [RUN(SAMN03734925):LibraryName="LIB1000"] [RUN(SAMN03734925):InsertSize="904"]; ENA experiment SRX1038904 "Illumina Truseq2 whole genome shotgun library preparation / Pippin Prep size selection" [D3:SRX1038904 DESIGN_DESCRIPTION]; BioSample isolate BT333_1 [R(SAMN03734925):isolate="BT333_1"]. The BioProject itself links PubMed 26220359, which is P2 [BP(PRJNA284903)] [D4]. The project's other runs are RNA-seq of ten birds and are not on the sheet [D2].

</details>

<details>
<summary>Other candidates considered</summary>

Mueller et al. 2023 Mol Biol Evol (10.1093/molbev/msad096): reuses the 2016 RNA-seq and generates new HiFi data; does not generate this genome run. Mueller et al. 2022 (P1): a different project of 10x data from 2015-2017 birds.

</details>

## PRJNA759394

[PRJNA759394](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA759394/) · Re-sequencing of 75 Blue tit (Cyanistes caeruleus) genomes · 75 samples

**P1** · [Mueller JC, Botero-Delgadillo E, Espíndola-Hernández P, Gilsenan C, Ewels P, Gruselius J, Kempenaers B (2022) Local selection signals in the genome of blue tits emphasize regulatory and neuronal evolution. Molecular Ecology 31(5):1504-1514](https://doi.org/10.1111/mec.16345)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data availability of P1: "The sequence data (fastq files) and the variant call format (VCF) file with all filtered variants and phased genotypes are deposited at the NCBI archive under bioproject number PRJNA759394" [P1:Data availability statement]. P1 describes generating them: "We selected 75 adult birds (40 males, 35 females) from the breeding population of Westerholz in the years 2015–2017" and "Sequencing libraries for each bird were individually prepared using the linked-read Chromium technology of 10× Genomics ... individually sequenced on a NovaSeq6000 device with a 2 × 151-bp setup" [P1:2.1, 2.2]. The project holds exactly 75 runs, one per BioSample, all NovaSeq 6000, 302-base spots [D1]; the BioProject title gives 75 genomes and links DOI 10.1111/mec.16345 [BP(PRJNA759394)] [D4]. BioSample sexes total 40 male and 35 female, as in P1. Sequencing yields (28.1-108.3 Gb per run, about 23-90x raw on a 1.2 Gb genome) fit the paper's final mean coverage of 28.4x (range 21.3-78.2x) after filtering (papers_notes.md).

</details>

<details>
<summary>Other candidates considered</summary>

Mueller et al. 2023 Mol Biol Evol (10.1093/molbev/msad096): cites P1 for the population, sequences other material (HiFi of one bird). Beck, Farine &amp; Kempenaers 2020 Proc R Soc B (10.1098/rspb.2019.2606): social-network study of the Westerholz population, no genome sequencing. Botero-Delgadillo et al. 2020 (P4): microsatellite genotypes of the population from which the 75 birds were drawn; not a sequencing source.

</details>

## Other papers in the review

**P4** · [Botero-Delgadillo E, Gilsenan C, Mueller JC, Kempenaers B (2020) Negative effects of individual heterozygosity on reproductive success in a wild bird population. Molecular Ecology 29(17):3196-3216](https://doi.org/10.1111/mec.15553)
