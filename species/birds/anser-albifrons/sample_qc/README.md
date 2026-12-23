# *Anser albifrons* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Provenance (JSON)](provenance.json)

**10 of 11** samples in the default cohort across 1 population. **11 of 11** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **11** |  |
| Individual WGS of this species | **11** |  |
| Pass QC | **11** |  |
| Wild or possibly wild | **11** |  |
| Eligible for selection | **11** |  |
| Default cohort | **10** | −1 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **7** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| A. albifrons, one unstructured group | 11 | 11 | 11 | 10 | 7 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [AnAl01M01](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262514/) (SAMEA112262514) | A. albifrons, one unstructured group | **Relatedness** | Close relative of AnAl01F01 (high confidence). AnAl01F01 was kept | [DEC5](decisions.md#dec5) |

<details>
<summary>Samples in the default cohort (10)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [AnAl01F01](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262509/) (SAMEA112262509) | A. albifrons, one unstructured group | pass |
| [AnAl01F02](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262510/) (SAMEA112262510) | A. albifrons, one unstructured group | pass with notes |
| [AnAl01F03](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262511/) (SAMEA112262511) | A. albifrons, one unstructured group | pass |
| [AnAl01F04](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262512/) (SAMEA112262512) | A. albifrons, one unstructured group | pass with notes |
| [AnAl01F05](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262513/) (SAMEA112262513) | A. albifrons, one unstructured group | pass |
| [AnAl01M02](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262515/) (SAMEA112262515) | A. albifrons, one unstructured group | pass |
| [AnAl01M03](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262516/) (SAMEA112262516) | A. albifrons, one unstructured group | pass |
| [AnAl01M04](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262517/) (SAMEA112262517) | A. albifrons, one unstructured group | pass |
| [AnAl01M05](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262518/) (SAMEA112262518) | A. albifrons, one unstructured group | pass |
| [AnAl01U02](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104378305/) (SAMEA104378305) | A. albifrons, one unstructured group | pass with notes |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 8 pass · 3 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **7 of 10** samples in the default cohort.

**AnAl01F02** (SAMEA112262510) · pass with notes · in the default cohort  
DNA quality note: coverage rises on GC-rich chromosomes. At QC SNPs on autosomes with at least 50% GC, 20.6% of sites exceeded the depth cap and 74.7% of genotypes passed filters. Heterozygosity was ordinary at matched depth.

**AnAl01F04** (SAMEA112262512) · pass with notes · in the default cohort  
DNA quality note: coverage is uneven, with low depth on many large chromosomes and high depth on GC-rich chromosomes. At QC SNPs on autosomes with at least 50% GC, 29.6% of sites exceeded the depth cap and 64.4% of genotypes passed filters. The heterozygosity deficit fell from about 4% to about 1% at matched depth.

**AnAl01U02** (SAMEA104378305) · pass with notes · in the default cohort  
subspecies per P2: A. a. albifrons (Eurasian); DNA quality note: coverage drops on GC-rich chromosomes. At QC SNPs on autosomes with at least 50% GC, 32.4% of sites had fewer than eight reads and 65.1% of genotypes passed filters.

## Kinship

![AnAl01F01 and AnAl01M01 are first-degree relatives (KING 0.247), most likely full siblings. Both were collected at Maren-Kessel. Collection dates are unknown. Both pass QC and only AnAl01F01 enters the default cohort.](figures/relatedness.png)

AnAl01F01 and AnAl01M01 are first-degree relatives (KING 0.247), most likely full siblings. Both were collected at Maren-Kessel. Collection dates are unknown. Both pass QC and only AnAl01F01 enters the default cohort.

55 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[55 of 55 possible pairs (TSV)](kinship.tsv) among 11 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Population structure

![The first four axes each explain about 11% of the variance, with one or two birds driving each axis. AnAl01U02 (PRJEB20373) falls among the birds collected in the Netherlands. We see no clear population structure in this sample.](figures/pca.png)

The first four axes each explain about 11% of the variance, with one or two birds driving each axis. AnAl01U02 (PRJEB20373) falls among the birds collected in the Netherlands. We see no clear population structure in this sample.

10 fitted, 1 projected, 0 not in the PCA. 73,537 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![AnAl01F04 and, to a lesser extent, AnAl01F02 have higher filtered F than peers. Both have unusually high depth on GC-rich chromosomes. AnAl01U02 has the opposite coverage pattern and ordinary filtered F.](figures/heterozygosity.png)

AnAl01F04 and, to a lesser extent, AnAl01F02 have higher filtered F than peers. Both have unusually high depth on GC-rich chromosomes. AnAl01U02 has the opposite coverage pattern and ordinary filtered F.

11 of 11 samples have filtered estimates. Pipeline F is available for 11 of them.

## Depth and missingness

![All eleven birds pass the depth and missingness criteria with wide margins (mean depth 16-27x, missingness 0.02-0.06).](figures/qc.png)

All eleven birds pass the depth and missingness criteria with wide margins (mean depth 16-27x, missingness 0.02-0.06).

11 of 11 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Depth loss

![Depth loss](figures/depth-loss.png)

## Goose z

![Goose z](figures/goose-Z.png)

## Populations

### A. albifrons, one unstructured group

11 samples. No genetic structure among the eleven birds: all 54 unrelated pairs share one tight kinship background (filtered KING -0.031 to -0.001, IBS0 0.030-0.033, kinship/pairs_stats.tsv) and the report PCA has no informative axis (PC1-PC4 each about 11% of variance, each driven by one or two birds, pca/pca_axes.tsv). The ten 2023 birds were all collected in the Netherlands [P1:Table S1]; the 2016 bird has no recorded locality but P2 assigns its sample to A. a. albifrons (Eurasian) [P2:Table 1] and it is genetically indistinguishable from the others. Limitation: breeding origins are unknown for all, and ten birds from one country cannot show range-wide structure.

[Coverage and chromosome Z in the greater white-fronted goose](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
