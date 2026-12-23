# *Scophthalmus maximus* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance](provenance.json)

**No default cohort.** None of the 15 samples is a wild or possibly wild sample that passes QC. **13 of 15** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample QC](../sample_qc.tsv) · [Cohort membership](../unrelated.tsv) · [Populations](../populations.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **15** |  |
| Individual WGS of this species | **14** | −1 pools, non-WGS or other species |
| Pass QC | **13** | −1 failed QC |
| Wild or possibly wild | **0** | −13 captive, bred line or unknown |
| Eligible for selection | **0** |  |
| Default cohort | **0** |  |
| Strict subset (also `dna_quality = pass`) | **0** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Spanish breeding stock | 10 | 10 | 0 | 0 | 0 |
| *Unassigned* | 5 | 3 | 0 | 0 | 0 |

For the default cohort, select rows with `in_set = yes` in [unrelated.tsv](../unrelated.tsv). Join tables on `sample_id`.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [TurbotUSC-F1](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907221/) (SAMN15907221) | Spanish breeding stock | **Sample type** | type bred line | [DEC13](decisions.md#dec13) |
| [TurbotUSC-F2](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907222/) (SAMN15907222) | Spanish breeding stock | **Sample type** | type bred line | [DEC13](decisions.md#dec13) |
| [TurbotUSC-F3](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907223/) (SAMN15907223) | Spanish breeding stock | **Sample type** | type bred line |  |
| [TurbotUSC-F4](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907224/) (SAMN15907224) | Spanish breeding stock | **Sample type** | type bred line | [DEC13](decisions.md#dec13) |
| [TurbotUSC-F5](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907225/) (SAMN15907225) | Spanish breeding stock | **Sample type** | type bred line | [DEC13](decisions.md#dec13) |
| [TurbotUSC-M1](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907216/) (SAMN15907216) | Spanish breeding stock | **Sample type** | type bred line | [DEC13](decisions.md#dec13) |
| [TurbotUSC-M2](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907217/) (SAMN15907217) | Spanish breeding stock | **Sample type** | type bred line |  |
| [TurbotUSC-M3](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907218/) (SAMN15907218) | Spanish breeding stock | **Sample type** | type bred line | [DEC13](decisions.md#dec13) |
| [TurbotUSC-M4](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907219/) (SAMN15907219) | Spanish breeding stock | **Sample type** | type bred line | [DEC13](decisions.md#dec13) |
| [TurbotUSC-M5](https://www.ncbi.nlm.nih.gov/biosample/SAMN15907220/) (SAMN15907220) | Spanish breeding stock | **Sample type** | type bred line | [DEC13](decisions.md#dec13) |
| [SMAX1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA3673148/) (SAMEA3673148) | — | **Sample type** | type unknown | [DEC8](decisions.md#dec8) |
| [USC-Turbot-SR](https://www.ncbi.nlm.nih.gov/biosample/SAMN15667284/) (SAMN15667284) | — | **QC failure** | pool-seq | [DEC2](decisions.md#dec2) |
| [turbot_female](https://www.ncbi.nlm.nih.gov/biosample/SAMN11618026/) (SAMN11618026) | — | **Sample type** | type bred line (possible) | [DEC4](decisions.md#dec4), [DEC6](decisions.md#dec6) |
| [turbot_illumina](https://www.ncbi.nlm.nih.gov/biosample/SAMN24443466/) (SAMN24443466) | — | **Sample type** | type bred line (possible) | [DEC7](decisions.md#dec7), [DEC14](decisions.md#dec14) |
| [turbot_male](https://www.ncbi.nlm.nih.gov/biosample/SAMN11618027/) (SAMN11618027) | — | **QC failure** | QC fail: genotype-dependent missingness: missing calls concentrated where the alternative allele is rare, inflating heterozygosity (f_miss 0.19, F -0.22) | [DEC3](decisions.md#dec3), [DEC6](decisions.md#dec6), [DEC10](decisions.md#dec10) |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 13 pass.

## Depth and missingness

![Depth against missingness: the mate-pair male (SAMN11618027) stands out with missingness three times its peers', and the combined ten-fish sample is the 140x point that fails as pool-seq.](figures/qc.png)

Depth against missingness: the mate-pair male (SAMN11618027) stands out with missingness three times its peers', and the combined ten-fish sample is the 140x point that fails as pool-seq.

15 of 15 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F against genotype depth: the WW super-female is almost completely homozygous, the mate-pair male's excess heterozygosity comes from genotype-dependent missingness (failed), and the farm fish sit together.](figures/heterozygosity.png)

Filtered F against genotype depth: the WW super-female is almost completely homozygous, the mate-pair male's excess heterozygosity comes from genotype-dependent missingness (failed), and the farm fish sit together.

14 of 15 samples have filtered estimates. Pipeline F is available for 14 of them.

## Kinship

![Four male-female pairs of farm fish are likely full siblings, well clear of a continuous within-farm background; no sample is wild, so no default cohort is drawn.](figures/relatedness.png)

Four male-female pairs of farm fish are likely full siblings, well clear of a continuous within-farm background; no sample is wild, so no default cohort is drawn.

91 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 4 measured samples are assigned to no population; their pairs are shown separately.

[91 of 91 possible pairs](kinship.tsv) among 14 samples were measured. [Reviewed pairs](pairs.tsv) records the decisions.

## Population structure

![Genetic structure: the Spanish breeding-programme fish cluster apart from the Chinese institute fish and the 2016 genome fish; projected points are one of each sibling pair and the homozygous super-female.](figures/pca.png)

Genetic structure: the Spanish breeding-programme fish cluster apart from the Chinese institute fish and the 2016 genome fish; projected points are one of each sibling pair and the homozygous super-female.

8 fitted, 5 projected, 2 not in the PCA. 50,064 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles](pca/pca_cohort.tsv) · [Scores](pca/pca.tsv) · [Axes](pca/pca_axes.tsv)

## Populations

### Spanish breeding stock

10 samples. One closed farm breeding population: P5 describes the ten as coming "from the breeding program of a turbot company" whose "population has been selectively bred for five generations" from NE Atlantic founders [P5:Methods]. Genetically they form one group, apart from the three Chinese institute fish and the 2016 genome fish on PC1-PC2 of the report PCA, with elevated background kinship among all pairs (filtered KING 0.01-0.11) and four probable full-sib pairs (pairs.tsv). Limitations: a farm stock, not a wild population; family structure within it; P3, which may describe how the families were made, was not obtained. The other fish are singletons from different studies with no shared population and stay unassigned.

## Evidence and history

[Current decisions](decisions.md) · [Decision log](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
