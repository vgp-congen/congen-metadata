# *Neofelis nebulosa* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA555324](#prjna555324) | 1 | Bursell et al. 2022 |
| [PRJNA611920](#prjna611920) | 1 | de Manuel et al. 2020, Proceedings of the National Academy of Sciences USA |
| [PRJNA914225](#prjna914225) | 21 | Yuan et al. 2023, Science Advances |
| [PRJNA1092733](#prjna1092733) | 3 | Armstrong et al. 2025, Genome Biology and Evolution |
| [PRJNA1031634 1](#prjna1031634-1) | 3 | Armstrong et al. 2025, Genome Biology and Evolution |
| [PRJNA1031634 2](#prjna1031634-2) | 2 | No source paper found |

## PRJNA555324

[PRJNA555324](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA555324/) · Neofelis nebulosa and Neofelis diardi Genome sequencing and assembly · 1 sample

**P2** · [Bursell MG, Dikow RB, Figueiró HV, Dudchenko O, Flanagan JP, Aiden EL, Goossens B, Nathan SK, Johnson WE, Koepfli KP, Frandsen PB (2022) Whole genome analysis of clouded leopard species reveals an ancient divergence and distinct demographic histories. iScience 25(12):105647](https://doi.org/10.1016/j.isci.2022.105647)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement [P2:Data and code availability]: "Genomic data have been deposited to Genbank and are publicly available as of the date of publication. Accession numbers are listed in the key resources table"; the key resources table lists "Neofelis nebulosa sequence reads This study GenBank: SRR13774416" (the sheet run) and SRR13774417, and the assembly under PRJNA555324 [P2:Key resources table]. [P2:Methods, Sample acquisition] describes blood from the captive-bred male "Sa Ming" (studbook 1434, NZP-CBI accession 114394); the BioSample isolate is SaMing-1434 [R(SAMN12307471):isolate="SaMing-1434"]. The sheet run is the 3-kb library [D4:SRX10160071 DESIGN_DESCRIPTION]; P2 made two 350-bp PCR-free libraries and one 3-kb mate-pair library per animal [P2:Methods, DNA extraction and whole-genome sequencing]. Discrepancies: ENA says library prep "was done by Macrogen" while P2 names Psomagen, and ENA lists HiSeq 2000 while P2 says HiSeq 2500 [RUN(SAMN12307471):Model="Illumina HiSeq 2000"]; neither affects the attribution.

</details>

<details>
<summary>Other candidates considered</summary>

P4 (and its journal version P3) analyse this animal's other run SRR13774417 as a trio offspring ("previously reported in Bursell et al. 2022") [P4:Methods]: reuse, not the source.

</details>

## PRJNA611920

[PRJNA611920](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA611920/) · The evolutionary history of extinct and living lions · 1 sample

**P5** · [de Manuel M, Barnett R, Sandoval-Velasco M, Yamaguchi N, Garrett Vieira F, Zepeda Mendoza ML, Liu S, Martin MD, Sinding MHS, Mak SST, Carøe C, Liu S, Guo C, Zheng J, Zazula G, Baryshnikov G, Eizirik E, Koepfli KP, Johnson WE, Antunes A, Sicheritz-Ponten T, Gopalakrishnan S, Larson G, Yang H, O'Brien SJ, Hansen AJ, Zhang G, Marques-Bonet T, Gilbert MTP (2020) The evolutionary history of extinct and living lions. Proceedings of the National Academy of Sciences USA 117(20):10927-10934](https://doi.org/10.1073/pnas.1919423117)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement [P5:Data Availability]: "The sequencing data for all resequenced specimens is available from the Sequence Read Archive (SRA) ... as BioProject PRJNA611920 ... The accession numbers for all of the data are listed in SI Appendix, Table S1". [P5:SI Appendix, Table S1] lists "Neofeils_nebulosa SAMN14352199 Present-day Clouded leopard This study, provided by Koepfli and Warren" (the sheet BioSample; isolate [R(SAMN14352199):isolate="CL1"]), used as the outgroup [P5:SI Appendix, section 10]. P5 did not sequence this animal itself: it "downloaded ... 1 genome of a clouded leopard" [P5:SI Appendix, section 3], provided by Koepfli and Warren (W. E. Johnson), who are authors of P2; genetically the genome is Sa Ming's (DEC13), and its HiSeq 2500 2x101-bp reads fit P2's sequencing of him. P5 is still the paper whose data statement covers this deposit and which lists it as "This study"; no paper reports this run otherwise. Discrepancy: P5 Table S1 gives this genome a depth of 25.5, but the single deposited run holds about 10 Gb [RUN(SAMN14352199):bases="10097811330"] and the pipeline depth is 3.97x [Q(SAMN14352199):mean_depth=3.97]; the deposit may be a subset of the data analysed. The submitting centre matches P5 [RUN(SAMN14352199):CenterName="UNIVERSITAT POMPEU FABRA"].

</details>

<details>
<summary>Other candidates considered</summary>

P2 sequenced the same animal (Sa Ming, DEC13) with the same platform and read length and is the probable origin of the reads, but it neither names PRJNA611920 nor this run, so it cannot be linked as the source of this deposit. 10.1038/s42003-025-07986-0 (Ngorongoro lions, 2025) cites PRJNA611920 for lion data only (title-level check; Europe PMC hit), not the clouded leopard run.

</details>

## PRJNA914225

[PRJNA914225](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA914225/) · Neofelis · 21 samples

**P1** · [Yuan J, Wang G, Zhao L, Kitchener AC, Sun T, Chen W, Huang C, Wang C, Xu X, Wang J, Lu H, Xu L, Jiangzuo Q, Murphy WJ, Wu D, Li G (2023) How genomic insights into the evolutionary history of clouded leopards inform their conservation. Science Advances 9(40):eadh9143](https://doi.org/10.1126/sciadv.adh9143)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement [P1:Data and materials availability]: "Raw FASTQ sequences have been deposited to NCBI Short Read Archive and genome assembly of clouded leopards under the BioProject accession number PRJNA914225". [P1:Table S1] lists the sheet BioSamples SAMN32324407-SAMN32324426 as N. nebulosa 1-20 with depth, insert size and sex; per-sample depth in P1 matches the pipeline closely (e.g. S1 32.7 vs [Q(SAMN32324407):mean_depth=31.99], S20 51.1 vs [Q(SAMN32324426):mean_depth=51.89]; see papers_notes.md). The 21st sheet sample SAMN32324429 is the Hi-C library of animal S20 [R(SAMN32324429):description="S20_HIC"] [RUN(SAMN32324429):LibraryName="NNE20_HIC"]; P1 generated "120 gigabytes of Hi-C reads" for its assembly [P1:Results and Discussion, Genomic data].

</details>

<details>
<summary>Other candidates considered</summary>

P4 maps its trio to P1's assembly SNNU_Nneo_1 but uses none of these reads: not a source.

</details>

## PRJNA1092733

[PRJNA1092733](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1092733/) · Mutation rate of the Pantherinae · 3 samples

**P3** · [Armstrong EE, Carey SB, Harkess A, Zenato Lazzari G, Solari KA, Maldonado JE, Fleischer RC, Aziz N, Walsh P, Koepfli KP, Eizirik E, Petrov DA, Campana MG (2025) Parameterizing Pantherinae: de novo mutation rate estimates from Panthera and Neofelis pedigrees. Genome Biology and Evolution 17(4):evaf060](https://doi.org/10.1093/gbe/evaf060)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

The published article P3 was not obtained in full; its bioRxiv version P4 by the same authors is the version read (SPEC 8.1). Data statement [P4:Data availability]: "Newly generated sequence reads are available under BioProject PRJNA1092733". [P4:Methods, Mainland clouded leopards]: blood from "Hannibal" SB1278 (sire), "Jao Chu" SB1276 (dam) and "Ta Moon" SB1433 (male offspring), TruSeq DNA PCR-free libraries sequenced 2x150 on a NovaSeq 6000 at Psomagen; [P4:Table S2] gives their NZP IDs 114296, 114297 and 114393, equal to the BioSample isolates [R(SAMN40727539):isolate="NZP/114296"] [R(SAMN40727540):isolate="NZP/114297"] [R(SAMN40727541):isolate="NZP/114393"]. The BioProject record cites the preprint [D6]. P4 is the same study as P3 (same title, authors and data statement; P3 front matter in archive/papers/10.1093_gbe.evaf060).

</details>

<details>
<summary>Other candidates considered</summary>

none: no other paper names PRJNA1092733 or these runs.

</details>

## PRJNA1031634 1

[PRJNA1031634](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1031634/) · Neofelis nebulosa Raw sequence reads · 3 samples · part of the project, assigned by sample

**P3** · [Armstrong EE, Carey SB, Harkess A, Zenato Lazzari G, Solari KA, Maldonado JE, Fleischer RC, Aziz N, Walsh P, Koepfli KP, Eizirik E, Petrov DA, Campana MG (2025) Parameterizing Pantherinae: de novo mutation rate estimates from Panthera and Neofelis pedigrees. Genome Biology and Evolution 17(4):evaf060](https://doi.org/10.1093/gbe/evaf060)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

These three runs carry the same reads as P3's PRJNA1092733 runs: identical spot and base counts, platform and read length (SB1276 [RUN(SAMN38116528):spots="208240937"] = Jao Chu [RUN(SAMN40727540):spots="208240937"]; SB1278 [RUN(SAMN38116529):spots="231787160"] = Hannibal [RUN(SAMN40727539):spots="231787160"]; SB1434 [RUN(SAMN46900642):spots="169801800"] = Ta Moon [RUN(SAMN40727541):spots="169801800"]), identical pipeline QC and kinship (filtered KING 0.5000 with zero discordance for each pair; pairs.tsv). The BioSample IDs name the same animals: studbook SB1278 and SB1276 [P4:Methods] and NZP IDs NN114296, NN114297 and NN114393 [R(SAMN38116529):isolate="NN114296"] [R(SAMN38116528):isolate="NN114297"] [R(SAMN46900642):isolate="NN114393"] [P4:Table S2]. The BioProject says these data were analysed in a 2023 course using "whole genome sequencing data from a subset of clouded leopards from the clouded leopard conservation breeding colony" [BP(PRJNA1031634)]. P3/P4 describe generating the sequencing (Psomagen, NovaSeq 6000) [P4:Methods, Mainland clouded leopards], so P3 is the source of these reads; the course re-deposited them. See calls.md, "Source of the PRJNA1031634 runs".

</details>

<details>
<summary>Other candidates considered</summary>

No course report or paper found; Europe PMC "Bioinformatics for Conservation Genomics" (4 hits) concerns other species.

</details>

## PRJNA1031634 2

[PRJNA1031634](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1031634/) · Neofelis nebulosa Raw sequence reads · 2 samples · part of the project, assigned by sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

No paper reports generating these two runs (SB1887 and SB1181). The BioProject states only that the data were analysed in the course "Bioinformatics for Conservation Genomics" at the Smithsonian-Mason School of Conservation, March 2023 [BP(PRJNA1031634)], and does not say the data are unpublished, so the status is none found. The runs match the other three course runs in platform and read length [RUN(SAMN38116526):Model="Illumina NovaSeq 6000"] [RUN(SAMN38116531):Model="Illumina NovaSeq 6000"] and probably come from the same Smithsonian sequencing batch, but P3/P4 analyse only the trio [P4:Table S2], so nothing links these two runs to a paper. SAMN38116531 is genetically the mNeoNeb1 reference animal (see samples.tsv), but the VGP assembly used long reads and Hi-C [D5], not these short reads.

</details>

<details>
<summary>Other candidates considered</summary>

P3/P4: analyse only Hannibal, Jao Chu, Ta Moon and Sa Ming, not SB1887 or SB1181. P2: Sa Ming only.

</details>

## Other papers in the review

**P4** · [Armstrong EE et al. (2024) Parameterizing Pantherinae: de novo mutation rate estimates from Panthera and Neofelis pedigrees. bioRxiv preprint 2024.04.06.587788 (v1), author version of P3](https://doi.org/10.1101/2024.04.06.587788)
