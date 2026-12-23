# *Cervus elaphus* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB45134](#prjeb45134) | 1 | Pemberton et al. 2021, Wellcome Open Research |
| [PRJNA1187868](#prjna1187868) | 92 | de Jong et al. 2025, Molecular Biology and Evolution |
| [PRJNA324173](#prjna324173) | 1 | Bana et al. 2018, Molecular Genetics and Genomics |

## PRJEB45134

[PRJEB45134](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB45134/) · Cervus elaphus (red deer), genomic and transcriptomic data · 1 sample

**P2** · [Pemberton J, Johnston SE, Fletcher TJ, Darwin Tree of Life Barcoding collective, Wellcome Sanger Institute Tree of Life programme, Wellcome Sanger Institute Scientific Operations: DNA Pipelines collective, Tree of Life Core Informatics collective, Darwin Tree of Life Consortium (2021). The genome sequence of the red deer, Cervus elaphus Linnaeus 1758. Wellcome Open Research 6:336](https://doi.org/10.12688/wellcomeopenres.17493.1)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

The genome note gives "Accession number PRJEB45171" as its data availability statement and its Table 1 lists the raw data "10X Genomics Illumina ERR6054832-ERR6054835" for BioSample SAMEA7523520 [P2:Data availability; Table 1]. The three sheet runs ERR6054833, ERR6054834 and ERR6054835 fall in that range; ENA gives each the protocol "Chromium genome" and the BioSample SAMEA7523615 [D1]. The BioProject record lists PRJEB45171 as the TopAdmin parent of PRJEB45134 [D4]. The sheet BioSample SAMEA7523615 is the blood sample derived from the specimen BioSample SAMEA7523520 [R(SAMEA7523615):sample derived from="SAMEA7523520"]. Methods: "Pacific Biosciences HiFi circular consensus and 10X Genomics read cloud sequencing libraries were constructed" and "Sequencing was performed ... on Pacific Biosciences SEQUEL II and Illumina HiSeq X instruments" [P2:Methods].

</details>

<details>
<summary>Other candidates considered</summary>

PMC12409278 (NCBI PMC full-text hit for ERR6054834, recorded in search/cervus-elaphus/searches.tsv; not read: P2 already reports generating these runs, so any later citation is reuse).

</details>

## PRJNA1187868

[PRJNA1187868](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1187868/) · Resequencing of red deer (Cervus elaphus) · 92 samples

**P1** · [de Jong MJ, Anaya G, Niamir A, Pérez-González J, Broggini C, del Pozo AM, et al., Carranza J, Janke A (2025). Red Deer Resequencing Reveals the Importance of Sex Chromosomes for Reconstructing Late Quaternary Events. Molecular Biology and Evolution 42(2):msaf031](https://doi.org/10.1093/molbev/msaf031)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

"The short-read data have been deposited to the NCBI SRA repository (BioProject: PRJNA1187868)" [P1:Data Availability]. The BioProject describes the same study: "samples have been collected and sequenced (10-30x depth) from the entire species range ... For the purpose of outgroup, two Sika deer (Cervus nippon) have been added" [BP(PRJNA1187868)]. Every sheet sample name in this project is a row of P1 Table S1 (four with a suffix: SRA NorwayCE1-3 and RumaniaCE1 are Table S1 Norway1-3 and Rumania1), and P1 Table S2 depths agree with the sheet runs (median ratio 0.99; see papers_notes.md) [P1:Table S1; Table S2]. The project holds 145 runs, one per BioSample; the sheet uses 92 [D2].

</details>

## PRJNA324173

[PRJNA324173](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA324173/) · Cervus elaphus hippelaphus Genome sequencing and assembly · 1 sample

**P3** · [Bana NÁ, Nyiri A, Nagy J, Frank K, Nagy T, Stéger V, Schiller M, Lakatos P, Sugár L, Horn P, Barta E, Orosz L (2018). The red deer Cervus elaphus genome CerEla1.0: sequencing, annotating, genes, and chromosomes. Molecular Genetics and Genomics 293(3):665-684](https://doi.org/10.1007/s00438-017-1412-3)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

"The raw reads have been deposited into the SRA database (SRR4013902)" [P3:Data availability], the single sheet run of SAMN05196248. The BioProject links PubMed 29294181, this paper [BP(PRJNA324173)] [D4]. Methods: blood of a stag at the Bőszénfa deer farm; "one paired (&#126; 500 bp) and one mate pair (1.2 kb) library were prepared and sequenced in two and one illumina HiSeq 2000 lane (2 × 101 bp)"; the combined reads (2.2 × 10^9) "added up to 222.7 Gbp" [P3:Materials and methods; Results], matching the run's 1,102,764,534 spots and 222,758,435,868 bases [RUN(SAMN05196248):bases="222758435868"].

</details>

<details>
<summary>Other candidates considered</summary>

P6 (Frank et al. 2020): its data statement names PRJNA324173 but the study mines the already assembled CerEla1.0 genome ("the recently sequenced genome of the red deer was used for STR marker development") and genotypes 123 hunted stags by PCR, so it reuses these data. Incidental hits of the earlier search for Bőszénfa, not about these runs: 10.5194/aab-62-227-2019, 10.5194/aab-65-267-2022, 10.3390/ani16203288.

</details>

## Other papers in the review

**P4** · [Carranza J, Pérez-González J, Anaya G, de Jong M, Broggini C, Zachos FE, McDevitt AD, Niedziałkowska M, Sykut M, Csányi S, et al., Membrillo A (2024). Genome-wide SNP assessment of contemporary European red deer genetic structure highlights the distinction of peripheral populations and the main admixture zones in Europe. Molecular Ecology 33(18):e17508](https://doi.org/10.1111/mec.17508)

**P5** · [McFarlane SE, Hunter DC, Senn HV, Smith SL, Holland R, Huisman J, Pemberton JM (2020). Increased genetic marker density reveals high levels of admixture between red deer and introduced Japanese sika in Kintyre, Scotland. Evolutionary Applications 13(2):432-441](https://doi.org/10.1111/eva.12880)

**P6** · [Frank K, Bana NÁ, Bleier N, Sugár L, Nagy J, Wilhelm J, Kálmán Z, Barta E, Orosz L, Horn P, Stéger V (2020). Mining the red deer genome (CerEla1.0) to develop X-and Y-chromosome-linked STR markers. PLoS One 15(11):e0242506](https://doi.org/10.1371/journal.pone.0242506)
