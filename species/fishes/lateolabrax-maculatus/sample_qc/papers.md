# *Lateolabrax maculatus* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA701455](#prjna701455) | 100 | Chen et al. 2023, Evolutionary Applications |
| [PRJNA407434](#prjna407434) | 1 | Chen et al. 2019, Frontiers in Genetics |
| [PRJNA506801](#prjna506801) | 1 | Chen et al. 2019, Frontiers in Genetics |
| [PRJNA625614](#prjna625614) | 2 | No source paper found |
| [PRJNA320912](#prjna320912) | 1 | No source paper found |

## PRJNA701455

[PRJNA701455](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA701455/) · Whole genome re-sequencing of spotted sea bass · 100 samples

**P1** · [Chen B, Zhou Z, Shi Y, Gong J, Li C, Zhou T, Li Y, Zhang D, Xu P (2023) Genome-wide evolutionary signatures of climate adaptation in spotted sea bass inhabiting different latitudinal regions. Evolutionary Applications 16:1029-1043](https://doi.org/10.1111/eva.13551)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "All genomic resequencing data of L. maculatus are openly available in the Sequence Read Archive database of the National Center for Biotechnology Information at https://www.ncbi.nlm.nih.gov/bioproject/PRJNA701455, NCBI BioProject Accession: SRP305917." [P1:Data availability statement]. The paper resequenced "100 spotted sea bass collected from 14 sites" with one 250-bp library each on HiSeq 4000 [P1:Methods]; the BioProject describes "100 L. maculatus samples collected from 14 continuous sites along the coastline of China" [BP(PRJNA701455)]. All 100 sheet samples match Table S2 one to one by name (DS1 = DS_1 etc.) and by base count: every run's SRA bases equal the row's clean bases, e.g. [RUN(SAMN17882350):bases="13352121300"] = DS_1 13.3521213 Gbp [P1:Table S2]. Site codes in the names and in the isolate field match Table S1, e.g. [R(SAMN17882449):isolate="ZS"]. Grants in the BioProject record (2019A1515010731, JCYJ20170818142601870, 20720190099/102/108) are those acknowledged by the paper [D2] [P1:Acknowledgements]. ENA lists HiSeq X Ten for the runs [D1:filereport_PRJNA701455.tsv instrument_model] where the paper says HiSeq 4000; the volumes settle the match

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Zhang et al. 2026, Mol Ecol Resour) reuses these data: "we further included WGS data of 100 wild accessions ... from the NCBI SRA database (PRJNA701455) (Chen et al. 2023)" [P3:Methods]

</details>

## PRJNA407434

[PRJNA407434](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA407434/) · Whole genome sequencing of the Chinese seabass (Lateolabrax maculatus) · 1 sample

**P2** · [Chen B, Li Y, Peng W, Zhou Z, Shi Y, Pu F, Luo X, Chen L, Xu P (2019) Chromosome-level assembly of the Chinese seabass (Lateolabrax maculatus) genome. Frontiers in Genetics 10:275](https://doi.org/10.3389/fgene.2019.00275)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

No data statement or accession in the paper's PMC text (sources.tsv P2); matched by independent details. One fish: "A wild adult female Chinese seabass was collected in the Xiamen Bay, Fujian, China and used to collect blood sample" [P2:Methods] = [R(SAMN07654063):sex="female"], [R(SAMN07654063):tissue="blood"], [R(SAMN07654063):ecotype="Xiamen Bay"]. Same institution and grants: BioProject owners "Shenzhen research institute" and "College of Ocean and Earth Sciences, Xiamen University", grants JCYJ20170818142601870 and 20720160110 [D2], the paper's affiliations and funding [P2:Funding]. Same design: HiSeq 2500, 2 x 150 bp paired reads [D1:SRX3189061 DESIGN_DESCRIPTION], one 250 bp and three mate-pair libraries [P2:Methods]; the 10 Kbp library's 11.66 Gb [P2:Data] equals sheet run [RUN(SAMN07654063):bases="11661148200"] and the 5 Kbp 19.69 Gb equals lib_03 (SRR6040931, not on the sheet) [D1:filereport_PRJNA407434.tsv base_count]. The project's RNA libraries are "a mixture of 12 tissues from one female fish" [D1:SRX3189181 DESIGN_DESCRIPTION], as the paper's "pooled cDNA library of 12 tissues from the fish which was used for whole genome sequencing" [P2:Methods]. Released 2018-09-15 [RUN(SAMN07654063):ReleaseDate="2018-09-15 00:03:00"], before the paper (2019-04). The project has eight WGS libraries for the paper's four insert sizes and lib_06 matches no stated volume; see calls.md (Source of PRJNA407434 and PRJNA506801)

</details>

<details>
<summary>Other candidates considered</summary>

10.3389/fgene.2019.01126 (full-length transcriptome, Front Genet 2019) and 10.3390/ijms252212098 (IJMS 2024) cite PRJNA407434 (Europe PMC hits); by title and abstract they are transcriptome studies, not the source of the WGS runs (not read in full); 10.1093/gigascience/giy114 (Shao et al. 2018) is a different genome project (PRJNA408177, a farmed fish from Yantai)

</details>

## PRJNA506801

[PRJNA506801](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA506801/) · High-throughput chromosome conformation capture of liver in Chinese Spotted Seabass (Lateolabrax maculatus) · 1 sample

**P2** · [Chen B, Li Y, Peng W, Zhou Z, Shi Y, Pu F, Luo X, Chen L, Xu P (2019) Chromosome-level assembly of the Chinese seabass (Lateolabrax maculatus) genome. Frontiers in Genetics 10:275](https://doi.org/10.3389/fgene.2019.00275)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

No accession in the paper's PMC text; matched by independent details. The paper's Hi-C used DNA "collected from muscle tissue, were snap frozen using liquid nitrogen for 30 min and then stored at −80°C" and was sequenced on HiSeq 2500, 2 x 150 bp [P2:Methods]: the record has [R(SAMN10473954):store_cond="snap frozen using liquid nitrogen for 30min then stored at -80"] and [R(SAMN10473954):tissue="Muscle"], the run is [RUN(SAMN10473954):LibraryName="LMHiCLibrary01"] on HiSeq 2500 with 300 bp per spot, 163.3 Gb raw against "159.54 Gb pair-end Hi-C reads" [P2:Data]. The experiment was submitted from the same SRA account (submitter namespace pda&#124;cbh524674418) as the genome fish's WGS libraries of PRJNA407434 and the paper's first author's later PRJNA701455 [D1:SRX5058818 SUBMITTER_ID] [D1:SRX3189061 SUBMITTER_ID]; the BioProject owner, Ocean University of China [D2], is a paper affiliation (Key Laboratory of Mariculture) [P2:Affiliations]. Released 2018-11-26 [RUN(SAMN10473954):ReleaseDate="2018-11-26 20:34:57"], before the paper. Discrepancy: the BioProject title says liver, the experiment, BioSample and paper say muscle. See calls.md (Source of PRJNA407434 and PRJNA506801)

</details>

<details>
<summary>Other candidates considered</summary>

10.1093/gigascience/giy114 (Shao et al. 2018) made Hi-C from blood on BGISEQ-500 under PRJNA408177, so not these data

</details>

## PRJNA625614

[PRJNA625614](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA625614/) · BSA analysis of Lateolabrax maculatus alkalinity resistance · 2 samples

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

No paper reporting these BSA pools was found. The project describes a bulked-segregant analysis of alkalinity resistance by Ocean University of China [BP(PRJNA625614)]; the experiments describe two pools of 24 juveniles each from "600 juveniles of a full-sib family" [D1:SRX8121108 DESIGN_DESCRIPTION]. The BioProject does not say the data are unpublished

</details>

<details>
<summary>Other candidates considered</summary>

10.1007/s10126-024-10405-w (Mar Biotechnol 2025, GWAS of alkalinity tolerance in 287 individuals by the same university; abstract and references only, paywalled) does not describe pooled BSA; 10.1016/j.ygeno.2025.111190 (genomic selection for alkalinity tolerance) and 10.3390/genes11111271 (Slc4 gene family) are other studies; 10.17504/protocols.io.bc7nizme (a QTL-seq protocol, 2020) names no species data or accession

</details>

## PRJNA320912

[PRJNA320912](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA320912/) · Lateolabrax maculatus Raw sequence reads · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

No paper describing this Shanghai Ocean University testis genome survey was found. The project states "The goal of this project is to identified Lateolabrax maculatus genome information using de novo assembly of NextGen sequences" [BP(PRJNA320912)]; the experiment design is "genome survey" [D1:SRX1766395 DESIGN_DESCRIPTION]; released 2017-11-30 [RUN(SAMN04959071):ReleaseDate="2017-11-30 00:00:15"]. The published L. maculatus assemblies found (giy114, fgene.2019.00275, s41597-024-02988-9) name other projects and fish. The BioProject does not say the data are unpublished

</details>

<details>
<summary>Other candidates considered</summary>

10.1093/gigascience/giy114 (YSFRI, PRJNA408177), 10.3389/fgene.2019.00275 (Xiamen University, P2) and 10.1038/s41597-024-02988-9 (YSFRI, P4) describe other fish and projects

</details>

## Other papers in the review

**P3** · [Zhang C, Liu C, Hua J, Wang H, Wang L, Zhang Y, Dong Y, Li H, Chen T, Yang X, Qi X, Wen H, Zhang K, Wang Q, Zhao Y, Li Y (2026) The pan-genome of 1107 spotted sea bass accessions reveals gene evolution patterns during domestication selection. Molecular Ecology Resources 26:e70180](https://doi.org/10.1111/1755-0998.70180)

**P4** · [Sun Z, Li S, Liu Y, Li W, Liu K, Cao X, Lin J, Wang H, Wang Q, Shao C (2024) Telomere-to-telomere gapless genome assembly of the Chinese sea bass (Lateolabrax maculatus). Scientific Data 11:175](https://doi.org/10.1038/s41597-024-02988-9)
