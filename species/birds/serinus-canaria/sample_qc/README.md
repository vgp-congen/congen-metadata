# *Serinus canaria* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance](provenance.json)

**No default cohort.** None of the 15 samples is a wild or possibly wild sample that passes QC. **6 of 15** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample QC](../sample_qc.tsv) · [Cohort membership](../unrelated.tsv) · [Populations](../populations.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **15** |  |
| Individual WGS of this species | **6** | −9 pools, non-WGS or other species |
| Pass QC | **6** |  |
| Wild or possibly wild | **0** | −6 captive, bred line or unknown |
| Eligible for selection | **0** |  |
| Default cohort | **0** |  |
| Strict subset (also `dna_quality = pass`) | **0** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Belgian Waterslager (domestic breed) | 4 | 4 | 0 | 0 | 0 |
| *Unassigned* | 11 | 2 | 0 | 0 | 0 |

For the default cohort, select rows with `in_set = yes` in [unrelated.tsv](../unrelated.tsv). Join tables on `sample_id`.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [W23-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911125/) (SAMN13911125) | Belgian Waterslager (domestic breed) | **Sample type** | type bred line |  |
| [W41-10](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911128/) (SAMN13911128) | Belgian Waterslager (domestic breed) | **Sample type** | type bred line | [DEC7](decisions.md#dec7) |
| [W53-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911127/) (SAMN13911127) | Belgian Waterslager (domestic breed) | **Sample type** | type bred line |  |
| [W85-4](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911126/) (SAMN13911126) | Belgian Waterslager (domestic breed) | **Sample type** | type bred line | [DEC7](decisions.md#dec7) |
| [BRI](https://www.ncbi.nlm.nih.gov/biosample/SAMN04225734/) (SAMN04225734) | — | **QC failure** | pool-seq |  |
| [GIB](https://www.ncbi.nlm.nih.gov/biosample/SAMN04225736/) (SAMN04225736) | — | **QC failure** | pool-seq |  |
| [RED](https://www.ncbi.nlm.nih.gov/biosample/SAMN04225732/) (SAMN04225732) | — | **QC failure** | pool-seq | [DEC10](decisions.md#dec10) |
| [SerCan_Pearl](https://www.ncbi.nlm.nih.gov/biosample/SAMN40544623/) (SAMN40544623) | — | **QC failure** | pool-seq |  |
| [Urucum_pool_wgs](https://www.ncbi.nlm.nih.gov/biosample/SAMN12532845/) (SAMN12532845) | — | **QC failure** | pool-seq | [DEC10](decisions.md#dec10) |
| [WGS_MosaicRed](https://www.ncbi.nlm.nih.gov/biosample/SAMN13380175/) (SAMN13380175) | — | **QC failure** | pool-seq |  |
| [WGS_MosaicYellow](https://www.ncbi.nlm.nih.gov/biosample/SAMN13380176/) (SAMN13380176) | — | **QC failure** | pool-seq |  |
| [WILD](https://www.ncbi.nlm.nih.gov/biosample/SAMN04225733/) (SAMN04225733) | — | **QC failure** | pool-seq | [DEC5](decisions.md#dec5) |
| [WR](https://www.ncbi.nlm.nih.gov/biosample/SAMN04225737/) (SAMN04225737) | — | **QC failure** | pool-seq |  |
| [bSerCaa1](https://www.ncbi.nlm.nih.gov/biosample/SAMN55378694/) (SAMN55378694) | — | **Sample type** | type bred line |  |
| [bSerCaa2](https://www.ncbi.nlm.nih.gov/biosample/SAMN55378695/) (SAMN55378695) | — | **Sample type** | type bred line |  |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 6 pass.

## Depth and missingness

![Pipeline depth against missingness: all fifteen samples pass the numerical criteria, but the nine pools (crosses) fail as pool-seq and the six individuals are all bred line, so no wild sample is usable.](figures/qc.png)

Pipeline depth against missingness: all fifteen samples pass the numerical criteria, but the nine pools (crosses) fail as pool-seq and the six individuals are all bred line, so no wild sample is usable.

15 of 15 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Kinship

![Filtered KING against IBS0 for the six individually sequenced birds: the four Belgian Waterslager birds share elevated background kinship, the closest pair is uncertain (leaning second-degree), and the trio parents are unrelated.](figures/relatedness.png)

Filtered KING against IBS0 for the six individually sequenced birds: the four Belgian Waterslager birds share elevated background kinship, the closest pair is uncertain (leaning second-degree), and the trio parents are unrelated.

15 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 2 measured samples are assigned to no population; their pairs are shown separately.

[15 of 15 possible pairs](kinship.tsv) among 6 samples were measured. [Reviewed pairs](pairs.tsv) records the decisions.

## Population structure

![Report PCA of the six individually sequenced (all bred line) birds: PC1 separates the Belgian Waterslager breed from the two bird-farm trio parents; no wild individual is available to fit.](figures/pca.png)

Report PCA of the six individually sequenced (all bred line) birds: PC1 separates the Belgian Waterslager breed from the two bird-farm trio parents; no wild individual is available to fit.

6 fitted, 0 projected, 9 not in the PCA. 38,496 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles](pca/pca_cohort.tsv) · [Scores](pca/pca.tsv) · [Axes](pca/pca_axes.tsv)

## Populations

### Belgian Waterslager (domestic breed)

4 samples. A closed domestic song breed sequenced as one strain by one study [BP(PRJNA602931)]. Genetically the four birds form one group: positive KING within the breed (0.048-0.206) and negative KING with the two VGP trio parents (-0.165 to -0.362) in kinship/pairs_stats.tsv. A breed, not a natural population; the two trio parents (one bird farm, breed unrecorded) and the pools are left unassigned

## Evidence and history

[Current decisions](decisions.md) · [Decision log](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
