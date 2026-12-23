# *Monodon monoceros* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1026538](#prjna1026538) | 60 | de Greef E, Müller C, Thorstensen MJ, Ferguson SH, Watt CA, |
| [PRJNA520934 1](#prjna520934-1) | 1 | No source paper found |
| [PRJNA520934 2](#prjna520934-2) | 1 | No source paper found |
| [PRJNA508363](#prjna508363) | 1 | Westbury MV, Petersen B, Garde E, Heide-Jørgensen MP, Lorenz |
| [PRJNA925093](#prjna925093) | 1 | Bringloe TT, Parent GJ. 2023. Contrasting new and available |
| [PRJNA399349](#prjna399349) | 1 | Zoonomia Consortium. 2020. A comparative genomics multitool |

## PRJNA1026538

[PRJNA1026538](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1026538/) · Narwhal resequencing · 60 samples

**P1** · [de Greef E, Müller C, Thorstensen MJ, Ferguson SH, Watt CA, Marcoux M, Petersen SD, Garroway CJ. 2024. Unraveling the Genetic Legacy of Commercial Whaling and Population Dynamics in Arctic Bowhead Whales and Narwhals. Global Change Biology 30(10): e17528.](https://doi.org/10.1111/gcb.17528)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement of the author version P2 (bioRxiv preprint v2 of P1, same eight authors and study; P1 itself not obtained, Wiley bot check): [P2:Data accessibility statement] "Raw data are uploaded on NCBI BioProject PRJNA1026538 (narwhal) and BioProject PRJNA1026863 (bowhead whale)". Methods describe generating these data: [P2:Methods, Resequencing data] "Tissue samples were obtained from harvested narwhals (n = 62) [...] by Inuit subsistence hunters between 1982 and 2020 [...] samples were whole-genome sequenced with Illumina NovaSeq". All 60 sheet sample names appear in [P2:Table S2] (62 rows; ARRE_06_1164 and B95_51_BI are the two not on the sheet), and the submitter is [RUN(SAMN37748524):CenterName="UNIVERSITY OF MANITOBA"] (authors' institution). The BioProject text matches the study aim [BP(PRJNA1026538)] "population genomics and adaptation". Not checked: whether the published P1 tables differ from the preprint.

</details>

<details>
<summary>Other candidates considered</summary>

10.1086/738889 (de Greef et al. 2026, risk areas from future genetic adaptability in three Arctic whales): later paper by the same group, found by author search, not read; would at most reuse these data. 10.1111/mec.70521 (Orton et al. 2026): beluga, cites other BioProjects (PRJNA1182041, PRJNA1328577).

</details>

## PRJNA520934 1

[PRJNA520934](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA520934/) · Monodon monoceros isolate:NGI Genome sequencing and assembly · 1 sample · part of the project, assigned by sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links P5 [BP(PRJNA520934)] "PMID 36161960", which describes this specimen's assembly: [P5:SI Appendix, Genome sequencing and assembly of the narwhal] PacBio long reads "phased with FALCON-Phase, using previously generated Hi-C data" and "scaffolded in HiRise (v.2.1) using Dovetail Genomics Omni-C data"; its data availability lists PacBio CLR and Omni-C under PRJNA520934. It does not report generating the two sheet runs, a Dovetail Chicago library [RUN(SAMN10872456):LibraryName="CP-4190-Chic"] and a Dovetail Hi-C library [RUN(SAMN10872456):LibraryName="CP-6144-HiC"], which were released with the first NGI assembly [RUN(SAMN10872456):ReleaseDate="2019-05-02 13:54:24"] three years before P5. No paper describing the 2019 assembly or these libraries was found.

</details>

<details>
<summary>Other candidates considered</summary>

P5 (Damas et al. 2022 PNAS): uses the Hi-C data as "previously generated" and reports generating PacBio and Omni-C data, not these Chicago/Hi-C runs. P4 (Bringloe &amp; Parent 2023): reuse, "Publicly available RNAseq data and Hi-C data for [...] a male narwhal, were accessed through the Short Read Archive" [P4:Methods, Generation of read data].

</details>

## PRJNA520934 2

[PRJNA520934](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA520934/) · Monodon monoceros isolate:NGI Genome sequencing and assembly · 1 sample · part of the project, assigned by sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

The white narwhal run [RUN(SAMN29855413):LibraryName="F84331"] was submitted in 2022 [RUN(SAMN29855413):ReleaseDate="2022-11-02 07:36:00"] by [RUN(SAMN29855413):CenterName="NARWHAL INITIATIVE PROJECT"] into the NGI genome project. P5, the project's linked paper, predates the release and does not mention this animal. No paper on a white or albino narwhal genome was found. The BioProject does not say the data are unpublished, so the status is none found.

</details>

<details>
<summary>Other candidates considered</summary>

P5 (Damas et al. 2022 PNAS): earlier, covers only the reference specimen SAMN10872456.

</details>

## PRJNA508363

[PRJNA508363](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA508363/) · Monodon monoceros isolate:MVW Genome sequencing and assembly · 1 sample

**P3** · [Westbury MV, Petersen B, Garde E, Heide-Jørgensen MP, Lorenzen ED. 2019. Narwhal Genome Reveals Long-Term Low Genetic Diversity despite Current Large Abundance Size. iScience 15: 592-599.](https://doi.org/10.1016/j.isci.2019.03.023)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

[P3:Data and Software Availability] "The narwhal assembly and short reads are available under the GenBank BioProject ID PRJNA508363." The BioProject links the paper [BP(PRJNA508363)] "PMID 31054839". The sheet runs are two of P3's mate-pair libraries: [P3:Table S1] "Mate-pair 5kb 108,544,278" and "Mate-pair 10kb 100,789,266" reads equal [RUN(SAMN10519625):spots="108544278"] and [RUN(SAMN10519625):spots="100789266"]; [P3:Transparent methods] libraries built and sequenced at the UC Davis genome center on an Illumina HiSeq, matching [RUN(SAMN10519625):Model="Illumina HiSeq 2500"].

</details>

## PRJNA925093

[PRJNA925093](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA925093/) · Genome sequence of Beluga and Narwhal · 1 sample

**P4** · [Bringloe TT, Parent GJ. 2023. Contrasting new and available reference genomes to highlight uncertainties in assemblies and areas for future improvement: an example with monodontid species. BMC Genomics 24: 693.](https://doi.org/10.1186/s12864-023-09779-3)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

[P4:Availability of data and materials] "Raw DNA sequence reads and genome assembly accessions may be found under SRA Bioproject PRJNA925093." The BioProject links the paper [BP(PRJNA925093)] "PMID 37985969". [P4:Table S1] lists the narwhal "S_20_00708" with Illumina run SRR23640099, the sheet run [RUN(SAMN33394077):LibraryName="MPS123489629-A01"]; [P4:Methods, Generation of read data] "150 bp paired-end short reads on the Illumina NovaSeq6000 S4" matches [RUN(SAMN33394077):Model="Illumina NovaSeq 6000"].

</details>

## PRJNA399349

[PRJNA399349](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA399349/) · Monodon monoceros Genome sequencing and assembly · 1 sample

**P6** · [Zoonomia Consortium. 2020. A comparative genomics multitool for scientific discovery and conservation. Nature 587: 240-245.](https://doi.org/10.1038/s41586-020-2876-6)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

No data statement names PRJNA399349 or the run; P6 says assembly accessions are in its Supplementary Table 1 and "Sequence data and genome assemblies are available at https://www.ncbi.nlm.nih.gov/" [P6:Data availability]. Independent matches: (1) [P6:Supplementary Table 1] lists BioSample SAMN07678023 for Monodon monoceros, Set A (Discovar only), sequenced at the Broad Institute; (2) the provider there, Ocean Genome Legacy/Northeastern University, Dan Distel, equals [R(SAMN07678023):biomaterial provider="Dan Distel, Marine Science Center, Northeastern University &amp; Ocean Genome Legacy Foundation"]; (3) the run is a Broad library made for DISCOVAR [RUN(SAMN07678023):LibraryName="MonMon_BS03"] [RUN(SAMN07678023):CenterName="BROAD INSTITUTE"], ENA design "Standard Illumina PE library, &#126;450bp inserts, 2x250bp reads" [D1:SRX10914524 DESIGN_DESCRIPTION], matching [P6:Methods] PCR-free libraries from DNA sheared with the 400-bp programme, "sequenced on a single lane of the Illumina HiSeq2500 [...] 2×250-bp reads" [RUN(SAMN07678023):Model="Illumina HiSeq 2500"]; (4) yield [RUN(SAMN07678023):spots="160054900"] read pairs (320 million reads) is within P6's "mean 375 million (s.d. = 125 million) reads per sample". The run was released after the paper [RUN(SAMN07678023):ReleaseDate="2021-05-18 02:45:25"], as deposition of the raw reads, not new sequencing.

</details>

## Other papers in the review

**P2** · [de Greef E, Müller C, Thorstensen MJ, Ferguson SH, Watt CA, Marcoux M, Petersen SD, Garroway CJ. 2024. Unraveling the genetic legacy of commercial whaling in bowhead whales and narwhals. bioRxiv 2024.01.04.574243 (v2), preprint of P1.](https://doi.org/10.1101/2024.01.04.574243)

**P5** · [Damas J, Corbo M, Kim J, Turner-Maier J, Farré M, Larkin DM, Ryder OA, Steiner C, Houck ML, Hall S, Shiue L, Thomas S, Swale T, Daly M, Korlach J, Uliano-Silva M, Mazzoni CJ, Birren BW, Genereux DP, Johnson J, Lindblad-Toh K, Karlsson EK, Nweeia MT, Johnson RN, Zoonomia Consortium, Lewin HA. 2022. Evolution of the ancestral mammalian karyotype and syntenic regions. PNAS 119(40): e2209139119.](https://doi.org/10.1073/pnas.2209139119)
