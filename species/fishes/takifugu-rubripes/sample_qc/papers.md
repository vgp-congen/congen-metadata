# *Takifugu rubripes* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJDB3068](#prjdb3068) | 5 | Zhang et al. 2014, Scientific Reports |
| [PRJDB6607](#prjdb6607) | 1 | Yoshitake et al. 2018, Scientific Reports |
| [PRJDB7538](#prjdb7538) | 19 | Sato et al. 2019, Scientific Reports |
| [PRJEB19273](#prjeb19273) | 1 | Unpublished (stated by the BioProject) |
| [PRJNA522329](#prjna522329) | 26 | Zhang et al. 2020, Marine Biology |
| [PRJNA638440](#prjna638440) | 10 | Liu et al. 2021, Frontiers in Genetics |

## PRJDB3068

[PRJDB3068](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB3068/) · Dramatic improvement in genome assembly by using doubled-haploid individuals · 5 samples

**P4** · [Zhang H, Tan E, Suzuki Y, Hirose Y, Kinoshita S, Okano H, Kudoh J, Shimizu A, Saito K, Watabe S, Asakawa S (2014). Dramatic improvement in genome assembly achieved using doubled-haploid genomes. Scientific Reports 4:6780](https://doi.org/10.1038/srep06780)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 Accession codes: "The read data have been deposited in DDBJ under accession numbers DRR023068 to DRR023078" [P4:Accession codes]; the five sheet runs DRR023068, DRR023069, DRR023074, DRR023075 and DRR023076 lie in that range and in submission DRA002516 of this project [D5]. P4 describes generating them: "Genomic DNA was sampled from five torafugu individuals ... sequenced by an NGS system (Illumina GA IIx and Illumina HiSeq 2000)" [P4:Methods]. P4 Table 1 total residues match each sheet run exactly: WT-1 230-bp PE 25,142,359,600 [RUN(SAMD00019954):bases="25142359600"], WT-2 24,760,954,600 [RUN(SAMD00019986):bases="24760954600"], WT-3 400-bp PE 8,570,572,756 [RUN(SAMD00019987):bases="8570572756"], DH-1 230-bp PE 24,520,165,000 [RUN(SAMD00019953):bases="24520165000"], DH-2 23,626,748,200 [RUN(SAMD00019985):bases="23626748200"]; record names DH-Torafugu, WT-Torafugu, DH-Torafugu-2, WT-Torafugu-2, WT-Torafugu-3 follow the same individuals [R(SAMD00019953):sample name="DH-Torafugu"] [R(SAMD00019987):sample name="WT-Torafugu-3"]. The project title is the paper's subject [BP(PRJDB3068)].

</details>

<details>
<summary>Other candidates considered</summary>

P6 (10.1016/j.aquaculture.2012.12.003): earlier report of the gynogenesis trial cited in the records' isol_growth_condt field; it predates these 2014 runs and was not obtained (paywalled).

</details>

## PRJDB6607

[PRJDB6607](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB6607/) · Simultaneous and highly efficient construction of two independent sets of high-density linkage maps and draft sequences using an artificially generated hybrid organism · 1 sample

**P5** · [Yoshitake K, Igarashi Y, Mizukoshi M, Kinoshita S, Mitsuyama S, Suzuki Y, Saito K, Watabe S, Asakawa S (2018). Artificially designed hybrids facilitate efficient generation of high-resolution linkage maps. Scientific Reports 8:16104](https://doi.org/10.1038/s41598-018-34431-6)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P5 Accession Numbers: "WGS data has been deposited with the DNA Data Bank of Japan under accession number DRA006412" [P5:Accession Numbers]; the sheet run DRR119955 is in submission DRA006412 of this project together with the T. stictonotus female and 188 hybrid runs [D4]. P5 describes sequencing the male parent: "For T. rubripes, the stored sperm was used as source of paternal genomic DNA" [P5:Methods] and Table 1 gives 118,907,833 reads and 23.8 Gbp for the T. rubripes male [P5:Table 1], matching the run [RUN(SAMD00108306):spots="118907833"] [RUN(SAMD00108306):bases="23781566600"]; the record title is the father [R(SAMD00108306):title="Father (Takifugu rubripes)"]. The paper says HiSeq 2500; the run says HiSeq 2000 [RUN(SAMD00108306):Model="Illumina HiSeq 2000"], a minor discrepancy.

</details>

<details>
<summary>Other candidates considered</summary>

P2 (10.1038/s41598-019-43336-x): congen-metadata papers_consulted lead; it concerns PRJDB7538, not this project.

</details>

## PRJDB7538

[PRJDB7538](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB7538/) · Application of highly multiplexed amplicon sequencing in torafugu, Takifugu rubripes. · 19 samples

**P2** · [Sato M, Hosoya S, Yoshikawa S, Ohki S, Kobayashi Y, Itou T, Kikuchi K (2019). A highly flexible and repeatable genotyping method for aquaculture studies based on target amplicon sequencing using next-generation sequencing technology. Scientific Reports 9:6904](https://doi.org/10.1038/s41598-019-43336-x)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 Data availability: "The resequencing data and the amplicon sequence reads have been deposited in the DDBJ Sequence Read Archive (Submission: DRA007457-DRA007464; BioProject: PRJDB7538; BioSample: SAMD00143641-SAMD00144312)" [P2:Data availability]; the BioProject links PMID 31061473 (P2) [BP(PRJDB7538)]. The 19 sheet runs are WGS runs of submission DRA007464; the other submissions hold amplicon runs of farmed fish [D3]. P2 describes generating them: "We resequenced twenty commercially wild-caught fugu for genome-wide SNP scanning ... Ten samples were loaded per lane and sequenced 100 bp from both ends on the Illumina Hiseq 2000" [P2:Methods]. P2 Supplementary table S1 reads equal twice the run spots for every fish, e.g. UT1 46,780,614 reads, 4725 Mb [RUN(SAMD00144293):bases="4724842014"] and UT20 41,496,322 reads [RUN(SAMD00144312):bases="4191128522"]; UT13 (SAMD00144305) is not on the sheet.

</details>

<details>
<summary>Other candidates considered</summary>

P10 (10.1038/s41598-021-99829-1): later study by the same group; its data statement covers amplicon reads of DRA007457-DRA007464 and DRA011515, not the WGS runs.

</details>

## PRJEB19273

[PRJEB19273](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB19273/) · Vertebrate_Genome_Project_FISH · 1 sample

**Unpublished (stated by the BioProject)**

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject says "This data is part of a pre-publication release" [BP(PRJEB19273)]. No paper was found that reports generating the linked-read run ERR3332502 of fTakRub1 [R(SAMEA104384834):name="fTakRub1"] (library DN518444E:B1, "Chromium genome" [D2]). The only paper naming fTakRub1 uses the finished assembly and its Hi-C data as a test case [P9:Availability of data and materials], which is reuse.

</details>

<details>
<summary>Other candidates considered</summary>

P9 (10.1186/s12859-021-04453-5): uses the fTakRub1 assembly and Hi-C runs ERR4179374-ERR4179378 to test a scaffolder; does not describe the specimen or this 10x run. Europe PMC hits for PRJEB19273 (10.1038/s41597-024-03277-1, 10.1038/s41598-023-34237-1, 10.1038/s41587-022-01261-x, 10.12688/wellcomeopenres.16012.1, 10.1126/sciadv.abm4950) concern other VGP fish.

</details>

## PRJNA522329

[PRJNA522329](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA522329/) · There are five species in this project, including T.rubripes, T.flavidus, T.bimaculatus, T.niphobles, and T.obscurus. · 26 samples

**P1** · [Zhang H, Hou J, Liu H, Zhu H, Xu G, Xu J (2020). Adaptive evolution of low-salinity tolerance and hypoosmotic regulation in a euryhaline teleost, Takifugu obscurus. Marine Biology 167:90](https://doi.org/10.1007/s00227-020-03705-x)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Availability of data: "The datasets generated during the current study are available in the NCBI SRA repository (https://www.ncbi.nlm.nih.gov/bioproject/PRJNA522329/)" [P1:Availability of data]. P1 describes generating them: 29 T. rubripes among 90 fish "were used for genome re-sequencing ... on the Illumina HiSeq X Ten platform with 150 bp paired-end reads" [P1:Methods]. P1 Table S1 lists R01-R32 (29 fish) and Table S2 raw bases equal the sheet runs, e.g. R01 5.9463174 Gb [RUN(SAMN10928601):bases="5946317400"], R32 6.367449 Gb [RUN(SAMN10928629):bases="6367449000"]; record names are the same IDs [R(SAMN10928601):name="R01"]. R02, R13 and R19 (the three smallest data sets, 3.5-3.7 Gb) are not on the sheet. The project description matches P1 [BP(PRJNA522329)]; the submitting centre is CAFS [RUN(SAMN10928601):CenterName="CAFS"].

</details>

<details>
<summary>Other candidates considered</summary>

P3 (10.3389/fgene.2021.625600): reuses nine T. rubripes of PRJNA522329 (Table S1 "GeneBank accession number ... PRJNA522329"; Table S3 SRX accessions). P7 (10.1186/s12915-025-02296-7) and P8 (10.1002/advs.202417251): reuse ("Whole-genome sequencing (WGS) data were sourced from two projects (PRJNA522329 and PRJNA638440)"; "Publicly available resequencing data ... PRJNA522329 (90 samples)"). Preprint 10.21203/rs.2.16620/v1 is a version of P1 and was not needed.

</details>

## PRJNA638440

[PRJNA638440](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA638440/) · Genome Resequencing of nine Takifugu species · 10 samples

**P3** · [Liu B, Zhou Z, Bai Y, Yang J, Shi Y, Pu F, Xu P (2021). Genome-scale phylogenetic and population genetic studies provide insight into introgression and adaptive evolution of Takifugu species in East Asia. Frontiers in Genetics 12:625600](https://doi.org/10.3389/fgene.2021.625600)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 does not name this BioProject; its data statement says only that accession numbers "can be found in the article/Supplementary Material" [P3:Data Availability Statement], which list PRJNA522329 for downloaded data only. The match rests on independent details: (1) the project title and description list exactly P3's nine newly sequenced species [BP(PRJNA638440)] ("T. obscurus (To), T. bimaculatus (Tb), T. rubripes (Tr), T. flavidus (Tf), T. oblongus (Tob), T. ocellatus (Toc), T. poechilonotus (Tp), T. alboplumbeus (Ta), and T. xanthoptreus (Tx)" [P3:Sampling and DNA Extraction]); (2) P3 sequenced 10 T. rubripes at one north Yellow Sea site [P3:Table S1] and the project holds 10, Tr_1-Tr_10 [D7]; (3) P3 TableS2 data sizes Tr1-Tr10 (6.9, 6.2, 5.9, 7.3, 5.7, 6.1, 5.9, 5.8, 6.0, 5.5 Gb) equal the sheet runs to 0.1 Gb, e.g. [RUN(SAMN15194875):bases="6873692100"] [RUN(SAMN15194878):bases="7248933900"] [RUN(SAMN15194884):bases="5544522900"]; (4) the submitter is Xiamen University [RUN(SAMN15194875):CenterName="XIAMEN UNIVERSITY"], P3's institution; (5) release 2020-06 precedes publication in 2021. See calls.md.

</details>

<details>
<summary>Other candidates considered</summary>

P7 (10.1186/s12915-025-02296-7) and P8 (10.1002/advs.202417251): reuse of PRJNA638440 (P8: "PRJNA638440 (66 samples)").

</details>

## Other papers in the review

**P6** · [Zhang H, Hirose Y, Yoshino R, Kinoshita S, Saito K, Tan E, Suzuki Y, Shimizu A, Okano H, Kudoh J, Watabe S, Asakawa S (2013). Assessment of homozygosity levels in the mito-gynogenetic torafugu (Takifugu rubripes) by genome-wide SNP analyses. Aquaculture 380-383:114-119](https://doi.org/10.1016/j.aquaculture.2012.12.003)

**P7** · [He RS, Zhao R, Lin JJ, Li Y, Kong XZ, Xu JX et al. (2025). Construction of the graph genomes of Takifugu provides novel insights into the genomic mechanisms of population structure and migratory traits. BMC Biology 23:195](https://doi.org/10.1186/s12915-025-02296-7)

**P8** · [Liu K, Wang Q, Wang N, Meng L, Li S, Wang H et al. (2025). Patterns and processes of genomic evolution inferred from the ten smallest vertebrate genomes. Advanced Science 12:e17251](https://doi.org/10.1002/advs.202417251)

**P9** · [Guan D, McCarthy SA, Ning Z, Wang G, Wang Y, Durbin R et al. (2021). Efficient iterative Hi-C scaffolder based on N-best neighbors. BMC Bioinformatics 22:569](https://doi.org/10.1186/s12859-021-04453-5)

**P10** · [Hosoya S, Yoshikawa S, Sato M, Kikuchi K (2021). Genomic prediction for testes weight of the tiger pufferfish, Takifugu rubripes, using medium to low density SNPs. Scientific Reports 11:20372](https://doi.org/10.1038/s41598-021-99829-1)

**P11** · [Kamiya T, Kai W, Tasumi S, Oka A, Matsunaga T, Mizuno N et al. (2012). A trans-species missense SNP in Amhr2 is associated with sex determination in the tiger pufferfish, Takifugu rubripes (fugu). PLoS Genetics 8:e1002798](https://doi.org/10.1371/journal.pgen.1002798)
