# *Erithacus rubecula* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB71790](#prjeb71790) | 63 | Langebrake et al. 2026 |
| [PRJEB22206](#prjeb22206) | 1 | Dunn et al. 2021, Wellcome Open Research |
| [PRJNA545868](#prjna545868) | 1 | Feng et al. 2020, Nature |

## PRJEB71790

[PRJEB71790](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB71790/) · Population genomics of Spanish European robins · 63 samples

**P1** · [Langebrake C, Langebrake G, Pérez-Tris J, Illera JC, Liedvogel M (2026) From migrants to residents: Genomic insights into adaptive strategies in European robins (Erithacus rubecula). bioRxiv preprint, posted 2026-07-01, v1](https://doi.org/10.64898/2026.06.26.734870)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data statement: "The raw sequencing data of all individuals included in this study will be available on ENA under the accession number PRJEB71790 upon publication. Information about individuals is available through the supplements." [P1:Data accessibility]; methods: "Libraries were prepared through the Illumina DNA PCR-free prep, tagmentation and sequenced on a NovaSeq with paired-end 150 bp reads. Each sample was sequenced on to an average coverage of 30 X (Table S1, data is available under the accession number PRJEB71790)" [P1:Methods]. The sheet runs match: library "Illumina DNA PCR-Free" on NovaSeq 6000, 2 x 151 bp, mean depth 7-51x (median 30x); submitted by the Vogelwarte Helgoland, the corresponding author's institute; released 2024-12-31 [D2] [D3]. P1 names one sample, PN1886, as excluded for missingness [P1:Methods], which is SAMEA115094667 [R(SAMEA115094667):name="PN1886"]. P1 sequenced 125 birds from 17 locations (Germany, Spain, Ceuta, Morocco, Macaronesia); the project holds the 63 Spanish and Ceuta birds [BP(PRJEB71790)] "migratory and resident populations of the European robin distributed over Spain". P1 is a bioRxiv preprint (v1, 2026-07-01); no journal version found. Its Table S1 (P2) was not obtained, so individual rows were not matched.

</details>

<details>
<summary>Other candidates considered</summary>

10.1098/rspb.2023.2308 (Langebrake et al. 2024, Proc R Soc B, "Adaptive evolution and loss of a putative magnetoreceptor in passerines"; Europe PMC hit, a comparative gene study by title, not resequencing of these birds); 10.21203/rs.3.rs-10042519/v1 (Günther et al. 2026 preprint, "Climate-driven shifts in migratory strategy and ecological niche in a partially migratory songbird"; abstract read: EURING ring recoveries and climate data, no sequencing)

</details>

## PRJEB22206

[PRJEB22206](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB22206/) · 25_Genomes_for_25_Years_of_Genomics · 1 sample

**P3** · [Dunn JC, Liedvogel M, Smith M, et al. (2021) The genome sequence of the European robin, Erithacus rubecula Linnaeus 1758. Wellcome Open Research 6:172 (version 1)](https://doi.org/10.12688/wellcomeopenres.16988.1)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 is the genome note for specimen bEriRub2, BioSample SAMEA4760689; its Table 1 lists the raw data accessions "10X Genomics Illumina: ERX3341631-ERX3341634" [P3:Table 1], and the four sheet runs ERR3316121-ERR3316124 are exactly the runs of those experiments in the ENA run report [D2] with protocol "Chromium genome" [D1]. Methods: "10X Genomics read cloud sequencing libraries were constructed according to manufacturers' instructions. Sequencing was performed by the Scientific Operations core at the Wellcome Sanger Institute on ... Illumina HiSeq X instruments" [P3:Methods]; the runs are HiSeq X Ten from the Wellcome Sanger Institute [RUN(SAMEA4760689):CenterName="WELLCOME SANGER INSTITUTE"]. P3 "Underlying data" also names the umbrella project PRJEB38659, not relied on. The BioProject calls itself a pre-publication release [BP(PRJEB22206)] "This data is part of a pre-publication release", but P3 has since described these data.

</details>

## PRJNA545868

[PRJNA545868](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA545868/) · Bird 10,000 Genomes (B10K) Project - Family phase · 1 sample

**P4** · [Feng S, Stiller J, Deng Y, et al. (2020) Dense sampling of bird diversity increases power of comparative genomics. Nature 587:252-257](https://doi.org/10.1038/s41586-020-2873-9)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 Supplementary Table 1 lists B10K ID OUT-0015, Erithacus rubecula, BioProject PRJNA545868, BioSample SAMN12253986 and SRA Accession "SRR9853700, SRR9853701, SRR9853703", exactly the three sheet runs, contributed by the Mouritsen Group [P4:Supplementary Table 1]; Supplementary Table 2 marks the genome "Release in this paper: yes" with libraries "short fragment libraries: 180bp; mate-pair libraries: 3kb, 5kb" and contributors "Miriam Liedvogel, Henrik Mouritsen, Nadine Thiele" [P4:Supplementary Table 2]. The BioProject links P4 [BP(PRJNA545868)] "PMID 33177665: Dense sampling of bird diversity increases power of comparative genomics." The sheet run library names (ER59grey_180bp_designed, ER59grey_3kb_mate, ER59grey_5kb_mate) match the table [RUN(SAMN12253986):LibraryName="ER59grey_3kb_mate"].

</details>
