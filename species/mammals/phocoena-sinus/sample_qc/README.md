# *Phocoena sinus* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**12 of 20** samples in the default cohort across 1 population. **15 of 20** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **20** |  |
| Individual WGS of this species | **20** |  |
| Pass QC | **15** | −5 failed QC |
| Wild or possibly wild | **15** |  |
| Eligible for selection | **14** | −1 withheld (see below) |
| Default cohort | **12** | −2 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **11** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Northern Gulf of California | 20 | 15 | 15 | 12 | 11 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [SWFSC_1654](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563462/) (SAMN20563462) | Northern Gulf of California | **DNA quality** | flag: DNA quality concern (allele-imbalanced shared heterozygotes and reduced homozygous-ALT calls). Check other-allele read fractions at cohort-common homozygous sites in the BAM against same-depth controls | [DEC9](decisions.md#dec9), [DEC14](decisions.md#dec14) |
| [SWFSC_1663](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563464/) (SAMN20563464) | Northern Gulf of California | **QC failure** | QC fail: widespread spurious heterozygous calls (3.2x peer heterozygotes, mostly private and allele-imbalanced) | [DEC13](decisions.md#dec13) |
| [SWFSC_185383](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563475/) (SAMN20563475) | Northern Gulf of California | **QC failure** | QC fail: widespread spurious heterozygous calls (2.1x peer heterozygotes, mostly private and allele-imbalanced) | [DEC13](decisions.md#dec13) |
| [SWFSC_185384](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563476/) (SAMN20563476) | Northern Gulf of California | **QC failure** | QC fail: widespread spurious heterozygous calls (2.6x peer heterozygotes, mostly private and allele-imbalanced) |  |
| [SWFSC_4380](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563466/) (SAMN20563466) | Northern Gulf of California | **Relatedness** | Close relative of SWFSC_4393 (high confidence). SWFSC_4393 was kept | [DEC11](decisions.md#dec11), [DEC14](decisions.md#dec14) |
| [SWFSC_4382](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563468/) (SAMN20563468) | Northern Gulf of California | **QC failure** | QC fail: widespread allele-balance distortion with loss of homozygous calls and inflated kinship to all partners | [DEC8](decisions.md#dec8), [DEC14](decisions.md#dec14) |
| [SWFSC_4394](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563471/) (SAMN20563471) | Northern Gulf of California | **Relatedness** | Close relative of SWFSC_4390 (high confidence). SWFSC_4390 was kept | [DEC12](decisions.md#dec12) |
| [mPhoSin1 Vaquita tissue for G10K-VGP reference genome](https://www.ncbi.nlm.nih.gov/biosample/SAMN12325353/) (SAMN12325353) | Northern Gulf of California | **QC failure** | QC fail: widespread spurious heterozygous calls (2.7x peer heterozygotes, mostly private and allele-imbalanced) | [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5) |

<details>
<summary>Samples in the default cohort (12)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [SWFSC_1649](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563461/) (SAMN20563461) | Northern Gulf of California | pass |
| [SWFSC_1660](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563463/) (SAMN20563463) | Northern Gulf of California | pass |
| [SWFSC_183496](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563472/) (SAMN20563472) | Northern Gulf of California | pass |
| [SWFSC_184983](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563473/) (SAMN20563473) | Northern Gulf of California | pass |
| [SWFSC_184984](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563474/) (SAMN20563474) | Northern Gulf of California | pass |
| [SWFSC_185385](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563477/) (SAMN20563477) | Northern Gulf of California | pass with notes |
| [SWFSC_186934](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563478/) (SAMN20563478) | Northern Gulf of California | pass |
| [SWFSC_4379](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563465/) (SAMN20563465) | Northern Gulf of California | pass |
| [SWFSC_4381](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563467/) (SAMN20563467) | Northern Gulf of California | pass |
| [SWFSC_4390](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563469/) (SAMN20563469) | Northern Gulf of California | pass |
| [SWFSC_4393](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563470/) (SAMN20563470) | Northern Gulf of California | pass |
| [SWFSC_703](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563460/) (SAMN20563460) | Northern Gulf of California | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 13 pass · 1 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **11 of 12** samples in the default cohort.

**SWFSC_1654** (SAMN20563462) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-imbalanced shared heterozygotes and reduced homozygous-ALT calls). Check other-allele read fractions at cohort-common homozygous sites in the BAM against same-depth controls

**SWFSC_185385** (SAMN20563477) · pass with notes · in the default cohort  
DNA quality note: raw calls show excess allele-imbalanced private heterozygotes (same flow cell as three failing samples), which standard filters mostly remove

## Depth and missingness

![Depth against missingness: no sample fails the fixed criteria; the six failures are DNA-quality judgements (crosses), not depth or missingness problems.](figures/qc.png)

Depth against missingness: no sample fails the fixed criteria; the six failures are DNA-quality judgements (crosses), not depth or missingness problems.

20 of 20 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F against median genotype depth: four failed samples sit far below the cohort (spurious heterozygotes), SAMN20563468 sits lower than the rest, and the pipeline F (right) shows the same samples.](figures/heterozygosity.png)

Filtered F against median genotype depth: four failed samples sit far below the cohort (spurious heterozygotes), SAMN20563468 sits lower than the rest, and the pipeline F (right) shows the same samples.

20 of 20 samples have filtered estimates. Pipeline F is available for 20 of them.

## Kinship

![Filtered KING against IBS0: two documented mother-fetus pairs and two other parent-offspring pairs separate cleanly from the background; one member of each pair is left out of the default cohort.](figures/relatedness.png)

Filtered KING against IBS0: two documented mother-fetus pairs and two other parent-offspring pairs separate cleanly from the background; one member of each pair is left out of the default cohort.

190 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 14 within-population pairs with KING below -0.5 are drawn at -0.5.

[190 of 190 possible pairs (TSV)](kinship.tsv) among 20 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Population structure

![Report PCA of samples without DNA-quality problems: no population structure; positions reflect individuals and families rather than places or sampling periods.](figures/pca.png)

Report PCA of samples without DNA-quality problems: no population structure; positions reflect individuals and families rather than places or sampling periods.

12 fitted, 2 projected, 6 not in the PCA. 17,016 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Sampling locations

![Recorded origins: all in the far northern Gulf of California; one record point outside the range (SAMN20563460) is not used.](figures/map.png)

Recorded origins: all in the far northern Gulf of California; one record point outside the range (SAMN20563460) is not used.

4 of 20 samples have no coordinates and are not shown (Beach-cast and bycaught vaquitas 1985-2017 3, Live-caught calf 2017 1). Marker size shows the number of samples at a site.

## Populations

### Northern Gulf of California

20 samples. The vaquita exists as a single small population: it "exists only in a single isolated location in the far northern Gulf of California" [BP(PRJNA751981)] and is "found only in the northernmost Gulf of California, Mexico" [P1:main text]; P1 found uniformly low heterozygosity and a single demographic history across 1985-2017 samples [P1:main text]. The report PCA of the samples without DNA-quality problems shows no separated groups (pca/pca.tsv). The only structure is family (two mother-fetus and two other first-degree pairs) and sampling period.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
