# *Petromyzon marinus* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA385973](#prjna385973) | 1 | Smith et al. 2018, Nature Genetics |
| [PRJNA420358](#prjna420358) | 2 | Holland et al. 2018, Proceedings of the National Academy of Sciences USA |
| [PRJNA779416 1](#prjna779416-1) | 1 | Timoshevskaya et al. 2023, Cell Reports |
| [PRJNA779416 2](#prjna779416-2) | 1 | Timoshevskiy et al. 2025, Proceedings of the National Academy of Sciences USA |
| [PRJNA1024071](#prjna1024071) | 5 | No source paper found |
| [PRJNA720393](#prjna720393) | 4 | No source paper found |

## PRJNA385973

[PRJNA385973](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA385973/) · Petromyzon marinus strain:Wild &#124; isolate:Male1.2015 &#124; breed:Great Lakes Raw sequence reads · 1 sample

**P1** · [Smith JJ, Timoshevskaya N, Ye C, Holt C, Keinath MC, Parker HJ, et al. (2018) The sea lamprey germline genome provides insights into programmed genome rearrangement and vertebrate evolution. Nature Genetics 50:270-277](https://doi.org/10.1038/s41588-017-0036-1)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

The data statement of P1 lists "Re-sequencing data for detection of eliminated segments (NCBI SRA: SRR5535434-5)" [P1:Data availability], which includes the sheet run SRR5535434 [RUN(SAMN06921184):Run="SRR5535434"]. P1 Methods: "we generated whole genome shotgun sequence data for both sperm (73X coverage) and blood (80X coverage) DNAs that were isolated from the same individual" [P1:Methods]; the sheet run is the blood library [R(SAMN06921184):tissue="blood"] with 135.6 Gb [RUN(SAMN06921184):bases="135631077758"], about 75-80x of a 1.7-1.8 Gb genome. The BioProject describes "Comparative sequencing of sperm and blood DNA" [BP(PRJNA385973)] and its grant is J.J. Smith's NIGMS award on programmed genome rearrangement [D2]. The other run of the project (SRR5535435, sperm, SAMN06921183) is not on the sheet [D1].

</details>

<details>
<summary>Other candidates considered</summary>

P7, P8 and P9 reuse SRR5535434 as published data: P7 used "publicly available lamprey sperm (SRR5535435) and blood (SRR5535434) DNAseq datasets" [P7]; P8 "downloaded and mapped the same sperm (SRR5535435) and blood (SRR5535434) samples" [P8]; P9 analysed SRR5535434-5 [P9:Data availability]. None generated these data.

</details>

## PRJNA420358

[PRJNA420358](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA420358/) · Lamprey WGS and RNA-Seq · 2 samples

**P2** · [Holland SJ, Berghuis LM, King JJ, Iyer LM, Sikora K, Fifield H, et al. (2018) Expansions, diversification, and interindividual copy number variations of AID/APOBEC family cytidine deaminase genes in lampreys. Proceedings of the National Academy of Sciences USA 115:E3211-E3220](https://doi.org/10.1073/pnas.1720871115)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 Data Deposition: "Whole genome reads (accession nos. SAMN08109814-SAMN08109820) and raw transcriptome reads (accession nos. SAMN08109821-SAMN08109828) were submitted to the Sequence Read Archive at the NCBI" [P2:Data deposition]. The two sheet BioSamples lie in that whole-genome range and are the only P. marinus runs of this project [D1]; the statement gives a BioSample range rather than the BioProject or run range, and the BioProject itself names no paper [D2]. The match is confirmed by P2: "We also sequenced the genomes of four additional individuals: two P. marinus (Pm#1 and Pm#144)" [P2:Results], and SI Table S1 lists #144 (P. marinus, larva, Rhine, genome sequencing from blood) and Pm#1 (P. marinus, larva, Rhine, genome sequencing from whole body) [P2:SI Table S1], matching [R(SAMN08109816):isolate="Pm144"] [R(SAMN08109816):tissue="Blood"] and [R(SAMN08109817):tissue="Whole Body"]. Methods: TruSeq DNA PCR-Free libraries, "2 x 250 bp paired-end mode to a depth of 150 million reads ... on an HiSeq2500" [P2:Methods]; the runs are HiSeq 2500, 500 bp per spot, 61.1 M and 85.0 M spots [RUN(SAMN08109816):spots="61101146"] [RUN(SAMN08109817):spots="85007851"], i.e. 122 M and 170 M reads, near the stated depth.

</details>

## PRJNA779416 1

[PRJNA779416](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA779416/) · Petromyzon marinus comparative sequencing of DNA from different tissues · 1 sample · part of the project, assigned by sample

**P3** · [Timoshevskaya N, Eskut KI, Timoshevskiy VA, Robb SMC, Holt C, Hess JE, et al. (2023) An improved germline genome assembly for the sea lamprey Petromyzon marinus illuminates the evolution of germline-specific chromosomes. Cell Reports 42:112263](https://doi.org/10.1016/j.celrep.2023.112263)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 Data: "Comparative sequencing datasets for P. marinus are deposited under BioProject PRJNA779416" [P3:Data and code availability]. P3 Methods: germline-specific regions "were identified using &#126;52X coverage in germline (sperm) reads (413 million 150 bp Illumina NovaSeq 6000 read pairs) and &#126;96X coverage in somatic (blood) reads (486 million 150 bp Illumina read pairs)" [P3:Method details]; the sheet run SRR16928913 has 486,298,476 spots on a NovaSeq 6000 [RUN(SAMN23067069):spots="486298476"] [RUN(SAMN23067069):Model="Illumina NovaSeq 6000"] and is the blood library [RUN(SAMN23067069):LibraryName="Male7219b"]. P3 names the animal "Petromyzon marinus, adult, male, Male7219" [P3:Experimental model]. The key resources table of P3 gives "Sea Lamprey male testes &#124; Male7219 &#124; SAMN23067069" and "Sea Lamprey male blood &#124; Male7219 &#124; SAMN23067060", swapped relative to the BioSample [R(SAMN23067069):name="Blood DNA Male7219"] and the read counts; see papers_notes.md.

</details>

<details>
<summary>Other candidates considered</summary>

P4 is the source of the liver run of the same animal (row below) and does not describe this blood run [P4].

</details>

## PRJNA779416 2

[PRJNA779416](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA779416/) · Petromyzon marinus comparative sequencing of DNA from different tissues · 1 sample · part of the project, assigned by sample

**P4** · [Timoshevskiy VA, Timoshevskaya N, Eskut KI, Rajandran K, Smith JJ (2025) Biparental inheritance of germline-specific chromosomes in the sea lamprey and their roles in oocytes. Proceedings of the National Academy of Sciences USA 122:e2421883122](https://doi.org/10.1073/pnas.2421883122)  
Link: `accession_in_text`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 Results: "We aligned germline (testes, SRR16928914) and somatic (liver, SRR30991392) reads from the same male individual to the new female liver genome assembly" [P4:Results]; Methods: "mapping male germline and somatic short reads (PRJNA779416)" [P4:Materials and Methods]. SRR30991392 is the sheet run [RUN(SAMN44282437):Run="SRR30991392"] [RUN(SAMN44282437):LibraryName="Male7219liver"]. P4 does not say it generated the liver reads and its data statement lists other accessions only ("GSE280458, PRJNA1174724 ... SRP009181") [P4:Data availability]. It is the only paper found that names this run, it comes from the same laboratory (corresponding author J.J. Smith, who holds the project grants [D2]), it was received in October 2024, and the run was released on 2025-11-01 [RUN(SAMN44282437):ReleaseDate="2025-11-01 00:14:07"], after P3 (2023), which describes only the sperm and blood libraries. On that basis P4 is taken as the paper that first used and reported these data.

</details>

<details>
<summary>Other candidates considered</summary>

P3 predates this run and describes only sperm and blood libraries of Male7219 [P3:Method details].

</details>

## PRJNA1024071

[PRJNA1024071](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1024071/) · Cyclostome phylogeny · 5 samples

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

No paper found that generated or describes the five P. marinus runs (SRR26284222, SRR26284210, SRR26284188, SRR26284183, SRR26284181). The project holds 80 runs of many cyclostome species [D1] and describes only "Phylogenetic analysis of cyclostomes" [BP(PRJNA1024071)]; the record names no paper and says nothing about publication status [D2]. The only paper citing the project, P5, deposits a Geotria australis and a Caspiomyzon wagneri run there: "Whole genome sequences for G. australis (SRR26437263) and C. wagneri (SRR26284203) are deposited in the Sequence Read Archive (BioProject accession number PRJNA1024071)" [P5:Methods]; it does not mention P. marinus.

</details>

<details>
<summary>Other candidates considered</summary>

P5: generated other species' runs in this BioProject; no P. marinus data [P5:Methods].

</details>

## PRJNA720393

[PRJNA720393](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA720393/) · NOAA Genome Skimming of Marine animals inhabiting the US Exclusive Economic Zone · 4 samples

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

No paper found for the four P. marinus genome skims (SRR36182835, SRR37083676, SRR37083673, SRR38066845), released 2025-11-25 to 2026-04-13 [RUN(SAMN52826238):ReleaseDate="2025-11-25 08:04:53"] [RUN(SAMN57239938):ReleaseDate="2026-04-13 06:49:41"]. The project is a Smithsonian/NOAA barcode reference effort: "Each sample is voucher-based using curated and well identified specimens residing in museum collections" [BP(PRJNA720393)]; it has 5,260 runs [D1], parent PRJNA81359, and no publication link or unpublished statement [D2]. The project methods paper P6 covers other taxa sequenced before 2022; two of these vouchers were collected in 2024 [R(SAMN52826238):collection_date="2024-04-04"] [R(SAMN57239938):collection_date="2024-04-17"].

</details>

<details>
<summary>Other candidates considered</summary>

P6 (methods paper of the project, deposits under PRJNA720393 but reports other taxa and predates these specimens) [P6]. Europe PMC hits on other taxa, titles only checked: 10.1002/ece3.71795, 10.1002/ece3.71412, 10.7717/peerj.20029, 10.1007/s11033-024-09780-3.

</details>

## Other papers in the review

**P5** · [Morimoto R, Zhang G, Thomas OS, Docker MF, Yick JL, Devloo-Delva F, et al. (2025) Lamprey FOXN1 rescues the block of thymic epithelial cell development in the mouse Foxn1-deficient thymic rudiment. Proceedings of the National Academy of Sciences USA 122:e2520664122](https://doi.org/10.1073/pnas.2520664122)

**P6** · [Hoban ML, Whitney J, Collins AG, et al. (2022) Skimming for barcodes: rapid production of mitochondrial genome and nuclear ribosomal repeat reference markers through shallow shotgun sequencing. PeerJ 10:e13790](https://doi.org/10.7717/peerj.13790)

**P7** · [Timoshevskiy VA, Timoshevskaya NY, Smith JJ (2019) Germline-specific repetitive elements in programmatically eliminated chromosomes of the sea lamprey (Petromyzon marinus). Genes 10:832](https://doi.org/10.3390/genes10100832)

**P8** · [Yasmin T, Grayson P, Docker MF, et al. (2022) Pervasive male-biased expression throughout the germline-specific regions of the sea lamprey genome supports key roles in sex differentiation and spermatogenesis. Communications Biology 5:434](https://doi.org/10.1038/s42003-022-03375-z)

**P9** · [Angeloni A, Fissette S, Kaya D, et al. (2024) Extensive DNA methylome rearrangement during early lamprey embryogenesis. Nature Communications 15:1977](https://doi.org/10.1038/s41467-024-46085-2)
