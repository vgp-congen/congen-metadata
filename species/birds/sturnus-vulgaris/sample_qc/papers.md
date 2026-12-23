# *Sturnus vulgaris* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA293892](#prjna293892) | 1 | Stuart et al. 2022, Molecular Ecology Resources |
| [PRJNA214891](#prjna214891) | 21 | No source paper found |
| [PRJNA706841](#prjna706841) | 1 | Stuart et al. 2022, Molecular Ecology Resources |
| [PRJNA935977](#prjna935977) | 25 | Stuart et al. 2023, Molecular Biology and Evolution |
| [PRJNA938765](#prjna938765) | 24 | Hofmeister et al. 2025, Molecular Ecology |
| [PRJNA1165315](#prjna1165315) | 6 | Thompson et al. 2025, Molecular Ecology e17579 |

## PRJNA293892

[PRJNA293892](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA293892/) · Sturnus vulgaris Genome sequencing and assembly · 1 sample

**P4** · [Stuart KC, Edwards RJ, Cheng Y, Warren WC, Burt DW, Sherwin WB, Hofmeister NR, Werner SJ, Ball GF, Bateson M, Brandley MC, Buchanan KL, Cassey P, Clayton DF, De Meyer T, Meddle SL, Rollins LA (2022) Transcript- and annotation-guided genome assembly of the European starling. Molecular Ecology Resources 22(8): 3141-3160](https://doi.org/10.1111/1755-0998.13679)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 describes the sequencing of the earlier North American assembly (vNA) in its Appendix S4: "The S. vulgaris DNA for shotgun sequencing was derived from an adult male (Sturnus vulgaris; bird ID 715) collected from North America. Total sequence genome input coverage on the Illumina HiSeq instrument was approx. 74x (39x fragments, and 35x 3kb)" [P4:Appendix S4], and its data statement gives that assembly as "S. vulgaris vNA at GCF_001447265.1" [P4:Data availability]. GCF_001447265.1/GCA_001447265.1 (Sturnus_vulgaris-1.0) belongs to this BioProject and was built from SAMN04029017 [D5]. Matches: bird ID 715 = [R(SAMN04029017):isolate="715"], adult male [R(SAMN04029017):sex="male"]; HiSeq 2000 runs [RUN(SAMN04029017):Model="Illumina HiSeq 2000"]; two insert-size groups of libraries, consistent with fragment plus long-insert libraries; WUGSC submitter [RUN(SAMN04029017):CenterName="WUGSC"] and the WashU author Warren WC on P4. Discrepancies: the sheet runs hold 111.8 Gb (about 106x of a 1.05 Gb genome) against the paper's 74x, and the long-insert runs record about 800 bp, not 3 kb. P4 appeared in 2022, seven years after the 2015 release, but no earlier paper describing these reads was found. Link by sample match (calls.md, Source papers)

</details>

<details>
<summary>Other candidates considered</summary>

No earlier publication: the BioProject lists none [D4]. Bodt et al. 2020 [P7] cites and the Hofmeister preprint [P3] maps reads to GCF_001447265.1 but do not generate these data (reuse of the assembly)

</details>

## PRJNA214891

[PRJNA214891](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA214891/) · Sturnus vulgaris Random survey · 21 samples

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

No paper read reports generating these 21 MiSeq runs. The BioProject lists no publication [D4] and its description is only "Common starling" [BP(PRJNA214891)]. Submitter Deakin University [RUN(SAMN04197005):CenterName="DEAKIN UNIVERSITY"]; runs released 2016 [RUN(SAMN04197005):ReleaseDate="2016-10-21 00:00:00"]; birds from Western Australian range-edge localities with death dates 2003-2006, e.g. [R(SAMN04197005):geo loc name="Australia: Munglinup"]. Unverified candidate: Rollins et al. 2016 [P6], a Deakin-led study of mitochondrial variants and mtDNA copy number in the expanding Western Australian invasion; its abstract fits low-coverage shotgun data, but the paper was not obtained, so its methods, sample list and data statement could not be checked. One matching theme is not enough for a sample match.

</details>

<details>
<summary>Other candidates considered</summary>

P1 (10.1093/molbev/msad046): same research group and Munglinup site, but its WGS data are PRJNA935977 and PRJNA938765, not these runs. Bodt et al. 2020 [P7]: read; mitochondrial GenBank sequences only, no Illumina, MiSeq or BioProject accession in its text. Rollins et al. 2011 (10.1111/j.1365-294x.2011.05101.x, mitochondrial DNA and invasion history): search hit only, published before this BioProject was registered.

</details>

## PRJNA706841

[PRJNA706841](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA706841/) · Sturnus vulgaris isolate:sv1000_unsw Genome sequencing and assembly · 1 sample

**P4** · [Stuart KC, Edwards RJ, Cheng Y, Warren WC, Burt DW, Sherwin WB, Hofmeister NR, Werner SJ, Ball GF, Bateson M, Brandley MC, Buchanan KL, Cassey P, Clayton DF, De Meyer T, Meddle SL, Rollins LA (2022) Transcript- and annotation-guided genome assembly of the European starling. Molecular Ecology Resources 22(8): 3141-3160](https://doi.org/10.1111/1755-0998.13679)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

"The data have been deposited with links to BioProject accession no. PRJNA706841 in the NCBI BioProject database" [P4:Data availability]. The sheet run is the 10x linked-read library of the assembly bird: "A 10x GEM library was barcoded using the Chromium Genome Reagent Kits (v2 Chemistry). The library was run on a single lane of a S4 flowcell and sequenced using the Illumina Hiseq X Ten sequencing platform (150 bp paired end reads)" [P4:Appendix S2], matching [RUN(SAMN18145494):Model="HiSeq X Ten"] and [RUN(SAMN18145494):LibraryName="SI-GA-E4"]. The BioProject also links P4 [BP(PRJNA706841)]

</details>

<details>
<summary>Other candidates considered</summary>

Stuart et al. 2022 Frontiers in Genetics "Genetics and plasticity are responsible for ecogeographical patterns in a recent invasion" (PMID 35360868) is also linked by the BioProject; not read, cited there as a user of the genome, not as the source of these reads

</details>

## PRJNA935977

[PRJNA935977](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA935977/) · Contrasting patterns of single nucleotide polymorphisms and structural variations across multiple invasions · 25 samples

**P1** · [Stuart KC, Edwards RJ, Sherwin WB, Rollins LA (2023) Contrasting patterns of single nucleotide polymorphisms and structural variation across multiple invasions. Molecular Biology and Evolution 40(3): msad046](https://doi.org/10.1093/molbev/msad046)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

"Whole genome resequencing read data for individuals au09-au33 are available under the SRA accession PRJNA935977" [P1:Data Availability]. The 25 sheet samples are au09-au33 by name, e.g. [R(SAMN33331017):name="au09_mun"], and P1 Appendix 1 describes their collection and TruSeq PCR-free sequencing [P1:Appendix 1]; P1 Table S1 depths match the pipeline depths sample by sample (papers_notes.md).

</details>

<details>
<summary>Other candidates considered</summary>

Hofmeister et al. [P2] is also listed by this BioProject [BP(PRJNA935977)], but P1's data statement attributes only au01-08, us and uk (PRJNA938765) to that study; P2 was not obtained, so whether it later reused au09-au33 was not checked

</details>

## PRJNA938765

[PRJNA938765](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA938765/) · Concurrent starling invasions suggest selection on shared genomic regions even after genetic bottlenecks · 24 samples

**P2** · [Hofmeister NR, Stuart KC, Warren WC, Werner SJ, Bateson M, Ball GF, Buchanan KL, Burt DW, Cardilini APA, Cassey P, De Meyer T, George J, Meddle SL, Rowland HM, Sherman CDH, Sherwin WB, Vanden Berghe W, Rollins LA, Clayton DF (2025) Concurrent invasions of European starlings in Australia and North America reveal population-specific differentiation in shared genomic regions. Molecular Ecology 34(14): e17195 (published online 2023)](https://doi.org/10.1111/mec.17195)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links P2 [BP(PRJNA938765)] and P1 confirms the attribution: "Whole genome resequencing read data for individuals au01-08, us01-us08, and uk01-08 are available via the published Hofmesiter et al. (2021) manuscript through the SRA accession PRJNA938765" [P1:Data Availability]; "Individuals au01-au08, us 01-us08, and uk01-uk08 were included as part of an earlier study (Hofmeister et al. 2021)" [P1:Appendix 1]. P2 itself was not obtained; its author preprint P3 (same title stem and authors) describes generating these data: "We sequenced whole genomes of eight native-range individuals from Northumberland, UK and eight from each of the two invasions (NA: all 8 from New York City, USA; AU: 2 each from four locations in New South Wales, Australia" [P3:Results]; "Libraries for each individual starling were constructed using a TruSeq DNA PCR-free High Throughput Library Prep Kit" [P3:Methods]. The 24 sheet samples are au01-au08, us01-us08 and uk01-uk08 by name, e.g. [R(SAMN33443914):name="us01_nyc"]. Unchecked: the published version's data statement and Table S1; the preprint's "four locations in New South Wales" conflicts with P1 Table S1 and the records for au05-au08 (South Australia, Victoria)

</details>

<details>
<summary>Other candidates considered</summary>

P1 (10.1093/molbev/msad046) reuses these 24 birds ("included as part of an earlier study") and generated only au09-au33

</details>

## PRJNA1165315

[PRJNA1165315](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1165315/) · Population genetics and invasion history of the European Starling across Aotearoa, New Zealand: whole genome resequencing of New Zealand starlings · 6 samples

**P5** · [Thompson B, Atsawawaranunt K, Nehmens MC, Pearman WS, Perkins EO, Pipek P, Rollins LA, Tan HZ, Whibley A, Santure AW, Stuart KC (2025) Population genetics and invasion history of the European starling across Aotearoa New Zealand. Molecular Ecology e17579](https://doi.org/10.1111/mec.17579)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject carries the title of P5 and links it [BP(PRJNA1165315)], and states "The samples uploaded in this project is the whole genome resequencing data that was generated for some New Zealand caught individuals". P5 was not obtained (Wiley 403, no preprint). The authors' code deposit for P5 [D6] shows the study used these birds: "pick 3 x UK samples, 3 from NZ (S_BAD samples -- mix male and female)" and lists "S_BAD_001M", "S_BAD_007F", "S_BAD_008F" for PSMC [D6:09_PSMC_code.ipynb], matching [RUN(SAMN43910173):LibraryName="S_BAD_001M_DKDL220008004-1A_HHKVWCCX2_L1"]. Unchecked: the paper's own methods and data statement

</details>

<details>
<summary>Other candidates considered</summary>

The companion DArT-seq BioProject PRJNA1164936 of the same study holds reduced-representation data, none on the sheet

</details>

## Other papers in the review

**P3** · [Hofmeister NR, Stuart KC, Warren WC, Werner SJ, Bateson M, Ball GF, Buchanan KL, Burt DW, Cardilini APA, Cassey P, De Meyer T, George J, Meddle SL, Rowland HM, Sherman CDH, Sherwin WB, Vanden Berghe W, Rollins LA, Clayton DF (2021) Concurrent invasions by European starlings (Sturnus vulgaris) suggest selection on shared genomic regions even after genetic bottlenecks. bioRxiv preprint 2021.05.19.442026 (author version of P2)](https://doi.org/10.1101/2021.05.19.442026)

**P6** · [Rollins LA, Woolnough AP, Fanson BG, Cummins ML, Crowley TM, Wilton AN, Sinclair R, Butler A, Sherwin WB (2016) Selection on mitochondrial variants occurs between and within individuals in an expanding invasion. Molecular Biology and Evolution 33(4): 995-1007](https://doi.org/10.1093/molbev/msv343)

**P7** · [Bodt LH, Rollins LA, Zichello JM (2020) Contrasting mitochondrial diversity of European starlings (Sturnus vulgaris) across three invasive continental distributions. Ecology and Evolution 10(18): 10186-10195](https://doi.org/10.1002/ece3.6679)
