# *Megaptera novaeangliae* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1250286](#prjna1250286) | 12 | Furni et al. 2025, Science Advances |
| [PRJNA389516](#prjna389516) | 1 | Árnason et al. 2018, Science Advances |
| [PRJNA509641](#prjna509641) | 1 | Tollis et al. 2019, Molecular Biology and Evolution |
| [PRJNA512907](#prjna512907) | 1 | No source paper found |
| [PRJNA1018098](#prjna1018098) | 1 | No source paper found |

## PRJNA1250286

[PRJNA1250286](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1250286/) · Humpack whale demography · 12 samples

**P1** · [Furni F, Bérubé M, Suárez-Menéndez M, Secchi ER, Reeves RR, Robbins J, Speller CF, Palsbøll PJ (2025). Humpback whale genomes reflect the increased efficiency of commercial whaling. Science Advances 11(51): eady7091.](https://doi.org/10.1126/sciadv.ady7091)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "All raw sequencing reads generated in this study are deposited under the NCBI BioProject PRJNA1250286" [P1:Data and materials availability]. P1 describes extracting DNA from 16 historical bones and sequencing the "12 samples with the highest endogenous DNA content" on a NovaSeq 6000 S4 flow cell [P1:Methods]; its Table S1 and Table S2 list exactly the 12 isolates on the sheet, SG07, SG15, SG26, SG36, SG37, SG38, SG39, SG42, SG44, SG45, SG51 and SG54 [P1:Table S1], matching the BioSample isolates (e.g. [R(SAMN47936822):isolate="SG07"], [R(SAMN47936833):isolate="SG54"]) and the sheet runs (NovaSeq 6000, 2x151 bp, e.g. [RUN(SAMN47936822):Model="Illumina NovaSeq 6000"]). The project also holds 9 contemporary Antarctic Peninsula samples (AN01-AN09, DNBSEQ) that are not on the sheet [D4]. BioProject description "Sequences related to the whaling impact project" [BP(PRJNA1250286)]; the BioProject record links no publication.

</details>

## PRJNA389516

[PRJNA389516](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA389516/) · Baleen whale resequencing · 1 sample

**P3** · [Árnason Ú, Lammers F, Kumar V, Nilsson MA, Janke A (2018). Whole-genome sequencing of the blue whale and other rorquals finds signatures for introgressive gene flow. Science Advances 4(4): eaap9873.](https://doi.org/10.1126/sciadv.aap9873)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "Raw sequencing reads for the baleen whales and the hippopotamus have been deposited at the National Center for Biotechnology Information under BioProjects PRJNA389516 and PRJNA389773, respectively" [P3:Data and materials availability]. P3 sequenced one humpback whale, "Mno00 Humpback whale", 549,015,152 reads, 17.0x, insert 470, read length 125 [P3:table S1], from cell cultures established by the first author [P3:Methods]. The sheet sample is the only humpback in the project: [R(SAMN07201759):name="Mno_8087"], one run with [RUN(SAMN07201759):LibraryName="Mno_8087"], 2x125 bp, 270,191,526 read pairs (540,383,052 reads, 1.6% fewer than P3 reports), centre [RUN(SAMN07201759):CenterName="SENCKENBERG GESELLSCHAFT FUER NATURFORSCHUNG"] (author A. Janke's institute), released 2018-04-05, the month P3 was published. The paper ID Mno00 differs from the SRA name Mno_8087; the match rests on the single humpback in both.

</details>

<details>
<summary>Other candidates considered</summary>

doi:10.1093/molbev/msz099 (P2) reuses these reads for a PSMC analysis ("a second North Atlantic humpback whale (Árnason et al. 2018)" [P2:Results]); it did not generate them.

</details>

## PRJNA509641

[PRJNA509641](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA509641/) · Megaptera novaeangliae isolate:ASU/GRON-1 Genome sequencing and assembly · 1 sample

**P2** · [Tollis M, Robbins J, Webb AE, Kuderna LFK, Caulin AF, Garcia JD, Bèrubè M, Pourmand N, Marques-Bonet T, O'Connell MJ, Palsbøll PJ, Maley CC (2019). Return to the Sea, Get Huge, Beat Cancer: An Analysis of Cetacean Genomes Including an Assembly for the Humpback Whale (Megaptera novaeangliae). Molecular Biology and Evolution 36(8): 1746-1763.](https://doi.org/10.1093/molbev/msz099)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "The genomic sequencing, RNA sequencing, as well as the genome assembly for humpback whale (GCA_004329385.1) are available under NCBI BioProject PRJNA509641" [P2:Data availability]. P2 describes the biopsy of "Salt" and the paired-end, mate-pair and Chicago libraries [P2:Methods, Table 1]; the sheet runs are libraries named in that design ([RUN(SAMN10585801):LibraryName="megNov_MP10K"], [RUN(SAMN10585801):LibraryName="megNov_chicago1"], [RUN(SAMN10585801):LibraryName="megNov_500bp_S40"]), sample [R(SAMN10585801):name="Salt"]. P2 prints the BioSample as SAMN1058501, one digit short of SAMN10585801.

</details>

## PRJNA512907

[PRJNA512907](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA512907/) · DNA Zoo · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

Umbrella DNA Zoo project; the sheet run SRR17870678 (library DNA630) is the shotgun DNA-Seq of DNA Zoo sample Sample2559 [D2], [D1]. The DNA Zoo record names no paper for this assembly or sample [D1]. The four PubMed links on the BioProject are DNA Zoo papers on other topics (marsupial gliding membranes, the Aedes aegypti genome, condensin II across the tree of life, a woolly mammoth Hi-C map) [BP(PRJNA512907)]; a Europe PMC search of those four DOIs for Megaptera or humpback found nothing. The BioProject does not say the data are unpublished, so none found.

</details>

<details>
<summary>Other candidates considered</summary>

doi:10.1038/s41586-024-07305-3, doi:10.1126/science.aal3327, doi:10.1126/science.abe2218, doi:10.1016/j.cell.2024.06.002: linked to the DNA Zoo umbrella project, not about this sample (no mention of Megaptera or humpback in Europe PMC; titles concern other taxa or cross-species Hi-C architecture).

</details>

## PRJNA1018098

[PRJNA1018098](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1018098/) · Highly amplified KRTAP hair genes have been repurposed as 'baleen genes' in filter-feeding mysticete whales · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject title and description name a study of KRTAP "baleen genes" in mysticetes [BP(PRJNA1018098)] and the BioSample owner is University of California Riverside [D6]; no publication is linked to the BioProject and none was found by accession, title words or authors. The BioProject does not say the data are unpublished, so none found. Sample [R(SAMN37420686):isolate="Z 145207"], one run released 2024-12-01.

</details>

<details>
<summary>Other candidates considered</summary>

doi:10.1101/2022.03.10.483660 (Springer et al. 2022 bioRxiv review on the teeth-to-baleen transition): predates the project and generates no humpback genome data.

</details>
