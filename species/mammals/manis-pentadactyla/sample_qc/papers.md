# *Manis pentadactyla* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1144830](#prjna1144830) | 35 | Zhai et al. 2025, Science China Life Sciences |
| [PRJNA20331](#prjna20331) | 1 | Choo et al. 2016, Genome Research |
| [PRJNA298142](#prjna298142) | 1 | No source paper found |
| [PRJNA529512](#prjna529512) | 1 | Hu et al. 2020, National Science Review |
| [PRJNA529540](#prjna529540) | 21 | Hu et al. 2020, National Science Review |
| [PRJNA1114675](#prjna1114675) | 1 | Lan et al. 2025, GigaScience |

## PRJNA1144830

[PRJNA1144830](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1144830/) · Manis pentadactyla Raw sequence reads · 35 samples

**P2** · [Zhai TY, Wang JC, Zhan GQ, Hu JY, Yu L (2025) Population genomic landscapes and insights for conservation of the critically endangered island-endemic Chinese pangolin in Taiwan. Science China Life Sciences](https://doi.org/10.1007/s11427-024-2904-6)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement of Zhai et al. (read on the publisher preview page; article paywalled, P2): "The resequencing short-read Fastq files generated in this study have been deposited to the NCBI ... archive under project PRJNA1144830." [P2:Data and code availability]. The BioProject links the same DOI and describes resequencing "35 Chinese pangolins" [BP(PRJNA1144830)]. Sample match: the author supplement lists the 35 newly studied animals MPP01-MPP33, MP95 and MP96 with sampling area, coordinates and date [P3:Table S1], the same names as the BioSamples (e.g. [R(SAMN43044508):isolate="MPP01"], [R(SAMN43044542):isolate="MP96"]), and Table S2 clean data equal the run bases for 31 of 35 (MPP12 30.43 vs 31.43 Gb, MPP13 33.56 vs 31.56 Gb, MP95 32.28 vs 32.25 Gb, MP96 90.44 vs 89.86 Gb differ slightly) [P3:Table S2]. Access limit: the Methods (sampling, library preparation) were not obtained; sampling evidence is the data statement and the supplement.

</details>

<details>
<summary>Other candidates considered</summary>

Hu et al. 2020 (P1), Wang et al. 2022 (P6) and Lan et al. 2025 (P5) do not cover this project (earlier or different data).

</details>

## PRJNA20331

[PRJNA20331](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA20331/) · Chinese pangolin, sometimes referred to as the spiny anteater · 1 sample

**P4** · [Choo SW, Rayko M, Tan TK, Hari R, et al. (2016) Pangolin genomes and the evolution of mammalian scales and immunity. Genome Research 26(10):1312-1322](https://doi.org/10.1101/gr.203521.115)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Choo et al. Data access: "The Malayan pangolin and Chinese pangolin BioProjects are accessible at the NCBI BioProject ... under accession numbers PRJNA256023 and PRJNA20331, respectively ... The raw sequencing reads of Malayan pangolin and Chinese pangolin have been submitted to the NCBI Sequence Read Archive ... under accession numbers SRP078903 and SRX247981, respectively." [P4:Data access]. Supplement 1.1: "For Chinese pangolin, the DNA was derived from a single female animal (sample ID=MPE899) collected in the island of Taiwan" with libraries of "200-300 bp, 3 kb and 8 kb" [P4:Supplement 1.1]; the BioSample is that animal [R(SAMN01943338):isolate="MPE899"] [R(SAMN01943338):sex="female"]. The 22 sheet runs are the short-insert libraries 2859394745 (SRX247983) and 2859394450 (SRX247981) of the Washington University GSC submission [RUN(SAMN01943338):CenterName="WUGSC"] [D1:filereport_PRJNA20331]; Author contributions: "S.W.C., R.K.W., and P.M. led and designed library construction and NGS experiments" [P4:Author contributions], R.K. Wilson and P. Minx being at the McDonnell Genome Institute, Washington University [P4:Affiliations].

</details>

<details>
<summary>Other candidates considered</summary>

Hu et al. 2020 (P1) reuse it as MP07 ("collected from a ... Chinese pangolin individual (from Taiwan; NCBI, SRA, SRR770330-SRR770587) [16]"); Wang et al. 2022 (P6) "downloaded from NCBI"; Lan et al. 2025 (P5) and Zhai et al. 2025 (P2/P3, MPP34) reuse it; doi 10.3390/ani16071052 (Europe PMC hit, a 2026 reuse, not read in full).

</details>

## PRJNA298142

[PRJNA298142](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA298142/) · Pangoling genome sequencing · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

No paper found. The BioProject says only "Used for phylogenomic analyses in Laurasiatheria" [BP(PRJNA298142)] and its XML carries no publication or grant [D2:manPen_bioproject_PRJNA298142]; the record gives sample zh01 from the Kunming Institute of Zoology, collected 2005-05-03 by Wu Shifang [R(SAMN04155648):collected by="Wu Shifang"], submitted by Yunnan University [RUN(SAMN04155648):CenterName="YUNNAN UNIVERSITY"], released 2015-10-12. The project does not say the data are unpublished. The animal is genetically the same as MP11 of Hu et al. 2020 (pairs.tsv, DEC9), but that paper does not mention these runs.

</details>

<details>
<summary>Other candidates considered</summary>

Hu et al. 2020 (P1) does not cite PRJNA298142, SRR2591032 or zh01. Laurasiatheria phylogenomics hits checked: 10.1093/gbe/evx147 (Chen, Liang &amp; Zhang 2017), 10.1073/pnas.1616744114 (Liu et al. 2017), Doronina et al. 2015/2017, Tarver et al. 2016 - none from Yunnan University or naming these accessions. Text-checked with no mention of these accessions: 10.1073/pnas.2304096120, 10.1093/nsr/nwac174, 10.1093/molbev/msag099, 10.1038/s42003-022-03757-3, 10.1093/gigascience/giaf003.

</details>

## PRJNA529512

[PRJNA529512](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA529512/) · Manis javanica isolate:MJ74 Genome sequencing and assembly · 1 sample

**P1** · [Hu J-Y, Hao Z-Q, Frantz L, Wu S-F, et al. (2020) Genomic consequences of population decline in critically endangered pangolins and their demographic histories. National Science Review 7(4):798-814](https://doi.org/10.1093/nsr/nwaa031)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Hu et al.: "Two genome assemblies have been deposited in NCBI under projects PRJNA529512 and PRJNA529513." [P1:Methods, De novo genome sequencing and assembly]; the BioProject repeats the paper's working title [BP(PRJNA529512)]. The nine sheet runs are MJ74 libraries [RUN(SAMN11464812):LibraryName="MJ74_17k_4"] whose base counts equal Table S1 Malayan pangolin rows for 8 of 9 (500 bp-2 differs) [P1:Table S1], although they are registered to the MP20 BioSample [R(SAMN11464812):name="MP20"] (DEC2).

</details>

<details>
<summary>Other candidates considered</summary>

Lan et al. 2025 (P5), Wang et al. 2022 (P6) and Zhai et al. 2025 (P2) do not use these runs.

</details>

## PRJNA529540

[PRJNA529540](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA529540/) · Asian pangolin Genome sequencing · 21 samples

**P1** · [Hu J-Y, Hao Z-Q, Frantz L, Wu S-F, et al. (2020) Genomic consequences of population decline in critically endangered pangolins and their demographic histories. National Science Review 7(4):798-814](https://doi.org/10.1093/nsr/nwaa031)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Hu et al.: "Re-sequencing data are available at NCBI Read Archive under project PRJNA529540." [P1:Methods, Genome re-sequencing of Malayan and Chinese pangolin populations]; the BioProject links the same DOI [BP(PRJNA529540)]. Table S3 rows MP01-MP23 (without MP07 and MP20, which are reused or assembly data) carry the BioSample names (e.g. [R(SAMN11464718):name="MP01"]), and Table S3 clean data equal the run bases for 18 of 21; MP02, MP11 and MP17 differ by -0.1%, -3.8% and +5.4% with no other sheet run matching [P1:Table S3].

</details>

<details>
<summary>Other candidates considered</summary>

Wang et al. 2022 (P6): "sequencing data of 22 Chinese pangolin individuals (BioProject: PRJNA529540 and PRJNA20331 ...) were downloaded from NCBI" (reuse). Lan et al. 2025 (P5) and Zhai et al. 2025 (P2/P3) reuse it.

</details>

## PRJNA1114675

[PRJNA1114675](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1114675/) · Manis javanica and Manis pentadactyla Genome sequencing and assembly · 1 sample

**P5** · [Lan T, Tian Y, Shi M, Liu B, et al. (2025) Enhancing inbreeding estimation and global conservation insights through chromosome-level assemblies of the Chinese and Malayan pangolin. GigaScience 14:giaf003](https://doi.org/10.1093/gigascience/giaf003)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Lan et al. Data Availability: "Bioproject and biosample for the genomic data of this study were submitted to NCBI under accession number PRJNA1114675." [P5:Data Availability]. Methods: the genome-assembly animals "were wild individuals rescued by the Guangdong Wildlife Rescue Center", blood sampled, sequenced on "Illumina HiSeq X Ten ... for paired-end sequencing" [P5:Methods]. The sheet run [RUN(SAMN41491307):LibraryName="MP-LG_WGS"] has [RUN(SAMN41491307):bases="254052043800"], equal to Table 1 Chinese pangolin WGS 254.05 Gb [P5:Table 1]. The BioProject's own publication link (PMID 25746396, a 2015 mitogenome comparison) cannot describe these 2024 data [BP(PRJNA1114675)].

</details>

<details>
<summary>Other candidates considered</summary>

PMID 25746396 (Hassanin et al. 2015, mitochondrial genomes; linked by the BioProject, predates the data). Li B et al. 2026 Mol Biol Evol (PMC12888049), Shi M et al. 2026 Mol Ecol Resour (PMC12661482) and Li J et al. 2024 BMC Genomics 10.1186/s12864-024-11063-x: same institutions, no mention of these accessions.

</details>

## Other papers in the review

**P6** · [Wang Q, Lan T, Li H, Sahu SK, et al. (2022) Whole-genome resequencing of Chinese pangolins reveals a population structure and provides insights into their conservation. Communications Biology 5:821](https://doi.org/10.1038/s42003-022-03757-3)
