# *Pleuronectes platessa* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**22 of 22** samples in the default cohort across 2 populations. **22 of 22** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **22** |  |
| Individual WGS of this species | **22** |  |
| Pass QC | **22** |  |
| Wild or possibly wild | **22** |  |
| Eligible for selection | **22** |  |
| Default cohort | **22** |  |
| Strict subset (also `dna_quality = pass`) | **21** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Iceland | 9 | 9 | 9 | 9 | 9 |
| Continental shelf (North Sea to Baltic) | 13 | 13 | 13 | 13 | 12 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>Samples in the default cohort (22)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Pp450_416](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6517822/) (SAMEA6517822) | Continental shelf (North Sea to Baltic) | pass |
| [Sample_15_Pp330_21_1015](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519818/) (SAMEA6519818) | Continental shelf (North Sea to Baltic) | pass |
| [Sample_19_Pp338_22_0316](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519822/) (SAMEA6519822) | Continental shelf (North Sea to Baltic) | pass |
| [Sample_24_Pp369_22_0216](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519827/) (SAMEA6519827) | Continental shelf (North Sea to Baltic) | pass |
| [Sample_25_Pp375_22_0216](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519828/) (SAMEA6519828) | Continental shelf (North Sea to Baltic) | pass |
| [Sample_26_Pp379_22_0316](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519829/) (SAMEA6519829) | Continental shelf (North Sea to Baltic) | pass |
| [Sample_30_Pp396_25_0316](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519833/) (SAMEA6519833) | Continental shelf (North Sea to Baltic) | pass with notes |
| [Sample_32_Pp399_25_0316](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519835/) (SAMEA6519835) | Continental shelf (North Sea to Baltic) | pass |
| [Sample_33_Pp599_NS_0216](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519836/) (SAMEA6519836) | Continental shelf (North Sea to Baltic) | pass |
| [Sample_36_Pp615_NS_0216](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519839/) (SAMEA6519839) | Continental shelf (North Sea to Baltic) | pass |
| [Sample_38_Pp621_NS_0216](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519841/) (SAMEA6519841) | Continental shelf (North Sea to Baltic) | pass |
| [Sample_40_Pp636_NS_0216](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519843/) (SAMEA6519843) | Continental shelf (North Sea to Baltic) | pass |
| [Sample_50_Pp868_26_1015](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519853/) (SAMEA6519853) | Continental shelf (North Sea to Baltic) | pass |
| [Sample_57-F10-plaice1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519857/) (SAMEA6519857) | Iceland | pass |
| [Sample_58-G10-plaice2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519858/) (SAMEA6519858) | Iceland | pass |
| [Sample_60-A11-plaice12](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519860/) (SAMEA6519860) | Iceland | pass |
| [Sample_61-B11-plaice13](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519861/) (SAMEA6519861) | Iceland | pass |
| [Sample_62-C11-plaice14](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519862/) (SAMEA6519862) | Iceland | pass |
| [Sample_63-F11-plaice5](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519863/) (SAMEA6519863) | Iceland | pass |
| [Sample_64-G11-plaice6](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519864/) (SAMEA6519864) | Iceland | pass |
| [Sample_65-H11-plaice7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519865/) (SAMEA6519865) | Iceland | pass |
| [Sample_66-A12-plaice8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6519866/) (SAMEA6519866) | Iceland | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 21 pass · 1 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **21 of 22** samples in the default cohort.

**Sample_30_Pp396_25_0316** (SAMEA6519833) · pass with notes · in the default cohort  
DNA quality note: a quarter of reads failed read filtering (the source reports 79% mapped), leaving the lowest depth in the cohort, but retained genotypes are ordinary once filtered for depth

## Sampling locations

![Continental-shelf fish have capture coordinates from the North Sea to the Gdańsk deep; the 9 Iceland fish have no site, so they appear only in the table, not on the map.](figures/map.png)

Continental-shelf fish have capture coordinates from the North Sea to the Gdańsk deep; the 9 Iceland fish have no site, so they appear only in the table, not on the map.

9 of 22 samples have no coordinates and are not shown (Iceland 9). Marker size shows the number of samples at a site.

## Population structure

![PC1 separates the 9 Iceland fish from the 13 shelf fish. Within the shelf, PC2 follows sequencing depth (r = -0.89) and PC3 is driven by the lowest-depth fish (SAMEA6519833), so neither marks geography.](figures/pca.png)

PC1 separates the 9 Iceland fish from the 13 shelf fish. Within the shelf, PC2 follows sequencing depth (r = -0.89) and PC3 is driven by the lowest-depth fish (SAMEA6519833), so neither marks geography.

22 fitted, 0 projected, 0 not in the PCA. 36,971 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Filtered F is near zero for every fish, while pipeline F rises as depth falls (0.29 at 6.6x): pipeline F here reflects heterozygote dropout at low depth, not inbreeding.](figures/heterozygosity.png)

Filtered F is near zero for every fish, while pipeline F rises as depth falls (0.29 at 6.6x): pipeline F here reflects heterozygote dropout at low depth, not inbreeding.

22 of 22 samples have filtered estimates. Pipeline F is available for 22 of them.

## Kinship

![No pair approaches a first- or second-degree value (highest filtered KING 0.032, SAMEA6519835 with SAMEA6519843), so kinship removes no fish from the default subset.](figures/relatedness.png)

No pair approaches a first- or second-degree value (highest filtered KING 0.032, SAMEA6519835 with SAMEA6519843), so kinship removes no fish from the default subset.

231 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[231 of 231 possible pairs (TSV)](kinship.tsv) among 22 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### Iceland

9 samples. The source study separates all its Iceland fish from continental-shelf plaice: "Two distinct clusters were observed with the Icelandic samples clearly separated from the continental shelf samples" and ADMIXTURE "k = 2, at which all individuals from Iceland were distinguished from the remaining individuals", with FST 0.02 against every shelf sample [P1:Results]; a later study using the same data calls the split "long established", also seen in microsatellites and mitochondrial DNA [P3:Discussion]. Our report PCA (36,971 sites) puts these 9 fish alone on the positive side of PC1 (7.1% of variance) with no intermediates. A direct assignment by P1 of these individuals; only 9 of its 10 Iceland fish are on the sheet

### Continental shelf (North Sea to Baltic)

13 samples. P1 groups all non-Iceland fish as SHELF and finds "low population structuring among the continental shelf plaice samples, i.e., with no apparent differentiation between the North Sea (i.e., WNO, CNO, ENO) and the Baltic Sea samples (BEL, ARK, BOR, GDA)", with shelf FST values low and mostly nonsignificant [P1:Results]. In our PCA the 13 shelf fish (North Sea, Kattegat, Belt Sea, Bornholm basin, Gdańsk deep, and the P1 assembly individual from the Belt Sea) form one PC1 cluster; their spread on PC2 tracks sequencing depth (r = -0.89), not geography. Residual structure that may matter: P1 reports "subtle levels of genetic substructure among North Sea samples and between samples from the North Sea and the Baltic Sea", lowest nucleotide diversity in the Baltic, and Kattegat fish forming "isolated clusters" at outlier loci; P3 reports inversion karyotype frequency differences on chromosomes 4, 5 and 7 among regions [P3:Results]. Merged as the broadest defensible group; the sampled points span about 1,400 km in a straight line (Moray Firth to Gdańsk deep)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
