# *Astatotilapia calliptera* · Source papers

Prepared by AI review agents on 2026-12-24 · **Reviewed by Tim on 2026-12-24** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB27804](#prjeb27804) | 106 | Munby et al. 2021 |
| [PRJEB48145](#prjeb48145) | 23 | Unpublished (stated by the BioProject) |
| [PRJEB21343](#prjeb21343) | 9 | Blumer LM, Burskaia V, Artiushin I, Saha J, Camacho Garcia J |
| [PRJEB1254 1](#prjeb1254-1) | 5 | Malinsky et al. 2015, Science |
| [PRJEB1254 2](#prjeb1254-2) | 3 | Unpublished (stated by the BioProject) |
| [PRJEB48921](#prjeb48921) | 3 | Unpublished (stated by the BioProject) |

## PRJEB27804

[PRJEB27804](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB27804/) · 2018_cichlid_Massoko_DNA · 106 samples

**P1** · [Munby H, Linderoth T, Fischer B, Du M, Vernaz G, Tyers AM, Ngatunga BP, Shechonge A, Denise H, McCarthy SA, Bista I, Miska EA, Santos ME, Genner MJ, Turner GF, Durbin R (2021). Differential use of multiple genetic sex determination systems in divergent ecomorphs of an African crater lake cichlid. bioRxiv 2021.08.05.455235, version 4 (2021-10-05)](https://doi.org/10.1101/2021.08.05.455235)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 states "European Nucleotide Archive accessions for the raw Lake Masoko A. calliptera sequence data are provided in Supplementary Table 1" [P1:Results] and that 336 "cichl" samples collected in 2014-2016 and 2018 were sequenced on the HiSeqX to 12.0-23.2x [P1:Methods]. The WGS accession column of Table S1 contains the ERS accession of every one of the 106 sheet samples (for example ERS2648244 for SAMEA4828364, whose record title [R(SAMEA4828364):title="cichl187579992"] is the Table S1 sample ID) [P1:Table S1]. The BioProject describes "further population samples of Astatotilapia calliptera cichlids from Lake Massoko ... 336 further samples" [BP(PRJEB27804)], matching the 336 cichl batch. ENA records: HiSeq X Ten, protocol Standard [D1].

</details>

<details>
<summary>Other candidates considered</summary>

P6 (Liu et al. 2024): reuses an existing VCF of 648 Lake Masoko genomes from PRJEB1254, PRJEB10014 and PRJEB27804; P2 (Malinsky et al. 2015): earlier Masoko genomes under PRJEB1254, not these samples; 10.1038/s41559-022-01894-w (Vernaz et al. 2022): methylome and RNA data in GEO GSE174120, no WGS of these samples; 10.1186/s12862-024-02214-5 (Edgley et al. 2024): incidental Europe PMC hit, not read

</details>

## PRJEB48145

[PRJEB48145](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB48145/) · WGS_from_laboratory_crosses_of_cichlid_fish · 23 samples

**Unpublished (stated by the BioProject)**

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject says "This data is part of a pre-publication release" and that it covers "&#126;600 fish from three laboratory crosses ... These data derive from crosses between laboratory stocks established in the UK before 2014" [BP(PRJEB48145)]. The ENA run report names three groups of runs: 306 "Aulonocara stuartgranti x Astatotilapia calliptera", 177 "Tropheops sp. 'mauve' x Astatotilapia calliptera" and 67 "Astatotilapia calliptera"; the 23 sheet samples are among the pure A. calliptera runs [D1]. P4 and P5 report the A. calliptera x Au. stuartgranti cross under this BioProject (F1-F3 males at 4.5-8.6x, one G0 of each species at 17.4x and 21.1x) [P4:Supplementary Material, Species cross] [P5:Cross design], but none of the 23 sheet samples is identifiable in their tables: P4 Table S5 gives sequence IDs with BioSample "&lt;added_before_publication&gt;", P5 says the A. calliptera female founders "were unfortunately lost before sampling", and the sheet samples are labelled pure A. calliptera at 12-55x (for example [R(SAMEA11293783):GAL_sample_id="Astcal F0 1"]). No paper describing these runs was found.

</details>

<details>
<summary>Other candidates considered</summary>

P4 (Blumer et al. 2025) and P5 (Morris et al. 2026): report other runs of this BioProject (the interspecific cross), not these 23 A. calliptera samples

</details>

## PRJEB21343

[PRJEB21343](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB21343/) · Whole_genome_sequences_of_Lake_Malawi_haplochromine_cichlid_fish · 9 samples

**P4** · [Blumer LM, Burskaia V, Artiushin I, Saha J, Camacho Garcia J, Campuzano Jimenez F, Hooft van Huysduynen A, Elkin J, Fischer B, Van Houtte N, Zhou C, Gresham S, Malinsky M, Linderoth T, et al. (Svardal H and Durbin R corresponding) (2025). Introgression dynamics of sex-linked chromosomal inversions shape the Malawi cichlid radiation. Science 388(6752):eadr9961](https://doi.org/10.1126/science.adr9961)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4: "Accession numbers of raw sequencing data are given in Table S1" [P4:Data and materials availability]; "We collected and whole genome sequenced 1,375 Lake Malawi cichlids, of which 118 have been previously reported by us" [P4:Materials and methods]. Table S1 lists all nine sheet BioSamples under PRJEB21343 as A. calliptera from Lake_Malombe (Chimwala) or Lake_Kingiri with per-sample depth [P4:Table S1], for example SAMEA117806043 = cichlid7020305 [R(SAMEA117806043):title="cichlid7020305"]. P4 describes sampling ("specimens collected in the wild in Malawi during field trips in 2016 and 2017 ... The 20 Astatotilapia calliptera from Lake Kingiri ... kindly shared by Martin Genner") and sequencing [P4:Supplementary Material, Sample collection]. The nine are not among the 118 earlier samples (released 2025-03-14 [R(SAMEA117806043):ENA first public="2025-03-14"]).

</details>

<details>
<summary>Other candidates considered</summary>

P7 (Camacho Garcia et al. 2025): cites PRJEB21343 only for previously published Diplotaxodon reads; P1 (Munby et al. 2021): Table S5 lists genotype calls for these fish (cichlid7020305 etc.) but does not describe generating them

</details>

## PRJEB1254 1

[PRJEB1254](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB1254/) · Cichlid_diversity_sequencing___WTMGM_student_project · 5 samples · part of the project, assigned by sample

**P2** · [Malinsky M, Challis RJ, Tyers AM, Schiffels S, Terai Y, Ngatunga BP, Miska EA, Durbin R, Genner MJ, Turner GF (2015). Genomic islands of speciation separate cichlid ecomorphs in an East African crater lake. Science 350(6267):1493-1498](https://doi.org/10.1126/science.aac9927)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2: "Raw sequencing reads are in the SRA nucleotide archive: ... whole genome sequencing (BioProject PRJEB1254: sample accessions listed in Table S16)" [P2:Acknowledgments], and Table S16 lists A. calliptera "SAMEA1904326-SAMEA1904328 ... SAMEA2661381-SAMEA2661387, SAMEA2661389-SAMEA2661391", which include all five [P2:Table S16]. Table S6 gives one 15x individual each from Mbaka River (17/7/2011), Songwe River (28/01/2014), South Rukuru (19/10/2013), Near Kyela (14/07/2011) and Luwawa Dam (29/05/2010) with collectors and coordinates [P2:Table S6], matching the record descriptions [R(SAMEA1904326):sample description="Mbaka river"] [R(SAMEA2661383):sample description="Songwe River, site 81"] [R(SAMEA2661384):sample description="South Rukuru, site 30"] [R(SAMEA2661389):sample description="Near Kyela, site 2"] [R(SAMEA2661390):sample description="Luwawa"]. P3 (the BioProject's linked paper) lists the same accessions again in its Supplementary Table 4 as Malawi-catchment A. calliptera [P3:Supplementary Table 4].

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Malinsky et al. 2018): BioProject-linked; reanalyses these accessions, first reported in P2; P6: reuses PRJEB1254 genotypes

</details>

## PRJEB1254 2

[PRJEB1254](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB1254/) · Cichlid_diversity_sequencing___WTMGM_student_project · 3 samples · part of the project, assigned by sample

**Unpublished (stated by the BioProject)**

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject says "This data is part of a pre-publication release" [BP(PRJEB1254)]. These three are absent from P2 Table S16 and P3 Supplementary Table 4, which list the project's published A. calliptera accessions [P2:Table S16] [P3:Supplementary Table 4]. Records: [R(SAMEA2661295):name="A__calliptera_Salima_female_offspring-sc-2016626"], [R(SAMEA3388877):sample description="Lower Itupi"], [R(SAMEA3388878):sample description="Upper Itupi"]. P1 Table S5 lists genotypes of Salima and Upper and Lower Itupi fish under its own sequence IDs, without accessions, so it identifies neither these samples nor a source [P1:Table S5]. No paper describing these runs was found.

</details>

<details>
<summary>Other candidates considered</summary>

P2 and P3: their accession tables omit these samples; P1: Table S5 genotype calls only, no accessions

</details>

## PRJEB48921

[PRJEB48921](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB48921/) · WGS_from_Tanzania_cichlid_fish · 3 samples

**Unpublished (stated by the BioProject)**

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject says "This data is part of a pre-publication release" and describes "93 samples in two subsets: 33 Black_yellow_astatos (look for parallel evolution of black males from yellow ancestors in multiple crater lakes), and 60 samples from Lake Rukwa (Blue/yellow ecotypes plus riverine flowing in)" [BP(PRJEB48921)]. Every run in the ENA report is A. calliptera [D1]. P4 Table S1 lists SAMEA12814437 under PRJEB48921 as Copadichromis mloto from Makanjila at 34.09x [P4:Table S1], but the BioSample is A. calliptera with title fAstCal61 [R(SAMEA12814437):title="fAstCal61"] [R(SAMEA12814437):organism="Astatotilapia calliptera"] and its sheet run has 16.7 Gb (about 15.8x) [RUN(SAMEA12814437):bases="16706768954"] [Q(SAMEA12814437):mean_depth=15.82]; P4 therefore does not describe these runs (see calls.md). No paper describing these runs was found.

</details>

<details>
<summary>Other candidates considered</summary>

P4 (Blumer et al. 2025): Table S1 attaches PRJEB48921 BioSample accessions to Copadichromis rows that do not match the ENA records

</details>

## Other papers in the review

**P3** · [Malinsky M, Svardal H, Tyers AM, Miska EA, Genner MJ, Turner GF, Durbin R (2018). Whole-genome sequences of Malawi cichlids reveal multiple radiations interconnected by gene flow. Nature Ecology &amp; Evolution 2:1940-1955](https://doi.org/10.1038/s41559-018-0717-x)

**P5** · [Morris J, Rivas-Sanchez DF, Elkin J, Hickey A, Fischer B, Marconi A, Durbin R, Turner GF, Santos ME, Montgomery SH, et al. (2026). Genetic architecture of cichlid brain morphology. Genetics 234(4):iyag300](https://doi.org/10.1093/genetics/iyag300)

**P6** · [Liu Z, Kishe MA, Gabagambi NP, Shechonge AH, Ngatunga BP, Smith K, Saxon AD, Hudson AG, Linderoth T, Turner GF, Collins RA, Genner MJ (2024). Nuclear environmental DNA resolves fine-scale population genetic structure in an aquatic habitat. iScience 27(1):108669](https://doi.org/10.1016/j.isci.2023.108669)

**P7** · [Camacho Garcia JI, Malinsky M, Joyce DA, Santos ME, Vernaz G, Ngochera MJ, Svardal H, Chang B (2025). Widespread genetic signals of visual system adaptation in deepwater cichlid fishes. Molecular Biology and Evolution 42(7):msaf147](https://doi.org/10.1093/molbev/msaf147)
