# *Poecile atricapillus* · Source papers

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA545868](#prjna545868) | 1 | Feng et al. 2020, Nature |
| [PRJNA893818](#prjna893818) | 34 | Grabenstein et al. 2025, Evolution |

## PRJNA545868

[PRJNA545868](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA545868/) · Bird 10,000 Genomes (B10K) Project - Family phase · 1 sample

**P2** · [Feng S, Stiller J, Deng Y, et al. (2020). Dense sampling of bird diversity increases power of comparative genomics. Nature 587(7833):252-257](https://doi.org/10.1038/s41586-020-2873-9)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P2 data availability: "Genome sequencing data, the genome assemblies and annotations of 267 species generated in this study have been deposited in the NCBI SRA and GenBank under accession PRJNA545868" [P2:Data availability]; the BioProject links P2 (PMID 33177665) [BP(PRJNA545868)]. P2 Supplementary Table 2 lists genome ID OUT-0023, Poecile atricapillus, "Release in this paper: yes", BioProject PRJNA545868, libraries "short fragment libraries: 180bp; mate-pair libraries: 3kb, 8kb", ALLPATHS-LG, contributors Nancy Chen, Irby J. Lovette and Scott A. Taylor [P2:Supplementary Table 2], matching the sheet sample [R(SAMN12253993):isolate="OUT-0023"] and its contact list. The sheet run is the 3-kb library [RUN(SAMN12253993):LibraryName="Chickadee_3k_NoIndex_L003"] (ENA SRX6608210 design "insert size 3000") [D2:SRX6608210]

</details>

<details>
<summary>Other candidates considered</summary>

None found: no other paper describes generating the OUT-0023 libraries

</details>

## PRJNA893818

[PRJNA893818](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA893818/) · Disturbance-mediated hybridization leads to extensive local introgression in common backyard birds · 34 samples

**P1** · [Grabenstein KC, Theodosopoulos AN, Semenov GA, Kenyon HL, Pravosudov VV, Taylor SA (2025). Extensive local introgression despite rare contemporary hybridization between two backyard songbirds. Evolution 79(12):2819-2833](https://doi.org/10.1093/evolut/qpaf198)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

The authors' Dryad dataset for P1 (D1, published with the article and listing it as a related work) states: "The raw sequence data generated in this study from chickadees are deposited in the NCBI Sequence Read Archive (SRA) database under accession code PRJNA893818" [D1:README, Access information]. P1 itself is closed (not obtained); its abstract (Crossref) describes "569 whole genomes" of black-capped and mountain chickadees from Boulder County, matching [BP(PRJNA893818)] ("Evaluated hybridization between black-capped and mountain chickadees in Boulder County, CO using 3 years of monitored breeding populations"). The project holds 166 runs (102 recorded as Poecile atricapillus, 64 as P. gambeli; SRA study SRP404321, submitted by University of Colorado, Boulder, contact Kathryn Grabenstein, the first author) [D2:filereport_PRJNA893818] [D6]; all 34 sheet runs are NovaSeq 6000 libraries of this submission (Nextera XT in the two experiment records checked, SRX18010347 and SRX18010206) [RUN(SAMN31432627):LibraryName="P1-18-5"] [RUN(SAMN31432734):LibraryName="P1-3-17"]. The data statement is read from the author-supplied dataset description, not the article (SPEC 8 clarification); P1's methods and per-bird tables could not be checked. Fifteen of the sheet birds (2830_31820 ... 2830_31862) are also listed in P3 Table S1 as Boulder black-capped chickadees mist-netted in June-July 2018, with matching band numbers [R(SAMN31432630):Banding Number="2830_31820"] [P3:Supplementary Table S1]

</details>

<details>
<summary>Other candidates considered</summary>

P3 (Semenov et al. 2025, Evolution Letters) lists 15 of these birds by band number and library index (e.g. 2830_31820_S1_L003) as its "Allopatric" Colorado black-capped reference sample and sequenced to about 15x with Nextera XT on NovaSeq 6000 [P3:Supplementary Methods], but it names no SRA accession: its data statement points only to Dryad 10.5061/dryad.fn2z34v68 [P3:Data and code availability]. It is a second paper describing the same birds (cited for origin), not the credited source of these runs. 10.1111/gcb.16476 (Grabenstein et al. 2023, Global Change Biology): earlier range-wide ddRAD study of 409 birds (Dryad 10.5061/dryad.573n5tbb8 landing text), not whole genomes. 10.1002/ece3.8756 (Grabenstein et al. 2022): range-wide body-condition study, no 2018-2021 genomes. 10.1093/jeb/voae114 and 10.1093/ornithology/ukad033: song and parasite studies of the same system, not sequence sources

</details>

## Other papers in the review

**P3** · [Semenov G, Kenyon H, Funk E, Anderson W, McQuillan M, Spinelli J, Russell A, Martinez N, Van Huynh A, Alexander A, Schweizer R, Linck E, Cheviron Z, Carling M, Roth T, Robbins M, Rice A, Taylor S (2025). Replicate geographic transects across a hybrid zone reveal parallelism and differences in the genetic architecture of reproductive isolation. Evolution Letters 9(4):421-433](https://doi.org/10.1093/evlett/qraf009)
