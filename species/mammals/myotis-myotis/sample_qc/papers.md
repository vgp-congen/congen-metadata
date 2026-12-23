# *Myotis myotis* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1031993](#prjna1031993) | 2 | Foley et al. 2024, Cell Genomics |
| [PRJNA1051501](#prjna1051501) | 7 | Twort et al. 2024, BMC Genomics |
| [PRJNA399444](#prjna399444) | 1 | Zoonomia Consortium: Genereux et al. 2020, Nature |
| [PRJNA628559](#prjna628559) | 1 | Jebb et al. 2020, Nature |

## PRJNA1031993

[PRJNA1031993](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1031993/) · Karyotypic stasis and swarming influenced the evolution of viral tolerance in a species-rich bat radiation. · 2 samples

**P3** · [Foley NM, Harris AJ, Bredemeyer KR, Ruedi M, Puechmaille SJ, Teeling EC, Criscitiello MF, Murphy WJ (2024). Karyotypic stasis and swarming influenced the evolution of viral tolerance in a species-rich bat radiation. Cell Genomics 4(2): 100482](https://doi.org/10.1016/j.xgen.2023.100482)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject title is the P3 article title [BP(PRJNA1031993)] (description "Recombination aware phylogenomic analyses of Old World Myotis"). P3's data statement names a different project: "All short-read data generated as part of this study have been submitted to the NCBI Short Read Archive under the following BioProject PRJNA1035163" and its Key resources table lists "WGS data used to generate Myotis myotis recombination map &#124; This study &#124; PRJNA1035163" [P3:Data and code availability; Key resources table]. PRJNA1035163 has the same title but holds only two runs of other Myotis species [D1:filereport_PRJNA1035163.tsv], and neither project record names the other [D3], so the link to these runs is a sample match (calls.md, DEC11): P3 Methods select "two males MMY78 (LRB) and MMY243 (BEG) and one female (MMY4)" sampled in Brittany in 2013 [P3:STAR Methods, A recombination map for Myotis myotis]; the sheet runs are [RUN(SAMN37977959):LibraryName="MMY243_Myotis_myotis"] and [RUN(SAMN37977960):LibraryName="MMY4_Myotis_myotis"], experiments "sample MMY243 for recombination map" [D2:SRX22342027 TITLE] and "sample MMY4 for recombination map" [D2:SRX22342029 TITLE]; collection [R(SAMN37977959):collection_date="2013"] by [R(SAMN37977959):collected_by="Emma Teeling, Sebastien J. Puechmaille"] (P3 co-authors); HiSeq X Ten [RUN(SAMN37977959):Model="HiSeq X Ten"] and PCR libraries as in P3 ("NEBNext Ultra II ... &#126;20x ... 2 x 150-bp ... HISeq X"), submitted by [RUN(SAMN37977959):CenterName="TEXAS A&amp;M UNIVERSITY"] (P3 last author's institution); 39.4 Gb for MMY243 is about 19x of the 2.0 Gb assembly. The third bat, MMY78, is in this project with 0 bases in ENA [D1:filereport_PRJNA1031993.tsv]. Discrepancies: P3 gives MMY243 as male from Beganne and MMY4 as female, the BioSamples the reverse sexes and roosts (DEC6)

</details>

<details>
<summary>Other candidates considered</summary>

No other paper names these runs or samples in the searches made

</details>

## PRJNA1051501

[PRJNA1051501](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1051501/) · Myotis Phylogenomics · 7 samples

**P4** · [Twort VG, Laine VN, Field KA, Whiting-Fawcett F, Ito F, Reiman M, Bartonicka T, Fritze M, Ilyukha VA, Belkin VV, Khizhkin EA, Reeder DM, Fukui D, Jiang TL, Lilley TM (2024). Signals of positive selection in genomes of palearctic Myotis-bats coexisting with a fungal pathogen. BMC Genomics 25: 828](https://doi.org/10.1186/s12864-024-10722-3)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

All raw data generated in this study are accessible at NCBI under bioproject PRJNA1051501 [P4:Data availability]. [P4:Table S1] lists every sheet run by code with SRA accession: Myomyo_12 SRR27216493, Myomyo04 SRR27216489, Myomyo06 SRR27216488, Myomyo03 SRR27216487, Myomyo05 SRR27216502, Myomyo07 SRR27216501, Myomyo09 SRR27216500, all "Simon a Juda Mine, Moravia, Czech Republic", provided by Tomas Bartonicka, matching [RUN(SAMN38777296):LibraryName="Myomyo_12"] and [R(SAMN38777296):biomaterial_provider="Tomas Bartonicka"]; [P4:Table S6] raw read pairs equal the run spots for all seven (e.g. 400,181,367 for Myomyo04, [RUN(SAMN38777300):spots="400181367"]). Methods: NEBNext Ultra II FS libraries, NovaSeq 6000 2 x 150 bp [P4:Methods], as in [RUN(SAMN38777300):Model="Illumina NovaSeq 6000"]

</details>

## PRJNA399444

[PRJNA399444](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA399444/) · Myotis myotis isolate:US100 Genome sequencing and assembly · 1 sample

**P1** · [Zoonomia Consortium: Genereux DP, Serres A, Armstrong J, Johnson J, Marinescu VD, Murén E, Juan D, Bejerano G, Casewell NR, Chemnick LG, et al. (2020). A comparative genomics multitool for scientific discovery and conservation. Nature 587(7833): 240-245](https://doi.org/10.1038/s41586-020-2876-6)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

[P1:Supplementary Table 1] lists Myotis myotis with BioSample SAMN07678038, provider University College Dublin, Emma Teeling, and GenBank assembly GCA_004026985.1; the data statement says "Details of each Zoonomia genome assembly - including NCBI GenBank accession numbers - are provided in Supplementary Table 1" [P1:Data availability] but names no BioProject or run, so the run link is a sample match (calls.md, DEC11). P1 Methods: "a single lane of sequencing (2x 250-bp reads) on PCR-free libraries and assembling with DISCOVAR de novo"; the sheet run is [RUN(SAMN07678038):LibraryName="MyoMyo_U100"], "Illumina WGS sequencing of Myotis myotis US100 library for Discovar de novo assembly" [D2:SRX4562096 TITLE] with "2x250bp reads" [D2:SRX4562096 DESIGN_DESCRIPTION] on [RUN(SAMN07678038):Model="Illumina HiSeq 2500"], 93.7 Gb (about 47x of 1.96 Gb; P1 gives DISCOVAR coverage 47.8 for this assembly). Discrepancy: P1 gives Uppsala University as sequencing location, the run [RUN(SAMN07678038):CenterName="BROAD INSTITUTE"] as submitter

</details>

<details>
<summary>Other candidates considered</summary>

10.1016/j.xgen.2023.100482 (P3) reuses this run as "an additional M. myotis individual (NCBI: SRS3678524)" [P3:STAR Methods]: reuse

</details>

## PRJNA628559

[PRJNA628559](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA628559/) · Myotis myotis isolate:mMyoMyo1 Genome sequencing and assembly · 1 sample

**P2** · [Jebb D, Huang Z, Pippel M, Hughes GM, Lavrichenko K, Devanna P, Winkler S, Jermiin LS, Skirmuntt EC, Katzourakis A, Burkitt-Gray L, Ray DA, Sullivan KAM, Roscito JG, Kirilenko BM, Dávalos LM, Corthals AP, Power ML, Jones G, Ransome RD, Dechmann DKN, Locatelli AG, Puechmaille SJ, Fedrigo O, Jarvis ED, Hiller M, Vernes SC, Myers EW, Teeling EC (2020). Six reference-quality genomes reveal evolution of bat adaptations. Nature 583(7817): 578-584](https://doi.org/10.1038/s41586-020-2486-3)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links PMID 32699395, P2 [BP(PRJNA628559)]. P2 describes generating these data: "Hi-C confirmation capture of M. myotis, P. kuhlii, and R. ferrumequinum was outsourced to Phase Genomics" [P2:Supplementary Information 1.2.6]; [P2:Supplementary Table 28] "M. myotis 80 PE 376.4 30.1 15.0 Jun 2017" (million reads, Gbp) matches the sheet run's 188,189,585 read pairs and [RUN(SAMN14734277):bases="30110333600"], library [RUN(SAMN14734277):LibraryName="mMyoMyo1_HIC_Phase"]. The sample is P2's single M. myotis (MMY2607), female from Limerzel 2015 [P2:Supplementary Table 19], as in [R(SAMN14734277):geo loc name="France: Limerzel"]. P2's own data statement names umbrella BioProject PRJNA489245 for the assemblies [P2:Data availability]

</details>

<details>
<summary>Other candidates considered</summary>

10.3109/19401736.2015.1122775 (Jebb et al. 2017, mitogenome; also linked by the BioProject): GenBank KT901455 is a 2013 whole-blood sample, not these runs; 10.1016/j.xgen.2023.100482 (P3) reuses SRR11732436 ("Myotis myotis Hi-C data &#124; Jebb et al.")

</details>
