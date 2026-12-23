# *Amblyraja radiata* · Source papers

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA1189519](#prjna1189519) | 49 | Lesturgie et al. 2025, Nature Communications |
| [PRJNA1008113](#prjna1008113) | 1 | Rhie et al. 2021, Nature |

## PRJNA1189519

[PRJNA1189519](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1189519/) · Whole Genome data of the thorny skate (Amblyraja radiata) and the arctic skate (Amblyraja hyperborea) · 49 samples

**P1** · [Lesturgie P, Denton JSS, Yang L, Corrigan S, Kneebone J, Laso-Jadart R, Lynghammar A, Fedrigo O, Mona S, Naylor GJP (2025). Short-term evolutionary implications of an introgressed size-determining supergene in a vulnerable population. Nature Communications 16:1096](https://doi.org/10.1038/s41467-025-56126-z)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Data availability: "The raw sequence data generated in this study have been deposited on GeneBank under the BioProject ID: PRJNA1189519" [P1]; the Reporting Summary repeats it [P1:Reporting Summary]. P1 Methods describe generating the data: "Forty-nine Amblyraja radiata individuals were sampled from ten regions" ... "libraries were prepared, pooled, and loaded on the Illumina NovaSeq 6000 platform for whole genome sequencing with S4 flow cell and 2x151 setup" [P1:Methods]; the BioProject description gives "illumina short-read whole genome resequencing reads for 49 individuals of the thorny skate" [BP(PRJNA1189519)] and its record carries grant GR-000002881, the Lenfest award P1 acknowledges [D4]. The sheet holds all 49 A. radiata runs of the project (one per BioSample, NovaSeq 6000, about 302 bp per spot) [D7]; the project's A. hyperborea PacBio run (SAMN44979994) is not on the sheet. 46 samples are named in P1 Table S1 by their GN labels with volumes in line with the runs [P1:Table S1]; the other three (GN21821, GN21822, GN21823) are the P1 Table S1 individuals sAmbRad2, sAmbRad3 and sAmbRad5, matched by GenomeArk Illumina volumes (127.25, 127.80, 158.25 Gbp against 127.61, 128.27, 158.42 Gb in the runs) [D6] (papers_notes.md). Those three individuals' Illumina data were on GenomeArk under the VGP specimen names before the paper (page last updated 15 December 2020) [D6], so they may have been sequenced by the VGP; P1 counts them among the 49 it sequenced and deposited them here, and no other paper describes them.

</details>

<details>
<summary>Other candidates considered</summary>

Denton et al. 2024 (P3) analysed mitogenomes of the same tissue collection and supplies sample origin, not these reads. Rhie et al. 2021 (P2) describes only the reference individual sAmbRad1.

</details>

## PRJNA1008113

[PRJNA1008113](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008113/) · Amblyraja radiata (thorny skate) genome, sAmbRad1, sequence data. · 1 sample

**P2** · [Rhie A, McCarthy SA, Fedrigo O, Damas J, Formenti G, Koren S et al. (2021). Towards complete and error-free genome assemblies of all vertebrate species. Nature 592:737-746](https://doi.org/10.1038/s41586-021-03451-0)  
Link: `sample_match`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 describes generating 10X Chromium linked-read libraries for this BioSample: Supplementary Table 9 lists sAmbRad1, SAMN09948523, linked reads "Chromium (95.20x)" [P2:Supplementary Table 9], and Methods: "linked read libraries on the 10X Genomics Chromium platform ... sequenced ... on an Illumina NovaSeq S4 150-bp PE lane" [P2:Methods]. The six sheet runs are libraries sAmbRad1_10X_1, _2, _4, _5, _6 and _12 of SAMN09948523 [RUN(SAMN09948523):LibraryName="sAmbRad1_10X_1"], NovaSeq 6000, each ENA experiment titled "Amblyraja radiata Whole genome sequencing with 10X linked reads" [D3]. P2's data statement names the VGP umbrella PRJNA489243; PRJNA1008113 is a TopAdmin member of PRJNA593039 (the sAmbRad1 project P2 Supplementary Table 10 gives), which is a member of PRJNA489243 [D4]. The link is an inference rather than a data statement because PRJNA1008113 was registered on 2023-08-22, after P2, and holds Hi-C runs that P2 Supplementary Table 9 does not list; the 13 10x runs total 219.9 Gb [D2] against GenomeArk's "196.36 Gbp, 94.73x" for sAmbRad1 10x [D6] and P2's 95.20x (calls.md, "Source of the reference 10x runs").

</details>

<details>
<summary>Other candidates considered</summary>

P1 (Lesturgie et al. 2025) used the assembly but not these reads. Incidental Europe PMC hits for PRJNA593039 or sAmbRad1, not read (titles describe comparative genomics of other taxa or gene families): 10.7554/elife.78345 (little skate genome), 10.1038/s41598-022-10428-0, 10.3390/molecules26123529.

</details>

## Other papers in the review

**P3** · [Denton JSS, Kneebone J, Yang L, Lynghammar A, McElroy D, Corrigan S, Jakobsdottir K, Miri C, Simpson M, Naylor GJP (2024). Mitogenomic evidence of population differentiation of thorny skate, Amblyraja radiata, in the North Atlantic. Journal of Fish Biology 104(5):1513-1524](https://doi.org/10.1111/jfb.15689)

**P5** · [Niwa T, Uno Y, Ohishi Y, Kadota M, Aburatani N, Kiyatake I, Katooka D, Yorozu M, Tsuzuki N, Toyoda A, Takagi W, Nakamura M, Kuraku S (2025). Sharks and rays have the oldest vertebrate sex chromosome with unique sex determination mechanisms. PNAS 122(30):e2513676122](https://doi.org/10.1073/pnas.2513676122)
