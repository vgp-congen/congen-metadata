# *Anser albifrons* · Source papers

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB35788](#prjeb35788) | 10 | Ottenburghs et al. 2023, BMC Ecology and Evolution |
| [PRJEB20373](#prjeb20373) | 1 | Ottenburghs et al. 2016, Molecular Phylogenetics and Evolution |

## PRJEB35788

[PRJEB35788](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB35788/) · Recent introgression between Taiga Bean Goose and Tundra Bean Goose results in a largely homogeneous landscape of genetic differentiation · 10 samples

**P1** · [Ottenburghs J, Honka J, Heikkinen ME, Madsen J, Müskens GJDM, Ellegren H (2023). Highly differentiated loci resolve phylogenetic relationships in the Bean Goose complex. BMC Ecology and Evolution 23:2](https://doi.org/10.1186/s12862-023-02103-3)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 states "The genome re-sequencing data are freely available in EMBL-EBI European Nucleotide Archive (http://www.ebi.ac.uk/ena) under accession number PRJEB35788" [P1:Availability of data and materials] and describes generating them: "We collected blood and tissue samples for nine goose taxa ... the Greater White-fronted Goose (A. albifrons, n = 10)" and "Paired-end sequencing (150 bp) was performed" [P1:Methods]. The ten sheet samples are the ten A. albifrons rows of P1 Table S1 (AnAl01F01-F05, AnAl01M01-M05), matching the BioSample names, e.g. [R(SAMEA112262509):name="AnAl01F01"] and [R(SAMEA112262518):name="AnAl01M05"]. All ten were submitted together in ENA submission ERA23678346 (2023) with the other P1 species, separate from the 2019-2020 bean goose submission ERA2359420 [D2]. P1 Table S2 read counts are 2-4% above 2 x spots for every one of the ten runs with the same rank order (only F05 and M05, which differ by 0.2%, swap), e.g. AnAl01M03 380,954,523 reads vs [RUN(SAMEA112262516):spots="186390542"] (papers_notes.md). Discrepancy: P1 says HiSeqX, the runs say [RUN(SAMEA112262509):Model="Illumina HiSeq 2500"]; read length 2 x 151 fits P1's 150 bp paired-end. The BioProject title is that of P4, which created the project; P1 added the AnAl01 runs to it.

</details>

<details>
<summary>Other candidates considered</summary>

P4 (10.1038/s41437-020-0322-z): created PRJEB35788 and names it in its data statement, but its samples are the nine Taiga and nine Tundra Bean Geese of submission ERA2359420; it has no A. albifrons [P4:Supplementary Table S1] [D2], so it is not the source of these runs.

</details>

## PRJEB20373

[PRJEB20373](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB20373/) · A Phylogenomic Perspective on the Evolutionary History of the True Geese · 1 sample

**P2** · [Ottenburghs J, Megens HJ, Kraus RHS, Madsen O, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2016). A tree of geese: A phylogenomic perspective on the evolutionary history of True Geese. Molecular Phylogenetics and Evolution 101:303-313](https://doi.org/10.1016/j.ympev.2016.05.021)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links PMID 27233434 (P2) and PMID 28830337 (P3) [BP(PRJEB20373)], and its description repeats P2's abstract: "We sequenced nineteen goose genomes (representing all seventeen species of which three subspecies of the Brent Goose, Branta bernicla)" [BP(PRJEB20373)]. P2 describes generating these data: "We collected blood samples from 19 goose (sub)species ... sequenced paired end (100 bp) on the Hiseq2500" [P2:2.1 Sample collection and DNA extraction], matching [RUN(SAMEA104378305):Model="Illumina HiSeq 2500"] and [RUN(SAMEA104378305):avgLength="200"]. The project holds one BioSample per (sub)species, and SAMEA104378305 (AnAl01U02, [R(SAMEA104378305):title="Greater White-fronted Goose"]) is its only A. albifrons [D3], so it is P2's single Greater White-fronted Goose. P3, by the same authors and on the same 19 genomes, gives the data statement "The dataset supporting the conclusions of this article are available at Bioproject PRJEB20373" [P3:Availability of data and materials]; P2 is kept as source because it first reported generating the data and the BioProject title is P2's subtitle. P2 Table S2 lists 209,540,538 reads for A. albifrons against 247,218,138 (2 x spots) for the three sheet runs; the other 18 genomes show the same kind of shortfall (paper/ENA 0.85-0.93), so the counts are on a different basis and do not contradict the match (papers_notes.md).

</details>

<details>
<summary>Other candidates considered</summary>

P3 (10.1186/s12862-017-1048-2): companion analysis of the same 19 genomes by the same authors; its data statement names PRJEB20373 and it repeats P2's sampling tables, so it corroborates P2 rather than competing as an independent source. 10.1093/molbev/msac160 (Jax et al. 2022): reuse, "we further included genomic data from a study on the phylogeny of all goose species (ENA accession number PRJEB20373; Ottenburghs et al. 2016; Ottenburghs et al. 2017)".

</details>

## Other papers in the review

**P3** · [Ottenburghs J, Megens HJ, Kraus RHS, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2017). A history of hybrids? Genomic patterns of introgression in the True Geese. BMC Evolutionary Biology 17:201](https://doi.org/10.1186/s12862-017-1048-2)

**P4** · [Ottenburghs J, Honka J, Müskens GJDM, Ellegren H (2020). Recent introgression between Taiga Bean Goose and Tundra Bean Goose results in a largely homogeneous landscape of genetic differentiation. Heredity 125:73-84](https://doi.org/10.1038/s41437-020-0322-z)
