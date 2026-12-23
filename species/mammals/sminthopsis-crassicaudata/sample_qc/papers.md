# *Sminthopsis crassicaudata* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB102787](#prjeb102787) | 12 | Angeloni et al. 2026, Nature Communications |
| [PRJNA812859](#prjna812859) | 1 | Feigin et al. 2022, Genome Biology and Evolution |

## PRJEB102787

[PRJEB102787](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB102787/) · Enzymatic methyl-seq of embryonic development in the fat-tailed dunnart (Sminthopsis crassicaudata) · 12 samples

**P1** · [Angeloni A, Hammond JM, Peters TJ, Reis ALM, Kemp L, Amos TG, Gamaarachchi H, Humphries S, Wilmott LA, Pal S, Masamsetti VP, Weatherstone M, Ip CK, Pazaky K, Steel A, Lyons R, Walters ED, Liu N, Tam P, Polo JM, Waters PD, Clark SJ, Richards LJ, Smith AD, Lee HJ, Deveson IW, Griffith OW, Skvortsova K (2026). DNA methylation reprogramming in marsupial embryos is restricted to the extraembryonic lineage. Nature Communications 17:7538](https://doi.org/10.1038/s41467-026-73847-x)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "Enzymatic-methyl sequencing raw and processed data generated for this study has been deposited to ArrayExpress under accession number E-MTAB-16076" [P1:Data availability]. Chain to these runs: the ArrayExpress study E-MTAB-16076 links ENA study ERP184181 [D2], which is the secondary study accession of PRJEB102787 for all 48 runs [D1], and every sheet BioSample name carries the ArrayExpress prefix, e.g. [R(SAMEA120519481):name="E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) adult female liver, biological replicate 1"]. Same data: the per-sample read pairs of [P1:Supplementary Data 2] equal the summed spots of each sample's sheet runs for all 12 rows (e.g. E10 replicate 1: 226,972,788 pairs = the four runs of SAMEA120519483; sperm replicate 2: 432,424,407 = the three sheet runs plus ERR15843760 [D1]); the library protocol in [P1:Methods, EM-seq library preparation] is the ENA construction protocol of these runs [D1]. Generation, not reuse: "generated for this study".

</details>

<details>
<summary>Other candidates considered</summary>

P1 preprints (10.1101/2025.11.09.686659; 10.21203/rs.3.rs-8110586/v1) are earlier versions of the same study, not separate sources. Europe PMC found no other paper citing PRJEB102787, ERP184181, ERR15843714 or E-MTAB-16076.

</details>

## PRJNA812859

[PRJNA812859](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA812859/) · Genome sequencing of the fat-tailed dunnart (Sminthopsis crassicaudata) · 1 sample

**P2** · [Feigin C, Frankenberg S, Pask A (2022). A chromosome-scale hybrid genome assembly of the extinct Tasmanian tiger (Thylacinus cynocephalus). Genome Biology and Evolution 14(4):evac048](https://doi.org/10.1093/gbe/evac048)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "Dunnart reads are available at NCBI under PRJNA812859" [P2:Data Availability]; authorship: "A.P. and S.F. collected and sequenced fat-tailed dunnart samples used in heterozygosity analyses" [P2:Acknowledgements]. P2 Supplementary Table S4 lists the dunnart read data as submission SUB11101552 [P2:Supplementary Table S4], the NCBI submission of PRJNA812859 [D4:bioproject_812859.xml]. The BioProject itself links no publication [BP(PRJNA812859)]. P2 is a thylacine genome paper that uses these reads only for a heterozygosity comparison and describes no individual dunnart. The sheet run [RUN(SAMN26430055):Run="SRR18219588"] is one of two public runs of this BioSample with identical counts [D3].

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Ibeh et al. 2024) reuses these reads ("Illumina short reads (&#126;447.5 Gb in 2 × 150 bp format)" citing P2) [P3:Methods, Draft genome assembly]. Not about these reads: 10.7554/elife.103592 (Cook et al. 2025), 10.64898/2026.03.30.708387 (Feigin et al. preprint; scaffolds against the mapped assembly), 10.64898/2026.11.07.765090 (Tarulli et al. preprint), 10.3390/genes15010062, 10.3389/fcell.2025.1562403, 10.1101/gr.281284.125 (searched text has no PRJNA812859, SRR18219588, SAMN26430055 or Scras1).

</details>

## Other papers in the review

**P3** · [Ibeh N, Feigin CY, Frankenberg SR, McCarthy DJ, Pask AJ, Gallego Romero I (2024). De novo transcriptome assembly and genome annotation of the fat-tailed dunnart (Sminthopsis crassicaudata). GigaByte 2024:gigabyte118](https://doi.org/10.46471/gigabyte.118)

**P4** · [Cook LE, Newton AH, Hipsley CA, Pask AJ (2021). Postnatal development in a marsupial model, the fat-tailed dunnart (Sminthopsis crassicaudata; Dasyuromorphia: Dasyuridae). Communications Biology 4:1028](https://doi.org/10.1038/s42003-021-02506-2)
