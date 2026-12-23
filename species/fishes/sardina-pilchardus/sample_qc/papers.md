# *Sardina pilchardus* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB27990](#prjeb27990) | 1 | Louro B, De Moro G, Garcia C, Cox CJ, et al. 2019. A haploty |
| [PRJNA481265](#prjna481265) | 1 | Machado AM, Tørresen OK, Kabeya N, Couto A, et al. 2018. "Ou |
| [PRJNA688514 1](#prjna688514-1) | 6 | da Fonseca RR, Campos PF, Rey-Iglesia A, Barroso GV, et al. |
| [PRJNA688514 2](#prjna688514-2) | 1 | da Fonseca RR, Campos PF, Rey-Iglesia A, Barroso GV, et al. |
| [PRJNA1215307](#prjna1215307) | 34 | Sabatino SJ, Cabezas MP, Pereira P, Garrido S, et al. 2025. |

## PRJEB27990

[PRJEB27990](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB27990/) · De novo assembly of sardine genome · 1 sample

**P1** · [Louro B, De Moro G, Garcia C, Cox CJ, et al. 2019. A haplotype-resolved draft genome of the European sardine (Sardina pilchardus). GigaScience 8(5):giz059](https://doi.org/10.1093/gigascience/giz059)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data statement: "Raw data, assembled transcriptomes, and assembled genomes are available at the European Bioinformatics Institute ENA archive with the project accession PRJEB27990." [P1:Availability of supporting data and materials]. P1 Methods describe generating these data: one adult female caught off Olhão, "Microfluidic partitioned gDNA libraries using the 10x Genomics Chromium System", HiSeq X Ten, "759 million paired-end reads ... 113.8 gigabase pairs" [P1:Genome sequencing]; the single sheet run has [RUN(SAMEA4809152):spots="379285162"] (2 x 379.3 M reads = 759 M) on [RUN(SAMEA4809152):Model="HiSeq X Ten"]. It is the project's only WGS run; the other 11 runs are RNA-Seq [D1].

</details>

## PRJNA481265

[PRJNA481265](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA481265/) · Sardina pilchardus (European pilchard ) · 1 sample

**P2** · [Machado AM, Tørresen OK, Kabeya N, Couto A, et al. 2018. "Out of the Can": A draft genome assembly, liver transcriptome, and nutrigenomics of the European sardine, Sardina pilchardus. Genes 9(10):485](https://doi.org/10.3390/genes9100485)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links PMID 30304855 [BP(PRJNA481265)] = P2. P2 states "All accession numbers are indicated in Supplementary Table S1 of Supplementary File 2" and that table lists "Genome raw data &#124; SRR7535145" [P2:Supplementary File 2, Table S1], the single sheet run [RUN(SAMN09664902):LibraryName="spilchardus-muscle"]. P2 Methods describe one specimen caught off Esposende sequenced as one TruSeq Nano 150 bp paired-end library on HiSeq X Ten ("69.0 Gbp of raw reads"; SRA holds 59.1 Gb, see papers_notes.md).

</details>

## PRJNA688514 1

[PRJNA688514](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA688514/) · Population genomics of European sardines · 6 samples · part of the project, assigned by sample

**P3** · [da Fonseca RR, Campos PF, Rey-Iglesia A, Barroso GV, et al. 2024. Population genomics reveals the underlying structure of the small pelagic European sardine and suggests low connectivity within Macaronesia. Genes 15(2):170](https://doi.org/10.3390/genes15020170)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 data statement: "The Illumina fastq files raw reads are deposited in NCBI Sequence Read Archive (Bioproject accession no.: PRJNA688514, samples accession no.: SRR13325046, SRR13324980, ..." [P3:Data Availability Statement]; the list includes all 12 sheet runs of these six samples (one HC and one LC library each, e.g. [RUN(SAMN17179014):LibraryName="A1HC"] and [RUN(SAMN17179014):LibraryName="A1LC"]). Their BioSample names SPA1, SPG5, SPG8, SPM1, SPT1, SPT6 are rows of P3 Table S1 ("this study", nuclear depth 14.7-23.9x) [P3:Table S1]. P3 says NovaSeq 6000 while SRA records [RUN(SAMN17179014):Model="Illumina HiSeq 4000"]; the run list and per-sample depths agree, so the link stands.

</details>

<details>
<summary>Other candidates considered</summary>

10.22541/au.161628445.52373083/v3 (Authorea 2022 preprint of P3, same study, not read); 10.1002/evl3.265 (Barry et al. 2022, source of 20 P3 samples outside this project); 10.1111/eva.70080 (own samples, no accession of these runs); 10.1038/s41598-024-82054-x (own mitogenome samples); 10.64898/2026.07.28.741196 (2026 preprint by another group, not open access, not read).

</details>

## PRJNA688514 2

[PRJNA688514](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA688514/) · Population genomics of European sardines · 1 sample · part of the project, assigned by sample

**P3** · [da Fonseca RR, Campos PF, Rey-Iglesia A, Barroso GV, et al. 2024. Population genomics reveals the underlying structure of the small pelagic European sardine and suggests low connectivity within Macaronesia. Genes 15(2):170](https://doi.org/10.3390/genes15020170)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 names PRJNA688514 in its data statement but its run list omits SRR20668430, which was first public 2024-09-29, after P3 (January 2024) [D1]. The link rests on a sample match (calls.md, PRJNA688514 S1): the BioSample name [R(SAMN29996646):name="S1"] and title [R(SAMN29996646):title="S1_Canary_Islands"] match P3 Table S1 row S1, site CAN, "this study" [P3:Table S1]; P3 Table 1 lists Canary Islands samples from "Collaborators" in July 2017 and June 2022 [P3:Table 1]; and P3 reports S1 with a distinctive low nuclear coverage (1.283x over only 253,325 nuclear sites, mitogenome 818x) that matches this run's pipeline result [Q(SAMN29996646):percent_mapped=0.86] [Q(SAMN29996646):mean_depth=0.09]. Same submitter and project. Discrepancy: SRA records [RUN(SAMN29996646):Model="Illumina HiSeq 2000"]; P3 describes NovaSeq for its own libraries.

</details>

<details>
<summary>Other candidates considered</summary>

10.64898/2026.07.28.741196 (2026 preprint by another group, later than the run release, not read). No other candidate found.

</details>

## PRJNA1215307

[PRJNA1215307](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1215307/) · Pool-seq of European sardine Sardina pilchardus · 34 samples

**P4** · [Sabatino SJ, Cabezas MP, Pereira P, Garrido S, et al. 2025. Inversions dominate evolution in the European sardine (Sardina pilchardus) amid strong gene flow. Molecular Ecology 34(16):e70027](https://doi.org/10.1111/mec.70027)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 (published) was not obtained; its author version P5 was read (calls.md, PRJNA1215307 source). P5 data statement gives no accession ("will be made available on GenBank ... following publication") [P5:Data Availability]. Match: P5 generated pool-seq for "34 sample collections" with "DNA from 25 individuals ... pooled in equal amounts", NovaSeq6000, 2x150 bp [P5:Methods]; the BioProject describes "Whole-genome pool-seq data from 34 sample collections (n=25 individuals each)" [BP(PRJNA1215307)] with 34 single-run BioSamples, [RUN(SAMN46401022):Model="Illumina NovaSeq 6000"], [RUN(SAMN46401022):LibraryName="Pool23"]; the BioProject grant MAR-01.04.02-FEAMP-0024 [D2] is P5's funding ("PO Mar2020, MAR-01.04.02-FEAMP-0024") [P5:Acknowledgments]; stage counts agree (13 juvenile, 21 adult); BioSample names carry P5 population codes (e.g. CAN_A, NSB_J, SMO_J, ION_A, TOR_A); submitter CBMA (University of Minho) is an author affiliation. P4 and P5 abstracts both report "34 populations". Discrepancies in fish and location counts and 2021 dates are listed in papers_notes.md.

</details>

<details>
<summary>Other candidates considered</summary>

10.64898/2026.07.28.741196 (2026 preprint by another group, not read; would be reuse if it uses these data).

</details>

## Other papers in the review

**P5** · [Sabatino SJ, Cabezas MP, Pereira P, Garrido S, Múrias A, Carneiro M, Talhadas PJ, Louro B, Cox C, Canário AVM, Veríssimo A. 2025. Inversions dominate evolution in the highly admixed European sardine (Sardina pilchardus). bioRxiv preprint v1 (author version of P4)](https://doi.org/10.1101/2025.01.15.633256)

**P6** · [Brittain R, Adkins P, Scott-Somme K, Harley J, et al. 2024. The genome sequence of the sardine, Sardina pilchardus (Walbaum, 1792). Wellcome Open Research 9:434 (version 2)](https://doi.org/10.12688/wellcomeopenres.22826.2)
