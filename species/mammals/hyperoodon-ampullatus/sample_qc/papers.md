# *Hyperoodon ampullatus* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA809035](#prjna809035) | 35 | de Greef et al. 2022 |

## PRJNA809035

[PRJNA809035](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA809035/) · Northern bottlenose whale resequencing · 35 samples

**P1** · [de Greef E, Einfeldt AL, Miller PJO, Ferguson SH, Garroway CJ, Lefort KJ, Paterson IG, Bentzen P, Feyrer LJ (2022) Genomics reveal population structure, evolutionary history, and signatures of selection in the northern bottlenose whale, Hyperoodon ampullatus. Molecular Ecology 31(19):4919-4931. Supplement: Appendix S1 (MEC-31-4919-s001.pdf; Tables S1-S8, Figures S1-S7)](https://doi.org/10.1111/mec.16643)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data availability statement: "Raw sequence data and reference genome are deposited to NCBI database (BioProject PRJNA809035)" [P1:Data Availability Statement]; the BioProject links this paper [BP(PRJNA809035)] ("PMID 10.1111/mec.16643: Genomics reveal population structure, evolutionary history, and signatures of selection in the northern bottlenose whale"). Resequencing runs (34 sheet samples, NovaSeq 6000, submission SRA1375464): "Forty-nine tissue samples for resequencing data were collected from live wild animals (2003-2019)" and "sequenced on an Illumina NovaSeq platform" [P1:2.2 Resequencing data]; every sheet BioSample carries a BKW_ID that is a row of [P1:Table S2] (or the name Hyam-2016-06 for SAMN26138166), and the paper mean coverage tracks the pipeline depth (ratio 1.04-1.14 for 31 of 34 and 0.98 for one more; the two outliers are explained in papers_notes.md). Reference-genome run SRR21676923 of SAMN26263697 (BKW0485, HiSeq X, submission SRA1503527, released 2022-09-24): "The northern bottlenose whale reference genome was derived from an individual in the Scotian Shelf. The tissue sample was collected by dart biopsy from a live animal in 2016 ... sequenced ... using 10x-genomics linked reads" [P1:2.1 Reference genome]; the BioSample is Scotian Shelf, 2016 [R(SAMN26263697):isolate="BKW0485"] and the ENA design reads "sequenced for 10-genomics linked reads" [D1:SRX17675253 DESIGN_DESCRIPTION]. The data statement covers the reference genome in the same BioProject, so one row covers all 35 sheet samples.

</details>

<details>
<summary>Other candidates considered</summary>

doi:10.12688/wellcomeopenres.22743.1 (P2, genome note for the mapped DToL assembly mHypAmp2.1; its own runs are in PRJEB60010, not this project; used only for the reference specimen). doi:10.1002/ece3.5813 (Feyrer et al. 2019, mitogenomes; predates these 2022 runs; not read). Europe PMC topic hits on Hyperoodon genomics (comparative cetacean gene studies, HWE filtering review doi:10.1002/ece3.72688) are not sources of these runs.

</details>

## Other papers in the review

**P2** · [Feyrer LJ, de Greef E, Wellcome Sanger Institute Tree of Life teams, Darwin Tree of Life Consortium (2024) The genome sequence of the Northern Bottlenose Whale, Hyperoodon ampullatus (Forster, 1770). Wellcome Open Research 9:410](https://doi.org/10.12688/wellcomeopenres.22743.1)
