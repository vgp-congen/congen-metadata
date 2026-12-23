# *Panthera onca* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA348348 1](#prjna348348-1) | 1 | Figueiró et al. 2017, Science Advances |
| [PRJNA348348 2](#prjna348348-2) | 10 | Lorenzana et al. 2022, Journal of Genetics and Genomics |
| [PRJNA348348 3](#prjna348348-3) | 18 | Zenato Lazzari et al. 2025, Ecology and Evolution |
| [PRJNA1105330](#prjna1105330) | 3 | Meißner et al. 2025, Genome Biology |
| [PRJEB86104](#prjeb86104) | 1 | Cruz et al. 2026, BMC Genomic Data |
| [PRJNA399411](#prjna399411) | 1 | Zoonomia Consortium 2020, Nature |
| [PRJNA512907](#prjna512907) | 1 | No source paper found |

## PRJNA348348 1

[PRJNA348348](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA348348/) · Jaguar Genome Project · 1 sample · part of the project, assigned by sample

**P1** · [Figueiró HV, Li G, Trindade FJ, Assis J, Pais F, et al. (2017) Genome-wide signatures of complex introgression and adaptive evolution in the big cats. Science Advances 3:e1700299](https://doi.org/10.1126/sciadv.1700299)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data statement: "Jaguar genome data have been deposited in NCBI (BioProject ID PRJNA348348 and BioSample accession no. SAMN05907657)" [P1:Data and materials availability] [BP(PRJNA348348)]. The two sheet runs are the 3-kb and 8-kb mate-pair libraries of P1 [RUN(SAMN05907657):LibraryName="bPon309_3kb"] [RUN(SAMN05907657):LibraryName="bPon309_8kb"], and their spot counts equal P1 table S1 read counts (211,010,191 and 183,752,503) [P1:table S1] [RUN(SAMN05907657):spots="211010191"] [RUN(SAMN05907657):spots="183752503"]. P1 reports HiSeq 2500; SRA records HiSeq 2000 [RUN(SAMN05907657):Model="Illumina HiSeq 2000"].

</details>

<details>
<summary>Other candidates considered</summary>

10.1016/j.cub.2020.09.051 and 10.12688/openreseurope.13104.2 (Europe PMC hits for SAMN05907657: comparative felid papers citing the jaguar genome, reuse); P4 and P2 used this animal's 180-bp library SRR4444360, which is not on the sheet (reuse)

</details>

## PRJNA348348 2

[PRJNA348348](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA348348/) · Jaguar Genome Project · 10 samples · part of the project, assigned by sample

**P2** · [Lorenzana GP, Figueiró HV, Kaelin CB, Barsh GS, Johnson J, Karlsson E, Morato RG, Sana DA, Cullen L, May JA, Moraes EA, Kantek DLZ, Silveira L, Murphy WJ, Ryder OA, Eizirik E (2022) Whole-genome sequences shed light on the demographic history and contemporary genetic erosion of free-ranging jaguar (Panthera onca) populations. Journal of Genetics and Genomics 49(1):77-80](https://doi.org/10.1016/j.jgg.2021.10.006)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 could not be read (not obtained), so the link rests on independent details: P4 Table S2 lists each of these ten runs (SRR22298144-SRR22298153) with "Lorenzana et al., 2022" as its source, for example "AF017 modern 1998 ... SRR22298153 Lorenzana et al., 2022" [P4:Table S2] [RUN(SAMN29795429):Run="SRR22298153"], and P4 says these data "were obtained from a previous study [21] (NCBI BioProject: PRJNA348348)" where [21] is P2 [P4:Methods]; the runs were submitted by PUCRS [RUN(SAMN29795429):CenterName="PUCRS"], the senior author's institution [D4], into the Jaguar Genome Project of the same group [BP(PRJNA348348)]; P2 is a whole-genome study of free-ranging jaguars [D4]; sampling years in the records (1998-2014) match P4's rows [R(SAMN29795429):collection_date="1998-07-09"]. The runs were released in November 2022, a year after P2 appeared [RUN(SAMN29795429):ReleaseDate="2022-11-15 13:09:38"]. P3 used the same animals in its reference panel and attributes the 58 reference genomes to "Sartor et al., unpublished data" [P3:Methods]. See calls.md (BioProject sources).

</details>

<details>
<summary>Other candidates considered</summary>

P3 (uses these genomes in its reference panel; does not report generating them: "previously sequenced"); P4 (reuse: "obtained from a previous study"); P7 (preprint of P2, not obtained)

</details>

## PRJNA348348 3

[PRJNA348348](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA348348/) · Jaguar Genome Project · 18 samples · part of the project, assigned by sample

**P3** · [Zenato Lazzari G, Figueiró HV, Sartor CC, Donadio E, Di Martino S, Draheim HM, Eizirik E (2025) Development of a SNP Panel for Geographic Assignment and Population Monitoring of Jaguars (Panthera onca). Ecology and Evolution 15:e71465](https://doi.org/10.1002/ece3.71465)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 data statement: "Raw sequence reads of novel genomes reported here are also deposited in the SRA (BioProject PRJNA348348)" [P3:Data Availability Statement]; P3 "sequenced 18 additional complete jaguar genomes" [P3:Methods], and its Table S2 lists 18 animals 175-264 whose numbers, sexes and places match these eighteen records, e.g. bPon175 [R(SAMN45989854):sample name="bPon175"] [RUN(SAMN45989854):LibraryName="bPon175"] [P3:Table S2]; NovaSeq X sequencing as stated [RUN(SAMN45989854):Model="Illumina NovaSeq X"] [P3:Methods].

</details>

## PRJNA1105330

[PRJNA1105330](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1105330/) · Immunome and genome-wide diversity of the jaguar. · 3 samples

**P4** · [Meißner R, Winter S, Elbers JP, Plášil M, Futas J, Mohandesan E, Sharif M, Horin P, Prost S, Burger PA (2025) Unraveling genome- and immunome-wide genetic diversity in modern and historical Jaguars. Genome Biology](https://doi.org/10.1186/s13059-025-03868-0)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 data statement: "The raw sequencing reads are deposited as FASTQ files in Genbank under BioProject PRJNA1105330" [P4:Data availability] [BP(PRJNA1105330)]; P4 Table S2 lists the sheet runs SRR28820774 (PO05), SRR28820767 (PO09) and SRR28820766 (PO15) [P4:Table S2] [RUN(SAMN41100036):Run="SRR28820774"] [RUN(SAMN41100040):Run="SRR28820767"] [RUN(SAMN41100041):Run="SRR28820766"].

</details>

<details>
<summary>Other candidates considered</summary>

10.1101/2024.05.06.592690 (bioRxiv preprint of P4; not read, the published version was used)

</details>

## PRJEB86104

[PRJEB86104](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB86104/) · Panthera onca (Jaguar), genomic data. · 1 sample

**P5** · [Cruz F, Gómez-Garrido J, Vlasova A, Tarifa-Rieschle I, Campos M, Pisciottano F, Gut M, Alioto TS, et al., Gabaldón T (2026) Chromosome-level assembly and annotation of the Jaguar (Panthera onca) genome. BMC Genomic Data 27:73](https://doi.org/10.1186/s12863-026-01455-1)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P5 data statement: "All the sequencing data generated in this study are available at the European Nucleotide Archive (ENA) ... under the accession number PRJEB86104" [P5:Data availability] [BP(PRJEB86104)]; P5 Table 1 lists "Illumina sequence of male Jaguar Tango (SAMEA117749119)" [P5:Table 1] [R(SAMEA117749119):specimen_id="Tango"].

</details>

## PRJNA399411

[PRJNA399411](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA399411/) · Panthera onca isolate:BS21 Genome sequencing and assembly · 1 sample

**P6** · [Zoonomia Consortium (2020) A comparative genomics multitool for scientific discovery and conservation. Nature 587:240-245](https://doi.org/10.1038/s41586-020-2876-6)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P6 has no project-level accession; its data statement says assembly accessions are "provided in Supplementary Table 1" and "Sequence data and genome assemblies are available at https://www.ncbi.nlm.nih.gov/" [P6:Data availability]. Supplementary Table 1 lists the jaguar with BioSample SAMN07678103, provider San Diego Zoo (Oliver Ryder), sequencing at the Broad Institute and assembly GCA_004023805.1 in "Set A: Discovar only genomes" [P6:Supplementary Table 1]; the sheet run is "Illumina WGS sequencing of Panthera onca BS21 library for Discovar de novo assembly" with 2x250 reads from a &#126;450 bp insert library [D1:SRX10915219 DESIGN_DESCRIPTION], matching P6's method "a single lane of sequencing (2x 250-bp reads) on PCR-free libraries ... DISCOVAR de novo" [P6:Main text]; submitter Broad [RUN(SAMN07678103):CenterName="BROAD INSTITUTE"]. See calls.md (BioProject sources).

</details>

<details>
<summary>Other candidates considered</summary>

P2 and P4 (reuse: P4 Table S2 lists SRR14572000 as "MDAZ" from "Lorenzana et al., 2022")

</details>

## PRJNA512907

[PRJNA512907](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA512907/) · DNA Zoo · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

No paper describes generating the sheet run DNA512 for this jaguar. DNA Zoo describes the sample and library (Sample0147, Houston Zoo, "Cocoy", DNA512, NovaSeq 6000) and the draft assembly from "short insert-size PCR-free DNA-Seq data" [D2:dnaSamples] [D2:draftAssembly]; the BioProject is the multi-species DNA Zoo umbrella [BP(PRJNA512907)] whose linked papers are Hi-C method or other-species papers. P5 reused only this animal's Hi-C runs (not on the sheet) [P5:Supplementary Methods].

</details>

<details>
<summary>Other candidates considered</summary>

P5 (reuse of the Hi-C runs SRR11097150-SRR11097153 only); the 28 Europe PMC hits for PRJNA512907 are DNA Zoo papers on other species or methods (e.g. 10.1126/science.abe2218, 10.1073/pnas.2120555119, 10.1186/s12864-026-13118-7), none describing this jaguar library

</details>

## Other papers in the review

**P7** · [Lorenzana GP, Figueiró HV, Kaelin CB, et al., Eizirik E (2021) Whole-genome sequences shed light onto demographic history and contemporaneous genetic erosion of free-ranging jaguar (Panthera onca) populations. Authorea preprint](https://doi.org/10.22541/au.161553131.19371997/v1)
