# *Sus scrofa domesticus* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB71922](#prjeb71922) | 3 | No source paper found |
| [PRJNA531381](#prjna531381) | 3 | Ma et al. 2022, Molecular Ecology Resources |
| [PRJNA754250](#prjna754250) | 2 | Liu et al. 2024 |
| [PRJEB51909](#prjeb51909) | 1 | Boitard et al. 2023, Genetics Selection Evolution |
| [PRJEB39374](#prjeb39374) | 1 | Noskova et al. 2021, BMC Genomics |
| [PRJNA238851](#prjna238851) | 1 | Wang et al. 2015, Molecular Ecology Resources |
| [PRJNA418771](#prjna418771) | 1 | D'Alessandro et al. 2019, Genetics and Molecular Biology |
| [PRJNA842867](#prjna842867) | 1 | Ding et al. 2023, Communications Biology |
| [PRJNA1147173](#prjna1147173) | 1 | Du et al. 2024, Scientific Data |

## PRJEB71922

[PRJEB71922](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB71922/) · Cross_species_Colonies_WGS_LCMB · 3 samples

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

Wellcome Sanger Institute project: "Exploration of the somatic mutational landscape of blood in samples collected from different mammalian species. The study utilizes colonies grown from haematopoietic cells which will be sequenced via WGS-LCMB." [BP(PRJEB71922)]. The study (ERP156709) holds 380 runs of 320 samples across species [D3]; the three sheet samples are blood colonies of two pig subjects (KPIGD0005b, SSCRD0032b) released September-October 2025 [RUN(SAMEA115710963):ReleaseDate] [RUN(SAMEA115711046):ReleaseDate]. No publication or preprint naming the project, study, runs or the cross-species blood-colony design was found; the BioProject lists none [D4]. The project text does not say the data are unpublished, so the status is none found.

</details>

<details>
<summary>Other candidates considered</summary>

10.1038/s41586-025-08625-8 (Sanger haematopoiesis study in mouse only; not these data); 10.1371/journal.pbio.3003799 (review of mutation rates across species; no pig or blood-colony data)

</details>

## PRJNA531381

[PRJNA531381](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA531381/) · Sus scrofa domesticus breed:Ningxiang Genome sequencing and assembly · 3 samples

**P2** · [Ma H, Jiang J, He J, Liu H, Han L, Gong Y, et al. (2022) Long-read assembly of the Chinese indigenous Ningxiang pig genome and identification of genetic variations in fat metabolism among different breeds. Molecular Ecology Resources 22(4):1508-1520](https://doi.org/10.1111/1755-0998.13550)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

No data statement could be read (P2 not obtained). Independent details agree: (1) the project describes "the most contiguous Chinese local pig genome so far, with extensive investigation of unreported and Asian specific SV" [BP(PRJNA531381)], matching P2's title and abstract ("we report the sequencing and assembly of a highly contiguous Ningxiang pig genome"; "a set of Asian-specific SVs and SNPs") [D2]; (2) submitter and authors coincide: the BioSamples give INSDC center Hunan Agricultural university [R(SAMN22234328):INSDC center name="Hunan Agricultural university"] and P2's authors are at the College of Animal Science and Technology, Hunan Agricultural University, Changsha [D2]; (3) study design: P2 analysed "SNPs identified from whole genome resequencing data of 73 Chinese pigs, representing 17 geographically isolated breeds" [D2], and the project's resequencing submission SRA1199155 holds 56 WGS runs, seven animals for each of eight Chinese breeds (Daweizi, Debao, Hechuan, Ningxiang, Qinshaohua, Shaziling, Tiegu, Xiaoer) [D3], including the sheet runs Daweizi7, Shaziling2 and Shaziling4 [RUN(SAMN22234328):LibraryName="Daweizi7"] [RUN(SAMN22234330):LibraryName="Shaziling2"] [RUN(SAMN22234332):LibraryName="Shaziling4"]; (4) timing: these runs were released 2021-10-18 [RUN(SAMN22234328):ReleaseDate] and P2 was published online 2021-11-10 (Crossref). Limits: per-sample counts, yields and the data statement could not be checked, and 56 runs fit within, but do not equal, the 73 animals analysed. See calls.md "Source of PRJNA531381".

</details>

<details>
<summary>Other candidates considered</summary>

P9 (lists PRJNA531381 among downloaded datasets: reuse); Europe PMC accession hits are reuse papers (e.g. Jinhua and Neijiang T2T assemblies) and were not read in full

</details>

## PRJNA754250

[PRJNA754250](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA754250/) · 1k pigs project · 2 samples

**P3** · [Liu L, Yi G, Yao Y, et al. (2024) Multiomics analysis reveals signatures of selection and loci associated with complex traits in pigs. iMeta 3:e250](https://doi.org/10.1002/imt2.250)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 Data availability: "Raw sequencing reads newly generated in this work, including whole-genome sequencing of 313 individuals [...] were deposited in the National Center for Biotechnology Information (NCBI) database under the accession number PRJNA754250" [P3:Data availability statement]. Methods: "we collected the ear tissues of 313 individuals from 30 distinct breeds" [P3:Methods]. Table S14 lists both sheet animals as "Newly generated" with total lengths 34,174,639,200 (BR_GIZH74) and 39,391,085,700 (BR_MBH3) bases [P3:Table S14], exactly the sheet runs' bases [RUN(SAMN20802202):bases="34174639200"] [RUN(SAMN20802257):bases="39391085700"], with library names BR_GIZH74 and BR_MBH3 [RUN(SAMN20802202):LibraryName="BR_GIZH74"] [RUN(SAMN20802257):LibraryName="BR_MBH3"].

</details>

<details>
<summary>Other candidates considered</summary>

P15 (uses a subset of PRJNA754250 for six other breeds: reuse); 10.1016/j.isci.2025.111983 (cites PRJNA754250 for Hi-C and HiFi data only); 10.1093/molbev/msaf169 (reuses Western breeds from PRJNA754250); 10.1038/s41467-026-75525-4 (downloads Hi-C only)

</details>

## PRJEB51909

[PRJEB51909](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB51909/) · Large White diversity and evolution · 1 sample

**P4** · [Boitard S, Liaubet L, Paris C, et al. (2023) Whole-genome sequencing of cryopreserved resources from French Large White pigs at two distinct sampling times reveals strong signatures of convergent and divergent selection between the dam and sire lines. Genetics Selection Evolution 55:13](https://doi.org/10.1186/s12711-023-00789-z)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 Availability of data: "Raw sequencing data produced in this study (fastq files) can be found at https://www.ebi.ac.uk/ena under accession number PRJEB51909" [P4:Availability of data and materials]. P4 sequenced "ten LW boars born in 1977 and 13 recent boars from each selected line" [P4:Methods], matching the project description of 36 animals including "10 animals from a common ancestral line, born in 1977" [BP(PRJEB51909)] and the sheet library "1977_Anim10" [RUN(SAMEA13915333):LibraryName="1977_Anim10"]. Sequencing on HiSeq X Ten [P4:Methods] [RUN(SAMEA13915333):Model="HiSeq X Ten"].

</details>

## PRJEB39374

[PRJEB39374](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB39374/) · Sequencing of Swiss Large White pigs to assess genomic variation · 1 sample

**P5** · [Noskova A, Bhati M, Kadri NK, et al. (2021) Characterization of a haplotype-reference panel for genotyping by low-pass sequencing in Swiss Large White pigs. BMC Genomics 22:290](https://doi.org/10.1186/s12864-021-07610-5)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P5 Availability: "Raw sequencing read data of all key ancestor animals are available at the European Nucleotide Archive (ENA) [...] at BioProject PRJEB38156 and PRJEB39374" [P5:Availability of data and materials]; methods: "Whole genome sequence data were generated for 70 boars" with TruSeq PCR-free libraries sequenced on an Illumina NovaSeq6000 [P5:Methods], matching the sheet run's platform [RUN(SAMEA7059338):Model="Illumina NovaSeq 6000"]. The sheet run belongs to the project's first submission (ERA2770093, 77 samples), released 2020-07-16 [RUN(SAMEA7059338):ReleaseDate], before P5 (2021); a second submission (ERA21158826, 47 samples) was added later [D3]. Limits: the project holds 124 samples, more than P5's 70 boars spread over two projects, and P5 gives no list linking ETH_PIG_76 to an animal, so this run is attributed to P5 through the data statement and timing, not an individual match.

</details>

<details>
<summary>Other candidates considered</summary>

P13 and P14 (later papers citing PRJEB38156 and PRJEB39374 for larger Swiss reference panels; the sheet run predates both)

</details>

## PRJNA238851

[PRJNA238851](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA238851/) · Sus scrofa scrofa strain:Tongcheng pigs Genome sequencing · 1 sample

**P1** · [Wang C, Wang H, Zhang Y, Tang Z, Li K, Liu B (2015) Genome-wide analysis reveals artificial selection on coat colour and reproductive traits in Chinese domestic pigs. Molecular Ecology Resources 15(2):414-424](https://doi.org/10.1111/1755-0998.12311)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links P1 ("PMID 10.1111/1755-0998.12311: Genome-wide analysis reveals artificial selection on coat colour and reproductive traits in Chinese domestic pigs") [BP(PRJNA238851)] [D4]. P1's PubMed record lists SRA SRX473146-SRX473149 and SRX510749 [D2]; SRX510749 is the experiment of both sheet runs SRR1216756 and SRR1216770 [D3]. The authors' Dryad description for P1 gives read counts "identified from the Tongcheng sequencing pool" and genotypes of "four Tongcheng pigs" sequenced individually [D1:usageNotes], matching the project's pool BioSample [R(SAMN02646525):name="Tongcheng_pool"] and four individual Tongcheng BioSamples [D4]. P1 itself was not obtained (paywalled), so its data statement and methods were not read.

</details>

<details>
<summary>Other candidates considered</summary>

P11 (review table listing the project); P12 and P10 (reuse; list PRJNA238851 among downloaded datasets); P9 (reuse)

</details>

## PRJNA418771

[PRJNA418771](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA418771/) · Sus scrofa scrofa breed:NS Genome sequencing · 1 sample

**P6** · [D'Alessandro E, Giosa D, Sapienza I, et al. (2019) Whole genome SNPs discovery in Nero Siciliano pig. Genetics and Molecular Biology 42(3):594-599](https://doi.org/10.1590/1678-4685-gmb-2018-0169)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P6: "The raw reads used for the genome-wide analysis have been deposited in the NCBI Sequence Read Archive (SRA) under the following accession number: SRX3406507" [P6:data deposition statement], the experiment of the sheet run SRR6306121 and the project's only run [D3]. P6 sequenced "a male of Nero Siciliano pig", "registered in the Register of native breed (ANAS; ID:163347)" [P6:main text, methods], matching the sheet library name [RUN(SAMN08035066):LibraryName="IT163347"]; "a total of 346.8 million raw paired-reads were produced by Illumina HiSeq X sequencing" [P6:Abstract], matching [RUN(SAMN08035066):spots="346832803"].

</details>

<details>
<summary>Other candidates considered</summary>

P10 (lists PRJNA418771 among downloaded datasets: reuse)

</details>

## PRJNA842867

[PRJNA842867](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA842867/) · Nucleotide resolution genetic mapping in pigs by publicly accessible whole genome imputation · 1 sample

**P7** · [Ding R, Savegnago R, Liu J, et al. (2023) The SWine IMputation (SWIM) haplotype reference panel enables nucleotide resolution genetic mapping in pigs. Communications Biology 6:577](https://doi.org/10.1038/s42003-023-04933-9)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P7 Data availability: "Raw sequence data for 512 animals have been deposited to SRA (PRJNA842867)" [P7:Data availability]; the project holds 512 runs of 512 samples [D3]. P7 methods: "A total of 1530 animals are first reported in this study [...] 413 Duroc [...] were from Wen's Food Group Co., Ltd. (Yunfu, Guangdong, China)" [P7:Methods]. The sheet animal is a Duroc [R(SAMN28745148):breed="Duroc"] and its run SRR19443713 is not among the 729 downloaded SRA runs listed in Supplementary Data 2 [P7:Supplementary Data 2], so it is one of the animals sequenced for P7.

</details>

## PRJNA1147173

[PRJNA1147173](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1147173/) · Sus scrofa scrofa breed:Huai pig Genome sequencing · 1 sample

**P8** · [Du H, Lu S, Huang Q, et al. (2024) Chromosome-level genome assembly of Huai pig (Sus scrofa). Scientific Data 11:1072](https://doi.org/10.1038/s41597-024-03921-w)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P8 Data Records: "The raw sequencing data of this genome and the RNA-Seq of seven tissues are available at NCBI SRA under the project PRJNA1147173" [P8:Data Records]. P8: "In total, 197.78 Gb 150 bp paired-end reads were generated using an Illumina HiSeq 2000 platform" [P8:Methods], matching the sheet run [RUN(SAMN43144123):bases="197779279800"] [RUN(SAMN43144123):Model="Illumina HiSeq 2000"]; the project's other runs are long-read, Hi-C and RNA-seq data of the same animal [D3].

</details>

## Other papers in the review

**P9** · [Xie X, Zhang Z, Chen J, et al. (2023) Integration of selection signatures and protein interactions reveals NR6A1, PAPPA2, and PIK3C2B as the promising candidate genes underlying the characteristics of Licha black pig. Biology 12(4):500](https://doi.org/10.3390/biology12040500)

**P10** · [Xu J, Fu Y, Hu Y, et al. (2020) Whole genome variants across 57 pig breeds enable comprehensive identification of genetic signatures that underlie breed features. Journal of Animal Science and Biotechnology 11:115](https://doi.org/10.1186/s40104-020-00520-8)

**P11** · [Groenen MAM (2016) A decade of pig genome sequencing: a window on pig domestication and evolution. Genetics Selection Evolution 48:23](https://doi.org/10.1186/s12711-016-0204-2)

**P12** · [Peng Y, Derks MFL, Groenen MAM, et al. (2023) Distinct traces of mixed ancestry in western commercial pig genomes following gene flow from Chinese indigenous breeds. Frontiers in Genetics 13:1070783](https://doi.org/10.3389/fgene.2022.1070783)

**P13** · [Noskova A, Mehrotra A, Kadri NK, et al. (2023) Comparison of two multi-trait association testing methods and sequence-based fine mapping of six additive QTL in Swiss Large White pigs. BMC Genomics 24:192](https://doi.org/10.1186/s12864-023-09295-4)

**P14** · [Gorssen W, Kadri NK, Khayatzadeh N, et al. (2026) Genetic analysis of iris pigmentation in Swiss pig breeds identifies a missense KITLG variant as a potential causal factor for pale and heterochromatic irises. Genetics Selection Evolution 58:22](https://doi.org/10.1186/s12711-026-01040-1)

**P15** · [Wang Y, Song C, Yao Y, et al. (2024) Whole-genome analysis reveals distinct adaptation signatures to diverse environments in Chinese domestic pigs. Journal of Animal Science and Biotechnology 15:97](https://doi.org/10.1186/s40104-024-01053-0)
