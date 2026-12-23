# *Eublepharis macularius* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1225496](#prjna1225496) | 14 | Beaudier P, Ullate-Agote A, Tzika AC. 2026. Candidate genes |
| [PRJNA339626](#prjna339626) | 1 | Xiong Z, Li F, Li Q, Zhou L, Gamble T, Zheng J, Kui L, Li C, |
| [PRJNA730084](#prjna730084) | 7 | Guo L, Bloom J, Sykes S, Huang E, Kashif Z, Pham E, Ho K, Al |
| [PRJNA983248](#prjna983248) | 4 | Ullate-Agote A, Tzika AC. 2024. The dynamic behavior of chro |

## PRJNA1225496

[PRJNA1225496](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1225496/) · Homozygous and Heterozygous Hypomelanistic leopard gecko blood DNA-Seq · 14 samples

**P4** · [Beaudier P, Ullate-Agote A, Tzika AC. 2026. Candidate genes underlying hypomelanistic morphs in squamate reptiles. Genetics 232:iyaf236](https://doi.org/10.1093/genetics/iyaf236)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

[P4:Data availability] 'Hypome1, Hypome2, and Hypome3 leopard gecko genomic sequencing PRJNA1225496 and RNA-Seq GSE289890.' P4 describes generating these libraries: [P4:Methods, Genomic DNA next-generation sequencing] 'Genomic DNA was extracted from the parents and the offspring ... The TruSeq DNA PCR-free libraries were sequenced using an Illumina HiSeqX instrument producing 150 bp paired-end reads.' All 14 sheet libraries appear by name in [P4:Supplementary File 2, Supplementary Table 1] with total reads equal to the SRA spots, e.g. Tremp_parent_Hom 178,106,825 [RUN(SAMN46889285):spots="178106825"] and Bell_offspring_Hom 206,029,958 [RUN(SAMN46889298):spots="206029958"]. [BP(PRJNA1225496)] describes the same crosses. Discrepancy: the BioProject lists 'two parents' per cross, while the P4 table pools 3 or 4 females in one parental library for each cross (DEC5).

</details>

## PRJNA339626

[PRJNA339626](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA339626/) · Eublepharis macularius Genome sequencing and assembly · 1 sample

**P1** · [Xiong Z, Li F, Li Q, Zhou L, Gamble T, Zheng J, Kui L, Li C, Li S, Yang H, Zhang G. 2016. Draft genome of the leopard gecko, Eublepharis macularius. GigaScience 5:47](https://doi.org/10.1186/s13742-016-0151-4)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

[P1:Availability of supporting data] 'Raw sequencing reads have been deposited in the SRA (Sequence Read Archive) database under SRA ID SRA451060 and Bioproject ID PRJNA339626.' [BP(PRJNA339626)] links PMID 27784328, which is P1. P1 generated the data: [P1:Data description, Sample collection and sequencing] seven libraries with insert sizes 170 bp to 20 kb from TG1477 [R(SAMN05601430):name="TG1477"]. The sheet uses the 170, 500 and 800 bp libraries only; the 800 bp library's two sheet runs total 27.84 Gb, the figure in P1 Table 1. P1 says HiSeq 2000 where SRA gives [RUN(SAMN05601430):Model="Illumina Genome Analyzer II"]; this does not affect the attribution.

</details>

## PRJNA730084

[PRJNA730084](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA730084/) · Genome sequencing to identify Lemon Frost mutation in Leopard Geckos · 7 samples

**P2** · [Guo L, Bloom J, Sykes S, Huang E, Kashif Z, Pham E, Ho K, Alcaraz A, Xiao XG, Duarte-Vogel S, Kruglyak L. 2021. Genetics of white color and iridophoroma in “Lemon Frost” leopard geckos. PLoS Genetics 17:e1009580](https://doi.org/10.1371/journal.pgen.1009580)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

[P2:Data Availability] 'All sequencing data is available from the NCBI SRA database (accession number PRJNA730084).' P2 generated all seven sheet data sets: Mr. Frosty and the three pools ([P2:Methods, Homozygosity mapping] 'Pooled animals and Mr. Frosty were sequenced to &#126;30x coverage'), the RAD-seq of 188 pedigree animals ([P2:Results, Linkage and association analysis in a breeding pedigree]) and the skin RNA-seq ([P2:Methods, Transcriptome sequencing]). Run names and ENA experiment titles match these descriptions [D2]. P2's '&#126;30x' is approximate: sheet runs give [RUN(SAMN19217404):bases="117975017100"] for Mr. Frosty, about 50x of a 2.2 Gb genome before filtering.

</details>

<details>
<summary>Other candidates considered</summary>

P7 (Hastings et al. 2026, BMC Biology, doi 10.1186/s12915-026-02661-0): reuse; it reanalyses the P2 pools ('Germline variants from the current study and Guo et al.') and deposits its own data under PRJNA1339012. doi 10.1152/physiolgenomics.00015.2023 (Physiological Genomics 2023, 'Genetics and biology of coloration in reptiles: the curious case of the Lemon Frost geckos', from Crossref metadata): a review, not read in full, not a data source.

</details>

## PRJNA983248

[PRJNA983248](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA983248/) · Whole genome sequencing for Mack Super Snow leopard gecko mapping · 4 samples

**P3** · [Ullate-Agote A, Tzika AC. 2024. The dynamic behavior of chromatophores marks the transition from bands to spots in leopard geckos. PNAS 121:e2400486121](https://doi.org/10.1073/pnas.2400486121)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

[P3:Data, Materials, and Software Availability] "DNA sequences' data have been deposited in NCBI and GEO (PRJNA983248 (27) and GSE264342 (44))." P3 generated the four libraries: [P3:Materials and Methods, Crosses and Deep Sequencing of MSS Individuals] 'We prepared and sequenced separately three pools of DNA samples from: i) 12 mss/mss offspring, ii) 14 mss/+ offspring, and iii) the two parental females in equimolar concentrations, as well as the parental male.' [P3:SI Appendix, Table S1] total reads equal the SRA spots, e.g. male 199,699,441 [RUN(SAMN35723121):spots="199699441"] and females 189,344,321 [RUN(SAMN35723122):spots="189344321"]. The BioProject was submitted by the first author's later institute, [RUN(SAMN35723121):CenterName="CENTER FOR APPLIED MEDICAL RESEARCH"], which P3 gives as A. Ullate-Agote's present address.

</details>

## Other papers in the review

**P5** · [Pinto BJ, Gamble T, Smith CH, Keating SE, Havird JC, Chiari Y. 2023. The revised reference genome of the leopard gecko (Eublepharis macularius) provides insight into the considerations of genome phasing and assembly. Journal of Heredity 114:513-520](https://doi.org/10.1093/jhered/esad016)

**P6** · [Pinto BJ, Gamble T, Smith CH, Keating SE, Havird JC, Chiari Y. 2023. The revised reference genome of the leopard gecko (Eublepharis macularius) provides insight into the considerations of genome phasing and assembly. bioRxiv preprint 2023.01.20.523807 (author version of P5)](https://doi.org/10.1101/2023.01.20.523807)

**P7** · [Hastings et al. 2026. Dissecting cancer in a non-mammalian model: genomic insights from lemon frost geckos. BMC Biology](https://doi.org/10.1186/s12915-026-02661-0)
