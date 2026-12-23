# *Sus scrofa domesticus* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance](provenance.json)

**No default cohort.** None of the 14 samples is a wild or possibly wild sample that passes QC. **12 of 14** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample QC](../sample_qc.tsv) · [Cohort membership](../unrelated.tsv) · [Populations](../populations.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **14** |  |
| Individual WGS of this species | **13** | −1 pools, non-WGS or other species |
| Pass QC | **12** | −1 failed QC |
| Wild or possibly wild | **0** | −12 captive, bred line or unknown |
| Eligible for selection | **0** |  |
| Default cohort | **0** |  |
| Strict subset (also `dna_quality = pass`) | **0** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| European domestic | 7 | 6 | 0 | 0 | 0 |
| Chinese domestic | 5 | 5 | 0 | 0 | 0 |
| *Unassigned* | 2 | 1 | 0 | 0 | 0 |

For the default cohort, select rows with `in_set = yes` in [unrelated.tsv](../unrelated.tsv). Join tables on `sample_id`.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [BR_GIZH74](https://www.ncbi.nlm.nih.gov/biosample/SAMN20802202/) (SAMN20802202) | Chinese domestic | **Sample type** | type bred line |  |
| [BR_MBH3](https://www.ncbi.nlm.nih.gov/biosample/SAMN20802257/) (SAMN20802257) | Chinese domestic | **Sample type** | type bred line |  |
| [Daweizi7](https://www.ncbi.nlm.nih.gov/biosample/SAMN22234328/) (SAMN22234328) | Chinese domestic | **Sample type** | type bred line |  |
| [Shaziling2](https://www.ncbi.nlm.nih.gov/biosample/SAMN22234330/) (SAMN22234330) | Chinese domestic | **Sample type** | type bred line | [DEC5](decisions.md#dec5) |
| [Shaziling4](https://www.ncbi.nlm.nih.gov/biosample/SAMN22234332/) (SAMN22234332) | Chinese domestic | **Sample type** | type bred line | [DEC5](decisions.md#dec5) |
| [ETH_PIG_76](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7059338/) (SAMEA7059338) | European domestic | **Sample type** | type bred line |  |
| [GPS106801](https://www.ncbi.nlm.nih.gov/biosample/SAMEA13915333/) (SAMEA13915333) | European domestic | **Sample type** | type bred line |  |
| [NSP-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN08035066/) (SAMN08035066) | European domestic | **Sample type** | type bred line |  |
| [S21_A96](https://www.ncbi.nlm.nih.gov/biosample/SAMN28745148/) (SAMN28745148) | European domestic | **Sample type** | type bred line |  |
| [b1a9b31e-23fa-11ef-8995-024293460e78](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115710963/) (SAMEA115710963) | European domestic | **Sample type** | type bred line |  |
| [b32ccdca-23fa-11ef-8995-024293460e78](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115711046/) (SAMEA115711046) | European domestic | **QC failure** | duplicate of SAMEA115711124 | [DEC4](decisions.md#dec4) |
| [b3aa9624-23fa-11ef-8995-024293460e78](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115711124/) (SAMEA115711124) | European domestic | **Sample type** | type bred line | [DEC4](decisions.md#dec4) |
| [CAU-Huaizhu-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN43144123/) (SAMN43144123) | — | **Sample type** | type bred line |  |
| [Tongcheng_pool](https://www.ncbi.nlm.nih.gov/biosample/SAMN02646525/) (SAMN02646525) | — | **QC failure** | pool-seq | [DEC2](decisions.md#dec2) |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 12 pass.

## Population structure

![PC1 (31% of variance) separates the European from the Chinese domestic breeds and the Huai pig sits between them; PC2 and PC3 separate single Chinese breeds. Every animal is a bred line, so none can enter the wild default cohort.](figures/pca.png)

PC1 (31% of variance) separates the European from the Chinese domestic breeds and the Huai pig sits between them; PC2 and PC3 separate single Chinese breeds. Every animal is a bred line, so none can enter the wild default cohort.

11 fitted, 1 projected, 2 not in the PCA. 62,902 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles](pca/pca_cohort.tsv) · [Scores](pca/pca.tsv) · [Axes](pca/pca_axes.tsv)

## Kinship

![The two SSCRD0032b colonies are one genome and Shaziling2 and Shaziling4 are first-degree relatives; all other pairs are unrelated, with KING most negative between European and Chinese breeds.](figures/relatedness.png)

The two SSCRD0032b colonies are one genome and Shaziling2 and Shaziling4 are first-degree relatives; all other pairs are unrelated, with KING most negative between European and Chinese breeds.

78 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 1 measured samples are assigned to no population; their pairs are shown separately. 1 within-population pairs with KING below -0.5 are drawn at -0.5.

[78 of 78 possible pairs](kinship.tsv) among 13 samples were measured. [Reviewed pairs](pairs.tsv) records the decisions.

## Depth and missingness

![All samples pass the depth and missingness criteria; the two failures are the Tongcheng DNA pool and the duplicate colony SAMEA115711046.](figures/qc.png)

All samples pass the depth and missingness criteria; the two failures are the Tongcheng DNA pool and the duplicate colony SAMEA115711046.

14 of 14 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### European domestic

7 samples. Major genetic split of this cohort: PC1 of the report PCA (31% of variance) places these animals together (PC1 0.24 to 0.26; pca/pca.tsv), and their pairwise IBS0 is 0.033-0.069 against 0.14-0.18 with the Chinese breeds (kinship/pairs_stats.tsv). Breeds: French and Swiss Large White, Duroc, Nero Siciliano and two UK domestic pigs of unrecorded breed (the SSCRD0032b colonies are one animal). P3 places Duroc and Large White in its Western domestic group [P3:Table S13]. Breed structure remains inside the group (the Duroc has the most negative KING with the others), and all members are bred lines.

### Chinese domestic

5 samples. Major genetic split of this cohort: PC1 -0.35 to -0.42 (pca/pca.tsv) and IBS0 0.074-0.103 among these animals against 0.14-0.18 with the European pigs (kinship/pairs_stats.tsv). P3 places Guizhonghua, Minbeihua and Daweizi in its Eastern domestic group [P3:Table S13]; Shaziling is a Hunan indigenous breed by record. Strong breed structure inside the group (PC2-PC4 separate the breeds; KING -0.2 to -0.5 between breeds), and Shaziling2 and Shaziling4 are first-degree relatives. The Huai pig SAMN43144123 is left unassigned: P3 groups Huai pigs with the Eastern domestic breeds [P3:Table S13], but this animal lies between the groups on PC1 (0.07) and has lower IBS0 with the European pigs (0.041-0.053) than with the Chinese breeds (0.089-0.111). The Tongcheng pool SAMN02646525 has no individual genotype and is not assigned.

## Evidence and history

[Current decisions](decisions.md) · [Decision log](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
