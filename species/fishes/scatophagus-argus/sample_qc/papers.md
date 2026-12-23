# *Scatophagus argus* · Source papers

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJNA559409](#prjna559409) | 2 | Huang et al. 2019, Animals |
| [PRJNA637812 1](#prjna637812-1) | 1 | Huang et al. 2021, Genome Biology and Evolution |
| [PRJNA637812 2](#prjna637812-2) | 6 | No source paper found |
| [PRJNA688809](#prjna688809) | 1 | Pan et al. 2021, Mitochondrial DNA Part B |
| [PRJNA936574](#prjna936574) | 1 | No source paper found |
| [PRJNA1008551](#prjna1008551) | 1 | No source paper found |

## PRJNA559409

[PRJNA559409](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA559409/) · Genome survey sequencing of Scatophagus argus · 2 samples

**P1** · [Huang Y, Jiang D, Li M, Mustapha UF, Tian C, Chen H, Huang Y, Deng S, Wu T, Zhu C, Li G (2019). Genome Survey of Male and Female Spotted Scat (Scatophagus argus). Animals 9(12):1117](https://doi.org/10.3390/ani9121117)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 states for its two genome-survey fish "Entire read sets were deposited in the short read archive (SRA) databank ... and are available under accession number PRJNA559409" [P1:2.2. Whole Genome Sequencing], and describes generating them: "Two adults, one female and one male, were subjected to genome sequencing" [P1:2.1. Sample and Tissue Collection] with "Two paired-end libraries with an insert size of 350 base pairs (bp)" on HiSeq X Ten [P1:2.2. Whole Genome Sequencing]. Volumes match exactly: "A total of 55.809 and 51.154 GB of raw data were generated from female and male" [P1:3.1. Genome Sequencing and Sequence Quality Estimation] against [RUN(SAMN12541485):bases="55808601300"] (female, [R(SAMN12541485):sex="female"]) and [RUN(SAMN12541486):bases="51153870900"] (male, [R(SAMN12541486):sex="male"]); submitter [RUN(SAMN12541485):CenterName="GUANGDONG OCEAN UNIVERSITY"], the authors' institution.

</details>

<details>
<summary>Other candidates considered</summary>

10.1093/gbe/evab092 (P2, Huang et al. 2021): lists the female's 55.81 Gb of Illumina data in its genome Table S1 [P2:Supplementary Table S1] and cites P1 for the k-mer genome size, i.e. reuses these reads; generates no PRJNA559409 runs. 10.1038/s42003-025-08056-1 (P3): cites the female Illumina data through P2; reuse.

</details>

## PRJNA637812 1

[PRJNA637812](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA637812/) · Scatophagus argus Genome sequencing · 1 sample · part of the project, assigned by sample

**P2** · [Huang Y, Mustapha UF, Huang Y, Tian C, Yang W, Chen H, Deng S, Zhu C, Jiang D, Li G (2021). A Chromosome-Level Genome Assembly of the Spotted Scat (Scatophagus argus). Genome Biology and Evolution 13(6):evab092](https://doi.org/10.1093/gbe/evab092)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "The raw genome and RNA sequencing data have been submitted to the Sequence Read Archive (SRA) database under Bioproject number PRJNA637812" [P2:Data Availability]. P2 generated a Hi-C library from its single genome fish ("An adult female spotted scat ... reared in the breeding center of Guangdong Ocean University" [P2:Sample Collection and DNA Extraction]; "The Hi-C library (350 bp insert size) ... Sequencing was done using the Illumina HiSeq X Ten platform" [P2:Library Construction and Genome Sequencing]), which is this run: [RUN(SAMN15158754):LibraryName="muscle_genome_Hic"], [RUN(SAMN15158754):Model="HiSeq X Ten"], a female [R(SAMN15158754):sex="female"] muscle sample [R(SAMN15158754):tissue="muscle"] whose BioSample also carries the PacBio run of the assembly (library muscle_genome_PacBio, not on the sheet) [D1:filereport_PRJNA637812.tsv]. Released [RUN(SAMN15158754):ReleaseDate="2021-02-03 02:17:58"], the paper's year. Discrepancy: 41.7 Gb deposited against "69.50 Gb (121× sequence coverage) clean reads" reported for Hi-C [P2:Genome Sequencing and Assembly], the same coverage P2 gives for its 69.52 Gb of PacBio data, so the figure may be a copy error; the run may also be a subset.

</details>

<details>
<summary>Other candidates considered</summary>

10.1038/s42003-025-08056-1 (P3, Huang et al. 2025): names PRJNA637812 and says "the raw genome sequencing data was deposited at NCBI under BioProject PRJNA637812" for the female genome of its "previous study" (P2), i.e. reuse for this run; P3 generated other PRJNA637812 runs (male SAMN27553865, not on the sheet).

</details>

## PRJNA637812 2

[PRJNA637812](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA637812/) · Scatophagus argus Genome sequencing · 6 samples · part of the project, assigned by sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

Six blood resequencing samples, one run each, released with the project [RUN(SAMN16236978):ReleaseDate="2021-02-03 02:17:58"] by [RUN(SAMN16236978):CenterName="GUANGDONG OCEAN UNIVERSITY"], about 69-84 Gb each, e.g. [RUN(SAMN16361240):bases="83721797400"]; BioSamples [R(SAMN16236978):isolate="Zhuhai"], [R(SAMN16236978):tissue="blood"]. Neither paper that cites the project describes them: P2 sequenced one female (PacBio, Hi-C, RNA) and no blood [P2:Materials and Methods]; P3's resequenced spotted scat were "30 females and 30 males" bought at "Xiashan Market for Aquatic Products" [P3:Methods, Sample collection, library construction and genome sequencing] at about 4.3-5.9 Gb each [P3:Supplementary Table 5], deposited in PRJNA825131, which does not fit six Zhuhai fish at about 70-84 Gb deposited in 2021. The BioProject does not say the data are unpublished, so the status is none found.

</details>

<details>
<summary>Other candidates considered</summary>

10.1093/gbe/evab092 (P2): describes only its genome female; no blood samples. 10.1038/s42003-025-08056-1 (P3): its Sc. argus resequencing is 60 market fish in PRJNA825131 at 4-6 Gb each; its genome male SAMN27553865 is another PRJNA637812 BioSample. 10.3390/ani12050613 (P6) and 10.1186/s12864-020-6658-1 (P5): same group, no accession for these samples (P6 text has no NCBI accession; P5 cites PRJNA578058). Open-access GOU spotted scat papers PMC12153687, PMC11070376, PMC13604722 and PMC13603140 were fetched by a helper and grepped: none names PRJNA637812, PRJNA559409, SRR runs or blood resequencing.

</details>

## PRJNA688809

[PRJNA688809](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA688809/) · Scatophagus argus mitochondrion seqrencing · 1 sample

**P4** · [Pan C, Gao C, Chen T, Yang C, Zeng D, Feng P, Jiang W, Chen X, Peng M (2021). The complete mitochondrial genome of Scatophagus argus (Perciformes, Scatophagidae) from Beibu Bay and phylogenetic analysis. Mitochondrial DNA Part B 6(9):2544-2545](https://doi.org/10.1080/23802359.2021.1959445)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

Data statement: "The associated BioProject, SRA, and Bio-Sample numbers are PRJNA688809, SRR13336106, and SAMN17189441, respectively" [P4:Data availability statement]. P4 generated the run: "The total genomic DNA from the muscle of an individual was extracted ... DNA libraries were constructed using the TruSeq NanoTM kit and were sequenced on a HiSeq platform" [P4:Main text]; specimen "#BH201905310003" [P4:Main text] = [R(SAMN17189441):name="BH201905310003"]; submitter [RUN(SAMN17189441):CenterName="GUANGXI ACADEMY OF FISHERIES SCIENCES"]. Discrepancy: the run is [RUN(SAMN17189441):Model="Illumina NovaSeq 6000"], the paper says "HiSeq platform".

</details>

<details>
<summary>Other candidates considered</summary>

none

</details>

## PRJNA936574

[PRJNA936574](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA936574/) · Scatophagus argus · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

Iridian Genomes genome-assembly project: "Biomaterial provider: Ricardo Betancur ... SPAdes preassembly ... Accession: JARFNS000000000" [BP(PRJNA936574)]; grant IRGEN_RG_2021-1345 and Zenodo assembly records with empty descriptions [D2] [D5]; one run [RUN(SAMN33355758):LibraryName="scatophagus_argus_000"] from [RUN(SAMN33355758):CenterName="IRIDIAN GENOMES"]. No paper or genome report names the project, the assembly JARFNS000000000, the BioSample or the voucher [R(SAMN33355758):specimen_voucher="IRGN:CSIRO1"]; Iridian's Biodiversity Genomes reports (DOI prefix 10.56179) include none on Scatophagus. The project does not say the data are unpublished.

</details>

<details>
<summary>Other candidates considered</summary>

Biodiversity Genomes papers by Betancur (10.56179/001c.117765, 001c.117717, 001c.125785, 001c.125783, 001c.77448): other fish genera, no Scatophagus.

</details>

## PRJNA1008551

[PRJNA1008551](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008551/) · Scatophagus argus (Spotted scat) genome, fScaArg1, sequence data. · 1 sample

**No source paper found**

<details>
<summary>Evidence linking these samples to the source</summary>

VGP reference-genome data for fScaArg1 [BP(PRJNA1008551)], under the fScaArg1 umbrella PRJNA776881 and the Vertebrate Genomes Project [D2]; the sheet run is one of four 10X runs of the reference individual [RUN(SAMN12623616):LibraryName="fScaArg1_10X_2"] from [RUN(SAMN12623616):CenterName="G10K"]; the assembly GCA_020382885.1 was built from this BioSample [REF:accession]. No genome note or paper describing fScaArg1 or these reads was found (searches below); the BioProject does not say the data are unpublished.

</details>

<details>
<summary>Other candidates considered</summary>

none

</details>

## Other papers in the review

**P3** · [Huang Y-Q, Zhang X-H, Bian C, Jiao K-Z, Zhang L, Huang Y, Yang W, Li Y, Shi G, Huang Y, Tian C-X, Chen H-P, Deng S-P, Zhu C-H, Shi Q, Li G-L, Jiang D-N (2025). Allelic variation and duplication of the dmrt1 were associated with sex chromosome turnover in three representative Scatophagidae fish species. Communications Biology 8:627](https://doi.org/10.1038/s42003-025-08056-1)

**P5** · [Yang W, Wang Y, Jiang D, Tian C, Zhu C, Li G, Chen H (2020). ddRADseq-assisted construction of a high-density SNP genetic map and QTL fine mapping for growth-related traits in the spotted scat (Scatophagus argus). BMC Genomics 21:278](https://doi.org/10.1186/s12864-020-6658-1)

**P6** · [Mustapha UF, Assan D, Huang Y-Q, Li G-L, Jiang D-N (2022). High Polymorphism in the Dmrt2a Gene Is Incompletely Sex-Linked in Spotted Scat, Scatophagus argus. Animals 12(5):613](https://doi.org/10.3390/ani12050613)

**P7** · [Su M, Zhou J, Duan Z, Zhang J (2019). Transcriptional analysis of renal dopamine-mediated Na+ homeostasis response to environmental salinity stress in Scatophagus argus. BMC Genomics 20:418](https://doi.org/10.1186/s12864-019-5795-x)
