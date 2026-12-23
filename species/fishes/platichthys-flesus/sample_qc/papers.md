# *Platichthys flesus* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB88594](#prjeb88594) | 52 | Ferreira-Araújo T, Kemppainen P, Tanner SE, Reis-Santos P, G |
| [PRJNA902967](#prjna902967) | 1 | Curto M, Veríssimo A, Riccioni G, Santos CD, Ribeiro F, Jent |

## PRJEB88594

[PRJEB88594](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB88594/) · Whole genome sequence of Platichthys flesus · 52 samples

**P1** · [Ferreira-Araújo T, Kemppainen P, Tanner SE, Reis-Santos P, Gillanders BM, Kahilainen KK, Merilä J, Momigliano P. 2026. Evolution of freshwater reproduction in a marine fish: evidence from genetics and otolith microchemistry. Evolution 80(12):2610-2626](https://doi.org/10.1093/evolut/qpag165)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Data availability: "Raw sequence reads are deposited in the European Nucleotide Archive (ENA) under accession number PRJEB88594." [P1:Data availability]; the same statement appears in the author thesis [P2:Data Accessibility Statement]. P1 describes generating these data: "DNA was extracted from 54 muscle tissues or fin clips ... we constructed short read libraries, with 350 bp inserts, sequenced bidirectionally (150 bp, pair end) on an Illumina 4,000 machine" [P1:Sequencing, mapping, and variant calling]. Its Table 1 counts genomic samples PUL 18, TAN 10, NES 4, KAT 12, POR 10 (54) [P1:Table 1], equal to the 54 P. flesus BioSamples in the ENA run report (65 HiSeq 4000 runs, released 2025-10-31) [D1]; every sample name (PUL-1 ... POR-10) is listed with Genomic = Yes in [P2:Table S1]. 52 of the 54 are on the sheet: PUL-13 (SAMEA118444166, ERR15140427) and PUL-30 (SAMEA118444176, ERR15140437) are not. P1 reports a depth range of 7-20X; sheet samples have 8.1-19.5x pipeline mean depth [Q(SAMEA118444175):mean_depth=8.09] [Q(SAMEA118444209):mean_depth=19.53]. Submitter University of Helsinki [RUN(SAMEA118444162):CenterName="UNIVERSITY OF HELSINKI"], the authors' institution. The study also holds 22 runs of Platichthys italicus and P. luscus released 2026-12-14 (thesis chapter II) [D1]; none is on the sheet.

</details>

## PRJNA902967

[PRJNA902967](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA902967/) · Shot gun sequencing of genomes of Iberian freshwater fish species · 1 sample

**P3** · [Curto M, Veríssimo A, Riccioni G, Santos CD, Ribeiro F, Jentoft S, et al., Gante HF. 2025. Improving whole biodiversity monitoring and discovery with environmental DNA metagenomics. Molecular Ecology Resources 25(6):e14105](https://doi.org/10.1111/1755-0998.14105)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 Data Availability Statement: "Genome sequences produced in this study and corresponding short read data were deposited in GenBank under the bioproject PRJNA902967." [P3:Data Availability Statement]. P3 describes "newly generated whole genome sequence data from fish taxa present in Portuguese river drainages (Table S1)" [P3:2.6 Metagenomics Reference Databases], and its Table S1 lists Platichthys flesus with genome accession GCA_029874915 in database "(d) fish genomes_v2", reason "Fish families present in Portugal (freshwaters)" [P3:Table S1]. GCA_029874915.1 was assembled from BioSample SAMN31781931 in PRJNA902967 [D6], the sheet sample (run SRR24224975, NovaSeq 6000 [D2]). The BioProject describes the same data set: "We produced a reference database of whole genome sequences of freshwater fish species from Portuguese rivers. We also included some species from other European countries" [BP(PRJNA902967)]. Submitter: Faculty of Sciences, University of Lisbon [RUN(SAMN31781931):CenterName="FACULTY OF SCIENCES FROM THE UNIVERSITY OF LISBON"]. Neither P3 nor its supplements give specimen details for ENV1825 (see papers_notes.md).

</details>

## Other papers in the review

**P2** · [Ferreira-Araújo T. 2025. Evolutionary genomics and species boundaries in the European flounder. Licentiate thesis, University of Helsinki (chapter I is the study published as P1)](http://hdl.handle.net/10138/611440)

**P4** · [Fletcher C, Alexander D, Reed B, Natural History Museum Genome Acquisition Lab, et al. (Darwin Tree of Life Consortium). 2023. The genome sequence of the European flounder, Platichthys flesus (Linnaeus, 1758). Wellcome Open Research 8:381](https://doi.org/10.12688/wellcomeopenres.19909.1)

**P5** · [Momigliano P, Jokinen H, Fraimout A, Florin A-B, Norkko A, Merilä J. 2017. Extraordinarily rapid speciation in a marine fish. Proceedings of the National Academy of Sciences USA 114(23):6074-6079](https://doi.org/10.1073/pnas.1615109114)
