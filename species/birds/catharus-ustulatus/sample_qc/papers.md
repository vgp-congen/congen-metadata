# *Catharus ustulatus* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA275819](#prjna275819) | 5 | Delmore et al. 2015, Molecular Ecology |
| [PRJNA321499](#prjna321499) | 2 | Delmore et al. 2016, Current Biology |
| [PRJNA1008127](#prjna1008127) | 1 | No source paper found |
| [PRJNA761298](#prjna761298) | 2 | Termignoni-Garcia et al. 2022, Genome Biology and Evolution |
| [PRJNA979932](#prjna979932) | 22 | Justen et al. 2024, Proceedings of the National Academy of Sciences USA |
| [PRJNA1024534](#prjna1024534) | 17 | Blain et al. 2024, Ecology Letters |
| [PRJNA1130443 1](#prjna1130443-1) | 1 | Pegan et al. 2025, Nature Ecology &amp; Evolution |
| [PRJNA1130443 2](#prjna1130443-2) | 1 | No source paper found |

## PRJNA275819

[PRJNA275819](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA275819/) · Whole genome sequencing of Swainson's thrushes · 5 samples

**P1** · [Delmore KE, Hübner S, Kane NC, Schuster R, Andrew RL, Câmara F, Guigó R, Irwin DE (2015). Genomic analysis of a migratory divide reveals candidate genes for migration and implicates selective sweeps in generating islands of differentiation. Molecular Ecology 24(8):1873-1888](https://doi.org/10.1111/mec.13150)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 Data accessibility: "Raw Illumina sequencing data for the genome assembly and pooled populations have been deposited in the Sequencing Read Archive (SRA, BioProject PRJNA275819; barcodes provided in Table S1" [P1:Data accessibility]. P1 describes generating both kinds of sheet data: four pools of "n = 10 male birds/population" with barcoded 300-bp libraries [P1:Methods], matching the four pool samples by site and barcode [R(SAMN03353677):geo loc name="Canada: Vancouver, British Columbia"] [RUN(SAMN03353677):LibraryName="Lane3_tagged_barcodeACTTGA"] (Table S1 ACTTGA for Vancouver) [P1:Table S1], and 2-kb and 4-kb mate-pair libraries of the genome bird KF01K01, matching [RUN(SAMN03353681):LibraryName="KF01K011MP2K"] by name and by read count (Table S1 133,637,220 raw reads = twice the run's 66,818,610 spots) [P1:Table S1]. Discrepancies: two barcodes differ by one base from Table S1, and the two coastal pools each carry an extra run with identical read counts (SRR1813059, SRR1813075) that no Table S1 total explains [D1].

</details>

<details>
<summary>Other candidates considered</summary>

P2 (10.1016/j.cub.2016.06.015) reuses the P1 pool results only as published FST, not the reads.

</details>

## PRJNA321499

[PRJNA321499](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA321499/) · Catharus ustulatus Raw sequence reads · 2 samples

**P2** · [Delmore KE, Toews DPL, Germain RR, Owens GL, Irwin DE (2016). The genetics of seasonal migration and plumage color. Current Biology 26(16):2167-2173](https://doi.org/10.1016/j.cub.2016.06.015)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 Accession numbers: "The accession number for the raw sequencing reads reported in this paper is NCBI Short Read Archive: PRJNA321499" [P2:Accession numbers]; P2 genotyped "190 birds from the center of this zone using 59,485 SNPs" [P2:Results], and the project holds the two GBS lanes [BP(PRJNA321499)] "Genotyping-by sequencing data from hybrid populations" [RUN(SAMN04998769):LibraryName="GBS Lane 1"]. The Supplemental Experimental Procedures with the GBS methods were not obtained.

</details>

## PRJNA1008127

[PRJNA1008127](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008127/) · Catharus ustulatus (Swainson's thrush) genome, bCatUst1, sequence data. · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

VGP reference-specimen raw data for bCatUst1 [BP(PRJNA1008127)] "Sequence data for Catharus ustulatus (Swainson's thrush) genome, bCatUst1" [R(SAMN12618602):isolate="bCatUst1"]; the BioProject sits under umbrella PRJNA562193 and does not say the data are unpublished. No paper describing generation of these 10x runs (released 2023-08-22) was found. Papers citing bCatUst1 or GCA_009819885 use the assembly, not these reads.

</details>

<details>
<summary>Other candidates considered</summary>

10.7554/eLife.90848 (P14) and 10.1080/21541264.2025.2521764 cite bCatUst1 as a reference assembly only; P3 uses GCF_009819885.2 as its inland reference [P3:SI Appendix].

</details>

## PRJNA761298

[PRJNA761298](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA761298/) · Comparative population genomics of cryptic speciation and adaptive divergence in Bicknell's and Gray-cheeked Thrushes (Aves: Catharus bicknelli and C. minimus) Journal: Genome Biology and Evolution · 2 samples

**P9** · [Termignoni-Garcia F, Kirchman JJ, Clark J, Edwards SV (2022). Comparative population genomics of cryptic speciation and adaptive divergence in Bicknell's and Gray-cheeked thrushes (Aves: Catharus bicknelli and Catharus minimus). Genome Biology and Evolution 14(1):evab255](https://doi.org/10.1093/gbe/evab255)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P9 Data availability: "The raw Illumina sequencing reads and assembled reference genomes and museum vouchers analyzed in this article are available at NCBI, Bioproject number PRJNA761298" [P9:Data availability]; P9 sequenced "two Swainson's Thrushes (C. ustulatus) to serve as an outgroup" [P9:Methods], listed in Table S1 as MCZ 348330 (barcode AGGTAC) and NYSM 15384 (barcode ATCCGC) [P9:Table S1], matching [R(SAMN21302709):specimen voucher="MCZ-348330"] [RUN(SAMN21302709):LibraryName="AGGTAC"] and [R(SAMN21302710):specimen voucher="NYSM-15384"] [RUN(SAMN21302710):LibraryName="ATCCGC"].

</details>

## PRJNA979932

[PRJNA979932](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA979932/) · Mapping seasonal migration in a songbird hybrid zone. · 22 samples

**P3** · [Justen HC, Easton WE, Delmore KE (2024). Mapping seasonal migration in a songbird hybrid zone -- heritability, genetic correlations, and genomic patterns linked to speciation. Proceedings of the National Academy of Sciences USA 121(18):e2313442121](https://doi.org/10.1073/pnas.2313442121)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 Data availability: "The raw sequencing data are available on the SRA under BioProject: PRJNA979932" [P3:Data availability]; the BioProject title is the P3 title [BP(PRJNA979932)] "Mapping seasonal migration in a songbird hybrid zone". P3 sd03 lists all 22 sheet birds by ID (10 hybrid radio juveniles, 3 hybrid archival adults, 9 pure archival adults) [P3:sd03], e.g. [R(SAMN35616344):isolate="KF01K01"] at row 306. P3 describes the low-coverage libraries of tagged birds and the high-coverage parental libraries (Nextera DNA Flex, 18x), the latter "described by Louder et al." [P3:Methods]. P8 (Louder et al.) deposited only RNA-seq under PRJNA960838 [D2], so the high-coverage WGS reads were first released in this project with P3.

</details>

<details>
<summary>Other candidates considered</summary>

P8 (10.1038/s41467-023-44352-2) describes the high-coverage parental WGS method but its data statement names only PRJNA960838, an RNA-seq project [D2]. P14 (10.7554/eLife.90848; preprint 2023) reuses KF01K01 (SRS18060177) as its C. u. ustulatus genome and lists PRJNA979932 as the dataset "Mapping seasonal migration in a songbird..." [P14:Data availability]. Later papers citing the project as their data: P4, P6, P7, 10.1093/jeb/voaf148, 10.1098/rstb.2025.0021, 10.21203/rs.3.rs-8108392/v1, 10.1111/mec.17635 (with PRJNA1112856), 10.1093/molbev/msag266 (WGS under PRJNA979932).

</details>

## PRJNA1024534

[PRJNA1024534](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1024534/) · Swainson's thrush hybrid zone sequencing · 17 samples

**P4** · [Blain SA, Justen HC, Easton W, Delmore KE (2024). Reduced hybrid survival in a migratory divide between songbirds. Ecology Letters 27(4):e14420](https://doi.org/10.1111/ele.14420)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 Data availability: "All sequences have been uploaded to the NCBI Sequence Read Archive under BioProject numbers PRJNA979932 and PRJNA1024534 (Table S1)" [P4:Data availability statement], and the BioProject description is the P4 abstract [BP(PRJNA1024534)] ("We provide the first direct test of the second prediction here with one of the largest existing avian tracking datasets"). P4 sequenced tagged adults (2010-2012, 2019-2022) and radio-tagged juveniles (2019-2022) from the hybrid zone to low coverage [P4:Methods], with permits for British Columbia, Alaska and Washington [P4:Methods]. P4 Table S1, which lists the birds, was not obtained, so membership of each sheet bird is not checked: P6 Table S1 lists 13 of the 17 sheet birds under PRJNA1024534 [P6:Table S1] and P7 lists the hatch-year birds [P7:MOESM6], e.g. [R(SAMN37694810):isolate="DH27H05"]. The Washington birds bird_Y and bird_Z_plus (not banded in P6) may instead have been added for P6, which names the same project.

</details>

<details>
<summary>Other candidates considered</summary>

P6 (10.1093/molbev/msaf044) and P7 (10.1038/s41467-025-63188-6) name PRJNA1024534 with PRJNA979932 and PRJNA1157204 and follow the P3 methods; they postdate P4 and the BioProject description is the P4 abstract. 10.1098/rstb.2025.0021 and 10.21203/rs.3.rs-8108392/v1 cite the project as data used.

</details>

## PRJNA1130443 1

[PRJNA1130443](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1130443/) · Comparative phylogeography of North American migratory birds · 1 sample · part of the project, assigned by run

**P10** · [Pegan TM, Kimmitt AA, Benz BW, Weeks BC, Aubry Y, Burg TM, Hudon J, Jones AW, Kirchman JJ, Ruegg KC, Winger BM (2025). Long-distance seasonal migration to the tropics promotes genetic diversity but not gene flow in boreal birds. Nature Ecology &amp; Evolution](https://doi.org/10.1038/s41559-025-02699-3)  
Link: `bioproject_link`

<details>
<summary>Evidence linking these samples to the source</summary>

The BioProject links the P10 preprint [BP(PRJNA1130443)] "Population genetic consequences of the seasonal migrations of birds" (P12). P12 Data S1 lists specimen 72718 (CMNH, Minnesota, 47.87173, -92.12053) with 2.781 Gb total bases [P12:Data S1 row 72718], and P11 Dataset S1 gives its SRA BioSample as SAMN42203754 [P11:Dataset S1 row 72718]; the HiSeq run [RUN(SAMN42203754):LibraryName="C72718"] has 2,782,361,400 bases. P12: "We sequenced DNA from 1673 samples" [P12:Methods]. P10 article text not obtained (P11 and P12 read instead).

</details>

<details>
<summary>Other candidates considered</summary>

P13 (10.1093/gbe/evaf205) and 10.1111/eva.70163 reuse PRJNA1130443 data and attribute it to Pegan et al. 2025.

</details>

## PRJNA1130443 2

[PRJNA1130443](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1130443/) · Comparative phylogeography of North American migratory birds · 1 sample · part of the project, assigned by run

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

NovaSeq X run of the same specimen [RUN(SAMN42203754):LibraryName="72718"] (15.9 Gb, released 2025-02-25). Neither P11 nor P12 counts these bases (2.781 Gb total for 72718) [P11:Dataset S1 row 72718]; P13 and eva.70163 mention NovaSeq X sequencing in general but give no per-sample yield for 72718 [P13:Methods]. No source found for this run.

</details>

<details>
<summary>Other candidates considered</summary>

P13 (10.1093/gbe/evaf205): lists 72718 (SAMN42203754) in Dataset S4 but reports about 2.8x mean coverage and no top-up. 10.1111/eva.70163: new sequencing was of Appalachian samples; 72718 is from Minnesota.

</details>

## Other papers in the review

**P5** · [Blain SA, Justen HC, Easton W, Delmore KE (2024). Reduced hybrid survival in a migratory divide between songbirds. bioRxiv 2024.01.23.576948 (preprint of P4)](https://doi.org/10.1101/2024.01.23.576948)

**P6** · [Blain SA, Justen HC, Langdon QK, Delmore KE (2025). Repeatable selection on large ancestry blocks in an avian hybrid zone. Molecular Biology and Evolution 42(3):msaf044](https://doi.org/10.1093/molbev/msaf044)

**P7** · [Justen HC, Blain SA, Delmore KE (2025). The genetics of extrinsic postzygotic selection in a migratory divide between subspecies of the Swainson's thrush. Nature Communications 16:7897](https://doi.org/10.1038/s41467-025-63188-6)

**P8** · [Louder MIM, Justen H, Kimmitt AA, Lawley KS, Turner LM, Dickman JD, Delmore KE (2024). Gene regulation and speciation in a migratory divide between songbirds. Nature Communications 15:98](https://doi.org/10.1038/s41467-023-44352-2)

**P12** · [Pegan TM, Kimmitt AA, Benz BW, Weeks BC, Aubry Y, Burg TM, Hudon J, Jones AW, Kirchman JJ, Ruegg KC, Winger BM (2024). Population genetic consequences of the seasonal migrations of birds. bioRxiv 2024.06.28.601242 (preprint of P10)](https://doi.org/10.1101/2024.06.28.601242)

**P13** · [Pegan TM, Winger BM (2025). Large inversion polymorphisms are widespread in North American songbirds. Genome Biology and Evolution 17:evaf205](https://doi.org/10.1093/gbe/evaf205)

**P14** · [Winker K, Delmore KE (2025). Seasonally migratory songbirds have different historic population size characteristics than resident relatives. eLife 12:RP90848](https://doi.org/10.7554/eLife.90848)
