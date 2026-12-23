# *Hemiscyllium ocellatum* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1008657](#prjna1008657) | 1 | Sendell-Price et al. 2023, Nature Communications |
| [PRJNA900175](#prjna900175) | 11 | Sendell-Price et al. 2023, Nature Communications |

## PRJNA1008657

[PRJNA1008657](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008657/) · Hemiscyllium ocellatum (epaulette shark) genome, sHemOce1, sequence data · 1 sample

**P1** · [Sendell-Price AT, Tulenko FJ, Pettersson M, Kang D, Montandon M, Winkler S, et al., Currie PD, Burgess SM, Simakov O, Andersson L (2023). Low mutation rate in epaulette sharks is consistent with a slow rate of evolution in sharks. Nature Communications 14:6628](https://doi.org/10.1038/s41467-023-42238-x)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 generated the reference genome of the trio's F1 male: "A trio from our pedigree comprising the male and the female and one of their progeny was used for the genome assembly" [P1:Results, High-quality assembly of the Hemiscyllium ocellatum genome], including "a linked-reads library on the 10× Genomics Chromium platform ... sequenced ... on an Illumina NovaSeq S4 module using 150 bp PE chemistry (&#126;60× coverage)" [P1:Methods, 10× Genomics linked-reads], and names the resulting assembly GCA_020745735.1 [P1:Data availability]. GCA_020745735.1 was built from this BioSample [REF:accession] (sHemOce1, [R(SAMN22550098):isolate="sHemOce1"]). The sheet runs are this specimen's 10X libraries [RUN(SAMN22550098):LibraryName="sHemOce1_10X_2"] on [RUN(SAMN22550098):Model="Illumina NovaSeq 6000"], read length 2 x 151 [RUN(SAMN22550098):avgLength="302"], submitted by G10K [RUN(SAMN22550098):CenterName="G10K"] whose VGP authors generated the assembly in P1 (author contributions). PRJNA1008657 sits under the umbrella PRJNA776876 [D4]. The 8 deposited 10X runs total 354 Gb (about 89x raw) against the paper's "&#126;60× coverage". The data statement points to GenomeArk ("Data used for genome assembly construction are available at: https://genomeark.github.io/genomeark-all/Hemiscyllium_ocellatum.html" [P1:Data availability]), not to this BioProject, so the link is an inferred sample match (calls.md, Sources).

</details>

<details>
<summary>Other candidates considered</summary>

10.1371/journal.pbio.3004062 (Dale et al. 2026 PLoS Biol): uses embryos from the same Monash brood stock and cites P1 for husbandry; generates no data in these projects. 10.1093/conphys/coag039 (Dobszewicz et al. 2026 Conserv Physiol): review, mentions the breeding colony only. 10.1038/s41586-024-07830-1 (lungfish genomes, 2024) and 10.1093/molbev/msae246 (small-spotted catshark, 2024): Europe PMC hits for "sHemOce1" that use the assembly in comparisons (reuse). 10.1093/gbe/evag043 and 10.1073/pnas.2601272123 (2026): comparative genome papers citing P1 (reuse).

</details>

## PRJNA900175

[PRJNA900175](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA900175/) · Hemiscyllium ocellatum Raw sequence reads · 11 samples

**P1** · [Sendell-Price AT, Tulenko FJ, Pettersson M, Kang D, Montandon M, Winkler S, et al., Currie PD, Burgess SM, Simakov O, Andersson L (2023). Low mutation rate in epaulette sharks is consistent with a slow rate of evolution in sharks. Nature Communications 14:6628](https://doi.org/10.1038/s41467-023-42238-x)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "Additional raw Illumina sequencing reads used for the detection of candidate de novo mutations have been deposited at NCBI under the BioProject PRJNA900175" [P1:Data availability], repeated in the Reporting Summary [P1:Reporting Summary]. Supplementary Table 2 lists all eleven sheet samples of this project by accession: SAMN36403480 (sHemOce2, Mother), SAMN36403481 (sHemOce3, Father) and SAMN35791144-SAMN35791152 (ind1722-ind2046, Offspring) [P1:Supplementary Table 2], matching [R(SAMN36403480):isolate="sHemOce2"] and [R(SAMN35791144):isolate="ind1722"]. P1 describes generating both kinds of library: PCR-free Illumina libraries from the parents' blood [P1:Methods, Parental Illumina short-read sequencing] and 10x linked-read libraries from offspring embryo muscle [P1:Methods, 10x genomic linked read sequencing], matching the ENA experiment titles "maternal", "paternal" and "juvenille" [D1:filereport_PRJNA900175.tsv experiment_title] and the submitter [RUN(SAMN35791144):CenterName="UPPSALA UNIVERSITY"] (senior authors at Uppsala University). Volumes: the project holds 4-12 runs per sample and the sheet uses a subset (papers_notes.md); deposited totals are 76-158x raw for ten of the eleven samples, consistent with the paper's 50-136x depths, but ind1925 (SAMN35791148) has only 87 Gb (about 22x raw) deposited against a reported 61.9x, so some of its runs may be missing from SRA.

</details>

<details>
<summary>Other candidates considered</summary>

10.1371/journal.pbio.3004062 (Dale et al. 2026 PLoS Biol): uses embryos from the same Monash brood stock and cites P1 for husbandry; generates no data in these projects. 10.1093/conphys/coag039 (Dobszewicz et al. 2026 Conserv Physiol): review, mentions the breeding colony only. 10.1038/s41586-024-07830-1 (lungfish genomes, 2024) and 10.1093/molbev/msae246 (small-spotted catshark, 2024): Europe PMC hits for "sHemOce1" that use the assembly in comparisons (reuse). 10.1093/gbe/evag043 and 10.1073/pnas.2601272123 (2026): comparative genome papers citing P1 (reuse).

</details>
