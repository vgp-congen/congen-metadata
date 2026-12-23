# *Anser anser* · Source papers

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB20373](#prjeb20373) | 1 | Ottenburghs et al. 2017, BMC Evolutionary Biology |
| [PRJEB35788](#prjeb35788) | 13 | Ottenburghs et al. 2023, BMC Ecology and Evolution |
| [PRJNA678815](#prjna678815) | 7 | Ouyang et al. 2022, Communications Biology |
| [PRJNA722049](#prjna722049) | 9 | Yang et al. 2022, Gene |
| [PRJNA767757](#prjna767757) | 4 | Wen et al. 2023, Journal of Animal Science and Biotechnology |
| [PRJNA817006](#prjna817006) | 6 | Wen et al. 2023, Journal of Animal Science and Biotechnology |

## PRJEB20373

[PRJEB20373](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB20373/) · A Phylogenomic Perspective on the Evolutionary History of the True Geese · 1 sample

**P2** · [Ottenburghs J, Megens HJ, Kraus RHS, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2017). A history of hybrids? Genomic patterns of introgression in the True Geese. BMC Evolutionary Biology 17:201](https://doi.org/10.1186/s12862-017-1048-2)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 data statement: "The dataset supporting the conclusions of this article are available at Bioproject PRJEB20373" [P2:Availability of data and materials]. P2 Methods describe generating these genomes: "We collected blood samples from 19 goose (sub)species ... sequenced paired-end (100 bp) on the HiSeq2500" [P2:Methods, Genomic dataset]; the project holds one greylag (run alias AnAn01U02, ENA submission ERA1133718 [D1]) and P2 Table S1 has one Greylag Goose ("Collection Brenders") [P2:Additional file 1 Table S1]. The same 19 genomes were first described in P1, whose title the BioProject repeats [BP(PRJEB20373)]; P1 gives no accession, so the data statement of P2 is used. P9 attributes PRJEB20373 to both papers ("ENA accession number PRJEB20373; Ottenburghs et al. 2016; Ottenburghs et al. 2017") [P9:Methods]. Read counts: P1 Table S2 gives 180,263,790 reads for the greylag; the three sheet runs hold 102,291,094 spots (about 204.6 million reads), a difference not explained by the papers (P1 may count reads after processing)

</details>

<details>
<summary>Other candidates considered</summary>

P1: same data, first publication, no accession in the text (used for sampling, Table S1 and Appendix A note). P9 (10.1093/molbev/msac160): reuse ("we further included genomic data from a study on the phylogeny of all goose species (ENA accession number PRJEB20373 ...)")

</details>

## PRJEB35788

[PRJEB35788](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB35788/) · Recent introgression between Taiga Bean Goose and Tundra Bean Goose results in a largely homogeneous landscape of genetic differentiation · 13 samples

**P3** · [Ottenburghs J, Honka J, Heikkinen ME, Madsen J, Müskens GJDM, Ellegren H (2023). Highly differentiated loci resolve phylogenetic relationships in the Bean Goose complex. BMC Ecology and Evolution 23:2](https://doi.org/10.1186/s12862-023-02103-3)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 data statement: "The genome re-sequencing data are freely available in EMBL‐EBI European Nucleotide Archive (http://www.ebi.ac.uk/ena) under accession number PRJEB35788" [P3:Availability of data and materials]. P3 sequenced 13 greylags ("the Greylag Goose (A. anser, n = 13)") [P3:Methods]; Table S1 lists AnAn01U01, U02, U04-U09 and U11-U15 [P3:Additional file 1 Table S1], and the 13 sheet runs carry the same aliases (AnAn01U02 as AnAn01U02b) in ENA submission ERA23678346, which holds the other P3 taxa as well, while the Bean Goose runs of P4 are an earlier submission ERA2359420 [D1]. Reads per run (spots x 2) are 91-98% of P3 Table S2 "Number of reads" for every specimen [P3:Additional file 1 Table S2]. P3 reports an Illumina HiSeqX; runs.tsv gives Illumina HiSeq 2500 with 2 x 151 bp reads [RUN(SAMEA112262519):Model="Illumina HiSeq 2500"], a discrepancy in the run metadata only

</details>

<details>
<summary>Other candidates considered</summary>

P4 (10.1038/s41437-020-0322-z): BioProject title and data statement match, but it sequenced only Taiga and Tundra Bean Geese (n = 9 each), submission ERA2359420; no greylags. P5 (10.1534/g3.120.400886): same collector (M. Heikkinen) but GBS data in PRJNA634849; read for origin only

</details>

## PRJNA678815

[PRJNA678815](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA678815/) · Chromosome-level genome and population genomics reveal evolutionary characteristics and conservation status of Chinese indigenous geese · 7 samples

**P6** · [Ouyang J, Zheng S, Huang M, Tang H, Qiu X, Chen S, Wang Z, Zhou Z, Gao Y, Xiong Y, Zeng G, Huang J (2022). Chromosome-level genome and population genomics reveal evolutionary characteristics and conservation status of Chinese indigenous geese. Communications Biology 5:1191](https://doi.org/10.1038/s42003-022-04125-x)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P6 data statement: "The genome resequencing data for 994 domestic and wild geese have been deposited in the NCBI database as BioProject PRJNA678815" [P6:Data availability]; the BioProject links P6 [BP(PRJNA678815)]. P6 collected blood from "one European breed (50 LDG)" [P6:Methods, Sample collection]; Supplementary Data 3 lists Landaise goose LDG, 50 birds, sampled in "Nanfeng County, Fuzhou City, Jiangxi Province", sequencing depth 10x [P6:Supplementary Data 3]. The seven sheet samples are BioSamples with breed Landes goose and provider Jiangxi Science and Technology Normal University (the authors' institution), names LD19-LD46 and about 13-17 Gb each, consistent with the 10x stratum

</details>

<details>
<summary>Other candidates considered</summary>

P11 (10.1016/j.psj.2022.102269), P12 (10.3389/fvets.2022.847481), P13 (10.1016/j.psj.2026.106858): same group and BioProject, but each describes other subsets (Chinese breeds) and none mentions Landes geese

</details>

## PRJNA722049

[PRJNA722049](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA722049/) · Selective signature associated with coat colour in swan and greylag geese · 9 samples

**P8** · [Yang Y, Wang H, Li G, Liu Y, Wang C, Qiu S, Wang X, Yao J, Zhu L, He D (2022). Using comparative genomics to detect mutations regulating plumage variations in graylag (A. anser) and swan geese (A. cygnoides). Gene 834:146612](https://doi.org/10.1016/j.gene.2022.146612)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P8 data statement: "The raw reads from re-sequencing Magang (MG), Lionhead (ST), Zi (HZ), Roman (RM), and Hortobagy (HT) goose breeds were deposited in NCBI (PRJNA722049). Whole genome sequencing data for the Landes geese (LD) has been released in the project of PRJNA631863" [P8:6. Software and data availability]. P8 Methods describe generating these genomes: "There were 57 geese belonging to six breeds ... (2) Roman geese (RM) were collected from Ningbo Langde Company in Zhejiang province"; "Genomic DNA was extracted from whole blood ... All libraries were sequenced with &#126;10X depth on the Illumina X10 platform" [P8:2.1, 2.2]; Table 1a lists RM n = 10 (1 male, 9 female) [P8:Table 1a]. The BioProject text matches ("In total, 57 geese were re-sequenced at &#126;10X depth on Illumina X10 platform") [BP(PRJNA722049)]; owner Shanghai Academy of Agricultural Sciences [D4], the authors' institution. ENA holds 47 runs (RM1-RM10, HT1-HT10 and the Chinese breeds), i.e. the 57 birds less the 10 Landes geese deposited in PRJNA631863. Sheet runs are HiSeq X Ten [RUN(SAMN18744284):Model="HiSeq X Ten"] with breed Roman, RM2-RM10. P7 independently describes PRJNA722049 as the source of its Roman and Hortobagy goose data [P7:Methods]

</details>

<details>
<summary>Other candidates considered</summary>

P7 (10.1186/s40104-022-00826-9): reuse ("The data of Roman and Hortobagy geese were downloaded from ... PRJNA722049"). P10 (10.1371/journal.pcbi.1014603): reuse as a test dataset

</details>

## PRJNA767757

[PRJNA767757](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA767757/) · Whole Genome Sequencing of goose · 4 samples

**P7** · [Wen J, Li H, Wang H, Yu J, Zhu T, Zhang J, Li X, Jiang Z, Ning Z, Qu L (2023). Origins, timing and introgression of domestic geese revealed by whole genome data. Journal of Animal Science and Biotechnology 14:26](https://doi.org/10.1186/s40104-022-00826-9)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P7 data statement: "The data for 35 other Chinese domestic geese, Landaise geese, Yili geese, and Swan geese are available from NCBI (BioProject IDs: PRJNA767757 and PRJNA817006)" [P7:Availability of data and materials]. P7 sampled Yili geese (n = 10) and Landaise geese (n = 9) [P7:Methods, Sampling]; Table S2 lists YL1-YL10 and LD1-LD9 [P7:Table S2]. The sheet samples are YL2, YL3, LD1 and LD3 with the same names; the BioProject text ("seven Chinese domestic goose breeds, one European domestic goose breed, and the swan goose and the greylag") fits P7 [BP(PRJNA767757)]. P7 reports NovaSeq 6000 sequencing while these runs are HiSeq 2500 [RUN(SAMN21928428):Model="Illumina HiSeq 2500"]; P7 Table S2 yields (YL2 10.4, YL3 10.3, LD1 11.6, LD3 11.9 Gb) are about 0.74-0.79 of the run bases, a consistent clean-data ratio

</details>

<details>
<summary>Other candidates considered</summary>

none

</details>

## PRJNA817006

[PRJNA817006](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA817006/) · Whole Genome Sequencing of goose · 6 samples

**P7** · [Wen J, Li H, Wang H, Yu J, Zhu T, Zhang J, Li X, Jiang Z, Ning Z, Qu L (2023). Origins, timing and introgression of domestic geese revealed by whole genome data. Journal of Animal Science and Biotechnology 14:26](https://doi.org/10.1186/s40104-022-00826-9)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P7 data statement names PRJNA767757 and PRJNA817006 for its Landaise, Yili, swan and Chinese domestic geese [P7:Availability of data and materials]; P7 sampled 9 Landaise geese [P7:Methods, Sampling]. The six sheet samples are named LD01-LD06 in the records but P7 numbers its Landaise geese LD1-LD9, LD1-LD3 being the PRJNA767757 birds; P7 Table S2 yields for LD4-LD9 (37.3, 35.7, 31.7, 31.8, 32.1, 36.7 Gb) are 0.80-0.85 of the bases of LD01-LD06 (43.8, 43.3, 39.1, 39.0, 38.5, 45.6 Gb), the same ratio as the PRJNA767757 birds, so LD01-LD06 are P7's LD4-LD9 (order within the block not checked). Runs are NovaSeq 6000 as P7 states [RUN(SAMN26740353):Model="Illumina NovaSeq 6000"]

</details>

<details>
<summary>Other candidates considered</summary>

none

</details>

## Other papers in the review

**P1** · [Ottenburghs J, Megens HJ, Kraus RHS, Madsen O, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2016). A tree of geese: a phylogenomic perspective on the evolutionary history of True Geese. Molecular Phylogenetics and Evolution 101:303-313](https://doi.org/10.1016/j.ympev.2016.05.021)

**P4** · [Ottenburghs J, Honka J, Müskens GJDM, Ellegren H (2020). Recent introgression between Taiga Bean Goose and Tundra Bean Goose results in a largely homogeneous landscape of genetic differentiation. Heredity 125:73-84](https://doi.org/10.1038/s41437-020-0322-z)

**P5** · [Heikkinen ME, Ruokonen M, White TA, Alexander MM, Gündüz İ, Dobney KM, Aspi J, Searle JB, Pyhäjärvi T (2020). Long-term reciprocal gene flow in wild and domestic geese reveals complex domestication history. G3: Genes&#124;Genomes&#124;Genetics 10(9):3061-3070](https://doi.org/10.1534/g3.120.400886)

**P9** · [Jax E, Franchini P, Sekar V, Ottenburghs J, Monné Parera D, et al. (2022). Comparative genomics of the waterfowl innate immune system. Molecular Biology and Evolution 39(8):msac160](https://doi.org/10.1093/molbev/msac160)

**P10** · [Lee H, Kim S, Sunartha MA, Lee CY, Lee YS (2026). A portable recalibration workflow for reference-based variant calling in non-human genomes. PLoS Computational Biology](https://doi.org/10.1371/journal.pcbi.1014603)

**P11** · [Zheng S, Ouyang J, Liu S, Tang H, Xiong Y, Yan X, Chen H (2023). Genomic signatures reveal selection in Lingxian white goose. Poultry Science 102(1):102269](https://doi.org/10.1016/j.psj.2022.102269)

**P12** · [Huang J, Wang C, Ouyang J, Tang H, Zheng S, Xiong Y, Gao Y, et al. (2022). Identification of key candidate genes for beak length phenotype by whole-genome resequencing in geese. Frontiers in Veterinary Science 9:847481](https://doi.org/10.3389/fvets.2022.847481)

**P13** · [Chen H, Miao J, Hu Y, Zhou J, Tan H, Li J, Mao H, Ouyang J, et al. (2026). Genome-wide selection and association analyses implicate retinal and reproductive genes in laying-period variation of domestic geese. Poultry Science](https://doi.org/10.1016/j.psj.2026.106858)

**P14** · [Heikkinen ME, Ruokonen M, Alexander M, Aspi J, Pyhäjärvi T, Searle JB (2015). Relationship between wild greylag and European domestic geese based on mitochondrial DNA. Animal Genetics 46(5):485-497](https://doi.org/10.1111/age.12319)

**P15** · [Heikkinen ME et al. (2015). Relationship between wild greylag and European domestic geese based on mitochondrial DNA. Submitted revision of P14, dated 27 April 2015, White Rose eprints 100627](https://eprints.whiterose.ac.uk/100627/1/Submitted_revision_Heikkinen_et_al_27042015.pdf)

**P16** · [Bounas A, Catsadorakis G, Logotheti A, Voslamber B, Magoulas A, Tsaparis D (2018). Conservation genetics of a resident population of Greylag Goose (Anser anser) at the southernmost limit of the species’ distribution in Europe. Avian Research 9:47](https://doi.org/10.1186/s40657-018-0139-0)

**P17** · [Honka J, Heino MT, Kvist L, Askeyev IV, Shaymuratova DN, Askeyev OV, Askeyev AO, Heikkinen ME, Searle JB, Aspi J (2018). Over a Thousand Years of Evolutionary History of Domestic Geese from Russian Archaeological Sites, Analysed Using Ancient DNA. Genes 9(7):367](https://doi.org/10.3390/genes9070367)
