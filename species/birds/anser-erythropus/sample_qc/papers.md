# *Anser erythropus* · Source papers

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

Which study generated the reads in each BioProject, as established in the species review. Credit these studies when using the data. Papers that only reuse the data are listed under each project.

| BioProject | Samples | Source |
| --- | --- | --- |
| [PRJEB40857](#prjeb40857) | 20 | Díez-del-Molino et al. 2020, Scientific Reports |
| [PRJEB35788](#prjeb35788) | 3 | Ottenburghs et al. 2023, BMC Ecology and Evolution |
| [PRJEB20373](#prjeb20373) | 1 | Ottenburghs et al. 2017, BMC Evolutionary Biology |

## PRJEB40857

[PRJEB40857](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB40857/) · Whole genome sequencing of several lesser white-fronted goose (Anser erythropus) from diverse locations. · 20 samples

**P1** · [Díez-del-Molino D, von Seth J, Gyllenstrand N, Widemo F, Liljebäck N, Svensson M, Sjögren-Gulve P, Dalén L (2020). Population genomics reveals lack of greater white-fronted introgression into the Swedish lesser white-fronted goose. Scientific Reports 10:18347](https://doi.org/10.1038/s41598-020-75315-y)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P1 data statement: "All the raw data generated for this manuscript are available at the European Nucleotide Archive (ENA), accession number PRJEB40857" [P1:Data availability]. P1 Methods describe generating these data: blood from 21 birds (12 Swedish, 5 Russian, 4 Norwegian), "genomic libraries for whole genome sequencing built using the TruSeq PCR-Free protocol", "sequenced on five Illumina HiSeqX lanes using 2 x 150 bp paired-end read settings" [P1:Methods, Samples and dataset]. The project holds 21 runs in one submission (ERA2985354) by the same institute (NATURHISTORISKA RIKSMUSEET) [D1]; the submitted fastq file names carry the NGI lab IDs P7752_101-117 and P7752_119-122, exactly the Lab IDs of P1 Table 1 [P1:Table 1] [D1]. Only 20 BioSamples exist (aliases P7752_101-117, 119-121): from the run of file P7752_111 onward each run is attached to the BioSample of the preceding lab ID, so SAMEA7456493 (alias P7752_110) holds the runs of P7752_110 and P7752_111, and the run of P7752_122 sits under SAMEA7456503 (alias P7752_121) [D1]; the per-sample consequences are in calls.md (Sample identity, DEC2-DEC3). With the file-name reading, pipeline depth is 0.82-0.90 of P1 Table 1 coverage for all 21 runs (investigations/run_identity.py)

</details>

<details>
<summary>Other candidates considered</summary>

none: the only Europe PMC full-text hit for the project is P1

</details>

## PRJEB35788

[PRJEB35788](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB35788/) · Recent introgression between Taiga Bean Goose and Tundra Bean Goose results in a largely homogeneous landscape of genetic differentiation · 3 samples

**P4** · [Ottenburghs J, Honka J, Heikkinen ME, Madsen J, Müskens GJDM, Ellegren H (2023). Highly differentiated loci resolve phylogenetic relationships in the Bean Goose complex. BMC Ecology and Evolution 23:2](https://doi.org/10.1186/s12862-023-02103-3)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P4 data statement: "The genome re-sequencing data are freely available in EMBL-EBI European Nucleotide Archive (http://www.ebi.ac.uk/ena) under accession number PRJEB35788" [P4:Availability of data and materials]. P4 sequenced "the Lesser White-fronted Goose (A. erythropus, n = 3)" on an Illumina HiSeqX, 150 bp paired-end, TruSeq Nano libraries [P4:Methods]; Table S1 lists AnEr01U01 (NRM 20036732), AnEr01U02 (NRM 996391) and AnEr01U03 (NRM 20106538) [P4:Additional file 1 Table S1], and the three sheet runs carry the aliases AnEr01U01b, AnEr01U02 and AnEr01U03 in submission ERA23678346 [D2]. Reads per run (spots x 2: 303.2, 326.1 and 294.5 million) are 97.6-98.2% of P4 Table S2 "Number of reads" (310.7, 333.5 and 299.9 million) in the same order [P4:Additional file 1 Table S2] [RUN(SAMEA112262532):spots="151604748"] [RUN(SAMEA112262533):spots="163033803"] [RUN(SAMEA112262534):spots="147234116"]. The suffix b distinguishes AnEr01U01b from the different bird AnEr01U01 of PRJEB20373 (filtered KING 0.026, pairs.tsv). P4 reports a HiSeqX; runs.tsv gives Illumina HiSeq 2500 with 302-base read pairs [RUN(SAMEA112262532):Model="Illumina HiSeq 2500"], a discrepancy in the run metadata only

</details>

<details>
<summary>Other candidates considered</summary>

P5 (10.1038/s41437-020-0322-z): BioProject title and data statement match, but P5 studied only Taiga and Tundra Bean Geese; it mentions no Lesser White-fronted Goose

</details>

## PRJEB20373

[PRJEB20373](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB20373/) · A Phylogenomic Perspective on the Evolutionary History of the True Geese · 1 sample

**P3** · [Ottenburghs J, Megens HJ, Kraus RHS, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2017). A history of hybrids? Genomic patterns of introgression in the True Geese. BMC Evolutionary Biology 17:201](https://doi.org/10.1186/s12862-017-1048-2)  
Link: `data_availability`

<details>
<summary>Evidence linking these samples to the source</summary>

P3 data statement: "The dataset supporting the conclusions of this article are available at Bioproject PRJEB20373" [P3:Availability of data and materials]. P3 Methods describe generating these genomes: "We collected blood samples from 19 goose (sub)species ... sequenced paired-end (100 bp) on the HiSeq2500" [P3:Methods]; P3 Table S1 has one Lesser White-fronted Goose ("Collection Müskens") [P3:Additional file 1 Table S1], and the project holds one Lesser White-fronted Goose sample, alias AnEr01U01, two HiSeq 2500 runs of 2 x 100 bp [D3] [RUN(SAMEA104378304):avgLength="200"]. The same genomes were first described in P2, whose title the BioProject repeats [BP(PRJEB20373)]; the ENA project links both papers (PubMed 27233434 and 28830337) [D3]; P2 gives no accession, so the data statement of P3 is used. Read count: P2 Table S2 gives 239,825,881 reads for the Lesser White-fronted Goose [P2:Appendix A Table S2]; the two sheet runs hold 131,571,301 spots (about 263.1 million reads) [RUN(SAMEA104378304):spots="65669713"] [RUN(SAMEA104378304):spots="65901588"], a 9% difference the papers do not explain (P2 may count reads after trimming)

</details>

<details>
<summary>Other candidates considered</summary>

P2: same data, first publication, no accession in its text (used for sampling: Table S1 and the Appendix A statement on captive birds). P1: reuse ("Raw sequencing data from 22 other goose samples ... were downloaded from ENA (PRJEB20373)"). 10.1093/molbev/msac160 (Jax et al. 2022): reuse ("we further included genomic data from a study on the phylogeny of all goose species (ENA accession number PRJEB20373 ...)")

</details>

## Other papers in the review

**P2** · [Ottenburghs J, Megens HJ, Kraus RHS, Madsen O, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2016). A tree of geese: a phylogenomic perspective on the evolutionary history of True Geese. Molecular Phylogenetics and Evolution 101:303-313](https://doi.org/10.1016/j.ympev.2016.05.021)

**P5** · [Ottenburghs J, Honka J, Müskens GJDM, Ellegren H (2020). Recent introgression between Taiga Bean Goose and Tundra Bean Goose results in a largely homogeneous landscape of genetic differentiation. Heredity 125:73-84](https://doi.org/10.1038/s41437-020-0322-z)

**P6** · [Keleş SJ, O'Brien MF, Lopez Colom R, Natural History Museum Genome Acquisition Lab, Darwin Tree of Life Barcoding collective, et al. (2026). The genome sequence of the lesser white-fronted goose, Anser erythropus (Linnaeus, 1758) (Anseriformes: Anatidae). Wellcome Open Research 11:364](https://doi.org/10.12688/wellcomeopenres.26718.1)
