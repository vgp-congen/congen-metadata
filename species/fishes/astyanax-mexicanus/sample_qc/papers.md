# *Astyanax mexicanus* · Source papers

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA260715](#prjna260715) | 15 | Herman et al. 2018, Molecular Ecology |
| [PRJNA339312](#prjna339312) | 11 | Moran et al. 2022 |
| [PRJNA558458 1](#prjna558458-1) | 1 | Moran et al. 2022 |
| [PRJNA558458 2](#prjna558458-2) | 101 | Moran et al. 2023, Nature Communications |
| [PRJNA558458 3](#prjna558458-3) | 8 | No source paper found |
| [PRJNA899818](#prjna899818) | 5 | Garduño-Sánchez et al. 2023, Molecular Ecology |
| [PRJNA606808](#prjna606808) | 3 | Ahmad et al. 2020, BMC Genomics |
| [PRJNA533584](#prjna533584) | 2 | McGaugh et al. 2014, Nature Communications |
| [PRJNA734455](#prjna734455) | 2 | Imarazene et al. 2021, Current Biology |
| [PRJNA89115](#prjna89115) | 1 | Warren et al. 2021, Nature Communications |

## PRJNA260715

[PRJNA260715](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA260715/) · Astyanax Genome sequencing · 15 samples

**P1** · [Herman A, Brandvain Y, Weagley J, Jeffery WR, Keene AC, Kono TJY, Bilandžija H, Borowsky R, Espinasa L, O'Quin K, Ornelas-García CP, Yoshizawa M, Carlson B, Maldonado E, Gross JB, Cartwright RA, Rohner N, Warren WC, McGaugh SE (2018). The role of gene flow in rapid and repeated evolution of cave-related traits in Mexican tetra, Astyanax mexicanus. Molecular Ecology 27(22):4397-4416](https://doi.org/10.1111/mec.14877)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data statement: "Raw sequence data were submitted to the SRA. Project Accession Number: SRP046999, Bioproject: PRJNA260715" [P1:Acknowledgments]; its methods describe sequencing these populations ("whole genome resequencing with 100bp paired-end reads on an Illumina HiSeq2000") [P1:Methods, Sampling]; sample names on the sheet (e.g. Choy_05, Pach_3, Molino_7a, Tinaja_C, Rascon_04, Texas_Surface) match its populations, and P3 and P4 attribute these runs to "Herman et al. 2018" [P3:Supplementary Data 1] [P4:File S4]

</details>

<details>
<summary>Other candidates considered</summary>

P3, P4, P10 and Warren et al. 2021 (P7) reuse these data (P7: "The resequencing data used in this study are available ... PRJNA260715"; P10 "analyzes existing, publicly available data"); 10.1186/s12862-021-01823-8, 10.1016/j.cub.2021.06.077 and 10.1186/s12862-018-1199-9 are incidental PMC hits for SRP046999 not examined

</details>

## PRJNA339312

[PRJNA339312](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA339312/) · Astyanax Genome sequencing · 11 samples

**P2** · [Moran RL, Jaggard JB, Roback EY, Kenzior A, Rohner N, Kowalko JE, Ornelas-García CP, McGaugh SE, Keene AC (2022). Hybridization underlies localized trait evolution in cavefish. iScience 25(2):103778](https://doi.org/10.1016/j.isci.2022.103778)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links PMID 35146393 (P2) [BP(PRJNA339312)] and its target is "From Chica pools 1 and 5" [D4:PRJNA339312]; P2 describes generating these data: "We sequenced a total of 19 A. mexicanus samples from Chica cave (five from Pool 1 and 14 from Pool 2) using 125 bp paired end reads on an Illumina HiSeq 2500 at the University of Minnesota Genomics Center" [P2:STAR Methods, Sequencing and genotyping]; the sheet names (Chica1_1 to Chica5_5) are P2 Table S3 IDs, and the runs are HiSeq 2500 from the University of Minnesota [RUN(SAMN05589753):Model="Illumina HiSeq 2500"]; P3 marks them "UMGC, Moran et al. 2022" [P3:Supplementary Data 1]

</details>

<details>
<summary>Other candidates considered</summary>

P3 reuses these runs (Supplementary Data 1 note "UMGC, Moran et al. 2022"); P5 is a companion phylogeography paper that reanalysed WGS at RADseq loci

</details>

## PRJNA558458 1

[PRJNA558458](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA558458/) · Astyanax genome re-sequencing · 1 sample · part of the project, assigned by sample

**P2** · [Moran RL, Jaggard JB, Roback EY, Kenzior A, Rohner N, Kowalko JE, Ornelas-García CP, McGaugh SE, Keene AC (2022). Hybridization underlies localized trait evolution in cavefish. iScience 25(2):103778](https://doi.org/10.1016/j.isci.2022.103778)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links PMID 35146393 (P2) [BP(PRJNA558458)]; P2 describes generating this fish's data: "Fin clips were collected from adult fish from Los Sabinos cave (n = 3) in 2015 and were sequenced using 150 bp paired end reads on an Illumina NovaSeq S4" and names "Sabinos_T3076_S26" [P2:STAR Methods, Sequencing and genotyping]; the sheet run is that NovaSeq sample [RUN(SAMN13339086):SampleName="T3076_S26"]. P3 also lists Sabinos_T3076_S26 (note "UMGC") [P3:Supplementary Data 1], but P2 was published first and describes generating it

</details>

<details>
<summary>Other candidates considered</summary>

P3 lists the sample among its 184 newly sequenced samples, which conflicts with P2; P2 is kept as the first report of generation; P5 Table S2 marks Sabinos1 (T3076_S26) "This study" too; P2 kept as the first report. P2 Dryad Sequencing_stats lists Sabinos_T3076_S26 (Nano, 76,921,721 reads)

</details>

## PRJNA558458 2

[PRJNA558458](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA558458/) · Astyanax genome re-sequencing · 101 samples · part of the project, assigned by sample

**P3** · [Moran RL, Richards EJ, Ornelas-García CP, Gross JB, Donny A, Wiese J, Keene AC, Kowalko JE, Rohner N, McGaugh SE (2023). Selection-driven trait loss in independently evolved cavefish populations. Nature Communications 14:2557](https://doi.org/10.1038/s41467-023-37909-8)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 data statement: "All sequencing data generated for this project is available under PRJNA558458. Accession numbers for each sample used in sequence analyses are provided in Supplementary Data 1" [P3:Data availability]; every sample of this row is listed in Supplementary Data 1 by run or BioSample accession with facility UMGC or BGI, and the per-sample read counts equal the SRA run sizes (for the Tigre/Yerbaniz block, the run holding each named fish's files, DEC8) [P3:Supplementary Data 1]; the BioProject is described as "population genomic analyses on surface and cave populations of Astyanax" [BP(PRJNA558458)]

</details>

<details>
<summary>Other candidates considered</summary>

P10 (Guerra et al. 2026) reuses PRJNA558458 ("This paper analyzes existing, publicly available data"); P4 reuses part; P2 is the BioProject's linked paper but generated only Los Sabinos data in this project; 10.1016/j.cub.2026.05.003 = P10; P5 Table S2 also marks the 78 PRJNA558458 WGS samples it analysed "This study", but P5 (overlapping authors) gives no data statement for PRJNA558458 and P3 states generation and lists every sample, so P3 is kept

</details>

## PRJNA558458 3

[PRJNA558458](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA558458/) · Astyanax genome re-sequencing · 8 samples · part of the project, assigned by sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

Laboratory F0 parents and F1 crosses (DEC22): P4 describes the F0 fish and lists their WGS by SRA sample accession (SRS5696720-SRS5696722) with the note "Moran et al. 2023" [P4:File S4], but P3 Supplementary Data 1 does not list them [P3:Supplementary Data 1], and no paper lists the F1 WGS; the runs carry the PRJNA558458 TruSeq Nano design [D1:SRR10501636 DESIGN_DESCRIPTION]

</details>

<details>
<summary>Other candidates considered</summary>

P4 describes and reuses the F0 WGS, attributing it to P3; P3 does not describe these fish; P11 (Krishnan et al. 2022) and 10.1371/journal.pgen.1009642 were read as candidates and did no DNA resequencing of lab fish; 10.1186/s12864-023-09291-8 is not an Astyanax study

</details>

## PRJNA899818

[PRJNA899818](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA899818/) · Evolutionary history of Astyanax · 5 samples

**P5** · [Garduño-Sánchez M, Hernández-Lozano J, Moran RL, Miranda-Gamboa R, Gross JB, Rohner N, Elliott WR, Miller J, Lozano-Vilano L, McGaugh SE, Ornelas-García CP (2023). Phylogeographic relationships and morphological evolution between cave and surface Astyanax mexicanus populations (De Filippi 1853) (Actinopterygii, Characidae). Molecular Ecology 32(20):5626-5644](https://doi.org/10.1111/mec.17128)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P5 data statement names this BioProject: "Radseq sequences are available on the sequence read archive at NCBI under BioProject PRJNA899818 and for the WGS the corresponding NCBI BioProjects numbers are in Data Table S1" [P5:Data availability statement]; the project also holds these five WGS runs, whose experiment design repeats P5's methods ("Fish fin-clips fixed in ethanol 96%, WGS resequencing was performed through BGI Americas") [D3:SRX19172071 DESIGN_DESCRIPTION] and P5 "For 15 fin clips fixed in ethanol, WGS resequencing was performed through BGI Americas" [P5:2.1 Sampling and sequencing]; submitter UNAM with CONACYT/PAPIIT grants [D4:PRJNA899818], P5 senior author Ornelas-García and library names ending "POG" [RUN(SAMN32912814):LibraryName="Chica 1 POG"]. The supplement table the statement refers to (Table S2; the supplement has no table named "Data Table S1") lists "Chica1 Chica-1-POG_L1_1.bcf cave WGS This study Chica cave Sierra de el Abra Minnesota Genomics Center PRJNA899818" and Chica2-Chica5 alike [P5:Table S2], matching the sheet library names; its sequencing-service entry conflicts with the BGI run design and methods and is taken as a slip (DEC27, superseding the sample match of DEC23)

</details>

<details>
<summary>Other candidates considered</summary>

P2 sequenced Chica fish but in PRJNA339312; two runs here are the same fish as P2 samples (DEC9, DEC10), re-sequenced from vouchered fin clips

</details>

## PRJNA606808

[PRJNA606808](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA606808/) · Integrative genomic analysis reveals the gene contents, repeats landscapes and evolutionary dynamics of the B chromosomes in multiple species · 3 samples

**P9** · [Ahmad SF, Jehangir M, Cardoso AL, Wolf IR, Margarido VP, Cabral-de-Mello DC, O'Neill R, Valente GT, Martins C (2020). B chromosomes of multiple species have intense evolutionary dynamics and accumulated genes related to important biological processes. BMC Genomics 21:656](https://doi.org/10.1186/s12864-020-07072-1)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P9 lists the accessions: "NCBI Bioproject (PRJNA606808)" with runs "SRR11095917, SRR11095918, SRR11095919" for the A. mexicanus 0B, 1B and 2B males [P9:Availability of data and materials]; the BioProject links PMID 32967626 [BP(PRJNA606808)]

</details>

<details>
<summary>Other candidates considered</summary>

none

</details>

## PRJNA533584

[PRJNA533584](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA533584/) · Astyanax mexicanus isolate:Pachon cavefish Genome sequencing and assembly · 2 samples

**P6** · [McGaugh SE, Gross JB, Aken B, Blin M, Borowsky R, Chalopin D, Hinaux H, Jeffery WR, Keene A, Ma L, Minx P, Murphy D, O'Quin KE, Rétaux S, Rohner N, Searle SMJ, Stahl BA, Tabin C, Volff JN, Yoshizawa M, Warren WC (2014). The cavefish genome reveals candidate genes for eye loss. Nature Communications 5:5307](https://doi.org/10.1038/ncomms6307)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject is the Pachón cavefish genome project and links PMID 25329095 (P6) [BP(PRJNA533584)]; P6 describes generating Illumina "short insert paired-end reads" from DNA of "a single 7–year-old adult female cavefish (Pachón)" [P6:Methods]; the sheet runs are 2012 WUGSC paired-end fragment libraries [RUN(SAMN01780250):CenterName="WUGSC"]. P6 gives PRJNA89115 as the data project; PRJNA533584 is the later Pachón isolate project

</details>

<details>
<summary>Other candidates considered</summary>

P7 (Warren et al. 2021) cites PRJNA533584 only for its PacBio surface-fish reads

</details>

## PRJNA734455

[PRJNA734455](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA734455/) · Pachon cavefish Astyanax mexicanus genome sequencing and assembly · 2 samples

**P8** · [Imarazene B, Du K, Beille S, Jouanno E, Feron R, Pan Q, Torres-Paz J, Lopez-Roques C, Castinel A, Gil L, Kuchly C, Donnadieu C, Parrinello H, Journot L, Cabau C, Zahm M, Klopp C, Pavlica T, Al-Rikabi A, Liehr T, Simanovsky SA, Bohlen J, Sember A, Perez J, Veyrunes F, Mueller TD, Postlethwait JH, Schartl M, Herpin A, Rétaux S, Guiguen Y (2021). A supernumerary "B-sex" chromosome drives male sex determination in the Pachón cavefish, Astyanax mexicanus. Current Biology 31(21):4800-4809.e9](https://doi.org/10.1016/j.cub.2021.08.030)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links P8 (DOI 10.1016/j.cub.2021.08.030) [BP(PRJNA734455)]; P8 describes these pools: "DNA was collected from 91 phenotypic Pachón cave males and 81 phenotypic Pachón cave females and was pooled as male and female pools separately" [P8:STAR Methods, Pool-seq], matching the record titles [R(SAMN18310658):title="Pooled gDNA from 91 Pachon Cavefish phenotypic males"] [R(SAMN18310659):title="Pooled gDNA from 81 Pachon Cavefish phenotypic females"]

</details>

<details>
<summary>Other candidates considered</summary>

none

</details>

## PRJNA89115

[PRJNA89115](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA89115/) · Astyanax mexicanus isolate:Rio Sabinas/Rio Valles surface cross Genome sequencing and assembly · 1 sample

**P7** · [Warren WC, Boggs TE, Borowsky R, Carlson BM, Ferrufino E, Gross JB, Hillier L, Hu Z, Keene AC, Kenzior A, Kowalko JE, Tomlinson C, Kremitzki M, Lemieux ME, Graves-Lindsay T, McGaugh SE, Miller JT, Mommersteeg MTM, Moran RL, Peuß R, Rice ES, Riddle MR, Sifuentes-Romero I, Stanhope BA, Tabin CJ, Thakur S, Yamamoto Y, Rohner N (2021). A chromosome-level genome of Astyanax mexicanus surface fish for comparing population-specific genetic differences contributing to trait evolution. Nature Communications 12:1447](https://doi.org/10.1038/s41467-021-21733-z)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P7 data statement: "The raw sequencing and final assembly data generated in this study have been deposited in the NCBI BioProject database under accession code PRJNA89115" [P7:Data availability]; P7 polished the assembly with "an Illumina PCR-free library (150 bp read length) derived from Asty152 DNA" [P7:Methods], and the BioProject says the sequenced fish "is a Rio Sabinas/Rio Valles surface cross" [BP(PRJNA89115)], as P7 describes Asty152; the sheet run is a single HiSeq X Ten fragment library [RUN(SAMN08200084):Model="HiSeq X Ten"]. That this run is the polishing library is inferred from fish, project and platform

</details>

<details>
<summary>Other candidates considered</summary>

P6 also cites PRJNA89115 (for the Pachón genome data, a different fish); 10.3389/fgene.2022.884072 is a PMC hit for SRR6386652 not examined

</details>

## Other papers in the review

**P4** · [Richards EJ, Moran RL, Wiese J, O'Gorman M, Hutton P, Rastogi A, North OW, Manning AE, Roback EY, Kowalko JE, Rohner N, Keene AC, McGaugh SE (2026). Cave evolution on repeat: reuse of the same genomic regions across lineages of Astyanax mexicanus. Genetics 234(2):iyag223](https://doi.org/10.1093/genetics/iyag223)

**P10** · [Guerra DP, Bandara S, Leal F, Vasquez-Gross H, Petereit J, von Lintig J, Riddle MR (2026). Disruption of carotenoid metabolism in cavefish via loss of beta-carotene oxygenase 2a. Current Biology 36(11):2918-2929](https://doi.org/10.1016/j.cub.2026.05.003)

**P11** · [Krishnan J, Seidel CW, Zhang N, Singh NP, VanCampen J, Peuß R, Xiong S, Kenzior A, Li H, Conaway JW, Rohner N (2022). Genome-wide analysis of cis-regulatory changes underlying metabolic adaptation of cavefish. Nature Genetics 54(5):684-693](https://doi.org/10.1038/s41588-022-01049-4)
