# *Anguilla anguilla* · Source papers

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1007610](#prjna1007610) | 1 | No source paper found |
| [PRJNA554219](#prjna554219) | 2 | Nikolic et al. 2020, Molecular Ecology |
| [PRJNA668259](#prjna668259) | 3 | Enbody et al. 2021, Proceedings of the National Academy of Sciences USA |
| [PRJNA693699](#prjna693699) | 1 | Parey et al. 2023, Science |
| [PRJNA73577 1](#prjna73577-1) | 1 | Henkel et al. 2012, PLoS ONE |
| [PRJNA73577 2](#prjna73577-2) | 1 | No source paper found |
| [PRJNA812038](#prjna812038) | 50 | Liu et al. 2022, Molecular Ecology |

## PRJNA1007610

[PRJNA1007610](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1007610/) · Anguilla anguilla (European eel) genome, fAngAng1, sequence data. · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

The two sheet runs are the 10x linked-read libraries of the VGP reference individual fAngAng1 [RUN(SAMN12623627):LibraryName="fAngAng1_10x_1"], submitted by [RUN(SAMN12623627):CenterName="G10K"] and released in 2023 [RUN(SAMN12623627):ReleaseDate="2023-08-21 12:19:46"]. The BioProject ("Sequence data Anguilla anguilla (European eel) genome, fAngAng1") links no publication and sits under the VGP umbrella PRJNA562168 [D3] [BP(PRJNA1007610)]. P3 and P2 cite the fAngAng1 assembly (GCA_013347855.1) as a VGP product but describe no generation of these reads; no genome note or VGP paper describing the European eel data was found. The BioProject does not say the data are unpublished, so none found.

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Enbody et al. 2021): mapped to the fAngAng1 assembly, generated no fAngAng1 reads. P2 (Liu et al. 2022): mapped to the same assembly. 10.1038/s41586-021-03451-0 (Rhie et al. 2021, VGP flagship): no Anguilla entry in its text or supplementary tables (preprint and published version searched in earlier work).

</details>

## PRJNA554219

[PRJNA554219](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA554219/) · Study of speciation history of the Atlantic eels · 2 samples

**P4** · [Nikolic N, Liu S, Jacobsen MW, Jónsson B, Bernatchez L, Gagnaire P-A, Hansen MM (2020) Speciation history of European (Anguilla anguilla) and American eel (A. rostrata), analysed using genomic data. Molecular Ecology 29(3): 565-577](https://doi.org/10.1111/mec.15342)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4's data statement: "The genome sequences of the two American, two European and two F1 hybrid eels are deposited in the NCBI Sequence Read Archive under project number PRJNA554219" [P4:Data availability statement]; the BioProject also links P4 (PMID 31863605) [BP(PRJNA554219)]. P4 "selected two European eels, two American eels and two F1 hybrids" sequenced "2* 100 bp paired-end reads; HiSeq 2500 platform" at "ca. 20×" [P4:Methods 2.3], matching the two European sheet runs [RUN(SAMN12257743):LibraryName="EU_1"] and [RUN(SAMN12257744):LibraryName="EU_2"] on [RUN(SAMN12257743):Model="Illumina HiSeq 2500"] from [RUN(SAMN12257743):CenterName="AARHUS UNIVERSITY"] (about 26 and 23 Gb). The American eels and hybrids (AM_1, AM_2, F1_1, F1_2 [D4]) are not on the sheet. Table S1 names both EU samples and distinguishes them from the American eels and hybrids [P4:Table S1].

</details>

## PRJNA668259

[PRJNA668259](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA668259/) · Low-coverage re-sequencing of European eel and American eel individuals · 3 samples

**P3** · [Enbody ED, Pettersson ME, Sprehn CG, Palm S, Wickström H, Andersson L (2021) Ecological adaptation in European eels is based on phenotypic plasticity. Proceedings of the National Academy of Sciences USA 118(4): e2022620118](https://doi.org/10.1073/pnas.2022620118)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3's data statement: "All DNA-sequencing data from this study are available through the National Center for Biotechnology Information Sequence Read Archive (BioProject ID code PRJNA668259)" [P3:Data Availability]. The sheet samples carry P3's sample prefixes ("Short name refers to the prefix used in sample names found in Supplementary Figures and SRA accession names" [P3:SI Appendix, Table S1]): AES (England, Severn river, 2002) for [RUN(SAMN16492506):LibraryName="AES13"] and [RUN(SAMN16492519):LibraryName="AES26"], ASRI (Sweden, Ringhals, 2019) for [RUN(SAMN16492742):LibraryName="ASRI26"]; NovaSeq as P3 describes [RUN(SAMN16492742):Model="Illumina NovaSeq 6000"], [RUN(SAMN16492742):CenterName="UPPSALA UNIVERSITY"]. The project holds 494 runs [D1]; three are on the sheet.

</details>

## PRJNA693699

[PRJNA693699](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA693699/) · Anguilla anguilla isolate:tag_6206 Genome sequencing and assembly · 1 sample

**P7** · [Parey E, Louis A, Montfort J, Bouchez O, Roques C, Iampietro C, Lluch J, Castinel A, Donnadieu C, Desvignes T, Floi Bucao C, Jouanno E, Wen M, Mejri S, Dirks R, Jansen H, Henkel C, Chen W-J, Zahm M, Cabau C, Klopp C, Thompson AW, Robinson-Rechavi M, Braasch I, Lecointre G, Bobe J, Postlethwait JH, Berthelot C, Roest Crollius H, Guiguen Y (2023) Genome structures resolve the early diversification of teleost fishes. Science 379(6632): 572-575](https://doi.org/10.1126/science.abq4257)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P7's data statement lists "PRJNA693699 (Anguilla anguilla)" among the BioProjects of its seven Elopomorpha genome projects [P7:Data and materials availability]; its preprint P8 says the same and describes the A. anguilla Hi-C library ("For G. javanicus, and A. Anguilla, Hi-C libraries were prepared" [P8:Supplementary Materials, Hi-C libraries]) from the Grand-Lieu lake eel of 23 December 2018 [P8:Supplementary Materials, sample table], matching [RUN(SAMN17394405):LibraryName="hic_A_anguilla"], [RUN(SAMN17394405):Model="Illumina HiSeq 3000"] and [RUN(SAMN17394405):CenterName="INRAE (FISH PHYSIOLOGY AND GENOMICS LABORATORY)"]. P8's sample table gives the eel's ONT and Illumina data as from a different eel (Lake Veere, Future Genomics Technologies); only the Hi-C run is on the sheet.

</details>

## PRJNA73577 1

[PRJNA73577](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA73577/) · Anguilla anguilla Genome sequencing and assembly · 1 sample · part of the project, assigned by run

**P5** · [Henkel CV, Burgerhout E, de Wijze DL, Dirks RP, Minegishi Y, Jansen HJ, Spaink HP, Dufour S, Weltzien F-A, Tsukamoto K, van den Thillart GEEJM (2012) Primitive duplicate Hox clusters in the European eel's genome. PLoS ONE 7(2): e32231](https://doi.org/10.1371/journal.pone.0032231)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

No data statement names these runs, but P5 describes generating them: DNA from "blood of a female yellow European eel (A. anguilla, caught in Lake Veere, The Netherlands)" with paired-end "libraries PE200 and PE600" sequenced at "2×76 nucleotides (to ∼20-fold genome coverage)" on an Illumina GAIIx [P5:Methods]; P5 Table S1 gives PE200 12.4 Gbp and PE600 8.9 Gbp raw data [P5:Table S1]. The runs are [RUN(SAMN02777865):LibraryName="PE200"] (12.38 Gb, 152 bases per spot) and [RUN(SAMN02777865):LibraryName="PE600"] (8.90 Gb) on [RUN(SAMN02777865):Model="Illumina Genome Analyzer IIx"], from the female Lake Veere eel collected December 2009 [R(SAMN02777865):collection-date="2009-12"] [R(SAMN02777865):sex="female"] submitted by [R(SAMN02777865):INSDC center name="ZF-screens B.V."]. Several independent details agree (calls.md, PRJNA73577).

</details>

<details>
<summary>Other candidates considered</summary>

P6 (Jansen et al. 2017) reuses these runs for polishing ("previously generated 2 Illumina data (NCBI Sequence Read Archive SRR5235521-SRR5235523)") [P6:Methods].

</details>

## PRJNA73577 2

[PRJNA73577](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA73577/) · Anguilla anguilla Genome sequencing and assembly · 1 sample · part of the project, assigned by run

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

[RUN(SAMN02777865):LibraryName="PE280"] on [RUN(SAMN02777865):Model="Illumina HiSeq 2000"] (11.88 Gb, 302 bases per spot) is from the same Lake Veere female but is not among P5's libraries (P5 Table S1 lists PE200, PE600, MP3K and MP10K only, all GAIIx [P5:Table S1]). P6 describes it as "11.9 Gbp in sequence previously generated at 2 × 151 nt on an Illumina Hiseq 2000 (NCBI Sequence Read Archive SRR5235521)" [P6:Methods], i.e. data it reused. No paper reporting its generation was found.

</details>

<details>
<summary>Other candidates considered</summary>

P6 (Jansen et al. 2017): reuse ("previously generated"). P5 (Henkel et al. 2012): describes only GAIIx libraries, none matching PE280.

</details>

## PRJNA812038

[PRJNA812038](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA812038/) · Genome-wide methylation in the panmictic European eel (Anguilla anguilla) · 50 samples

**P1** · [Liu S, Tengstedt ANB, Jacobsen MW, Pujolar JM, Jónsson B, Lobón-Cervià J, Bernatchez L, Hansen MM (2022) Genome-wide methylation in the panmictic European eel (Anguilla anguilla). Molecular Ecology 31(16): 4286-4306](https://doi.org/10.1111/mec.16586)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

The accepted manuscript of P1 (P2, same title, authors and journal submission) states: "Raw data files for both WGS and WGBS are available at NCBI (The National Center for Biotechnology Information) with accession number PRJNA812038" [P2:Data Accessibility and Benefit Sharing]. P2 analysed 50 European eels by whole-genome sequencing at seven locations (P2 Table 1: N(WGS) per site 5, 6, 5+7, 5, 5, 6+4 and 7) [P2:Table 1]; the 50 sheet samples are the WGS libraries of the 50 fish, named by those site codes, e.g. [RUN(SAMN26366573):LibraryName="Bur_01_WGS"] and [RUN(SAMN26366622):LibraryName="Val_10_WGS"], HiSeq 2500 as described [RUN(SAMN26366573):Model="Illumina HiSeq 2500"], from [RUN(SAMN26366573):CenterName="AARHUS UNIVERSITY"]; per-site sheet counts equal Table 1. The published study confirms the accession [P1:Data Accessibility]. All 50 WGS labels match [P1:Tables S1 and S3]. Read counts in Table S3 are within 0.63% of twice the paired spot counts.

</details>

## Other papers in the review

**P2** · [Liu S, Tengstedt ANB, Jacobsen MW, Pujolar JM, Jónsson B, Lobón-Cervià J, Bernatchez L, Hansen MM (2022) Genome-wide methylation in the panmictic European eel (Anguilla anguilla). Accepted manuscript (MEC-22-0272.R1, "For Review Only" pages), DTU Orbit repository copy of P1](https://doi.org/10.1111/mec.16586)

**P6** · [Jansen HJ, Liem M, Jong-Raadsen SA, Dufour S, Weltzien F-A, Swinkels W, Koelewijn A, Palstra AP, Pelster B, Spaink HP, van den Thillart GE, Dirks RP, Henkel CV (2017) Rapid de novo assembly of the European eel genome from nanopore sequencing reads. Scientific Reports 7: 7213](https://doi.org/10.1038/s41598-017-07650-6)

**P8** · [Parey E, Louis A, Montfort J, et al., Roest Crollius H, Guiguen Y (2022) Genome structures resolve the early diversification of teleost fishes. bioRxiv 2022.04.07.487469 (preprint of P7)](https://doi.org/10.1101/2022.04.07.487469)
