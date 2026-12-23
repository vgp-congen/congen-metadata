# *Dasypus novemcinctus* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA591897](#prjna591897) | 5 | Ballouz et al. 2023, Nature Communications |
| [PRJNA1333566](#prjna1333566) | 6 | Foley et al. 2026, Nature |

## PRJNA591897

[PRJNA591897](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA591897/) · Transcriptional legacy in the armadillo · 5 samples

**P1** · [Ballouz S, Kawaguchi RK, Pena MT, Fischer S, Crow M, French L, Knight FM, Adams LB, Gillis J (2023). The transcriptional legacy of developmental stochasticity. Nature Communications 14:7226](https://doi.org/10.1038/s41467-023-43024-5)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data availability of P1: "The accession numbers for the sequencing datasets reported in this paper have been deposited in Gene Expression Omnibus (GEO) under GSE141951 and Sequence Read Archive (SRA) under SRP233269" [P1:Data availability]. The ENA run report gives SRP233269 as the secondary study accession of all five sheet runs [D1]. Methods describe generating these data: "We pooled DNA from all four individuals of a quadruplet [...] Library preparation was Illumina TruSeq Nano DNA, 450 bp. Sequencing was done on the NovaSeq with 2 × 150 bp" [P1:Methods, Armadillo DNA-sequencing], and the SRA design text repeats it [D3]. Sample names match Tables S1 and S4 one to one (12-10, 15-50, 16-20, 16-30, 16-90, with matching sexes) [RUN(SAMN13390506):SampleName="Quadruplets 12-10"] [P1:Table S4]. The project title matches the paper [BP(PRJNA591897)]; the BioProject itself links no publication.

</details>

## PRJNA1333566

[PRJNA1333566](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1333566/) · Population Genomic Sequencing of Dasypus novemcinctus · 6 samples

**P2** · [Foley NM, Rasulis RG, Wani Z, Mendoza Cerna MN, Figueiró HV, Koepfli KP, Raudsepp T, Murphy WJ (2026). An ancient recombination desert is a speciation supergene in placental mammals. Nature 649(8099):1228-1236](https://doi.org/10.1038/s41586-025-09740-2)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data availability of P2: "New Illumina short-read sequencing data have been submitted to NCBI's short-read archive and are available under bioproject IDs PRJNA1333566 and PRJNA1335549" [P2:Data availability]; PRJNA1335549 is a black-footed ferret project, so the armadillo data are this project. Methods describe generating them: "Where unavailable, we generated new short-read Illumina data (Supplementary Table 1)", NEBNext Ultra II fragment libraries, about 20x, 2 × 150 bp [P2:Methods, Recombination maps]; Supplementary Table 1 lists Dasypus novemcinctus under PRJNA1333566 [P2:Supplementary Table 1]. The BioProject describes sequencing "for the generation of a recombination map using ReLERNN" [BP(PRJNA1333566)], the paper's method; submitter Texas A&amp;M [RUN(SAMN51799584):CenterName="TEXAS A&amp;M UNIVERSITY"], the authors' institution; BioProject grants include NSF DEB-2150664 [D5]. Discrepancies: P2 lists five armadillo rows and says the map "was constructed from 5 individuals" [P2:Supplementary Figure 6], the sheet has six, all from one SRA submission [D2]; the table's read counts match none of the runs, but its mapping rates rank like the pipeline's for five samples, leaving SAMN51799584 unmatched (papers_notes.md). P2 says HiSeq X, the runs say [RUN(SAMN51799585):Model="Illumina NovaSeq 6000"]. The data statement covers the whole project.

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Childers et al. 2026, bioRxiv; Journal of Heredity doi 10.1093/jhered/esag094): same lab, reuses the P2 armadillo recombination map ("In addition to previously published recombination maps (Foley et al 2026)"); its data statement lists only sloth and aardvark accessions [P3].

</details>

## Other papers in the review

**P3** · [Childers IR, Foley NM, Bredemeyer KR, Murphy WJ (2026). Comparative Genomics Reveals the Ancestral Recombination Landscape of Placental Mammals. bioRxiv preprint 2026.04.02.716207 (published in Journal of Heredity, doi 10.1093/jhered/esag094)](https://doi.org/10.64898/2026.04.02.716207)

**P4** · [Vazquez JM, Pena MT, Muhammad B, Kraft M, Adams LB, Lynch VJ (2022). Parallel evolution of reduced cancer risk and tumor suppressor duplications in Xenarthra. eLife 11:e82558](https://doi.org/10.7554/eLife.82558)
