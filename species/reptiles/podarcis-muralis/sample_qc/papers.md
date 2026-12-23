# *Podarcis muralis* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1008404](#prjna1008404) | 147 | Feiner et al. 2024, Science Advances |
| [PRJEB63068](#prjeb63068) | 114 | Unpublished (stated by the BioProject) |
| [PRJNA1284928](#prjna1284928) | 28 | Bode et al. 2026, Molecular Ecology |
| [PRJNA715201 1](#prjna715201-1) | 4 | Yang et al. 2021, Nature Communications |
| [PRJNA715201 2](#prjna715201-2) | 16 | Yang et al. 2022, Molecular Biology and Evolution |
| [PRJNA515813](#prjna515813) | 1 | Andrade et al. 2019, PNAS |
| [PRJNA662234](#prjna662234) | 1 | Feiner et al. 2024, Science Advances |
| [PRJNA1268171](#prjna1268171) | 1 | Xie et al. 2026, Current Biology |

## PRJNA1008404

[PRJNA1008404](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008404/) · WGS of Podarcis muralis from Italy · 147 samples

**P1** · [Feiner N, Yang W, Bunikis I, While GM, Uller T (2024) Adaptive introgression reveals the genetic basis of a sexually selected syndrome in wall lizards. Science Advances 10(14):eadk9315](https://doi.org/10.1126/sciadv.adk9315)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "WGS data are available under BioProject PRJNA1008404." [P1:Data and materials availability]. Methods: "WGS was performed for 149 male individuals with insert size of 300 to 500 base pairs (bp) on the Illumina HiSeq X platform by NOVOGENE Ltd. (Hong Kong)" and "60 were of pure nigriventris or ancestral phenotypes ... while 89 were selected from populations in the three geographic areas with intermediate phenotypes" [P1:Methods, Genotyping/WGS]; Table S2 lists "WGS 149 individuals, HiSeq X, PRJNA1008404" [P1:Table S2]. The authors' code archive lists the 149 WGS IDs with their population codes [D1:WGS_149ind_assignment.csv]; 146 sheet labels match it exactly (e.g. [R(SAMN37118777):name="LE61"]) and [R(SAMN37118875):name="FG27_WGS"] is its FG27; the other two listed IDs (PP01, LC18) are in the ENA project report but not on the sample sheet [D2]. Every sheet run is HiSeq X Ten from Lund (e.g. [RUN(SAMN37118777):Model="HiSeq X Ten"], [RUN(SAMN37118777):CenterName="LUND UNIVERSITY"]; Uller group, last author of P1), all records male as in P1 (e.g. [R(SAMN37118777):sex="male"]), and the project description matches: "identifying the genomic basis of the nigriventris phenotype" [BP(PRJNA1008404)]. Four sheet samples (AS18, NL24, LE42, PE54) carry the same run data as PRJNA715201 records (identical library names and yields; see PRJNA715201 rows and calls.md).

</details>

<details>
<summary>Other candidates considered</summary>

Uller et al. 2026 Science (10.1126/science.adx3708): a later paper by the same group on the same syndrome; full text and data statement not obtained (paywall, bot check); at most a reuse of these data, abstract only read. Yang et al. 2022 (P3) reports WGS of LE42 and PE54 under PRJNA715201, not this project.

</details>

## PRJEB63068

[PRJEB63068](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB63068/) · Popgen_study · 114 samples

**Unpublished (stated by the BioProject)**

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject says the data are unpublished: "This data is part of a pre-publication release. For information on the proper use of pre-publication data shared by the Wellcome Trust Sanger Institute ... please contact Joana Meier" [BP(PRJEB63068)]. The project is a Sanger Tree of Life (Meier group) umbrella for several species: the ENA report lists 899 runs, of which 116 are P. muralis and the rest butterflies and spiders [D2]. All 114 sheet runs are NovaSeq 6000 from the Sanger Institute (e.g. [RUN(SAMEA113594682):Model="Illumina NovaSeq 6000"], [RUN(SAMEA113594682):CenterName="WELLCOME SANGER INSTITUTE"]), released July 2024 ([RUN(SAMEA113594682):ReleaseDate="2024-07-23 16:56:00"]). No paper describing the P. muralis runs was found.

</details>

<details>
<summary>Other candidates considered</summary>

Two papers cite PRJEB63068, both for butterfly data in the same umbrella project: 10.1371/journal.pbio.3003742 (2026, Lepidoptera mimicry coloration) and 10.1073/pnas.2410939122 (2025, Neotropical butterfly radiations); neither mentions Podarcis. Author-search hits for Meier J and Podarcis were Wellcome Open Research genome notes of other Podarcis species.

</details>

## PRJNA1284928

[PRJNA1284928](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1284928/) · Invasive common wall lizard (Podarcis muralis) sequences · 28 samples

**P4** · [Bode ER, Mason AJ, Bolton PE, Petren K, Gangloff EJ, Gibbs HL (2026) Surviving the squeeze: genomic analysis of a successful invasion by European common wall lizards (Podarcis muralis) in North America (Ohio, USA). Molecular Ecology 35(5):e70288](https://doi.org/10.1111/mec.70288)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "Raw sequence data used in this study are available in NCBI's Short Read Archive BioProject Accession No PRJNA1284928." [P4:Data Availability Statement]. Methods: "individual libraries were prepared using Illumina TruSeq Whole Genome library preparation kits and libraries were sequenced (PE 2 × 150) on an Illumina NovaSeq 6000 sequencer" and "A total of 35 samples were sequenced" [P4:Methods]. Table S1 lists every sheet BioSample with its SampleID, year and population (e.g. "SAMN49742202 Pm6047 ... 2007 Torrence Court: Cincinnati: Ohio: USA Cincinnati 2007") [P4:Table S1], matching [R(SAMN49742202):sample name="Pm6047"] and [RUN(SAMN49742202):Model="Illumina NovaSeq 6000"], submitted by [RUN(SAMN49742202):CenterName="THE OHIO STATE UNIVERSITY"]. Labels differ slightly for two Columbus animals (Table S1 "Pm204", "Pm211"; records [R(SAMN49742223):sample name="Pm204_Apr1"], [R(SAMN49742225):sample name="Pm0211"]) but the BioSample accessions agree. The project abstract matches P4 ("whole genome sequences of 35 individuals from the native and introduced locations across multiple time points") [BP(PRJNA1284928)].

</details>

## PRJNA715201 1

[PRJNA715201](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA715201/) · Wall lizards (genus Podarcis) Genome Sequencing · 4 samples · part of the project, assigned by sample

**P2** · [Yang W, Feiner N, Pinho C, While GM, Kaliontzopoulou A, Harris DJ, Salvi D, Uller T (2021) Extensive introgression and mosaic genomes of Mediterranean endemic lizards. Nature Communications 12:2762](https://doi.org/10.1038/s41467-021-22949-9)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "All sequence data generated in this study have been deposited in NCBI Sequence Reads Archive (SRA) with accession number PRJNA715201." [P2:Data availability]. The four samples are in the paper's sample list: "DB13473 Podarcis muralis 40.37 -0.67 Iberian lineage (SP)", "M151 Podarcis muralis 39.18 21.73 Balkan lineage (GC)", "AS18 Podarcis muralis 42.41 13.51 Italian lineage (IT)", "NL24 Podarcis muralis 44.21 8.41 Southern Alps lineage (SA)" [P2:Supplementary Table 1], matching [RUN(SAMN18354891):LibraryName="WLGS34 M151"], [RUN(SAMN18354892):LibraryName="WLGS34 AS18"], [RUN(SAMN18354893):LibraryName="WLGS34 DB13473"], [RUN(SAMN18354894):LibraryName="WLGS34 NL24"]. Runs HiSeq X Ten from Lund ([RUN(SAMN18354891):Model="HiSeq X Ten"], [RUN(SAMN18354891):CenterName="LUND UNIVERSITY"]), released 2021 ([RUN(SAMN18354891):ReleaseDate="2021-03-19 11:12:06"]); study size matches "A total of 36 samples from 26 species" [BP(PRJNA715201)].

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Yang et al. 2022) also names PRJNA715201 but its runs are the separate 2023 submissions on the next row.

</details>

## PRJNA715201 2

[PRJNA715201](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA715201/) · Wall lizards (genus Podarcis) Genome Sequencing · 16 samples · part of the project, assigned by sample

**P3** · [Yang W, Feiner N, Salvi D, Laakkonen H, Jablonski D, Pinho C, Carretero MA, Sacchi R, Zuffi MAL, Scali S, Plavos K, Pafilis P, Poulakakis N, Lymberakis P, Jandzik D, Schulte U, Aubret F, Badiane A, Perez i de Lanuza G, Abalos J, While GM, Uller T (2022) Population genomics of wall lizards reflects the dynamic history of the Mediterranean Basin. Molecular Biology and Evolution 39(1):msab311](https://doi.org/10.1093/molbev/msab311)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "All sequence data generated in this study have been deposited in NCBI Sequence Reads Archive (SRA) with accession number PRJNA486080 (RAD-Seq data) and PRJNA715201 (whole genome data)." [P3:Data Availability]. Methods: "we conducted WGS for 16 individuals (supplementary table S2 ...) with insert size of 300–500 bp on the Illumina HiSeq X platform by NOVOGENE Ltd." [P3:Materials and Methods]. Table S2 lists 16 WGS sites (AQF, Elba_east, Elba_west, GRC, KOP, LE, NL, NM, PDT, PEN, RCM, RO, SLOVK, SR, TK, TU) [P3:Table S2], and the 16 sheet records are named by exactly these codes (e.g. [R(SAMN36866721):name="AQF"], [R(SAMN36866736):name="TU"]). Runs HiSeq X Ten from Lund ([RUN(SAMN36866721):Model="HiSeq X Ten"]), released August 2023 ([RUN(SAMN36866721):ReleaseDate="2023-08-21 02:28:44"]), after the paper. Six of these runs carry the same data as runs in other records (identical library name and yield): M151, AS18, DB13473 and NL24 as on the row above (first reported by P2), LE42 and PE54 as in PRJNA1008404 (also reported by P1); see calls.md.

</details>

<details>
<summary>Other candidates considered</summary>

P2 (Yang et al. 2021) is the source of the 2021 submissions of four of these genomes (row above), not of these records.

</details>

## PRJNA515813

[PRJNA515813](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA515813/) · Podarcis muralis Genome sequencing and assembly · 1 sample

**P5** · [Andrade P, Pinho C, Perez i de Lanuza G, Afonso S, Brejcha J, Rubin CJ, Wallerman O, Pereira P, Sabatino SJ, Bellati A, Pellitteri-Rosa D, Bosakova Z, Bunikis I, Carretero MA, Feiner N, Marsik P, Pauperio F, Salvi D, Soler L, While GM, Uller T, Font E, Andersson L, Carneiro M (2019) Regulatory changes in pterin and carotenoid genes underlie balanced color polymorphisms in the wall lizard. PNAS 116(12):5633-5642](https://doi.org/10.1073/pnas.1820320116)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "The reference genome sequence, annotation, and all high-throughput sequencing data reported in this article have been deposited to National Center for Biotechnology Information (BioProject PRJNA515813)." [P5:footnote]; the BioProject links PMID 30819892 [BP(PRJNA515813)]. The sheet run is the Illumina data of the PodMur_1.0 reference individual: "To improve the accuracy of the genome sequence generated by FALCON, we sequenced the same individual at 30X coverage using Illumina reads" [P5:SI Appendix, Reference genome sequencing], the individual being "a yellow male" [P5:SI Appendix] whose muscle was used for DNA; the record says [R(SAMN10786390):specimen voucher="Reference individual HiSeq reads"], [R(SAMN10786390):phenotype="Yellow"], [R(SAMN10786390):sex="male"], [R(SAMN10786390):tissue="Muscle"], with [RUN(SAMN10786390):LibraryName="Pmuralis_HiSeq"] and [RUN(SAMN10786390):Model="Illumina HiSeq 2500"] (34x in the pipeline [Q(SAMN10786390):mean_depth=34.09]). The project also holds pooled WGS, amplicon, RNA-seq and long-read runs not on the sheet [D2].

</details>

<details>
<summary>Other candidates considered</summary>

Europe PMC also returned 10.1093/jhered/esad023 (2023 squamate sex-chromosome review), which cites the project as data: reuse.

</details>

## PRJNA662234

[PRJNA662234](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA662234/) · Podarcis muralis nigriventris Genome sequencing and assembly · 1 sample

**P1** · [Feiner N, Yang W, Bunikis I, While GM, Uller T (2024) Adaptive introgression reveals the genetic basis of a sexually selected syndrome in wall lizards. Science Advances 10(14):eadk9315](https://doi.org/10.1126/sciadv.adk9315)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "All data related to the construction of genome assemblies (Oxford Nanopore long reads, Hi-C sequence data, short reads used for polishing, and final genome assemblies) are available under BioProject PRJNA662234." [P1:Data and materials availability]. Methods: "one male with a nigriventris phenotype from SMA (a population with consistent nigriventris phenotypes) and one male with an ancestral phenotype from CDS ... The two individuals were captured, processed using our standard procedure ..., and transferred to Lund University where they were sacrificed and tissues were snap-frozen. Blood samples of both lizards were submitted to the SciLifeLabs Sweden" [P1:Methods, Genome assemblies]. The sheet sample is the SMA male: [R(SAMN16078633):isolate="SMA-M2-Green"], [R(SAMN16078633):organism="Podarcis muralis nigriventris"], [R(SAMN16078633):sex="male"], [R(SAMN16078633):tissue="blood"]; its sheet run is the short-read library ([RUN(SAMN16078633):Model="Illumina NovaSeq 6000"], [RUN(SAMN16078633):LibraryName="Sample_TK-2748-8-Green-Blood-DE010-2-2A"]); the project's other runs are Hi-C and PromethION data and the CDS male [D2]. The project text cites "Feiner et al., in prep" [BP(PRJNA662234)].

</details>

## PRJNA1268171

[PRJNA1268171](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1268171/) · Zootoca vivipara whole genome sequencing for phylogeny and viviparity evolution study · 1 sample

**P6** · [Xie H, Recknagel H, Li C, Capstick L, Guillaume O, Bain MM, Clobert J, Elmer KR (2026) Genome-wide barriers to gene flow reveal the genetic basis of viviparity evolution in a lizard. Current Biology 36](https://doi.org/10.1016/j.cub.2026.07.055)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "The whole-genome sequencing data generated in this study can be found in NCBI bioproject PRJNA1268171." [P6:Data and code availability]. Key resources table: "Podarcis muralis / Elmer lab tissue sample collection / ELT12115" and "Whole genome resequencing of Zootoca vivipara, Lacerta agilis and Podarcis muralis samples / This paper / NCBI bioproject PRJNA1268171" [P6:Key resources table]; Results: "two outgroup species (Podarcis muralis and Lacerta agilis, both oviparous lacertids)" [P6:Results]. Matches [R(SAMN53186228):isolate="ELT12115"], [R(SAMN53186228):biomaterial provider="Kathryn R. Elmer"] (corresponding author of P6) and [RUN(SAMN53186228):CenterName="UNIVERSITY OF GLASGOW"]; the project description names "Podarcis muralis, serve as outgroups" [BP(PRJNA1268171)].

</details>

<details>
<summary>Other candidates considered</summary>

Xie et al.'s related Proc R Soc B 2026 paper (10.1098/rspb.2026.1433, archived) uses other Zootoca data (PRJNA1479429, PRJNA657575) and does not mention Podarcis or ELT12115.

</details>
