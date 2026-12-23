# *Scophthalmus maximus* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB11743](#prjeb11743) | 1 | Figueras A, Robledo D, Corvelo A, Hermida M, Pereiro P, Rubi |
| [PRJNA542243](#prjna542243) | 2 | Xu X-W, Shao C-W, Xu H, Zhou Q, You F, Wang N, Li W-L, Li M, |
| [PRJNA649485](#prjna649485) | 11 | Martínez P, Robledo D, Taboada X, Blanco A, Moser M, Maroso |
| [PRJNA792617](#prjna792617) | 1 | Xu X-W, Zheng W, Meng Z, Xu W, Liu Y, Chen S 2022. Identific |

## PRJEB11743

[PRJEB11743](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB11743/) · WHOLE GENOME SEQUENCING OF TURBOT: A FISH ADAPTED TO DEMERSAL LIFE · 1 sample

**P1** · [Figueras A, Robledo D, Corvelo A, Hermida M, Pereiro P, Rubiolo JA, et al. (31 authors, last Martínez P) 2016. Whole genome sequencing of turbot (Scophthalmus maximus; Pleuronectiformes): a fish adapted to demersal life. DNA Research 23(3):181-192](https://doi.org/10.1093/dnares/dsw007)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Data availability: "Sequencing data are available in the ENA with the following study accession: PRJEB11743." [P1:Data availability]. The paper reports generating them: "We sequenced the turbot genome using a whole genome shotgun approach ... two PE libraries, two MP libraries and a fosmid-end library" [P1:Results, Genome sequencing and assembly], with PE inserts of "480-770 bp and 220-430 bp" run "on the GAIIx platform in 2x151 bp" [P1:Supplementary File 1, Supplementary Methods]; SSPACE used "library insert sizes ... 215 and 480" [P1:Supplementary File 1]. The seven sheet runs of SMAX1 are GAIIx paired runs of libraries 042C ([RUN(SAMEA3673148):InsertSize="215"]) and 198C ([RUN(SAMEA3673148):InsertSize="479"]) from [RUN(SAMEA3673148):CenterName="CENTRO NACIONAL DE ANÁLISIS GENÓMICO"] (CNAG, a P1 affiliation), released 2016-01-11, as P1 appeared (received 2015-10-05). The BioProject title equals the paper's subject [BP(PRJEB11743)].

</details>

<details>
<summary>Other candidates considered</summary>

10.3390/ijms17020243 (Robledo et al. 2016, Int J Mol Sci): uses the assembly as a mapping reference ("European Nucleotide Archive (ENA) project: PRJEB11743"), reuse. 10.1038/s41598-021-01062-3 (Sci Rep 2021, upper temperature tolerance QTL): uses the genome as reference for SLAF design, reuse; its own data are PRJNA607371.

</details>

## PRJNA542243

[PRJNA542243](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA542243/) · Draft genomes of female and male turbot (Scophthalmus maximus) · 2 samples

**P2** · [Xu X-W, Shao C-W, Xu H, Zhou Q, You F, Wang N, Li W-L, Li M, Chen S-L 2020. Draft genomes of female and male turbot Scophthalmus maximus. Scientific Data 7:90](https://doi.org/10.1038/s41597-020-0426-6)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 Data Records: "The genomic sequence data have been deposited to NCBI Sequence Read Archive (SRA) with the accession number SRP197491" [P2:Data Records]; SRP197491 is the SRA study of every run of PRJNA542243 in the ENA run report [D1:filereport_PRJNA542243.tsv]. P2 reports generating them from "One female (ZW) and one male (ZZ) adult turbot" [P2:Methods, Turbot samples and genome sequencing]. Sample match: female [RUN(SAMN11618026):LibraryName="170"] has [RUN(SAMN11618026):bases="20332076488"], equal to P2 Table 1 female 170 bp raw data 20.33 Gb; male [RUN(SAMN11618027):LibraryName="DLP-2k"] has [RUN(SAMN11618027):bases="16837811700"], equal to Table 1 male 2 kb raw data 16.84 Gb [P2:Table 1]. Platforms match (female HiSeq 2000, male HiSeq 4000) and the submitter is [RUN(SAMN11618026):CenterName="YELLOW SEA FISHERIES RESEARCH INSTITUTE"], the authors' institute. Runs released 2019-05-10, P2 received 2019-07-19.

</details>

## PRJNA649485

[PRJNA649485](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA649485/) · Chromosome differentiaion between Z and W potentially involved in sex determination in turbot · 11 samples

**P3** · [Martínez P, Robledo D, Taboada X, Blanco A, Moser M, Maroso F, Hermida M, Gómez-Tato A, Álvarez-Blázquez B, Cabaleiro S, Piferrer F, Bouza C, Lien S, Viñas AM 2021. A genome-wide association study, supported by a new chromosome-level genome assembly, suggests sox2 as a main driver of the undifferentiatiated ZZ/ZW sex determination of turbot (Scophthalmus maximus). Genomics 113(4):1705-1718](https://doi.org/10.1016/j.ygeno.2021.04.007)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 full text not obtained (sources.tsv); the link rests on its abstract [D4] and the project record. The BioProject describes one study with three parts: "we resequenced five males (ZZ: M1, M2, M3, M4, M5) and five WW females (F1, F2, F3, F4, F5) (WW) using an Illumina 150 bp pair end sequencing approach taking the new turbot genome as reference", a Nanopore reassembly from one ZZ male and one WW female, and 2bRAD genotyping of "1181 fishes pertaining to 36 full-sib families" for GWAS [BP(PRJNA649485)]. P3's abstract reports the same design: "a new long-read turbot genome assembly", "A genome wide association study (GWAS) identified a &#126; 6.8 Mb region ... in 69.4% of the 36 families analyzed" and "A single SNP showed consistent differences between Z and W chromosomes" [D4]. Same institution (BioProject owner University of Santiago de Compostela; P3 authors Martínez, Robledo, Bouza et al.) and timing (sheet BioSamples public 2020-07-29 and 2020-08-26; P3 published April 2021). P5 (same senior author) cites the long-read assembly GCA_013347765.1 to P3 (its reference 27) [P5:Methods]. The sheet runs are the ten individual libraries [RUN(SAMN15907216):LibraryName="TurbotUSC-M1"] ... [RUN(SAMN15907225):LibraryName="TurbotUSC-F5"] (HiSeq 2500) and their merged copy [RUN(SAMN15667284):LibraryName="USC-Turbot-SR"], whose bases equal the sum of the ten [D1:filereport_PRJNA649485.tsv]. Unverified: that P3's methods describe these resequenced fish and their accession. P5 also claims these data (see rejected); both papers are by the same group. See calls.md, BioProject sources.

</details>

<details>
<summary>Other candidates considered</summary>

P5 (Andersen et al. 2023, Sci Rep): its data statement reads "Resequencing data of five males and five females are available at NCBI databases BioProject PRJNA649485 ..., accession number SRX8843737" [P5:Data availability] and its Methods describe ten fish "re-sequenced using 150 bp PE reads on an Illumina NovaSeq 6000 System to 20 × coverage" [P5:Methods]. Not taken as the source: the runs were deposited in July-August 2020, more than two years before P5 was received (2022-11-02); the runs are HiSeq 2500 [RUN(SAMN15907216):Model="Illumina HiSeq 2500"], not NovaSeq 6000; and the BioProject text is the P3 study plan. P5 is a later use of the same data by the same group and is cited for the fish's origin.

</details>

## PRJNA792617

[PRJNA792617](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA792617/) · Identification of stress-related genes by co-expression network analysis based on the improved turbot genome · 1 sample

**P4** · [Xu X-W, Zheng W, Meng Z, Xu W, Liu Y, Chen S 2022. Identification of stress-related genes by co-expression network analysis based on the improved turbot genome. Scientific Data 9:374](https://doi.org/10.1038/s41597-022-01458-4)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 Data Records: "The raw data, including Illumina and PacBio sequencing data of the whole genome, was submitted to the NCBI SRA with accession number SRP352610" [P4:Data Records]; SRP352610 is the SRA study of PRJNA792617 [D1:filereport_PRJNA792617.tsv]. P4 reports generating them: an Illumina "pair-end (PE) library with 350 bp insert size ... sequenced using the Illumina HiSeq 4000 platform", "51.80 Gb raw reads" [P4:Methods], from "a super-female (WW) turbot". The sheet run [RUN(SAMN24443466):LibraryName="turbot_illumina"] has [RUN(SAMN24443466):bases="51819111900"] on [RUN(SAMN24443466):Model="Illumina HiSeq 4000"], matching P4 Table 1 (51.80 Gb). The BioProject title equals P4's title [BP(PRJNA792617)].

</details>

## Other papers in the review

**P5** · [Andersen Ø, Rubiolo JA, Pirolli D, Aramburu O, Pampín M, Righino B, Robledo D, Bouza C, De Rosa MC, Martínez P 2023. Non-synonymous variation and protein structure of candidate genes associated with selection in farm and wild populations of turbot (Scophthalmus maximus). Scientific Reports 13:3019](https://doi.org/10.1038/s41598-023-29826-z)
