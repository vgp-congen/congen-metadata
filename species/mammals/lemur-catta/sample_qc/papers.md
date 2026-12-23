# *Lemur catta* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB32376](#prjeb32376) | 10 | Cagan et al. 2022, Nature |
| [PRJEB59576](#prjeb59576) | 1 | Kuderna et al. 2023, Science |
| [PRJNA1008634](#prjna1008634) | 1 | Palmada-Flores et al. 2022, GigaScience |

## PRJEB32376

[PRJEB32376](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB32376/) · Cross_species_somatic_mutation_rate_project___ring_tailed_lemur · 10 samples

**P1** · [Cagan A, Baez-Ortega A, Brzozowska N, et al. (2022) Somatic mutation rates scale with lifespan across mammals. Nature 604:517-524](https://doi.org/10.1038/s41586-022-04618-z)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P1's data statement names the European Genome-Phenome Archive ("DNA sequence data have been deposited in the European Genome-Phenome Archive (EGA; https://ega-archive.org) under overarching accession EGAD00001008032" [P1:Data availability]), not this ENA project, so the link rests on matches. (1) Project: the title "Cross_species_somatic_mutation_rate_project___ring_tailed_lemur" and description ("we plan to compare the somatic mutation rate in a range of species ... using whole-genome sequence data from monoclonal colonies ... and laser-capture microdissected individual colonic crypts") [BP(PRJEB32376)] are P1's study design ("we isolated 208 individual intestinal crypts from 56 individuals across 16 species ... ring-tailed lemur" [P1:main text]). (2) Sample IDs: eight of the ten sheet BioSample titles are P1 sample IDs verbatim: crypts RTLD0001b_lo0010 to RTLD0001b_lo0013 and RTLD0001d_lo0004, RTLD0001d_lo0006, and matched normals RTLD0001b_lo0016 and RTLD0001d_lo0011 [P1:Supplementary Table 2], e.g. [R(SAMEA5533120):title="RTLD0001b_lo0010"], [R(SAMEA5533126):title="RTLD0001b_lo0016"], [R(SAMEA5533110):title="RTLD0001d_lo0011"]. The other two, RTLD0001d_lo0001 [R(SAMEA5533100):title="RTLD0001d_lo0001"] and RTLD0001d_lo0003 [R(SAMEA5533102):title="RTLD0001d_lo0003"], are not in P1's tables; they share the RTLD0001d specimen prefix, the library plate DN531410W [RUN(SAMEA5533100):LibraryName="DN531410W:F5"] and this project, and P1 excluded 41 of 249 crypt samples by somatic-mutation filters [P1:Methods, Sample filtering], so they are taken as P1's unreported crypts (calls.md). (3) Submitter and platform: Wellcome Sanger Institute [RUN(SAMEA5533120):CenterName="WELLCOME SANGER INSTITUTE"], P1's CASM group; HiSeq X Ten paired reads [RUN(SAMEA5533120):Model="HiSeq X Ten"] vs "sequenced using Illumina XTEN and Novaseq 6000 machines to generate 150 base pair (bp) paired-end reads" [P1:Methods]. (4) Yield: each sample has five runs in ENA (111.0-156.8 Gb, about 43-61x of the 2.56 Gb LemCat_v1_BIUU assembly P1 used [P1:Supplementary Table 5]) [D1:filereport_PRJEB32376.tsv]; for the six crypts P1 lists, 112.7-125.9 Gb (44-49x) against reported median depths of 45-51 [P1:Supplementary Table 2]. The sheet uses three or four of each sample's five runs. (5) Timing: runs public 2020-05-19 to 2021-03-15 [RUN(SAMEA5533100):ReleaseDate], paper 2022.

</details>

<details>
<summary>Other candidates considered</summary>

none: no other paper found

</details>

## PRJEB59576

[PRJEB59576](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB59576/) · WGS data for primates sequenced in Kuderna et al., 2023 · 1 sample

**P2** · [Kuderna LFK, Gao H, Janiak MC, et al. (2023) A global catalog of whole-genome diversity from 233 primate species. Science 380:906-913](https://doi.org/10.1126/science.abn7829)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The project title names P2: "WGS data for primates sequenced in Kuderna et al., 2023", and its description says "This project contains the raw sequencing data presented in Kuderna et al.; Gao, Hamp, et al.; Sørensen, Harris, Zhang, Raveendran, et al.;" [BP(PRJEB59576)]. P2 describes generating such data: "We sequenced the genomes of 703 individuals from 211 primate species on the Illumina NovaSeq 6000 platform ... We sequenced paired-end reads of 151 base pairs (bp) to an average production target of at least 100 gigabases (Gb)" [P2:main text], and the libraries "were sequenced on NovaSeq6000 (Illumina) in paired-end mode with a read length of 2x151+17+8bp" [P4:Supplementary Materials, Library preparation]. The sheet run matches: NovaSeq 6000 [RUN(SAMEA112483149):Model="Illumina NovaSeq 6000"], 125.9 Gb [RUN(SAMEA112483149):bases="125924567634"], mean read pair length 302 [RUN(SAMEA112483149):avgLength="302"], submitted by P2's corresponding institute [RUN(SAMEA112483149):CenterName="IBE(CSIC-UNIVERSITAT POMPEU FABRA)"], sample first public 2023-06-01 [R(SAMEA112483149):ENA-FIRST-PUBLIC="2023-06-01T00:20:09Z"], the week P2 was published; P4 maps genus Lemur to the Lemur catta assembly GCA_020740605.1 [P4:Table S1]. Discrepancies: P2's own data statement names a different project ("All sequencing data have been deposited at the European Nucleotide Archive under the accession number PRJEB49549." [P2:Data and materials availability]); ENA records the run as SINGLE layout [RUN(SAMEA112483149):LibraryLayout="SINGLE"] with no library name or protocol [D1:run_ERR11476908.tsv], although P2 describes paired-end reads. The per-sample table that would list PD_0620 (P3, Data S1) was not obtained, so this sample's presence in P2 is not confirmed row by row.

</details>

<details>
<summary>Other candidates considered</summary>

10.1126/science.abn8197 (Gao, Hamp et al. 2023, Science; named in the project description; a companion analysis of the same primate catalogue rather than its generation; not read); Sørensen, Harris et al. 2023 (named in the project description; not read; P2 is the catalogue paper that describes generating the sequence data); full-text hits for PRJEB59576 that reuse it for other taxa: 10.1186/s13059-026-04197-6 (howler monkey genome), 10.1038/s41597-025-06124-z (great ape dataset), 10.1101/gr.280875.125 (great ape NUMTs), 10.1111/1755-0998.13979 (dried blood spot storage)

</details>

## PRJNA1008634

[PRJNA1008634](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008634/) · Lemur catta (Ring-tailed lemur) genome, mLemCat1, sequence data · 1 sample

**P5** · [Palmada-Flores M, Orkin JD, Haase B, et al. (2022) A high-quality, long-read genome assembly of the endangered ring-tailed lemur (Lemur catta). GigaScience 11:giac026](https://doi.org/10.1093/gigascience/giac026)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P5's data statement: "The raw sequencing data and assembly are available via NCBI BioProject: PRJNA562215." [P5:Data Availability]. The NCBI record of this project lists PRJNA562215 as its TopAdmin parent, and PRJNA562215 is titled "Lemur catta (Ring-tailed lemur) genome, mLemCat1" with the description "Sequencing was conducted with Pacific long reads, Bionano optical maps, and 10X Genomics libraries at the Rockefeller University Vertebrate Genomes Lab" [D2:bioproject_1008634.xml, bioproject_562215.xml]. P5 describes generating these runs: "Unfragmented uHMW DNA was used to generate a linked-reads library on the 10X Genomics Chromium ... This 10X library was sequenced on an Illumina Novaseq (Illumina NovaSeq 6000 Sequencing System ...) S4 150-bp PE lane" [P5:Library preparation and sequencing]; the two sheet runs are 10X libraries of mLemCat1 on NovaSeq 6000 [RUN(SAMN12621102):LibraryName="mLemCat1_10X_1"], [RUN(SAMN12621102):LibraryName="mLemCat1_10X_3"], [RUN(SAMN12621102):Model="Illumina NovaSeq 6000"]. The specimen matches: "A sample of spleen tissue was collected post-mortem from a male at the Copenhagen Zoo (Denmark) in 2015" [P5:Library preparation and sequencing] vs [R(SAMN12621102):tissue="spleen"], [R(SAMN12621102):sex="male"], [R(SAMN12621102):collection date="2015-12-16"], [R(SAMN12621102):isolate="mLemCat1"]. The runs were made public on 2023-08-24 [RUN(SAMN12621102):ReleaseDate], after P5 (2022); the release date alone does not date the sequencing.

</details>

<details>
<summary>Other candidates considered</summary>

Incidental Europe PMC hits for "mLemCat1" that use the assembly, not these reads: 10.1002/ece3.70734 (nanopore assembly of a lemur in Madagascar), 10.1093/molbev/msaf152 (immune loci), 10.1038/s41598-025-23648-x (TAS1R2), 10.1093/g3journal/jkae185 (aye-aye assembly), 10.3390/v16040493 (mouse PYHIN)

</details>

## Other papers in the review

**P4** · [Kuderna LFK, Gao H, Janiak MC, et al. (2023) A global catalog of whole-genome diversity from 233 primate species. bioRxiv preprint 2023.05.02.538995 v1, with Supplementary Materials](https://doi.org/10.1101/2023.05.02.538995)
