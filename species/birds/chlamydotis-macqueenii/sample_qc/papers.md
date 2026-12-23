# *Chlamydotis macqueenii* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1338100](#prjna1338100) | 30 | Hoareau et al. 2026, Scientific Reports |
| [PRJNA212891](#prjna212891) | 1 | Zhang et al. 2014, GigaScience |
| [PRJNA1140157](#prjna1140157) | 1 | Formenti et al. 2026 |
| [PRJNA1140158](#prjna1140158) | 1 | Formenti et al. 2026 |

## PRJNA1338100

[PRJNA1338100](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1338100/) · Chlamydotis macqueenii Genome sequencing · 30 samples

**P1** · [Hoareau TB, Collier KA, Miller MJ, Hingrat Y, Le Nuz E, Batbayar N, Hatzofe O, Mayrose A, Lesobre L (2026). Genome wide data recover hierarchical genetic structure and help define conservation units for the threatened Asian Houbara. Scientific Reports 16:3691](https://doi.org/10.1038/s41598-025-33691-3)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

The paper's data statement reads "The sequencing data are accessible in the National Center for Biotechnology Information (NCBI) Sequence Read Archive (SRA) under BioProject accession number PRJNA1338100 (sample accessions SRR35788338–SRR35788451)" [P1:Data availability]; all 30 sheet runs (SRR35788366-SRR35788425) lie in that range and the ENA report lists exactly 114 runs SRR35788338-SRR35788451 for the project [D3], matching the 114 resequenced birds of the paper [P1:Results]. The paper describes generating the data: "Our samples comprised 114 individuals collected from 10 different sites" and libraries "prepared as either BGISEQ or Illumina libraries" [P1:Methods]. Every sheet run's sample name equals a ring number in Table S1 [P1:Table S1], with identical coordinates, and the paper's per-bird depth is 1.09-1.12 times the pipeline mean depth for all 30 (papers_notes.md). The 30 sheet samples are the paper's Israel (5), Eastern Kazakhstan (11) and Mongolia (14) birds, the counts of Table 1 [P1:Table 1]. The project description, "Draft Asian Houbara genome used as a remapping reference in" the study [BP(PRJNA1338100)], names the same study. Discrepancies: the NCBI/SRA ID column of Table S1 gives PRJNA1346667, an unrelated saker falcon project [D5]; SRA records the 30 sheet runs as Illumina HiSeq 2500 [D3] while the methods name Illumina NovaSeq at OMRF or BGISEQ at BGI [P1:Methods]

</details>

<details>
<summary>Other candidates considered</summary>

Research Square preprint rs-5892351/v1 linked from the BioProject record [D2] is an earlier version of the same study; not read because the published article and supplement were available

</details>

## PRJNA212891

[PRJNA212891](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA212891/) · Chlamydotis macqueenii Genome sequencing and assembly · 1 sample

**P2** · [Zhang G, Li B, Li C, Gilbert MTP, Jarvis ED, Wang J, The Avian Genome Consortium (2014). Comparative genomic data of the Avian Phylogenomics Project. GigaScience 3:26](https://doi.org/10.1186/2047-217X-3-26)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

The data note states "The NCBI BioProject/SRA/Study IDs for are listed in Additional file 2" [P2:Availability of supporting data]; Additional file 2 lists Chlamydotis macqueenii with PRJNA212891, SRA098203 and SRP028950 [P2:Additional file 2], and the ENA report gives submission SRA098203 for both sheet runs [D3]. The note describes generating the low-coverage genomes: "For the low-coverage genomes, libraries of two insert sizes (500 bp and 800 bp) were constructed", sequenced on Illumina HiSeq 2000 at BGI [P2:Genome sequencing], and its table gives MacQueen's Bustard 27X with 500 and 800 bp inserts [P2:Table 1]; the two sheet runs are BGI HiSeq 2000 libraries with insert sizes 500 and 800 [RUN(SAMN02324157):InsertSize="500"] [RUN(SAMN02324157):InsertSize="800"]. The GigaDB dataset published with the note describes the bird [D1]. The BioProject links the companion analysis paper PMID 25504712 [BP(PRJNA212891)], which reports the same 48 genomes [P3]

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Zhang et al. 2014 Science) is the analysis paper linked by the BioProject; it reports these genomes but its accession table S2 was not read, so the data note (P2), whose own data statement names this BioProject, is used. P5 (Jarvis et al. 2014) analyses the same genomes for phylogeny; companion, not the data statement

</details>

## PRJNA1140157

[PRJNA1140157](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1140157/) · Chlamydotis macqueenii (MacQueen's bustard) genome, bChlMac2, sequence data · 1 sample

**P4** · [Formenti G, Absolon DE, Abueg LAL, Ackerman F, Al-Ajli FO, et al. (2026). The Vertebrate Genomes Project Phase I: A global reference genome resource. bioRxiv (preprint)](https://doi.org/10.64898/2026.06.24.732306)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4's data statement: "All the assemblies in the data sets presented here have been grouped under the VGP umbrella (NCBI BioProject PRJNA489243)" and "Additional sequencing and assembly-associated metadata, including publicly deposited sequence records and assembly accessions, are available through NCBI under the VGP umbrella BioProject PRJNA489243 and affiliated project records" [P4:Data availability]. The project chain is verified in the records: PRJNA1140157 is a member of PRJNA1067650, "Chlamydotis macqueenii (MacQueen's bustard) genome, bChlMac1", which is a member of PRJNA489243 [D2]. PRJNA1067650 says samples "were also obtained from the parents (mother bChlMac3 and father bChlMac2)" "to create trio-based high-quality assemblies", sequenced at the Vertebrate Genomes Lab [D2], and P4 lists bChlMac1 (GCA_036417535.1) as a "HiFi, Hifiasm trio" assembly [P4:Supplementary Table 1], the assembly type in which "parental short read data were used to completely phase child long reads" [P4:Results]. The single sheet run is the parent's Illumina library [RUN(SAMN39296384):LibraryName="bChlMac2_Illumina_1"] [D3]. P4 is a preprint; no other publication of this assembly was found

</details>

<details>
<summary>Other candidates considered</summary>

none

</details>

## PRJNA1140158

[PRJNA1140158](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1140158/) · Chlamydotis macqueenii (MacQueen's bustard) genome, bChlMac3, sequence data · 1 sample

**P4** · [Formenti G, Absolon DE, Abueg LAL, Ackerman F, Al-Ajli FO, et al. (2026). The Vertebrate Genomes Project Phase I: A global reference genome resource. bioRxiv (preprint)](https://doi.org/10.64898/2026.06.24.732306)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

As for PRJNA1140157: P4's data statement names the VGP umbrella PRJNA489243 and "affiliated project records" [P4:Data availability]; PRJNA1140158 is a member of PRJNA1067650 (bChlMac1 trio), itself a member of PRJNA489243 [D2]; PRJNA1067650 describes collecting the parents for the trio assembly [D2], and P4 lists bChlMac1 as a "HiFi, Hifiasm trio" assembly [P4:Supplementary Table 1]. The single sheet run is the parent's Illumina library [RUN(SAMN39296385):LibraryName="bChlMac3_Illumina_1"] [D3]

</details>

<details>
<summary>Other candidates considered</summary>

none

</details>

## Other papers in the review

**P3** · [Zhang G, Li C, Li Q, Li B, Larkin DM, Lee C, Storz JF, et al. (2014). Comparative genomics reveals insights into avian genome evolution and adaptation. Science 346(6215):1311-1320](https://doi.org/10.1126/science.1251385)

**P5** · [Jarvis ED, Mirarab S, Aberer AJ, Li B, Houde P, Li C, et al. (2014). Whole-genome analyses resolve early branches in the tree of life of modern birds. Science 346(6215):1320-1331](https://doi.org/10.1126/science.1253451)
