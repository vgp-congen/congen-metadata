# *Pogoniulus pusillus* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1008668](#prjna1008668) | 1 | Sebastianelli et al. 2024, Nature Communications |
| [PRJNA1241442](#prjna1241442) | 10 | Rancilhac et al. 2025, Systematic Biology |
| [PRJNA987636](#prjna987636) | 10 | Sebastianelli et al. 2024, Nature Communications |

## PRJNA1008668

[PRJNA1008668](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008668/) · Pogoniulus pusillus (red-fronted tinkerbird) genome, bPogPus1, sequence data · 1 sample

**P1** · [Sebastianelli M, Lukhele SM, Secomandi S, de Souza SG, Haase B, Moysi M, Nikiforou C, Hutfluss A, Mountcastle J, Balacco J, Pelan S, Chow W, Fedrigo O, Downs CT, Monadjem A, Dingemanse NJ, Jarvis ED, Brelsford A, vonHoldt BM, Kirschel ANG (2024) A genomic basis of vocal rhythm in birds. Nature Communications 15:3095](https://doi.org/10.1038/s41467-024-47305-5)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 reports generating this specimen's genome data: "We generated a de novo chromosome-level reference genome assembly from a pusillus female individual sampled in Mlawula Game Reserve, Eswatini, using four different sequencing technologies: ... 10x Genomics linked-reads" [P1:Methods], the linked reads "sequenced on an Illumina NovaSeq 6000 S4 150-bp PE lane at &#126;60× coverage" [P1:Supplementary Methods 2]. The assembly, GCA_015220805.1, is named in P1's data statement ("accession codes GCA_015220805.1 and GCA_015220175.1") [P1:Data availability] and was built from SAMN15098508 (reference_biosample.tsv). The sheet run matches the specimen and method: [R(SAMN15098508):isolate="bPogPus1"], [R(SAMN15098508):sex="female"], [R(SAMN15098508):geo loc name="Eswatini"], [R(SAMN15098508):collection_date="2019-07-03"] (P1: collected "in July 2019"), [R(SAMN15098508):treatment="99% Ethanol/Dry Ice"] (P1: "blood stored in 100% ethanol and placed on dry ice") [P1:Supplementary Methods 1]; library [RUN(SAMN15098508):LibraryName="bPogPus1_10X_1"] on [RUN(SAMN15098508):Model="Illumina NovaSeq 6000"], [RUN(SAMN15098508):bases="105043294960"] (about 70-80× of the 1.27-1.53 Gb genome, against P1's "&#126;60×"). P1's authors include the Vertebrate Genomes Project team that submitted the run (CenterName G10K). The data statement names the assembly, not this raw-data BioProject (whose only link is to the TopAdmin parent PRJNA641122 [D6]), so the link to these runs is inferred: sample_match (calls.md "Source papers").

</details>

<details>
<summary>Other candidates considered</summary>

No other candidate found. Europe PMC finds no paper citing PRJNA1008668, SRP456786, GCA_015220805 or bPogPus1. doi:10.56179/001c.165572 (genomes of three other African barbets, 2026, different authors; search hit only).

</details>

## PRJNA1241442

[PRJNA1241442](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1241442/) · Introgression across narrow contact zones shapes the genomic landscape of phylogenetic variation in an African bird clade · 10 samples

**P2** · [Rancilhac L, de Souza SG, Lukhele SM, Sebastianelli M, Ogolowa BO, Moysi M, Nikiforou C, Asfaw T, Downs CT, Brelsford A, vonHoldt BM, Kirschel ANG (2025) Introgression across narrow contact zones shapes the genomic landscape of phylogenetic variation in an African bird clade. Systematic Biology 74(6):935-951](https://doi.org/10.1093/sysbio/syaf033)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

"WGS reads are available on the NCBI SRA (BioProjects PRJNA987636 and PRJNA1241442)" [P2:Data availability]; "We assembled a WGS data set consisting of previously published Illumina data from 11 samples from South Africa (Sebastianelli et al. 2024; BioProject PRJNA987636), and 32 newly sequenced samples (Supplementary Table S1; BioProject PRJNA1241442)" [P2:Methods]. All ten sheet samples are rows of P2 Table S1 with BioProject PRJNA1241442 and matching labels [P2:Table S1], e.g. [R(SAMN47449872):sample name="AS63208"], [R(SAMN47555433):sample name="K38705"], [R(SAMN47555438):sample name="t132482"]; NovaSeq 6000 2 × 150 nt at "approximately 15-fold coverage" [P2:Methods] fits the runs (21.6-33.5 Gb each, e.g. [RUN(SAMN47555421):bases="22081606780"]).

</details>

<details>
<summary>Other candidates considered</summary>

none

</details>

## PRJNA987636

[PRJNA987636](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA987636/) · A role for vocal rhythm in speciation · 10 samples

**P1** · [Sebastianelli M, Lukhele SM, Secomandi S, de Souza SG, Haase B, Moysi M, Nikiforou C, Hutfluss A, Mountcastle J, Balacco J, Pelan S, Chow W, Fedrigo O, Downs CT, Monadjem A, Dingemanse NJ, Jarvis ED, Brelsford A, vonHoldt BM, Kirschel ANG (2024) A genomic basis of vocal rhythm in birds. Nature Communications 15:3095](https://doi.org/10.1038/s41467-024-47305-5)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

"All sequencing data associated with this study have been deposited in the GenBank database under accession codes GCA_015220805.1 and GCA_015220175.1, BioProject accession number PRJNA987636" [P1:Data availability]. P1 "sequenced 137 further tinkerbirds at the whole-genome level ... on Illumina NovaSeq 6000 S4 150-bp PE lanes" [P1:Supplementary Methods 2], and every sheet label is a row of P1 Table S16 (whole-genome samples) [P1:Table S16], e.g. [R(SAMN35984648):name="AR93139"], [R(SAMN35984767):name="AS53282"], [R(SAMN35984780):name="R19tink"]. P1 gives a median depth of 8.53× for its population genomes, while these ten are 15.7-35.4× [Q(SAMN35984780):mean_depth=15.65] [Q(SAMN35984648):mean_depth=35.37]: they are among its more deeply sequenced birds. P1 gives no per-sample yields to compare. Runs released 2023-06-30 [RUN(SAMN35984648):ReleaseDate], before P1 (April 2024).

</details>

<details>
<summary>Other candidates considered</summary>

P2 (Rancilhac et al. 2025) reuses these data: "previously published Illumina data from 11 samples from South Africa (Sebastianelli et al. 2024; BioProject PRJNA987636)" [P2:Methods]; cited only for localities and sex. doi:10.1111/mec.15691 (Kirschel et al. 2020, Mol Ecol, ddRAD data on Dryad doi:10.5061/dryad.jm63xsj87; published before these runs were released; full text not obtained; search hit only).

</details>
