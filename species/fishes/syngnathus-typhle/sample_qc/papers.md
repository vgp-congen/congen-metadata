# *Syngnathus typhle* · Source papers

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB32126](#prjeb32126) | 1 | Roth et al. 2020, Proceedings of the National Academy of Sciences USA |
| [PRJEB48726](#prjeb48726) | 24 | Knutsen et al. 2022, Molecular Ecology |
| [PRJNA607895](#prjna607895) | 1 | Margaryan et al. 2021, Environmental DNA |

## PRJEB32126

[PRJEB32126](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB32126/) · Evolution of pregnancy reveals remodeling of vertebrate immunity · 1 sample

**P2** · [Roth O, Solbakken MH, Tørresen OK, Bayer T, Matschiner M, Baalsrud HT, Hoff SNK, Brieuc MSO, Haase D, Hanel R, Reusch TBH, Jentoft S (2020). Evolution of male pregnancy associated with remodeling of canonical vertebrate immunity in seahorses and pipefishes. Proceedings of the National Academy of Sciences USA 117(17):9431-9439](https://doi.org/10.1073/pnas.1916251117)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "The sequences reported in this paper have been deposited in the European Nucleotide Archive ... (accession no. PRJEB32126)" [P2:Data deposition]. The paper generated these reads: SI section 2.2 "two paired end libraries (180 bp and 300 bp insert size, 100 bp read length) were sequenced on the Illumina platform using HiSeq 2000 instruments at the Norwegian Sequencing Centre" and section 2.3 "S. typhle was assembled based on 35 Gbp of the 180 bp insert size library, 37 Gbp of the 300 bp insert size library" [P2:SI Appendix 2.2-2.3]. The sheet runs are the Syty_180 and Syty_300 libraries [RUN(SAMEA5563360):LibraryName="Syty_180"] [RUN(SAMEA5563360):LibraryName="Syty_300"]; their bases sum to 35.08 Gbp (ERR3278810 + ERR3278811) and 37.21 Gbp (ERR3278812 + ERR3278813), matching the paper. The BioSample centre is CEES (University of Oslo) [R(SAMEA5563360):INSDC center name="CEES"]. The ENA report lists five further Syty libraries (3 kbp, 8 kbp, 10 kbp mate pairs, ERR3278814-ERR3278818) that are not on the sheet [D2].

</details>

<details>
<summary>Other candidates considered</summary>

none (the Europe PMC full-text search for PRJEB32126 returned only P2)

</details>

## PRJEB48726

[PRJEB48726](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB48726/) · Gene flow in coastal fishes in Norway · 24 samples

**P1** · [Knutsen H, Catarino D, Rogers L, Sodeland M, Mattingsdal M, Jahnke M, Hutchings JA, Mellerud I, Espeland SH, Johanneson K, Roth O, Hansen MM, Jentoft S, André C, Jorde PE (2022). Combining population genomics with demographic analyses highlights habitat patchiness and larval dispersal as determinants of connectivity in coastal fish species. Molecular Ecology 31(9):2562-2577](https://doi.org/10.1111/mec.16415)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "The WGS data used in the study have been uploaded to the European Nucleotide Archive, ENA, accession no. PRJEB48726" [P1:Data availability]. The paper generated these data: "a subset of four pipefish individuals were taken from eight of the 16 locations, resulting in 32 individuals for WGS" sequenced with the "Illumina TruSeq DNA PCR Free protocol" on the "Illumina HiSeq platform at the Norwegian High-Throughput Sequencing Centre" [P1:2.3]. The ENA project holds exactly 32 WGS runs on HiSeq 2500 from 32 male samples, four from each of eight localities [D2]; the BioProject description says "We used whole genome sequencing to study demographic history" in the broadnosed pipefish [BP(PRJEB48726)]. The ENA total of 821,254,089 read pairs (mean 25.7 M) is close to the paper's "848,053,562 reads (mean 26,501,673 per individual)" [P1:2.3]. 24 of the 32 runs are on the sheet; the other eight (SYN6, SYN50, SYN52, SYN53, SYN64, SYN91, SYN94, SYN252) are the eight lowest-yield runs (21.6-23.7 M pairs) [D2].

</details>

<details>
<summary>Other candidates considered</summary>

none (Europe PMC full-text search for PRJEB48726 returned only P1; ERP133134 returned 0)

</details>

## PRJNA607895

[PRJNA607895](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA607895/) · Raw sequence reads from Danish species · 1 sample

**P3** · [Margaryan A, Noer CL, Richter SR, Restrup ME, Bülow-Hansen JL, Leerhøi F, Langkjær EMR, Gopalakrishnan S, Carøe C, Gilbert MTP, Bohmann K (2021). Mitochondrial genomes of Danish vertebrate species generated for the national DNA reference database, DNAmark. Environmental DNA 3(2):472-480](https://doi.org/10.1002/edn3.138)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "Raw sequencing data are deposited in the SRA under project number PRJNA607895" [P3:Data availability statement]. The paper generated genome-skimming data from "210 vouchered vertebrate specimens collected across Denmark", libraries "aiming at ca. 5 Gb/library and principally sequenced on the Illumina HiSeq 4,000 platform using 150 bp paired-end chemistry" [P3:2.1-2.2]. The sheet run is library DM176 on HiSeq 4000 with 4.03 Gbp [RUN(SAMN14333275):LibraryName="DM176"] [RUN(SAMN14333275):Model="Illumina HiSeq 4000"], from the University of Copenhagen [R(SAMN14333275):INSDC center name="University of Copenhagen"], matching the design; the BioProject says the reads were "sequenced with the purpose of assembling mito genomes" of Danish species [BP(PRJNA607895)]. The per-specimen Table S1 was not obtained [P3], so the DM176 row itself could not be read.

</details>

<details>
<summary>Other candidates considered</summary>

Europe PMC hits for PRJNA607895: 10.1186/s12864-026-12770-3 (Apis mellifera insecticide-resistance study) and 10.1093/nargab/lqab071 (CONSULT contamination-removal method), both reuse of other runs of the project, not of this specimen

</details>

## Other papers in the review

**P4** · [Drewalowski J, Taub E, Abashkina M, Trillo O, Rosenqvist G, Kliver S, Kovacic I, Mak SST, Bogaards J, Kvarnemo C, Petersen B, Nesme J, Gouillieux B, Møller PR, Larsen RS, Gilbert MTP, Mobley KB, Stiller J (2026). Convergent molecular changes in populations of two pipefish species in the Baltic Sea. bioRxiv preprint](https://doi.org/10.64898/2026.09.23.753463)

**P5** · [Dubin A, Parker J, Böhne A, Roth O (2025). Sexual antagonism and sex determination in three syngnathid species alongside a male pregnancy gradient. Genome Biology and Evolution 17(7):evaf103](https://doi.org/10.1093/gbe/evaf103)
