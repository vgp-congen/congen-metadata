# *Betta splendens* · Source papers

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJDB7253 1](#prjdb7253-1) | 30 | Wang et al. 2021, Molecular Biology and Evolution |
| [PRJDB7253 2](#prjdb7253-2) | 7 | Wang et al. 2022, Zoological Research |
| [PRJEB19273](#prjeb19273) | 7 | Kwon et al. 2022, Science Advances |
| [PRJEB25124](#prjeb25124) | 16 | Kwon et al. 2022, Science Advances |
| [PRJNA778896](#prjna778896) | 30 | Kwon et al. 2022, Science Advances |
| [PRJNA689926](#prjna689926) | 44 | Zhang et al. 2022, Science Advances |
| [PRJNA809835](#prjna809835) | 10 | Zhang et al. 2022, Science Advances |
| [PRJNA629633](#prjna629633) | 2 | Zhang et al. 2022, Science Advances |
| [PRJNA416843](#prjna416843) | 4 | Fan et al. 2018, GigaScience |

## PRJDB7253 1

[PRJDB7253](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB7253/) · The genome sequences of betta splendens · 30 samples · part of the project, assigned by sample

**P3** · [Wang L, Sun F, Wan ZY, Ye B, Wen Y, Liu H, Yang Z, Pang H, Meng Z, Fan B, Alfiko Y, Shen Y, Bai B, Lee MSQ, Piferrer F, Schartl M, Meyer A, Yue GH (2021). Genomic basis of striking fin shapes and colors in the fighting fish. Molecular Biology and Evolution 38(8):3383-3396](https://doi.org/10.1093/molbev/msab110)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 data statement: "Sequences used for whole-genome sequencing, RNA sequencing, and RAD sequencing are available with the DDBJ Sequencing Read Archive (SRA) through BioProject ID PRJDB7253-PRJDB7255" [P3:Data Availability]. P3 Materials and Methods describes generating these runs: the genome fish ("one highly inbred yellow single-tail female and one transparent double-tail male", short-insert and jumping libraries, plus "one female (albino and double-tail) and one male ... with 550-bp insert libraries") and the resequenced fish ("Six wild ... and 28 randomly selected domesticated fish were sequenced with 500-bp insert libraries" and nine elephant-ear mutants) [P3:Materials and Methods]. D1 places the four genome-fish sheet runs in DRA007259, DRA007262 and DRA007263 and the 26 resequencing sheet runs in DRA011821 [D1]; record descriptions match P3, e.g. [R(SAMD00135363):description="A single tail yellow female betta for de novo genome assembly"] and [R(SAMD00177047):description="Big ear male 1"]. P3 Table S8 lists no accessions, so individual rows cannot be matched by record (calls.md, Wild betta).

</details>

<details>
<summary>Other candidates considered</summary>

P4 (Wang et al. 2022 BMC Biol) cites PRJDB7253 for its XX, XY and YY fish and genotyped wild fish, but P3, published first by the same group, describes generating these runs; P4 is used only as a second account of origin. P5 cites PRJDB7253 for its own 11 giant bettas (next row).

</details>

## PRJDB7253 2

[PRJDB7253](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB7253/) · The genome sequences of betta splendens · 7 samples · part of the project, assigned by sample

**P5** · [Wang L, Sun F, Lee M, Yue GH (2022). Whole-genome resequencing infers genomic basis of giant phenotype in Siamese fighting fish (Betta splendens). Zoological Research 43(1):78-80](https://doi.org/10.24272/j.issn.2095-8137.2021.266)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P5 data statement: "Raw sequencing reads were archived in the DDBJ Sequencing Read Archive (SRA) database with BioProject ID PRJDB7253" [P5]. P5 sequenced "the whole genomes of 11 additional giant bettas randomly collected from different colored strains, with &#126;12x coverage" using "an Illumina DNA PCR-Free Prep Kit" on the NextSeq500 [P5:Supplementary Methods]. D1 places the sheet runs in DRA012790, eleven runs with protocol "Truseq PCR free" [D1]; records read "Giant betta sample &lt;n&gt; from SG", e.g. [R(SAMD00407020):description="Giant betta sample 03 from SG"].

</details>

<details>
<summary>Other candidates considered</summary>

P3 and P4 describe earlier PRJDB7253 submissions, not DRA012790.

</details>

## PRJEB19273

[PRJEB19273](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB19273/) · Vertebrate_Genome_Project_FISH · 7 samples

**P1** · [Kwon YM, Vranken N, Hoge C, Lichak MR, Norovich AL, Francis KX, Camacho-Garcia J, Bista I, Wood J, McCarthy S, Chow W, Tan HH, Howe K, Bandara S, von Lintig J, Rüber L, Durbin R, Svardal H, Bendesky A (2022). Genomic consequences of domestication of the Siamese fighting fish. Science Advances 8(10):eabm4950](https://doi.org/10.1126/sciadv.abm4950)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data statement: "Sequence data are available at NCBI GenBank GCA_900634795.3 and BioProject PRJNA486171, PRJEB25124, PRJEB19273, PRJEB30365, PRJEB30366, PRJNA522468, and PRJNA778896" [P1:Data and materials availability]. PRJEB19273 is the VGP fish umbrella [BP(PRJEB19273)]; P1 Table S1 lists all seven sheet fish under BioProject PRJEB19273 by VGP_ID or Sanger sample ID: fBetSpl1 [R(SAMEA104381745):name="fBetSpl1"], fBetSpl5 [R(SAMEA4843593):subject id="4616STDY7556631"], and fBetSpl4, fBetSpl6, fBetSpl7, fBetSpl8 and fBetSpl9 (subject ids 4616STDY8045965-4616STDY8045969) [P1:Table S1]. P1 authors include the Sanger and VGP sequencing team, and P1 describes the reference assembly and the resequencing of wild fish [P1:Materials and Methods].

</details>

<details>
<summary>Other candidates considered</summary>

P5 (Wang et al. 2022 Zool Res) uses "the genome sequence of a wild-type betta (Kwon et al., 2021)": reuse.

</details>

## PRJEB25124

[PRJEB25124](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB25124/) · Anabantoid_93_fin_clips · 16 samples

**P1** · [Kwon YM, Vranken N, Hoge C, Lichak MR, Norovich AL, Francis KX, Camacho-Garcia J, Bista I, Wood J, McCarthy S, Chow W, Tan HH, Howe K, Bandara S, von Lintig J, Rüber L, Durbin R, Svardal H, Bendesky A (2022). Genomic consequences of domestication of the Siamese fighting fish. Science Advances 8(10):eabm4950](https://doi.org/10.1126/sciadv.abm4950)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data statement names PRJEB25124 [P1:Data and materials availability]. The BioProject is the Sanger "Anabantoid_93_fin_clips" pre-publication release [BP(PRJEB25124)]; P1 Table S1 lists the sixteen sheet fish as SplKan rows with BioProject PRJEB25124 and their SRA sample accessions, e.g. [R(SAMEA6526510):title="Anaban27350565"] = SplKan1, ERS4290915 [P1:Table S1]. P1 sequenced "58 wild-caught individuals" to about 15x [P1:Results].

</details>

<details>
<summary>Other candidates considered</summary>

None found; P1 is the only full-text hit.

</details>

## PRJNA778896

[PRJNA778896](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA778896/) · Betta splendens whole genome sequencing · 30 samples

**P1** · [Kwon YM, Vranken N, Hoge C, Lichak MR, Norovich AL, Francis KX, Camacho-Garcia J, Bista I, Wood J, McCarthy S, Chow W, Tan HH, Howe K, Bandara S, von Lintig J, Rüber L, Durbin R, Svardal H, Bendesky A (2022). Genomic consequences of domestication of the Siamese fighting fish. Science Advances 8(10):eabm4950](https://doi.org/10.1126/sciadv.abm4950)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data statement names PRJNA778896 [P1:Data and materials availability]; P1 Table S1 lists every sheet sample by its BioSample accession as an ornamental fish (Orn0-Orn39), e.g. [R(SAMN23002932):name="Orn0"] [P1:Table S1]; P1 sequenced "37 ornamental betta from different sources" to about 15x with QIASeq FX libraries [P1:Results].

</details>

<details>
<summary>Other candidates considered</summary>

None found.

</details>

## PRJNA689926

[PRJNA689926](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA689926/) · Betta splendens whole genome re-sequencing · 44 samples

**P2** · [Zhang W, Wang H, Brandt DYC, Hu B, Sheng J, Wang M, Luo H, Li Y, Guo S, Sheng B, Zeng Q, Peng K, Zhao D, Jian S, Wu D, Wang J, Zhao G, Ren J, Shi W, van Esch JHM, Klingunga S, Nielsen R, Hong Y (2022). The genetic architecture of phenotypic diversity in the Betta fish (Betta splendens). Science Advances 8(38):eabm4955](https://doi.org/10.1126/sciadv.abm4955)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 data statement: "The population genomic resequencing data for 727 domesticated and 59 wild individuals are available at BioProject PRJNA689926 and PRJNA809835" [P2:Data and materials availability]. The BioProject describes "clean sequencing data of 728 domesticated Siamese fighting fishes" [BP(PRJNA689926)]; records give domesticated breeds, e.g. [R(SAMN17222414):breed="HMPK"], matching the 727 domesticated fish "bought from the Yuexiu pet market in Guangzhou, China" [P2:Materials and Methods].

</details>

<details>
<summary>Other candidates considered</summary>

None found.

</details>

## PRJNA809835

[PRJNA809835](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA809835/) · Betta genus sequencing · 10 samples

**P2** · [Zhang W, Wang H, Brandt DYC, Hu B, Sheng J, Wang M, Luo H, Li Y, Guo S, Sheng B, Zeng Q, Peng K, Zhao D, Jian S, Wu D, Wang J, Zhao G, Ren J, Shi W, van Esch JHM, Klingunga S, Nielsen R, Hong Y (2022). The genetic architecture of phenotypic diversity in the Betta fish (Betta splendens). Science Advances 8(38):eabm4955](https://doi.org/10.1126/sciadv.abm4955)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 data statement names PRJNA809835 for its 59 wild-type individuals [P2:Data and materials availability]; the BioProject holds "genome sequencing data of multiple species in the Betta genus" [BP(PRJNA809835)]. The ten sheet samples are B. splendens among them, BSP1-BSP10, e.g. [R(SAMN26203209):name="BSP1"]; P2 labels B. splendens "BSP" [P2:Fig. 1] and counts 11 wild-type B. splendens [P2:Table S8].

</details>

<details>
<summary>Other candidates considered</summary>

None found.

</details>

## PRJNA629633

[PRJNA629633](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA629633/) · Betta splendens breed:HMPK Genome sequencing and assembly · 2 samples

**P2** · [Zhang W, Wang H, Brandt DYC, Hu B, Sheng J, Wang M, Luo H, Li Y, Guo S, Sheng B, Zeng Q, Peng K, Zhao D, Jian S, Wu D, Wang J, Zhao G, Ren J, Shi W, van Esch JHM, Klingunga S, Nielsen R, Hong Y (2022). The genetic architecture of phenotypic diversity in the Betta fish (Betta splendens). Science Advances 8(38):eabm4955](https://doi.org/10.1126/sciadv.abm4955)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 data statement: "The PacBio sequencing, Illumina sequencing, BioNano, Hi-C, and pool RNA-seq data associated with the genome assembly and annotation are available at BioProject PRJNA629633" [P2:Data and materials availability]; the two genome fish came "from the same brood of an F2 crossbred between two inbred solid red individuals", one for PacBio, Illumina and 10x data and the other for Hi-C and BioNano [P2:Materials and Methods]. Sheet runs: the Illumina library of [R(SAMN14784700):name="BettaSRF1.0"] and the Hi-C library of [R(SAMN14986802):name="BettaSRF1.0(2)"] [D5].

</details>

<details>
<summary>Other candidates considered</summary>

None found.

</details>

## PRJNA416843

[PRJNA416843](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA416843/) · Betta splendens isolate:Giant Genome sequencing and assembly · 4 samples

**P6** · [Fan G, Chan J, Ma K, Yang B, Zhang H, Yang X, Shi C, Law HC, Ren Z, Xu Q, Liu Q, Wang J, Chen W, Shao L, Gonçalves D, Ramos A, Cardoso SD, Guo M, Cai J, Xu X, Wang J, Yang H, Liu X, Wang Y (2018). Chromosome-level reference genome of the Siamese fighting fish Betta splendens, a model species for the study of aggression. GigaScience 7(11):giy087](https://doi.org/10.1093/gigascience/giy087)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P6 data statement: "Data is deposited in NCBI under the BioProject accession number PRJNA416843" [P6:Availability of supporting data]; the BioProject links PMID 30010754, this paper [BP(PRJNA416843)]. P6 sequenced the Giant variety (short-insert and mate-pair libraries) and "four short insert size DNA libraries for the other four B. splendens varieties" [P6:Data description]; sheet records name Giant, HalfMoon, Halfmoon plakat and Fighter, e.g. [R(SAMN07955939):name="Betta splendens GIANT"] and [R(SAMN08972862):name="Betta splendens Fighter"].

</details>

<details>
<summary>Other candidates considered</summary>

P3 reuses five of these genomes ("Domesticated samples 12, 18, 25, 26 and 27 are from Fan et al. (2018)" [P3:Table S8]); P5 compares with "giant bettas (Fan et al., 2018)" [P5]: reuse.

</details>

## Other papers in the review

**P4** · [Wang L, Sun F, Wan ZY, Yang Z, Tay YX, Lee M, Ye B, Wen Y, Meng Z, Fan B, Alfiko Y, Shen Y, Piferrer F, Meyer A, Schartl M, Yue GH (2022). Transposon-induced epigenetic silencing in the X chromosome as a novel form of dmrt1 expression regulation during sex determination in the fighting fish. BMC Biology 20:5](https://doi.org/10.1186/s12915-021-01205-y)
