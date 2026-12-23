# *Phocoena sinus* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA751981 1](#prjna751981-1) | 19 | Robinson et al. 2022, Science |
| [PRJNA751981 2](#prjna751981-2) | 1 | Morin et al. 2021, Molecular Ecology Resources |
| [PRJNA1008625](#prjna1008625) | 1 | Morin et al. 2021, Molecular Ecology Resources |

## PRJNA751981 1

[PRJNA751981](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA751981/) · Phocoena sinus whole genome raw sequence reads · 19 samples · part of the project, assigned by sample

**P1** · [Robinson JA, Kyriazis CC, Nigenda-Morales SF, Beichman AC, Rojas-Bracho L, Robertson KM, Fontaine MC, Wayne RK, Lohmueller KE, Taylor BL, Morin PA (2022). The critically endangered vaquita is not doomed to extinction by inbreeding depression. Science 376: 635-639 (PMC9881057, NIH author manuscript NIHMS1864134, PMID 35511971)](https://doi.org/10.1126/science.abm1742)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Data and materials availability: "Vaquita raw sequence reads have been deposited in the Sequence Read Archive (SRA) under BioProject PRJNA751981 (see table S1 for details)." [P1:Data and materials availability]. Table S1 lists each of these 19 animals by sample ID (the BioSample isolate, e.g. [R(SAMN20563460):isolate="z0000703"]) with its SRA runs, and says "We generated whole genome sequence data from 19 vaquitas" [P1:Table S1]. The BioProject text matches: "We sequenced whole genomes of 20 individuals" [BP(PRJNA751981)]. Every sheet run of these samples is listed in Table S1 against the same animal (papers_notes.md).

</details>

<details>
<summary>Other candidates considered</summary>

none: no other paper found citing PRJNA751981, its study SRP332382 or its runs

</details>

## PRJNA751981 2

[PRJNA751981](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA751981/) · Phocoena sinus whole genome raw sequence reads · 1 sample · part of the project, assigned by sample

**P2** · [Morin PA, Archer FI, Avila CD, Balacco JR, Bukhman YV, Chow W, Fedrigo O, Formenti G, Fronczek JA, Fungtammasan A, Gulland FMD, Haase B, Heide-Jorgensen MP, Houck ML, Howe K, Misuraca AC, Mountcastle J, Musser W, Paez S, Pelan S, Phillippy A, Rhie A, Robinson J, Rojas-Bracho L, Rowles TK, Ryder OA, Smith CR, Stevenson S, Taylor BL, Teilmann J, Torrance J, Wells RS, Westgate AJ, Jarvis ED (2021). Reference genome and demographic history of the most endangered marine mammal, the vaquita. Molecular Ecology Resources 21: 1008-1020 (PMC8247363, PMID 33089966)](https://doi.org/10.1111/1755-0998.13284)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 deposited this run in PRJNA751981 but did not generate it: Table S1 says the authors "incorporated previously generated sequence data from a single individual (z0186935) (12)" and "The library for the previously sequenced individual was generated with a 10X Genomics Chromium linked-reads library kit (12)", listing SRR15435901 among its four runs [P1:Table S1]; reference 12 is P2. P2 reports generating that library from the reference animal's cultured cells: "We used the same unfragmented DNA to generate a 10X Genomics Chromium linked-reads library ... We sequenced this 10X Genomics library on an Illumina Novaseq S4 150 bp PE lane" [P2:Methods]. The run matches: NovaSeq 6000, library [RUN(SAMN12325353):LibraryName="z0186935.HGLW3DSXX.1.10x.HudsonAlpha_d"], BioSample of the reference specimen V02F [R(SAMN12325353):sample name="V02F"]. P2's own data statement names the assembly BioProjects PRJNA557831 and PRJNA557832, not this project, so the link is an inference (calls.md).

</details>

<details>
<summary>Other candidates considered</summary>

P1 (10.1126/science.abm1742) reused this 10x run as its 20th genome and deposited it here; it did not generate it

</details>

## PRJNA1008625

[PRJNA1008625](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008625/) · Phocoena sinus (Vaquita) genome, mPhoSin1, sequence data · 1 sample

**P2** · [Morin PA, Archer FI, Avila CD, Balacco JR, Bukhman YV, Chow W, Fedrigo O, Formenti G, Fronczek JA, Fungtammasan A, Gulland FMD, Haase B, Heide-Jorgensen MP, Houck ML, Howe K, Misuraca AC, Mountcastle J, Musser W, Paez S, Pelan S, Phillippy A, Rhie A, Robinson J, Rojas-Bracho L, Rowles TK, Ryder OA, Smith CR, Stevenson S, Taylor BL, Teilmann J, Torrance J, Wells RS, Westgate AJ, Jarvis ED (2021). Reference genome and demographic history of the most endangered marine mammal, the vaquita. Molecular Ecology Resources 21: 1008-1020 (PMC8247363, PMID 33089966)](https://doi.org/10.1111/1755-0998.13284)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

G10K BioProject for the mPhoSin1 sequence data, registered 2023-08-23 under umbrella PRJNA560233, with no publication link [BP(PRJNA1008625)] [D3]. Its sheet run SRR25743144 [RUN(SAMN12325353):LibraryName="mPhoSin1_10X_4"] has exactly the spots and bases of SRR15435901 in PRJNA751981 (139,993,564 spots; 42,278,056,328 bases) [RUN(SAMN12325353):bases="42278056328"] [D1], so it is the same 10x Chromium data that P2 reports generating for the mPhoSin1 assembly ("We used the same unfragmented DNA to generate a 10X Genomics Chromium linked-reads library" [P2:Methods]). P2's data statement points to GenomeArk and PRJNA557831/PRJNA557832 rather than this project, so the link rests on the identical run and the specimen (calls.md).

</details>

<details>
<summary>Other candidates considered</summary>

P1 (10.1126/science.abm1742) uses the same 10x data via PRJNA751981 and did not generate it

</details>
