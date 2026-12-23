# *Thunnus albacares* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB14402](#prjeb14402) | 8 | Barth JMI, Damerau M, Matschiner M, Jentoft S, Hanel R. 2017 |
| [PRJEB45133](#prjeb45133) | 1 | No source paper found |
| [PRJNA504596](#prjna504596) | 2 | Dimens PV, Jones KL, Margulies D, Scholey V, Cusatti S, McPe |

## PRJEB14402

[PRJEB14402](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB14402/) · Genomic insights reveal a shared demographic history of differentiated Atlantic and Indo-Pacific yellowfin tuna (Thunnus albacares) populations · 8 samples

**P1** · [Barth JMI, Damerau M, Matschiner M, Jentoft S, Hanel R. 2017. Genomic differentiation and demographic histories of Atlantic and Indo-Pacific yellowfin tuna (Thunnus albacares) populations. Genome Biology and Evolution 9(4):1084-1098. Supplementary material (Figs S1-S4, Tables S1-S6) in evx067_Supp.pdf](https://doi.org/10.1093/gbe/evx067)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "Data deposition: This project has been deposited at the European Nucleotide Archive (ENA) under the accession PRJEB14402." [P1:front matter]. The paper describes sampling 42 fish at 8 localities and sequencing each with TruSeq PCR-free libraries on an Illumina HiSeq 2500 in three runs [P1:Sample Collection] [P1:DNA Extraction and Sequencing]; ENA run report D1 gives the same protocol and University of Oslo as centre ([RUN(SAMEA4032484):CenterName="UNIVERSITY OF OSLO"]). The eight sheet samples are Table S1 rows CAP247, CAP248, IVO014, IVO016, JAP004, OMA004, USA002 and USA004, matched by BioSample name ([R(SAMEA4032484):name="CAP247"], [R(SAMEA4032525):name="USA004"]) and ENA sample_alias (D1). CAP248 has six sheet runs (17.3 Gb) against three (9.9-15.1 Gb) for each of the others, consistent with "One sample from each of the Atlantic and Pacific Oceans was sequenced at higher coverage (means: 21.67" [P1:Mapping and Variant Calling] and the paper naming "the two high-coverage genomes representing the Atlantic (CAP248)" [P1:Demography and Gene Flow]; our mean depth [Q(SAMEA4032485):mean_depth=19.76] versus 10.69-16.28 for the other seven. BioProject title matches the paper's subject [BP(PRJEB14402)].

</details>

<details>
<summary>Other candidates considered</summary>

Europe PMC full-text search for PRJEB14402 returned only P1 (D6); no reuse papers found by accession. The study accession ERP016045 and runs ERR1462404/ERR1462407 and BioSample SAMEA4032484 gave no hits (D6).

</details>

## PRJEB45133

[PRJEB45133](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB45133/) · Thunnus albacares (yellowfin tuna), genomic and transcriptomic data · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

Wellcome Sanger Institute Tree of Life reference-genome project for fThuAlb1 [BP(PRJEB45133)]: "The assembly is provided by the Wellcome Sanger Institute Tree of Life Programme ... in collaboration with Pierre Feutry ... at CSIRO". The sheet runs ERR6842410 and ERR6842412 are 10x Chromium libraries of the specimen ([RUN(SAMEA8654761):CenterName="WELLCOME SANGER INSTITUTE"], D2). No genome note or other paper reporting the generation of these runs was found. The BioProject does not call the data unpublished or a pre-publication release (it cites the Tree of Life Open Data Release Policy), so the status is none found.

</details>

<details>
<summary>Other candidates considered</summary>

P4 (Vancaester et al. 2025, G3, doi 10.1093/g3journal/jkaf061): uses the fThuAlb1 specimen and the GCA_914725855.1 assembly and reports generating only additional PacBio read sets ERR13510304-ERR13510306, not the Chromium sheet runs; reuse for these runs, used here only for specimen origin. Europe PMC hits for GCA_914725855.1 (doi 10.1038/s41598-025-15147-w, 10.1073/pnas.2409302122, 10.1186/s12864-025-11247-z, 10.12688/wellcomeopenres.20730.1, 10.1101/2024.07.29.605683) cite the assembly as reused data (titles only). P5 (Grewe et al. 2026) uses its own yellowfin assembly (PRJEB108453), not this project.

</details>

## PRJNA504596

[PRJNA504596](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA504596/) · Thunnus albacares draft genome assembly and linkage map · 2 samples

**P2** · [Dimens PV, Jones KL, Margulies D, Scholey V, Cusatti S, McPeak B, Hildahl TE, Saillant EAE. 2024. Genomic resources for the yellowfin tuna Thunnus albacares. Molecular Biology Reports 51:232](https://doi.org/10.1007/s11033-023-09117-6)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement of P2, read on the publisher page (D7): "The sequencing data obtained during this project (PacBio and Illumina sequences used in assembly, dd-RAD illumine sequencing reads) were uploaded in genbank (Bioproject PRJNA504596)" [D7:Data availability]. The sheet runs SRR25294386 and SRR25294385 are the two Illumina genome libraries YFTg_1_Il and YFTg_2_Il ([RUN(SAMN36466073):LibraryName="YFTg_1_Il"], [RUN(SAMN36466074):LibraryName="YFTg_2_Il"]) from the University of Southern Mississippi ([RUN(SAMN36466073):CenterName="THE UNIVERSITY OF SOUTHERN MISSISSIPPI"]); the remaining 276 project runs are ddRAD (D3). Abstract: "Illumina and PacBio SMRT sequencing were used in combination to generate a hybrid assembly" [D7:Abstract]. The full text is paywalled (P2 not obtained), so the methods describing the genome fish and libraries were not read.

</details>

<details>
<summary>Other candidates considered</summary>

No other candidate found. The Aquila dataset page linked from P2 (https://aquila.usm.edu/datasets/7/) is titled for a different study (Atlantic stock structure) and its files returned HTTP 403.

</details>

## Other papers in the review

**P4** · [Vancaester E, et al. 2025. Myxozoan parasite genomes assembled from contaminated host data reveal extensive gene order conservation and rapid sequence evolution. G3 Genes&#124;Genomes&#124;Genetics jkaf061](https://doi.org/10.1093/g3journal/jkaf061)

**P5** · [Grewe PM, Hammond JM, Reis ALM, Devloo-Delva F, Stevanovski I, Aulich J, Potter N, Hyde JR, Holleley CE, Machado AC, Jaccoud D, Davies CR, Deveson IW, et al. 2026. The origin and evolution of tuna sex chromosomes. BMC Genomics 27:888](https://doi.org/10.1186/s12864-026-13229-1)
