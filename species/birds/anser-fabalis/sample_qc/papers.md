# *Anser fabalis* · Source papers

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB20373](#prjeb20373) | 2 | Ottenburghs et al. 2016, Molecular Phylogenetics and Evolution |
| [PRJEB35788](#prjeb35788) | 8 | Ottenburghs et al. 2020, Heredity |

## PRJEB20373

[PRJEB20373](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB20373/) · A Phylogenomic Perspective on the Evolutionary History of the True Geese · 2 samples

**P2** · [Ottenburghs J, Megens HJ, Kraus RHS, Madsen O, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2016). A tree of geese: A phylogenomic perspective on the evolutionary history of True Geese. Molecular Phylogenetics and Evolution 101:303-313](https://doi.org/10.1016/j.ympev.2016.05.021)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links PubMed 27233434 (P2) and 28830337 (P3) [BP(PRJEB20373)] [D7]. P2 describes generating these genomes: "We sequenced nineteen goose genomes" and "We collected blood samples from 19 goose (sub)species ... sequenced paired end (100 bp) on the Hiseq2500" [P2:Abstract, 2.1]; the sheet runs are 100 bp paired-end HiSeq 2500 [RUN(SAMEA104378308):Model="Illumina HiSeq 2500"] [RUN(SAMEA104378310):Model="Illumina HiSeq 2500"] released 2017-11-14. P2 Table S1 lists one Taiga Bean Goose and one Tundra Bean Goose, matching the record titles [R(SAMEA104378308):title="Taiga Bean Goose"] [R(SAMEA104378310):title="Tundra Bean Goose"]. P2 Table S2 read counts (234,490,156 Taiga; 237,129,371 Tundra) are 84.5% of the sheet reads for both samples, a constant ratio. The companion paper by the same authors repeats the same sampling and mapping tables and states "The dataset supporting the conclusions of this article are available at Bioproject PRJEB20373" [P3:Availability of data and materials]; P2 is kept as source because it first reported generating the data and P3 cites its taxonomy as "previously published in Ottenburghs et al. (2016)".

</details>

<details>
<summary>Other candidates considered</summary>

P3 (10.1186/s12862-017-1048-2): companion analysis of the same 19 genomes; its data statement corroborates the attribution but the genomes were first reported in P2. P6 (10.1093/molbev/msac160): reuse ("we further included genomic data from a study on the phylogeny of all goose species (ENA accession number PRJEB20373...)"). P4 (10.1186/s12862-023-02103-3) and P1 (10.1038/s41437-020-0322-z): later studies reusing the sample name AnFa01U01 for a re-sequencing under PRJEB35788, not these runs.

</details>

## PRJEB35788

[PRJEB35788](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB35788/) · Recent introgression between Taiga Bean Goose and Tundra Bean Goose results in a largely homogeneous landscape of genetic differentiation · 8 samples

**P1** · [Ottenburghs J, Honka J, Müskens GJDM, Ellegren H (2020). Recent introgression between Taiga Bean Goose and Tundra Bean Goose results in a largely homogeneous landscape of genetic differentiation. Heredity 125:73-84](https://doi.org/10.1038/s41437-020-0322-z)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

"The genome re-sequencing data are freely available in EMBL-EBI European Nucleotide Archive (http://www.ebi.ac.uk/ena) under accession number PRJEB35788" [P1:Data archiving]. The BioProject title is P1's title [BP(PRJEB35788)]. P1 Table S1 lists AnFa01U02-AnFa01U09, matching the BioSample names [R(SAMEA6505024):name="AnFa01U02"] [R(SAMEA6505031):name="AnFa01U09"], and its methods describe TruSeq Nano libraries with a 350 bp insert and 150 bp paired-end reads, matching [RUN(SAMEA6505024):InsertSize="350"] [RUN(SAMEA6505024):avgLength="302"]. P1 says HiSeqX where the runs say HiSeq 2500 [RUN(SAMEA6505024):Model="Illumina HiSeq 2500"]. P1 Table S2 read counts exceed the sheet reads by 3-9% for every sample, with the same ranking (largest AnFa01U06 and AnFa01U03, smallest AnFa01U04) and the lowest mapping rate for AnFa01U04 in both P1 (83.74%) and the pipeline [Q(SAMEA6505026):percent_mapped=90.44].

</details>

<details>
<summary>Other candidates considered</summary>

P4 (10.1186/s12862-023-02103-3): reuse of PRJEB35788 with additional species submitted in 2023 (ERA23678346); repeats P1 Table S1 rows. Its Europe PMC hit for PRJEB35788 is a reuse.

</details>

## Other papers in the review

**P3** · [Ottenburghs J, Megens HJ, Kraus RHS, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2017). A history of hybrids? Genomic patterns of introgression in the True Geese. BMC Evolutionary Biology 17:201](https://doi.org/10.1186/s12862-017-1048-2)

**P4** · [Ottenburghs J, Honka J, Heikkinen ME, Madsen J, Müskens GJDM, Ellegren H (2023). Highly differentiated loci resolve phylogenetic relationships in the Bean Goose complex. BMC Ecology and Evolution 23:2](https://doi.org/10.1186/s12862-023-02103-3)

**P5** · [Honka J, Baini S, Searle JB, Kvist L, Aspi J (2022). Genetic assessment reveals inbreeding, possible hybridization, and low levels of genetic structure in a declining goose population. Ecology and Evolution 12:e8547](https://doi.org/10.1002/ece3.8547)

**P6** · [Jax E, Franchini P, Sekar V, Ottenburghs J, Monné Parera D, Kellenberger RT, Magor KE, Müller I, Wikelski M, Kraus RHS (2022). Comparative Genomics of the Waterfowl Innate Immune System. Molecular Biology and Evolution 39(8):msac160](https://doi.org/10.1093/molbev/msac160)
