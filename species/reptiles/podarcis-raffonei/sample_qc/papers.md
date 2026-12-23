# *Podarcis raffonei* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1089471](#prjna1089471) | 20 | Gabrielli et al. 2026, Heredity |
| [PRJNA715201](#prjna715201) | 1 | Yang et al. 2021, Nature Communications |

## PRJNA1089471

[PRJNA1089471](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1089471/) · Population genomics of the critically endangered Aeolian wall lizard (Podarcis raffonei) · 20 samples

**P1** · [Gabrielli M, Benazzo A, Biello R, Iannucci A, Salvi D, Ficetola GF, Ciofi C, Trucchi E, Bertorelle G (2026) The relationship between genomic variation and genetic load: insights from small island populations. Heredity](https://doi.org/10.1038/s41437-026-00835-8)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "Raw sequencing data are available under NCBI BioProject PRJNA1089471." [P1:Data availability]. The paper reports generating these data: "A total of 32 lizards were sampled ... Genomic libraries were constructed using an Illumina DNA PCR-Free Prep Kit ... sequenced paired-end on an Illumina NovaSeq 6000" [P1:Methods], and its Table S1 lists all 20 sheet IDs (LC01-LC04, LC07, LC08, LC10-LC13, ST01-ST05, DB25900, DB26046, DB26056, DB26087, DB26109) as P. raffonei from La Canna or Strombolicchio [P1:Table S1], matching the sheet library names, e.g. [RUN(SAMN40540456):LibraryName="LC01"] and [RUN(SAMN40540475):LibraryName="DB26109"]. The BioProject description matches the study: "we compared the genetic load between two exceptionally small populations of the Aeolian wall lizard (La Canna and Strombolicchio) and the Sicilian wall lizard" [BP(PRJNA1089471)]. Grant MIUR PRIN 201794ZXTL appears in both the BioProject record [D4] and the paper acknowledgements [P1]. All runs NovaSeq 6000 [RUN(SAMN40540456):Model="Illumina NovaSeq 6000"], submitted by [RUN(SAMN40540456):CenterName="UNIVERSITY OF FERRARA"]. The project has 32 runs; the other 12 are the study's P. waglerianus and P. siculus samples [D2]. The project is a member of umbrella PRJNA712951 [D4], not relied on.

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Salvi 2023, Animals): describes the 31 July 2020 La Canna capture and tail-tip sampling that supplied the LC samples, but reports only nd4 sequences ("DNA sequence data generated in this study are available in GenBank"), not these WGS runs; used for sampling context only. P5 (Gabrielli et al. 2023, J Hered): the reference genome of a different animal (rPodRaf1), not these runs. Incidental Europe PMC hits not about these samples: 10.1016/j.isci.2024.111097 and 10.1371/journal.pone.0253631 (Capo Grosso, Vulcano), 10.1016/j.ijppaw.2026.101245 (mite treatment), 10.64898/2026.03.06.710193 (bioRxiv preprint of P1).

</details>

## PRJNA715201

[PRJNA715201](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA715201/) · Wall lizards (genus Podarcis) Genome Sequencing · 1 sample

**P2** · [Yang W, Feiner N, Pinho C, While GM, Kaliontzopoulou A, Harris DJ, Salvi D, Uller T (2021) Extensive introgression and mosaic genomes of Mediterranean endemic lizards. Nature Communications 12:2762](https://doi.org/10.1038/s41467-021-22949-9)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "All sequence data generated in this study have been deposited in NCBI Sequence Reads Archive (SRA) with accession number PRJNA715201." [P2:Data availability]. The sample is in the paper's sample list: "DB26218 Podarcis raffonei 38.82 15.25" [P2:Supplementary Table 1], matching [RUN(SAMN18355762):LibraryName="WLGS34 DB26218"] and [R(SAMN18355762):name="DB26218"]. Methods: "Short-insert (300-500 bp) libraries were sequenced on an Illumina HiSeq X platform" [P2:Methods], matching [RUN(SAMN18355762):Model="HiSeq X Ten"] and [RUN(SAMN18355762):CenterName="LUND UNIVERSITY"] (Uller group, last author of P2). Study size matches: "A total of 36 samples ... representing 26 species" [P2:Methods] and "A total of 36 samples from 26 species of wall lizards and outgroup" [BP(PRJNA715201)]. Run released 2021-03-20, paper published 2021.

</details>

<details>
<summary>Other candidates considered</summary>

P4 (Yang et al. 2022, MBE) also names PRJNA715201 in its data statement ("PRJNA715201 (whole genome data)") but uses it for 13 other Podarcis species/lineages; its text and supplementary table S3 contain no P. raffonei or DB26218, so it is not the source of this run. P1 (Gabrielli et al. 2026) reuses this genome: "we used six Podarcis genomes from Yang et al. (2021): one Aeolian wall lizard from Strombolicchio" and lists run SRR14009404 in its Table S5: reuse, not source.

</details>

## Other papers in the review

**P3** · [Salvi D (2023) Climbing on the La Canna volcanic sea stack to obtain first-hand data on the tiniest population of the critically endangered Aeolian wall lizard Podarcis raffonei. Animals 13(14):2289](https://doi.org/10.3390/ani13142289)

**P4** · [Yang W, Feiner N, Salvi D, et al., Uller T (2022) Population genomics of wall lizards reflects the dynamic history of the Mediterranean Basin. Molecular Biology and Evolution 39(1):msab311](https://doi.org/10.1093/molbev/msab311)

**P5** · [Gabrielli M, Benazzo A, Biello R, Ancona L, Fuselli S, Iannucci A, et al., Bertorelle G (2023) A high-quality reference genome for the critically endangered Aeolian wall lizard, Podarcis raffonei. Journal of Heredity 114(3):279-285](https://doi.org/10.1093/jhered/esad014)
