# *Rhinolophus affinis* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA740148](#prjna740148) | 2 | Ding Y, Chen W, Li Q, Rossiter SJ, Mao X. 2021. Mitonuclear |
| [PRJNA993631 1](#prjna993631-1) | 20 | Zhao L, Yuan J, Wang G, Jing H, Huang C, Xu L, Xu X, Sun T, |
| [PRJNA993631 2](#prjna993631-2) | 2 | Ding Y, Chen W, Li Q, Rossiter SJ, Mao X. 2021. Mitonuclear |

## PRJNA740148

[PRJNA740148](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA740148/) · genome resequencing of Rhinolophus affinis · 2 samples

**P2** · [Ding Y, Chen W, Li Q, Rossiter SJ, Mao X. 2021. Mitonuclear mismatch alters nuclear gene expression in naturally introgressed Rhinolophus bats. Frontiers in Zoology 18:42](https://doi.org/10.1186/s12983-021-00424-x)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2's data statement: "All raw sequencing reads have deposited to NCBI’s Sequence Read Archive database (SRA) (BioProject accession numbers: PRJNA727985; PRJNA740060; PRJNA740148)" [P2:Availability of data and materials]. P2 generated "&#126; 30 Gb data with the whole-genome sequencing coverage of 15 × for each of the two individuals (Him-16 and Him-17)" from muscle DNA, NEB Next Ultra libraries, "sequenced on the Illumina HiSeq X Ten (paired-end 150 bp)" [P2:Methods]. PRJNA740148 holds exactly two runs, both WGS on HiSeq X Ten from East China Normal University (P2's institution) [RUN(SAMN19821493):Model="HiSeq X Ten"] [RUN(SAMN19821494):Model="HiSeq X Ten"] [D1]. The records match the two bats: 190116 is "mitonuclear mismatch biological replicate 1" [R(SAMN19821493):replicate="mitonuclear mismatch biological replicate 1"] and 190117 "mitonuclear match biological replicate 1" [R(SAMN19821494):replicate="mitonuclear match biological replicate 1"], as Him-16 (mismatched group) and Him-17 (matched group) [P2:Table 1]; both are adult males from muscle [R(SAMN19821493):tissue="muscle"] [R(SAMN19821494):sex="male"], as P2's ten captured bats were adult males and WGS used muscle [P2:Methods]. Yields are 41.3 and 51.7 Gb [RUN(SAMN19821493):bases="41253547800"] [RUN(SAMN19821494):bases="51657272700"], above the approximate "&#126; 30 Gb". The BioProject description repeats P2's transcriptome design [BP(PRJNA740148)]; P2's RNA-seq runs are in its other projects (D1 lists no RNA-seq runs here). The same names, 190116 and 190117, are P1's original names for its samples 4 and 5 [P1:Table S1].

</details>

<details>
<summary>Other candidates considered</summary>

P3 (10.1002/ece3.7966): RNA-seq reanalysis of P2's data (PRJNA727985); it only mentions P2's whole-genome resequencing, reuse [P3:Data availability]. P1 (10.24272/j.issn.2095-8137.2024.027): reuses these two bats' reads as ZJ4 and ZJ5 (original names 190116, 190117) [P1:Table S1]; not the source of this project. 10.1016/j.ympev.2020.106886 (Mao &amp; Rossiter 2020, sequence-capture data, published before these runs) and 10.1093/cz/zoad045, 10.1002/ece3.9025 (later long-read and RNA-seq studies of the same group, other BioProjects): incidental search hits, not sources.

</details>

## PRJNA993631 1

[PRJNA993631](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA993631/) · Rhinolophus affinis isolate:bianfu-2019 Genome sequencing · 20 samples · part of the project, assigned by sample

**P1** · [Zhao L, Yuan J, Wang G, Jing H, Huang C, Xu L, Xu X, Sun T, Chen W, Mao X, Li G. 2024. Chromosome-level genome and population genomics of the intermediate horseshoe bat (Rhinolophus affinis) reveal the molecular basis of virus tolerance in Rhinolophus and echolocation call frequency variation. Zoological Research 45(5):1147-1160](https://doi.org/10.24272/j.issn.2095-8137.2024.027)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1's data statement: "The raw FASTQ sequences (BioProjectID PRJNA993631) and the reference genome assembly (accession number: JAUKPG000000000) of R. affinis were deposited in the NCBI database" [P1:Data availability]. P1 sequenced one genome bat, "a single adult male R. affinis was captured by mist net in a cave in Yunnan, China" [P1:Sample collection], and 21 resequenced bats listed in Table S1 [P1:Table S1]. The genome bat is the isolate bianfu-2019 BioSample [R(SAMN36405434):isolate="bianfu-2019"], adult male from Yunnan [R(SAMN36405434):sex="male"] [R(SAMN36405434):geo_loc_name="China: Yunnan province"], whose assembly GCA_040057535.1 has WGS prefix JAUKPG01 [D3]; its sheet run is the Illumina short-read library RAF22_2 [RUN(SAMN36405434):LibraryName="RAF22_2"] (the project's Hi-C and GridION runs of the same BioSample are not on the sheet [D1]). The 21 resequencing BioSamples S1-S21 (libraries RAF1-RAF21) [RUN(SAMN41257752):LibraryName="RAF1"] match P1's 21 bats (Table S1 Number 1-21, ZJ1-ZJ21): the same RAF1-RAF21 names sit in P1's GSA deposit PRJCA026695, which links P1 (PubMed 39257377) [D4]; matching S&lt;n&gt; to Table S1 row n, the pipeline mean depths correlate with P1's per-sample mean depths (r = 0.90 over the 19 bats on this row; shifted by one row r = 0.02 and 0.14), and the five rows P1 assigns to the island subspecies R. a. hainanus (6-10) are exactly the five genetically distinct, low-diversity bats S6-S10, the four R. a. macrurus rows (11, 12, 15, 16) the second distinct group (papers_notes.md). Discrepancy: SRA records Illumina HiSeq 2000 [RUN(SAMN41257752):Model="Illumina HiSeq 2000"], P1 states HiSeq 4000 for resequencing and NovaSeq 6000 for the genome short reads [P1:Genome sequencing]. Yields of 25.1-35.8 Gb per resequenced bat [RUN(SAMN41257759):bases="25064293276"] [RUN(SAMN41257770):bases="35808725523"] fit P1's "approximately 30 Gb of resequencing data" [P1:Whole-genome resequencing]. S4 and S5 of this project are on their own row (P2).

</details>

<details>
<summary>Other candidates considered</summary>

P2 (10.1186/s12983-021-00424-x): source only of the S4 and S5 reads (separate row); its own data statement names PRJNA740148, not this project. P3 (10.1002/ece3.7966): RNA-seq reuse, no PRJNA993631 data. 10.1093/cz/zoad045 and 10.1002/ece3.9025: incidental hits on other data of the Mao group.

</details>

## PRJNA993631 2

[PRJNA993631](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA993631/) · Rhinolophus affinis isolate:bianfu-2019 Genome sequencing · 2 samples · part of the project, assigned by sample

**P2** · [Ding Y, Chen W, Li Q, Rossiter SJ, Mao X. 2021. Mitonuclear mismatch alters nuclear gene expression in naturally introgressed Rhinolophus bats. Frontiers in Zoology 18:42](https://doi.org/10.1186/s12983-021-00424-x)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

These two runs are re-deposits of P2's whole-genome reads of Him-16 and Him-17 (calls.md, PRJNA993631 S4 and S5). S4's run has 137,494,304 spots [RUN(SAMN41257755):spots="137494304"] against 137,511,826 in P2's run of 190116 [RUN(SAMN19821493):spots="137511826"] (0.013% fewer, read length 298 versus 300), and S5's 172,092,506 [RUN(SAMN41257756):spots="172092506"] against 172,190,909 for 190117 [RUN(SAMN19821494):spots="172190909"] (0.057% fewer); independently sequenced libraries do not agree to that precision, and the pipeline genotypes of each pair are identical (filtered KING 0.5000, 0 opposite homozygotes; [K(SAMN19821493,SAMN41257755)=0.498] [K(SAMN19821494,SAMN41257756)=0.498]). P1's Table S1 gives the original names of its samples 4 and 5 as 190116 and 190117 [P1:Table S1], the names of P2's PRJNA740148 BioSamples [R(SAMN19821493):name="190116"] [R(SAMN19821494):name="190117"], and X. Mao, corresponding author of P2, co-led P1 and provided its samples [P1:Authors' contributions]. P2 reports generating the WGS of Him-16 and Him-17 [P2:Methods] and deposited it in PRJNA740148 (row above). P1's data statement covers the PRJNA993631 deposit [P1:Data availability] and its methods say "we generated approximately 30 Gb" for each sample, but its Table S1 names and the read identity show these two are P2's data.

</details>

<details>
<summary>Other candidates considered</summary>

P1 (10.24272/j.issn.2095-8137.2024.027): re-deposited these reads in PRJNA993631 and analysed them, but did not generate them (see justification); kept as the source of the other 20 samples of this project.

</details>

## Other papers in the review

**P3** · [Chen W, Mao X. 2021. Extensive alternative splicing triggered by mitonuclear mismatch in naturally introgressed Rhinolophus bats. Ecology and Evolution 11:12003-12010](https://doi.org/10.1002/ece3.7966)
