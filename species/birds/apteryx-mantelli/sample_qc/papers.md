# *Apteryx mantelli* · Source papers

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB6383](#prjeb6383) | 2 | Le Duc et al. 2015, Genome Biology |
| [PRJNA745563](#prjna745563) | 17 | Bemmels et al. 2021, Proceedings of the Royal Society B |

## PRJEB6383

[PRJEB6383](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB6383/) · The genome sequence of the North island brown kiwi, Apteryx mantelli · 2 samples

**P2** · [Le Duc D, Renaud G, Krishnan A, Almen MS, Huynen L, Prohaska SJ, Ongyerth M, Bitarello BD, Schioth HB, Hofreiter M, Stadler PF, Prufer K, Lambert D, Kelso J, Schoneberg T (2015). Kiwi genome provides insights into evolution of a nocturnal lifestyle. Genome Biology 16:147](https://doi.org/10.1186/s13059-015-0711-4)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 Data availability: "Assembly, raw DNA, and RNA sequencing reads have been deposited in the European Nucleotide Archive under the BioProject with accession number: PRJEB6383". P2 Methods: "Libraries with insert sizes of 240 bp, 420 bp, 800 bp, 2 kb, 3 kb, and 4 kb were obtained from individual kiwi code 73"; [P2:Additional file 1, Table S1] gives raw data 42.88 Gb for the 240 bp library and 32.56 Gb for the 420 bp library, both kiwi individual code 73, matching [RUN(SAMEA2554516):bases="42875263358"] (insert 240) and [RUN(SAMEA2554517):bases="32568182250"] (insert 420); both BioSamples are titled [R(SAMEA2554516):title="Kiwi individual 73"] and [R(SAMEA2554517):title="Kiwi individual 73"]. Submitter [RUN(SAMEA2554516):CenterName="MPI-EVA"] is the institution of several P2 authors (Max Planck Institute for Evolutionary Anthropology, Leipzig). Only the two small-insert libraries are on the sample sheet; the project's mate-pair, AT5, 800 bp and transcriptome runs (D2) are not.

</details>

<details>
<summary>Other candidates considered</summary>

Other Europe PMC full-text hits, judged from their titles and dates in the cached results (archive/api/europepmc/q_PRJEB6383.json, q_ERR519283.json), not read in full: 10.1080/23802359.2016.1186511 (2016, complete mitochondrial genome of North Island brown kiwi), 10.1093/nar/gkv1311 (2016, biocuration of functional annotation at ENA) and 10.1186/s12864-019-6131-1 (2019, GC-rich avian genes absent from assemblies). All postdate P2 and none describes generating the 2014 genome libraries; treated as reuse or citation of the project.

</details>

## PRJNA745563

[PRJNA745563](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA745563/) · Whole-genome sequencing of kiwi (Apteryx) · 17 samples

**P1** · [Bemmels JB, Mikkelsen EK, Haddrath O, Colbourne RM, Robertson HA, Weir JT (2021). Demographic decline and lineage-specific adaptations characterize New Zealand kiwi. Proceedings of the Royal Society B 288(1965):20212362](https://doi.org/10.1098/rspb.2021.2362)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Data accessibility: "DNA sequences: NCBI SRA: PRJNA745563 [64]", reference 64 "Whole-genome sequencing of kiwi (Apteryx). NCBI BioProject database, BioProject accession number PRJNA745563". P1 Methods: "We sequenced 52 whole genomes (150 bp paired-end reads; three to five individuals per lineage, electronic supplementary material, table S1) on an Illumina HiSeq X"; ESM Methods: libraries "sequenced (150-bp paired-end reads) by The Centre for Applied Genomics ... six individuals pooled per lane of an Illumina (San Diego) HiSeq X". [P1:ESM Table S1] lists each individual with ID, lineage, sample name, coordinates, year and BioSample accession; all 17 sheet samples appear there (KW01, KW03-KW06, KW09-KW20 = SAMN20169426, SAMN20169428-SAMN20169443) with sample names equal to the BioSample titles (e.g. [R(SAMN20169441):title="kiwi carcass 1"], KW18) and library names WGS_KW&lt;n&gt; [RUN(SAMN20169441):LibraryName="WGS_KW18"]. Platform agrees ([RUN(SAMN20169441):Model="HiSeq X Ten"], 302 bp per spot = 2 x 151). BioProject description matches the design: [BP(PRJNA745563)] "We sequenced the whole genomes of three to five individuals from each of the 11 previously recognized lineages of kiwi". Submitter University of Toronto Scarborough is the corresponding authors' institution (Weir). P1 Table S1 lists 52 individuals and the project holds 52 runs (D1); KW02 (SAMN20169427) is in both but not on the sample sheet.

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Weir et al. 2016, PNAS 10.1073/pnas.1603795113): earlier GBS and mtDNA study of ROM kiwi samples (GBS BioSamples SAMN0552xxxx); generates no WGS runs of PRJNA745563 and is cited only for specimen identity and locality of three matching birds. Europe PMC full-text hits for PRJNA745563 other than P1 were not found (1 hit, P1 itself).

</details>

## Other papers in the review

**P3** · [Weir JT, Haddrath O, Robertson HA, Colbourne RM, Baker AJ (2016). Explosive ice age diversification of kiwi. Proceedings of the National Academy of Sciences USA 113(38):E5580-E5587](https://doi.org/10.1073/pnas.1603795113)
