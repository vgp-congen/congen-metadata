# *Salvelinus alpinus* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB62707](#prjeb62707) | 22 | Saha A, Kurland S, Kutschera VE, Díez-del-Molino D, et al. 2 |
| [PRJNA1031558](#prjna1031558) | 58 | Dallaire X, Normandeau E, Brazier T, Harris L, et al. 2025. |
| [PRJNA516628](#prjna516628) | 3 | Christensen KA, Rondeau EB, Minkley DR, Leong JS, et al. 201 |
| [PRJNA803600](#prjna803600) | 21 | Pappas F, Johnsson M, Andersson G, Debes PV, et al. 2025. Sp |
| [PRJNA808978](#prjna808978) | 11 | No source paper found |
| [PRJNA860083](#prjna860083) | 26 | Pappas F, Kurta K, Vanhala T, Jeuthe H, et al. 2023. Whole-g |
| [PRJNA946925](#prjna946925) | 7 | Kurta K, Jeuthe H, Naboulsi R, de Koning DJ, et al. 2023. Se |

## PRJEB62707

[PRJEB62707](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB62707/) · Conservation genomics of Arctic charr · 22 samples

**P1** · [Saha A, Kurland S, Kutschera VE, Díez-del-Molino D, et al. 2024. Monitoring genome-wide diversity over contemporary time with new indicators applied to Arctic charr populations. Conservation Genetics 25:513–531](https://doi.org/10.1007/s10592-023-01586-3)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Data availability: "Illumina raw sequences from this study have been deposited in the European Nucleotide Archive (ENA) at EMBL-EBI under project accession number PRJEB62707" [P1:Data availability]. P1 describes generating these data: muscle from 10 fish per lake and decade (Ånnsjön, Lilla Stensjön, Lilla Bävervattnet; 1970s and 2017-2018), TruSeq PCR-free libraries, NovaSeq 6000 S2, 2 x 150 bp, "Each individual was sequenced in two lanes" [P1:Material and methods]. The ESM "bam stats" sheet lists each sample ID used as the BioSample name (e.g. P13257_144, P9721_142) with its lake, year and sequenced bases [P1:ESM bam stats]; all 22 sheet samples appear there, and sheet bases are a constant 1.12x (P13257 batch) or 1.16x (P9721 batch) of the ESM sequenced bases (papers_notes.md). The BioProject description matches the paper ("three landlocked populations inhabiting protected alpine lakes in central Sweden over four decades") [BP(PRJEB62707)].

</details>

<details>
<summary>Other candidates considered</summary>

P2 (Dallaire et al. 2025) reuses these runs as a Swedish outgroup: "raw sequences (PRJEB62707) from a landlocked population in an inland lake of Sweden (Lilla Stensjön) (Saha et al." [P2:Material and Methods] - reuse. 10.1111/mec.70085 (Kurta et al. 2025, Icelandic and Norwegian morphs, PRJNA1175689) surfaced in topic searches only.

</details>

## PRJNA1031558

[PRJNA1031558](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1031558/) · low-coverage Whole Genome Sequencing of Salvelinus alpinus · 58 samples

**P2** · [Dallaire X, Normandeau E, Brazier T, Harris L, et al. 2025. Leveraging whole genomes, mitochondrial DNA and haploblocks to decipher complex demographic histories: an example from a broadly admixed Arctic fish. Molecular Ecology 34:e17772](https://doi.org/10.1111/mec.17772)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 Data Availability Statement: "All Salvelinus alpinus raw sequencing data analysed in this manuscript is available on Short Read Archive as part of projects PRJNA1031558 (Canada and Greenland) and PRJEB62707 (Sweden)." [P2:Data Availability Statement]. P2 generated the data: adipose fins of anadromous Arctic Char "collected at the mouth of rivers across Arctic Canada and Western Greenland between 2007 and 2023", Nextera libraries, NovaSeq 6000 PE150; "For the medium-coverage dataset, we selected 100 random samples in five populations (20 per population) and repeated sequencing on five lanes" [P2:Material and Methods]; the five 8x populations are COP, SAT, ISU, KGJ and TJL [P2:Supinfo Figure S1]. The 54 sheet samples titled "depth = 6X" come from exactly these five sites (COP, SAT, ISU, KGJ, and IPI/SPI = TJL) [R(SAMN47767024):title="lcWGS data for Salvelinus alpinus (depth = 6X)"]; the four "depth = 2X" samples (ISU and SAM) belong to the 2x dataset. All 58 sheet runs were first released in April 2025 (D2). The BioProject record links P4 [BP(PRJNA1031558)], which deposited an earlier batch (see rejected).

</details>

<details>
<summary>Other candidates considered</summary>

P4 (Dallaire et al. 2023) deposited new Arctic Char lcWGS in this project ("All new genetic data have been deposited on Short Read Archive for Arctic Char (PRJNA1031558)" [P4:Data Availability]) for 520 fish at 1.65x from 16 sites; those runs were first released in October 2023 (D2), whereas every sheet run was first released in April 2025 and the medium-coverage resequencing is described only in P2, so P4 is not the source of these runs. P3 (Dallaire et al. 2026) is a reanalysis: "We reanalysed sequencing data from 1016 Arctic Char from 30 Canadian populations (Table S1), published in Dallaire et al. (2025) (SRA project: PRJNA1031558)" [P3:Methodology] - reuse. 10.1111/1755-0998.14040 (Beemelmanns et al. 2025, SNP panels from lcWGS) surfaced in topic searches and was not read; it did not cite PRJNA1031558 in Europe PMC.

</details>

## PRJNA516628

[PRJNA516628](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA516628/) · Whole genome resequencing of Nauyuk Lake and Tree River hybrids. · 3 samples

**P8** · [Christensen KA, Rondeau EB, Minkley DR, Leong JS, et al. 2018. The Arctic charr (Salvelinus alpinus) genome and transcriptome assembly. PLoS ONE 13:e0204076 (retracted 2021, see P10)](https://doi.org/10.1371/journal.pone.0204076)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

No data statement names this project; P8 lists only GCF_002910315.2, SRP101753 and SRS2043860-SRS2043871 [P8:Data Availability]. P8 describes generating whole-genome resequencing of exactly this design: "Two Tree River (Tree River: TR, Nauyuk Lake: NL), two hybrid individuals (between a TR male and NL female), and four crosses (of various mating strategies: (TRm x (TRm x NLf)f)m x (TRm xNLf)f, NLm x ((TRm x NLf)m x TRf)f, (TRm x NLf)m x NLf, TRm x ((TRm x NLf)m x TRf)f) ... were sampled ... These fish were obtained from and reared at Icy Waters Limited (Whitehorse, Canada) ... Each library was sequenced on one lane of Illumina HiSeq2500" [P8:Materials and methods]. The project has eight HiSeq 2500 runs, one per fish (D3), released 2019-01-23 [RUN(SAMN10792173):ReleaseDate], described as resequencing of "Nauyuk Lake and Tree River hybrids" from Icy Waters [BP(PRJNA516628)]; the sheet records carry the same cross notation, e.g. [R(SAMN10792177):breeding_history="(TRm x (TRm x NLf)f)m x (TRm x NLf)f"] and [R(SAMN10792173):breeding_history="TRm x TRf"], provider [R(SAMN10792173):biomaterial provider="Icy Waters Arctic Charr"], and University of Victoria submitter (P8 authors are from the Koop laboratory, Victoria). P9 cites P8 as its reference 17 for these same "eight hybrid fish ... each sequenced on one lane of an Illumina HiSeq2500" [P9:Materials and methods]. P8 was retracted because its genome specimen was probably Dolly Varden (P10); the retraction does not concern the resequenced Icy Waters fish. See calls.md "Source of PRJNA516628".

</details>

<details>
<summary>Other candidates considered</summary>

P9 (Nugent et al. 2019) used these sequences for SNP discovery and cites P8 [17] for them - reuse; its data statement says "All relevant data are within the manuscript and its Supporting Information files". P10 is the retraction notice of P8, not a data source.

</details>

## PRJNA803600

[PRJNA803600](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA803600/) · Genome-wide methylation in Arctic charr · 21 samples

**P6** · [Pappas F, Johnsson M, Andersson G, Debes PV, et al. 2025. Sperm DNA methylation landscape and its links to male fertility in a non-model teleost using EM-seq. Heredity 134:293–305](https://doi.org/10.1038/s41437-025-00756-y)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P6 Data availability: "The sequenced reads were deposited in the National Centre for Biotechnology Information repository as fastq files under project ID PRJNA803600." [P6:Data availability]. P6 generated these EM-seq libraries from milt of 8th-generation Swedish breeding-programme males: "Library preparation was performed using the NEBNext Enzymatic Methyl-seq kit ... Overall, 48 EM-seq libraries were constructed" [P6:Materials and methods]; its Table S1 lists sample IDs with BioSample accessions [P6:Table S1]. Every sheet experiment of this project has design description "EM-seq" [D8:SRX14048074 DESIGN_DESCRIPTION].

</details>

## PRJNA808978

[PRJNA808978](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA808978/) · Population Genomics of Arctic Charr · 11 samples

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

No paper found that generated these runs. The project is described as "The project aimed at determining the genetic drivers of rapid diversification in five putatively independent divergences of Arctic charr" [BP(PRJNA808978)], submitted by the University of Glasgow; the 11 sheet samples are Loch Dughaill fish with recorded benthic or pelagic ecotype [R(SAMN26135495):description="Loch Dughaill"] [R(SAMN26135495):ecotype="benthic"]. The runs were first released on 2025-12-31 [RUN(SAMN26135495):ReleaseDate], so a paper may still be in preparation; the BioProject does not say the data are unpublished, so the status is "none found".

</details>

<details>
<summary>Other candidates considered</summary>

P11 (Jacobs et al. 2020) samples Loch Dughaill benthic and pelagic charr but uses ddRAD (PRJNA607173) and RNA-seq (PRJNA551374), not these WGS runs. P12 (Fenton et al. 2025) uses ddRAD (PRJNA1061680, PRJNA607173). P13 (Fenton et al. 2025 preprint) is a 24,878-SNP genome-wide SNP dataset, not WGS (abstract only; full text not obtained). 10.1111/mec.17305 (Fenton et al. 2024, Mol Ecol) surfaced in searches, not obtained, no indication of WGS of this project.

</details>

## PRJNA860083

[PRJNA860083](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA860083/) · Signatures of selection in Nordic Arctic charr using WGS · 26 samples

**P5** · [Pappas F, Kurta K, Vanhala T, Jeuthe H, et al. 2023. Whole-genome re-sequencing provides key genomic insights in farmed Arctic charr (Salvelinus alpinus) populations of anadromous and landlocked origin from Scandinavia. Evolutionary Applications 16:797–813](https://doi.org/10.1111/eva.13537)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P5 Data availability: "Sequenced reads in the form of fastq files were deposited to the National Centre for Biotechnology Information (NCBI) repository and are publicly available under the project ID PRJNA860083." [P5:Data Availability Statement]. P5 generated the data: fin clips of 48 broodfish (24 Swedish breeding programme, 24 Norwegian commercial farm), TruSeq DNA PCR-free libraries, NovaSeq 6000 2 x 150 [P5:Materials and methods]. Every project experiment has design description "TruSeq DNA PCR free" [D8:SRX16342064 DESIGN_DESCRIPTION]; record names encode population, year class and sex (e.g. [R(SAMN29827581):name="13-f-174"], [R(SAMN29827606):name="N-f-22"]) and the paper lists the same IDs (S13.f.174) in its Table S3 [P5:Table S3].

</details>

## PRJNA946925

[PRJNA946925](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA946925/) · Salvelinus alpinus breed:Arctic Superior Raw sequence reads · 7 samples

**P7** · [Kurta K, Jeuthe H, Naboulsi R, de Koning DJ, et al. 2023. Seasonal and age-related changes in sperm quality of farmed arctic charr (Salvelinus alpinus). BMC Genomics 24:519](https://doi.org/10.1186/s12864-023-09614-9)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P7 Data Availability: "Sequenced reads in the form of fastq files were deposited to the National Centre for Biotechnology Information (NCBI) repository and are publicly available under the project ID PRJNA946925" [P7:Data Availability]. P7 generated the data: WGS of 16 males from the 8th generation of the Swedish breeding programme with high or variable sperm quality, TruSeq DNA PCR-free, NovaSeq 6000 2 x 150 [P7:Materials and methods]. Every sheet experiment has design description "TruSeq DNA PCR free" [D8:SRX19754112 DESIGN_DESCRIPTION].

</details>

## Other papers in the review

**P3** · [Dallaire X, Beemelmanns A, Harris L, Gallagher C, et al. 2026. Conservation units for anadromous Arctic char (Salvelinus alpinus) in the Canadian Arctic informed by genetic structure, population connectivity and adaptive genomic variation. Evolutionary Applications 19:e70259](https://doi.org/10.1111/eva.70259)

**P4** · [Dallaire X, Bouchard R, Hénault P, Ulmo-Diaz G, et al. 2023. Widespread deviant patterns of heterozygosity in whole-genome sequencing due to autopolyploidy, repeated elements, and duplication. Genome Biology and Evolution 15:evad229](https://doi.org/10.1093/gbe/evad229)

**P9** · [Nugent CM, Leong JS, Christensen KA, Rondeau EB, et al. 2019. Design and characterization of an 87k SNP genotyping array for Arctic charr (Salvelinus alpinus). PLoS ONE 14:e0215008](https://doi.org/10.1371/journal.pone.0215008)

**P10** · [Christensen KA, Rondeau EB, Minkley DR, Leong JS, et al. 2021. Retraction: The Arctic charr (Salvelinus alpinus) genome and transcriptome assembly. PLoS ONE 16:e0247083](https://doi.org/10.1371/journal.pone.0247083)

**P11** · [Jacobs A, Carruthers M, Yurchenko A, Gordeeva NV, et al. 2020. Parallelism in eco-morphology and gene expression despite variable evolutionary and genomic backgrounds in a Holarctic fish. PLoS Genetics 16:e1008658](https://doi.org/10.1371/journal.pgen.1008658)

**P12** · [Fenton S, Bean CW, Martin SAM, Poultney G, et al. 2025. Defining conservation units in a highly diverse species: a case on Arctic charr. Evolutionary Applications 19:e70190](https://doi.org/10.1111/eva.70190)

**P13** · [Fenton S, Bean CW, Elmer KR, Adams CE. 2025. The historical patterns that have shaped contemporary genetic differentiation across populations of Arctic charr in Scotland. bioRxiv 2025.10.07.680933 (published in Biological Journal of the Linnean Society, doi 10.1093/biolinnean/blag007)](https://doi.org/10.1101/2025.10.07.680933)
