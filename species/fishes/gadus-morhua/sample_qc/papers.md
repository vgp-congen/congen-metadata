# *Gadus morhua* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB12803](#prjeb12803) | 104 | Kirubakaran et al. 2016, Molecular Ecology |
| [PRJEB29231](#prjeb29231) | 98 | Barth et al. 2019, Molecular Ecology |
| [PRJEB41431](#prjeb41431) | 37 | Pinsky et al. 2021, PNAS |
| [PRJEB43149](#prjeb43149) | 9 | Matschiner et al. 2022, Nature Ecology &amp; Evolution |
| [PRJEB83307](#prjeb83307) | 52 | Helmerson et al. 2025, Science Advances |
| [PRJNA663624](#prjna663624) | 154 | Árnason et al. 2023 |
| [PRJNA689357](#prjna689357) | 19 | Sodeland et al. 2022, PNAS |

## PRJEB12803

[PRJEB12803](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB12803/) · Two adjacent inversions maintain genomic differentiation between migratory and stationary ecotypes of Atlantic cod · 104 samples

**P2** · [Kirubakaran TG, Grove H, Kent MP, Sandve SR, Baranski M, Nome T, De Rosa MC, Righino B, Johansen T, Otterå H, Sonesson A, Lien S, Andersen Ø (2016) Two adjacent inversions maintain genomic differentiation between migratory and stationary ecotypes of Atlantic cod. Molecular Ecology 25:2130-2143](https://doi.org/10.1111/mec.13592)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links PMID 26923504 (P2) [D2] and carries P2's title; its description reads as P2's methods and describes generating these genomes: "104 cod from the National cod breeding program were selected for sequencing comprising 50 fish of NEAC origin, 11 fish of NCC origin and 43 fish offspring of NEAC x NCC crosses ... Genomic DNA from the 104 breeding program fish was prepared for sequencing using the Truseq Library prep kit ... Paired-end sequencing (2 x 100 nts) was carried out using an Illumina HiSeq 2000 instrument to generate approximately 10x coverage of the genome for each sample" [BP(PRJEB12803)]. The sheet holds exactly these 104 fish: 103 runs of the 2018 submission ERA1246614 plus Sample_1 (ERR1278028, ERA565480, public 2016-04-11, the year P2 appeared) [D1]; sheet runs are HiSeq 2000, &#126;2 x 100 bp [RUN(SAMEA104694524):Model="Illumina HiSeq 2000"]. P2 itself was not obtained (bot check), so its own data statement is unread. The same group's later paper P3 corroborates the data: "The 102 individual samples read data are available at ENA, with the study accession number PRJEB12803" [P3:Data Availability] and lists the 102 fish with sex in [P3:Supplementary File 8] (all sheet fish except Sample_500_CROSS and Sample_501_CROSS); P3 describes the same breeding-programme fish but its method details differ (HiSeq 2500; "parents in year classes 2005 or 2006"), consistent with reuse or a re-description of P2's data.

</details>

<details>
<summary>Other candidates considered</summary>

P3 (10.1038/s41598-018-36748-8): names PRJEB12803 for its 102 fish and describes library preparation, but the project and the 2016 run predate it and the project is linked to P2 with P2's title; treated as later use of P2's data (cited as corroboration). 10.3389/fbinf.2026.1842658 (ONYX, Frontiers in Bioinformatics 2026): incidental hit on one run accession; a methods paper reusing public data.

</details>

## PRJEB29231

[PRJEB29231](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB29231/) · Disentangling structural genomic and behavioral barriers in a sea of connectivity · 98 samples

**P4** · [Barth JMI, Villegas-Ríos D, Freitas C, Moland E, Star B, André C, Knutsen H, Bradbury I, Dierking J, Petereit C, Righton D, Metcalfe J, Jakobsen KS, Olsen EM, Jentoft S (2019) Disentangling structural genomic and behavioural barriers in a sea of connectivity. Molecular Ecology 28:1394-1411](https://doi.org/10.1111/mec.15010)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 data statement: "Whole sequencing read data have been deposited on the European Nucleotide Archive (ENA) under accession number PRJEB29231" [P4:Data accessibility]. P4 describes generating them: "A total of 204 individuals ... from seven sites were sampled ... DNA extraction, library preparation (Illumina Truseq DNA PCR‐free kit ...), and sequencing (Illumina HiSeq 2500, V4 chemistry, 2 × 125 bp paired‐end) was performed at the Norwegian Sequencing Centre" [P4:2.1 Sampling and bioinformatics]. All 98 sheet specimens (TVE 66, AVE 12, ORE 11, NOR 9) are rows of [P4:Table S2] (record name = P4 ID plus 0101, e.g. [R(SAMEA4984331):name="AVE14090020101"] = AVE1409002), sequenced on HiSeq 2500 with &#126;2 x 126 bp reads [RUN(SAMEA4984331):avgLength="252"] and released 2019-06-27 with P4 [D1].

</details>

<details>
<summary>Other candidates considered</summary>

P5 (10.1126/sciadv.adp3342) lists PRJEB29231 among its deposited projects but these runs were public in 2019 and P5 only reuses NOR 2002 fish as an outgroup; P8 (10.1038/s41559-022-01661-x) reuses two AVE1409 runs ("Published in Barth et al."); 10.1098/rsbl.2022.0021 (Martínez-García et al. 2022, Biology Letters): Europe PMC hit, uses the project as a modern reference panel (reuse; not read in full).

</details>

## PRJEB41431

[PRJEB41431](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB41431/) · Genomic stability through time despite decades of exploitation in cod on both sides of the Atlantic · 37 samples

**P6** · [Pinsky ML, Eikeset AM, Helmerson C, Bradbury IR, Bentzen P, Morris C, Gondek-Wyrozemska AT, Baalsrud HT, Brieuc MSO, Kjesbu OS, Godiksen JA, Barth JMI, Matschiner M, Stenseth NC, Jakobsen KS, Jentoft S, Star B (2021) Genomic stability through time despite decades of exploitation in cod on both sides of the Atlantic. PNAS 118:e2025453118](https://doi.org/10.1073/pnas.2025453118)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P6 data statement: "Raw sequencing reads for the historical and modern samples reported in this article are available at the European Nucleotide Archive (project no. PRJEB41431)" [P6:Data Availability]. P6 generated the modern data: "modern libraries were prepared at the Department of Biosciences, University of Oslo" (main text Methods) and "Modern libraries were created by using a TruSeq DNA PCR-Free Preparation Kit" [P6:SI Materials and Methods]. All 37 sheet specimens (LOF1403 x 20, TWI1307 x 17) are rows of [P6:Table S2] and their read counts match: e.g. LOF1403007 "55" M read pairs vs 13,854,419,964 bases / 252 = 55.0 M [RUN(SAMEA7587975):bases="13854419964"]; TWI1307001 "30" M vs 30.0 M [RUN(SAMEA7587993):bases="9052764382"] (all 37 compared in papers_notes.md).

</details>

<details>
<summary>Other candidates considered</summary>

P5 (10.1126/sciadv.adp3342) lists PRJEB41431 among its projects and reuses the LOF2014 March data ("sequenced according to the description stated in Pinsky et al."); P8 reuses LOF1103 runs of this project; 10.1098/rsbl.2022.0021: reuse as a reference panel (not read in full).

</details>

## PRJEB43149

[PRJEB43149](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB43149/) · Origin and fate of supergenes in Atlantic cod · 9 samples

**P8** · [Matschiner M, Barth JMI, Tørresen OK, Star B, Baalsrud HT, Brieuc MSO, Pampoulie C, Bradbury I, Jakobsen KS, Jentoft S (2022) Supergene origin and maintenance in Atlantic cod. Nature Ecology &amp; Evolution 6:469-481](https://doi.org/10.1038/s41559-022-01661-x)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P8 data statement: "read data for all Atlantic cod specimens listed in Supplementary Table 4 are deposited on ENA with project number PRJEB43149" [P8:Data availability]; P8 Methods: "Twenty-two migratory and stationary Atlantic cod individuals were sampled ... and were subjected to medium-coverage (8.1–17.0×) whole-genome Illumina sequencing". Eight sheet specimens are rows of [P8:Supplementary Table 4] with these ENA accessions (e.g. BAT1309Z03 ERR5321896, ICO0304Z23 ERR5321898); the ninth, LOF1103Z24 (ERR5330167), is P8's "Migratory Gadus morhua individual LOF1103Z24" listed with accession ERR5330167 as "This study" [P8:Supplementary Information, phylogenomic dataset table]. Note: LOF1103Z11 and LOF1103Z24 have the same read counts as P6's LOF1103011 and LOF1103024 (about 34 M pairs each) and P8 Supplementary Table 18 gives their earlier accessions in PRJEB41431, so these two runs re-deposit reads first sequenced for P6; the deposit in this project is P8's.

</details>

<details>
<summary>Other candidates considered</summary>

The bioRxiv preprint 10.1101/2021.02.28.433253 ("Origin and fate of supergenes in Atlantic cod") is an earlier version of P8, not read.

</details>

## PRJEB83307

[PRJEB83307](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB83307/) · A century of anthropogenic perturbations impact genomic signatures of the iconic migratory Atlantic cod (2) · 52 samples

**P5** · [Helmerson C, Durant JM, Hoff SNK, Brieuc MSO, Berg PR, Jorde PE, Maurstad MF, Bradbury I, Kjesbu OS, Godiksen JA, Stenseth NC, Star B, Jakobsen KS, Jentoft S (2025) A century of anthropogenic perturbations impact genomic signatures of the iconic migratory Atlantic cod. Science Advances 11:eadp3342](https://doi.org/10.1126/sciadv.adp3342)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P5 data statement: "All raw sequences from the historical dataset and the modern dataset are deposited in the European Nucleotide Archive (ENA) at EMBL-EBI, with project accession numbers: PRJEB29231, PRJEB41431, PRJEB80359, and PRJEB83307" [P5:Data and materials availability]; the project title is P5's title with "(2)" (sibling PRJEB80359 is "(1)") [BP(PRJEB83307)]. P5 describes the modern data: "the modern samples were extracted, prepped, and sequenced according to the description stated in Pinsky et al. ... yielding a mean sequencing coverage of 9.2×" [P5:Whole-genome sequencing and data processing]. All 52 sheet specimens (LOF1106 x 12, LOF1408 x 24, LOF1103016, GOM0907 x 15) are rows of P5's Supplementary data and coverage workbooks (record title, e.g. [R(SAMEA117628901):title="LOF1106Z01"], is the workbook ID) and the project was released 2025-02-09 [D1]. LOF1103016 has the same read count as P6's LOF1103016 (33 M pairs; [RUN(SAMEA117628926):bases="6725844722"]), so its reads were probably first sequenced for P6; the deposit here is P5's.

</details>

## PRJNA663624

[PRJNA663624](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA663624/) · Genomic coalescent-based evidence of sweepstakes reproduction in Atlantic cod · 154 samples

**P1** · [Árnason E, Koskela J, Halldórsdóttir K, Eldon B (2023) Sweepstakes reproductive success via pervasive and recurrent selective sweeps. eLife 12:e80781](https://doi.org/10.7554/eLife.80781)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data statement: "The bam files of the whole-genome sequencing of each individual aligned to the Gadmor3 reference genome ... are available from the NCBI SRA Sequence Read Archive under accession number BioProject ID: PRJNA663624" [P1:Data availability]. P1 describes generating them: South/south-east fish sequenced by Omega Bioservices "on a 4000/X Ten Illumina platform" and Þistilfjörður fish "on NovaSeq (Illumina) S4 lanes at the Broad Institute" [P1:Materials and methods, Molecular analysis]; the sheet runs split the same way by locality and instrument (75 [R(SAMN16170946):breed="south/south-east"] fish on HiSeq 4000; 79 Thistilfjordur fish on NovaSeq 6000) [D1]. P1 analyses 68 + 71 = 139 fish after a PCA/admixture screen; the project holds 169 BioSamples and the sheet 154, so 15 sheet fish are not in P1's analysed set (no per-fish table to identify them; see calls.md).

</details>

## PRJNA689357

[PRJNA689357](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA689357/) · WG North Sea Skagerrak Atlantic cod · 19 samples

**P7** · [Sodeland M, Jentoft S, Jorde PE, Mattingsdal M, Albretsen J, Kleiven AR, Synnes AEW, Espeland SH, Olsen EM, André C, Stenseth NC, Knutsen H (2022) Stabilizing selection on Atlantic cod supergenes through a millennium of extensive exploitation. PNAS 119:e2114904119](https://doi.org/10.1073/pnas.2114904119)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P7 data statement: "Sequencing data have been deposited in the Sequence Read Archive (SRA) database (https://www.ncbi.nlm.nih.gov/sra/?term=PRJNA689357)" [P7:Data Availability]; Methods: "A total of 41 Atlantic cod, 11 coastal cod from location LIL, 8 coastal cod from location RIS, and 22 offshore cod from location NS1 were chosen for resequencing ... Genomic DNA was prepared for sequencing using the Truseq Library prep kit (Illumina) at the Norwegian Sequencing Centre" [P7:Materials and Methods]. The sheet holds the 11 LIL and 8 RIS fish ([R(SAMN17207312):location="LIL"]); the 22 NS1 runs of the project are not on the sheet [D1]. P7 cites the project as "Institute of Marine Research, Whole-genome re-sequencing North Sea and Skagerrak offshore and inshore Atlantic cod. Sequence Read Archive" (ref. 79).

</details>

## Other papers in the review

**P3** · [Kirubakaran TG, Andersen Ø, De Rosa MC, Andersstuen T, Hallan K, Kent MP, Lien S (2019) Characterization of a male specific region containing a candidate sex determining gene in Atlantic cod. Scientific Reports 9:116](https://doi.org/10.1038/s41598-018-36748-8)
