# *Ovis canadensis* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA160933](#prjna160933) | 3 | No source paper found |
| [PRJNA277231](#prjna277231) | 6 | Kardos et al. 2015, Molecular Ecology |
| [PRJNA399410](#prjna399410) | 1 | Zoonomia Consortium (Genereux DP, Serres A, Armstrong J, et |
| [PRJNA512907](#prjna512907) | 1 | No source paper found |
| [PRJNA764308](#prjna764308) | 6 | Chen et al. 2021, Communications Biology |

## PRJNA160933

[PRJNA160933](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA160933/) · Ovis aries diversity study · 3 samples

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

International Sheep Genomics Consortium resequencing project sequenced at Baylor College of Medicine: "Genome sequence comparison of various sheep breeds." [BP(PRJNA160933)]; three of its 75 runs are bighorn sheep (OCAN1-3) [D2:filereport_PRJNA160933]. The SRA experiments carry a data usage statement ("Pre-publication use restricted as per the Toronto agreement ... The ISGC intends to publish genome wide analyses of these data") [D2:SRX150335 data usage statement], but the BioProject record itself states no pre-publication release or publication [D3:PRJNA160933], so the status is none found rather than unpublished. No paper describing the generation of the bighorn runs or the origin of the animals was found; the ISGC run3 metadata lists them with origin "unknown" [D4:SRR501895, SRR501898, SRR501858].

</details>

<details>
<summary>Other candidates considered</summary>

P5 (Jiang et al. 2014, ISGC sheep genome paper): main text has no bighorn, OCAN or PRJNA160933; supplements not obtained [P5]. P6 (Naval-Sanchez et al. 2018): cites PRJNA160933 data but sequenced domestic breeds and used Asiatic mouflon; no bighorn in text, Supplementary Information or Supplementary Data 1 [P6]. Reuse of the bighorn reads: 10.1186/1471-2148-13-256 (bovid ERVs, maps "the available reads"). Europe PMC hits for PRJNA160933 are reuses of the domestic sheep data: 10.1186/s12864-026-12966-7, 10.1111/mec.17796, 10.1101/2025.02.07.637078, 10.3390/ani14030444, 10.3389/fgene.2023.1109490, 10.3390/ani10091542, 10.1038/s41437-018-0112-z, 10.1038/s41467-024-48261-w, 10.3389/fgene.2021.612492, 10.1093/gigascience/gix115, 10.1371/journal.pone.0074700, 10.1093/gbe/evae090, 10.12688/f1000research.12216.1, 10.1186/s12711-017-0354-x, 10.1186/s12864-017-3982-1; SRP013208 hit 10.1186/s12859-019-3246-y uses Ovis aries runs only.

</details>

## PRJNA277231

[PRJNA277231](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA277231/) · Ovis canadensis Genome sequencing · 6 samples

**P3** · [Kardos M, Luikart G, Bunch R, Dewey S, Edwards W, McWilliam S, Stephenson J, Allendorf FW, Hogg JT, Kijas J (2015) Whole-genome resequencing uncovers molecular signatures of natural and sexual selection in wild bighorn sheep. Molecular Ecology 24:5616-5632](https://doi.org/10.1111/mec.13415)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

Inferred match; the data statement of P3 could not be read (P3 not obtained). Independent details agree: (1) aims: "Whole genome sequencing of big horn sheep (Ovis canadensis) to identify variants and genomic regions bearing signatures of historical directional selection (selective sweeps)" [BP(PRJNA277231)] versus P3 abstract "whole-genome resequencing of wild Rocky Mountain bighorn sheep ... genomic regions bearing signatures of directional selection (i.e. selective sweeps)" [D1:abstract]; (2) institution and authors: submitted by CSIRO with contact Sean McWilliam, and P3 authors include Bunch, McWilliam and Kijas of CSIRO [D1:authors]; (3) places: the pools come from Grand Teton National Park and Whiskey Basin, Wyoming, and Sun River, Montana [R(SAMN03387930):description="Pooled DNA from 10 animals collected at Grand Teton National Park North Wyoming USA"], and P3 authors include Grand Teton National Park and Wyoming Game and Fish staff with Grand Teton and Wyoming funders [D1:grants]; P3 reports "a selective sweep shared across multiple populations" [D1:abstract]; (4) the SRA design description is a pasted manuscript methods paragraph with line numbers ("50 ul of 127 pooled DNA was sheared ...") [D2:SRX899955 DESIGN_DESCRIPTION]; (5) runs first public September-November 2015, P3 published November 2015 with its Dryad VCFs released 2015-10-08 [D5]. Discrepancy: the abstract reports "&gt;50-fold coverage" while each pool has 47-143 Gb of sheet runs (about 180x in total before 44-49% duplicate removal); the full text is needed to check which coverage is meant. See calls.md (PRJNA277231 source).

</details>

<details>
<summary>Other candidates considered</summary>

No other candidate found; Europe PMC full-text searches for the project, study and run accessions returned no hits.

</details>

## PRJNA399410

[PRJNA399410](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA399410/) · Ovis canadensis isolate:BS48 Genome sequencing and assembly · 1 sample

**P2** · [Zoonomia Consortium (Genereux DP, Serres A, Armstrong J, et al.) (2020) A comparative genomics multitool for scientific discovery and conservation. Nature 587:240-245](https://doi.org/10.1038/s41586-020-2876-6)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 Supplementary Table 1 lists BioSample SAMN07678102, Ovis canadensis cremnobates (Peninsular bighorn sheep), provider San Diego Zoo (Oliver Ryder), sequenced at the Broad Institute, GenBank assembly GCA_004026945.1 with DISCOVAR coverage 25.2 [P2:Supplementary Table 1]; P2 data statement: "Details of each Zoonomia genome assembly—including NCBI GenBank accession numbers—are provided in Supplementary Table 1" [P2:Data availability], which names no BioProject or run. The sheet run is the single PCR-free 2x250 library the methods describe ("a single lane of sequencing (2× 250-bp reads) on PCR-free libraries and assembling with DISCOVAR de novo") [P2:Main text]: "Illumina WGS sequencing of Ovis canadensis BS48 library for Discovar de novo assembly", "Illumina PE, &#126;450bp inserts, 2x250bp reads" [D2:SRX8010126], HiSeq 2500 [RUN(SAMN07678102):Model="Illumina HiSeq 2500"]; its 64.96 Gb [RUN(SAMN07678102):bases="64964221000"] is 25.3x of the 2.57 Gb assembly, matching the reported coverage. PRJNA399410 is a child of PRJNA312960 "200 Mammals" [D3:PRJNA399410]. See calls.md (PRJNA399410 source).

</details>

<details>
<summary>Other candidates considered</summary>

10.1093/gbe/evae090 (Anatolian and Cyprian mouflon, 2024) cites PRJNA399410 as downloaded data: reuse.

</details>

## PRJNA512907

[PRJNA512907](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA512907/) · DNA Zoo · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

DNA Zoo umbrella project: "The DNA Zoo is a consortium focused on facilitating conservation efforts through the rapid generation and release of high-quality genomics resources." [BP(PRJNA512907)]. The sheet runs are the PCR-free WGS libraries of DNA Zoo Sample2891 ("WGS of Ovis canadensis nelsoni DNA Zoo Sample2891", "PCR-free WGS") [D2:SRX21778221, SRX21778222]. The BioProject-linked papers concern other taxa, and no paper reporting these runs was found. The project text states no pre-publication release, so the status is none found.

</details>

<details>
<summary>Other candidates considered</summary>

BioProject-linked papers about other taxa: 10.1038/s41586-024-07305-3 (marsupial Emx2), 10.1126/science.aal3327 (Aedes aegypti), 10.1126/science.abe2218 (condensin II across species, published before these runs were released in 2023), 10.1016/j.cell.2024.06.002 (woolly mammoth).

</details>

## PRJNA764308

[PRJNA764308](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA764308/) · Ovis aries, Ovis ammon, Ovis canadensis, Ovis vignei, Ovis musimon, Ovis nivicola, Ovis dalli, Ovis orientalis Clean sequence reads · 6 samples

**P1** · [Chen ZH, Xu YX, Xie XL, Wang DF, Aguilar-Gómez D, Liu GJ, et al., Coltman DW, Lenstra JA, Nielsen R, Li MH (2021) Whole-genome sequence analysis unveils different origins of European and Asiatic mouflon and domestication-related genes in sheep. Communications Biology 4:1307](https://doi.org/10.1038/s42003-021-02817-4)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data statement: "Raw sequencing data that support the findings of this study can be found in the NCBI SRA database under the BioProject (PRJNA764308) with the accession numbers SRR16036485, SRR16036486, ..." including all six sheet runs [P1:Data availability]. P1 generated these genomes ("Thirty-four whole-genome sequences were sequenced in this study ... O. canadensis (n = 6)") [P1:Methods, Samples and DNA extraction], and Supplementary Data 1 lists bighorn1, bighorn11 and bighorn2-5 with "This study" and clean bases equal to each sheet run's bases [P1:Supplementary Data 1, data quality].

</details>

<details>
<summary>Other candidates considered</summary>

10.1093/gbe/evae090 (2024) cites PRJNA764308 as downloaded data: reuse.

</details>

## Other papers in the review

**P4** · [Olagunju TA, Pospelova M, et al., Rosen BD, Murdoch BM (2025) Bighorn sheep T2T genome assembly reveals differences in immune genes: a potential cause of high morbidity due to respiratory pathogens. bioRxiv preprint](https://doi.org/10.1101/2025.09.30.679298)

**P5** · [Jiang Y, Xie M, Chen W, et al. (2014) The sheep genome illuminates biology of the rumen and lipid metabolism. Science 344:1168-1173](https://doi.org/10.1126/science.1252806)

**P6** · [Naval-Sanchez M, Nguyen Q, McWilliam S, Porto-Neto LR, Tellam R, Vuocolo T, et al. (2018) Sheep genome functional annotation reveals proximal regulatory elements contributed to the evolution of modern breeds. Nature Communications 9:859](https://doi.org/10.1038/s41467-017-02809-1)
