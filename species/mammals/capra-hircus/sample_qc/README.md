# *Capra hircus* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance](provenance.json)

**No default cohort.** None of the 17 samples is a wild or possibly wild sample that passes QC. **16 of 17** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample QC](../sample_qc.tsv) · [Cohort membership](../unrelated.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **17** |  |
| Individual WGS of this species | **17** |  |
| Pass QC | **16** | −1 failed QC |
| Wild or possibly wild | **0** | −16 captive, bred line or unknown |
| Eligible for selection | **0** |  |
| Default cohort | **0** |  |
| Strict subset (also `dna_quality = pass`) | **0** |  |

For the default cohort, select rows with `in_set = yes` in [unrelated.tsv](../unrelated.tsv). Join tables on `sample_id`.

| Outside the cohort | Category | Reason | Decisions |
| --- | --- | --- | --- |
| [B34](https://www.ncbi.nlm.nih.gov/biosample/SAMN17776788/) (SAMN17776788) | **Sample type** | type bred line | [DEC4](decisions.md#dec4) |
| [C01M4](https://www.ncbi.nlm.nih.gov/biosample/SAMN40876990/) (SAMN40876990) | **Sample type** | type bred line |  |
| [ETCH-ABR-0034](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6619284/) (SAMEA6619284) | **DNA quality** | flag: DNA quality concern (low effective depth and allele-balance distortion at its higher-depth sites). Check per-site depth, read pairing and mapping in the BAM, then allele balance at sites near its median depth | [DEC8](decisions.md#dec8) |
| [FRCH-SAV-0022](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6675403/) (SAMEA6675403) | **Sample type** | type bred line |  |
| [Fellata goat 18](https://www.ncbi.nlm.nih.gov/biosample/SAMN39410416/) (SAMN39410416) | **Sample type** | type bred line |  |
| [ISCH-ICE-8100](https://www.ncbi.nlm.nih.gov/biosample/SAMEA12598460/) (SAMEA12598460) | **Sample type** | type bred line | [DEC9](decisions.md#dec9) |
| [Iraq-1-11](https://www.ncbi.nlm.nih.gov/biosample/SAMN25290621/) (SAMN25290621) | **Sample type** | type bred line | [DEC5](decisions.md#dec5) |
| [MGCH-AND-0005](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5555687/) (SAMEA5555687) | **Sample type** | type bred line |  |
| [NZCH-BOE-0300](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5555809/) (SAMEA5555809) | **Sample type** | type bred line | [DEC6](decisions.md#dec6) |
| [SAMIN0010478-SUR-63](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117791219/) (SAMEA117791219) | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygosity (filtered F -0.48) | [DEC7](decisions.md#dec7) |
| [STG012](https://www.ncbi.nlm.nih.gov/biosample/SAMN10743912/) (SAMN10743912) | **Sample type** | type bred line |  |
| [STG082](https://www.ncbi.nlm.nih.gov/biosample/SAMN10743927/) (SAMN10743927) | **Sample type** | type bred line |  |
| [Wm102-3](https://www.ncbi.nlm.nih.gov/biosample/SAMN10391534/) (SAMN10391534) | **Sample type** | type bred line | [DEC2](decisions.md#dec2) |
| [XN33A](https://www.ncbi.nlm.nih.gov/biosample/SAMN41901033/) (SAMN41901033) | **Sample type** | type bred line |  |
| [boer0511](https://www.ncbi.nlm.nih.gov/biosample/SAMN16533909/) (SAMN16533909) | **Sample type** | type bred line |  |
| [low melatonin-2-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN33620009/) (SAMN33620009) | **Sample type** | type bred line |  |
| [m16](https://www.ncbi.nlm.nih.gov/biosample/SAMN14422751/) (SAMN14422751) | **Sample type** | type bred line |  |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 15 pass · 1 pass with concern.

**ETCH-ABR-0034** (SAMEA6619284) · pass with concern · outside the cohort  
flag: DNA quality concern (low effective depth and allele-balance distortion at its higher-depth sites). Check per-site depth, read pairing and mapping in the BAM, then allele balance at sites near its median depth

## Depth and missingness

![Depth against missingness: every sample passes the fixed criteria; the cross marks the Surti goat (SAMEA117791219), failed by judgement, and ETCH-ABR-0034 sits at the highest missingness with a DNA quality concern.](figures/qc.png)

Depth against missingness: every sample passes the fixed criteria; the cross marks the Surti goat (SAMEA117791219), failed by judgement, and ETCH-ABR-0034 sits at the highest missingness with a DNA quality concern.

17 of 17 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F against median genotype depth: the Surti goat stands alone with excess heterozygosity (failed), the Icelandic goat is very homozygous at adequate depth (inbred breed, passes), and the low-depth Abergelle goat has few retained genotypes.](figures/heterozygosity.png)

Filtered F against median genotype depth: the Surti goat stands alone with excess heterozygosity (failed), the Icelandic goat is very homozygous at adequate depth (inbred breed, passes), and the low-depth Abergelle goat has few retained genotypes.

17 of 17 samples have filtered estimates. Pipeline F is available for 17 of them.

## Population structure

![Genetic structure of the passing goats by study group; all are bred-line domestic animals, so the usable wild set is empty and the PCA only describes breed structure.](figures/pca.png)

Genetic structure of the passing goats by study group; all are bred-line domestic animals, so the usable wild set is empty and the PCA only describes breed structure.

15 fitted, 0 projected, 2 not in the PCA. 58,788 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles](pca/pca_cohort.tsv) · [Scores](pca/pca.tsv) · [Axes](pca/pca_axes.tsv)

## Evidence and history

[Current decisions](decisions.md) · [Decision log](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
