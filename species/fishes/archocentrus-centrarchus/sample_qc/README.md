# *Archocentrus centrarchus* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**20 of 24** samples in the default cohort across 2 populations. **21 of 24** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **24** |  |
| Individual WGS of this species | **21** | −3 pools, non-WGS or other species |
| Pass QC | **21** |  |
| Wild or possibly wild | **20** | −1 captive, bred line or unknown |
| Eligible for selection | **20** |  |
| Default cohort | **20** |  |
| Strict subset (also `dna_quality = pass`) | **19** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Lake Managua | 10 | 10 | 10 | 10 | 9 |
| Lake Xiloá | 10 | 10 | 10 | 10 | 10 |
| *Unassigned* | 4 | 1 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Flyer cichlid](https://www.ncbi.nlm.nih.gov/biosample/SAMN16988351/) (SAMN16988351) | — | **DNA quality** | flag: DNA quality concern (genome-wide excess heterozygosity on a mate-pair library, filtered F -0.50). Check heterozygosity in the same female's paired-end runs SRR13192256-SRR13192260 against these calls | [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5), [DEC7](decisions.md#dec7) |
| [pool_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN06379698/) (SAMN06379698) | — | **QC failure** | pool-seq; non-WGS: RAD/GBS; QC fail: missingness above 0.50 (f_miss 0.90); depth below 5× (0.4×) |  |
| [pool_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN06379700/) (SAMN06379700) | — | **QC failure** | pool-seq; non-WGS: RAD/GBS; QC fail: missingness above 0.50 (f_miss 0.91); depth below 5× (0.4×) |  |
| [pool_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN06379701/) (SAMN06379701) | — | **QC failure** | pool-seq; non-WGS: RAD/GBS; QC fail: missingness above 0.50 (f_miss 0.93); depth below 5× (0.4×) |  |

<details>
<summary>Samples in the default cohort (20)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [ArhcCentr_Managua_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993257/) (SAMN16993257) | Lake Managua | pass |
| [ArhcCentr_Managua_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993258/) (SAMN16993258) | Lake Managua | pass |
| [ArhcCentr_Managua_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993259/) (SAMN16993259) | Lake Managua | pass |
| [ArhcCentr_Managua_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993260/) (SAMN16993260) | Lake Managua | pass |
| [ArhcCentr_Managua_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993261/) (SAMN16993261) | Lake Managua | pass with notes |
| [ArhcCentr_Managua_06](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993262/) (SAMN16993262) | Lake Managua | pass |
| [ArhcCentr_Managua_07](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993263/) (SAMN16993263) | Lake Managua | pass |
| [ArhcCentr_Managua_08](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993264/) (SAMN16993264) | Lake Managua | pass |
| [ArhcCentr_Managua_09](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993265/) (SAMN16993265) | Lake Managua | pass |
| [ArhcCentr_Managua_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993266/) (SAMN16993266) | Lake Managua | pass |
| [ArhcCentr_Xiloa_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993267/) (SAMN16993267) | Lake Xiloá | pass |
| [ArhcCentr_Xiloa_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993268/) (SAMN16993268) | Lake Xiloá | pass |
| [ArhcCentr_Xiloa_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993269/) (SAMN16993269) | Lake Xiloá | pass |
| [ArhcCentr_Xiloa_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993270/) (SAMN16993270) | Lake Xiloá | pass |
| [ArhcCentr_Xiloa_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993271/) (SAMN16993271) | Lake Xiloá | pass |
| [ArhcCentr_Xiloa_06](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993272/) (SAMN16993272) | Lake Xiloá | pass |
| [ArhcCentr_Xiloa_07](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993273/) (SAMN16993273) | Lake Xiloá | pass |
| [ArhcCentr_Xiloa_08](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993274/) (SAMN16993274) | Lake Xiloá | pass |
| [ArhcCentr_Xiloa_09](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993275/) (SAMN16993275) | Lake Xiloá | pass |
| [ArhcCentr_Xiloa_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993276/) (SAMN16993276) | Lake Xiloá | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 19 pass · 1 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **19 of 20** samples in the default cohort.

**ArhcCentr_Managua_05** (SAMN16993261) · pass with notes · in the default cohort  
DNA quality note: other-allele reads at homozygous calls rise with population allele frequency about three times as steeply as in the other lake fish (c_hom 0.0083 vs 0.0015-0.0035), with ordinary heterozygosity and allele balance

**Flyer cichlid** (SAMN16988351) · pass with concern · outside the cohort  
mate pair; parents wild-caught; flag: DNA quality concern (genome-wide excess heterozygosity on a mate-pair library, filtered F -0.50). Check heterozygosity in the same female's paired-end runs SRR13192256-SRR13192260 against these calls

## Population structure

![PC1 (11%) separates the Lake Managua and Lake Xiloá fish completely, as the published interlake divergence predicts; PC2 splits Managua five against five but is barely stronger than the noise axes (see calls.md). The F1 female is left out because of its DNA quality concern.](figures/pca.png)

PC1 (11%) separates the Lake Managua and Lake Xiloá fish completely, as the published interlake divergence predicts; PC2 splits Managua five against five but is barely stronger than the noise axes (see calls.md). The F1 female is left out because of its DNA quality concern.

20 fitted, 0 projected, 4 not in the PCA. 47,988 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![The F1 assembly female (mate-pair library, about 10x) stands far below every lake fish at filtered F -0.50, the basis of its DNA quality concern; Xiloá fish sit above Managua fish, as a founder population scored against both lakes' allele frequencies should.](figures/heterozygosity.png)

The F1 assembly female (mate-pair library, about 10x) stands far below every lake fish at filtered F -0.50, the basis of its DNA quality concern; Xiloá fish sit above Managua fish, as a founder population scored against both lakes' allele frequencies should.

21 of 24 samples have filtered estimates. Pipeline F is available for 21 of them.

## Kinship

![Within-lake pairs cluster at KING near zero and between-lake pairs far below it; no pair approaches first or second degree, so the default cohort loses no one to kinship.](figures/relatedness.png)

Within-lake pairs cluster at KING near zero and between-lake pairs far below it; no pair approaches first or second degree, so the default cohort loses no one to kinship.

210 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 1 measured samples are assigned to no population; their pairs are shown separately.

[210 of 210 possible pairs (TSV)](kinship.tsv) among 21 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Depth and missingness

![The three quaddRAD pools fail on depth (0.4x) and missingness (about 0.9) as well as being pooled RAD data; all 20 lake fish and the F1 female pass the fixed criteria.](figures/qc.png)

The three quaddRAD pools fail on depth (0.4x) and missingness (about 0.9) as well as being pooled RAD data; all 20 lake fish and the F1 female pass the fixed criteria.

24 of 24 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### Lake Managua

10 samples. Source-lake population of the great Lake Managua. P2 found "allopatric interlake genetic divergence" between Lake Managua and crater Lake Xiloá but no sympatric structure within either lake [P2:Abstract], and P1 models Managua as the source from which Xiloá was colonised about 5,000 generations ago, with later admixture [P1:Results]. Here the ten Managua fish are uniform (within-lake filtered KING -0.011 to 0.007) and separate clearly from Xiloá (between-lake KING -0.155 to -0.097, [DEC1](decisions.md#dec1)) and in the PCA. Membership from BioSample name and run title, confirmed by the genetics.

### Lake Xiloá

10 samples. Crater-lake population of Lake Xiloá, founded from Lake Managua with a bottleneck (P1 Table S7 estimates about 900 founders) and later admixture [P1:Table S7]; P2 found it genetically distinct from Managua with no within-lake clusters [P2:Abstract]. Here the ten Xiloá fish have lower heterozygosity (filtered rate about 0.20 vs 0.23 in Managua) and slightly higher background kinship (KING -0.028 to 0.024) than Managua, as a founder population would, and separate from Managua in the PCA. Only ten fish from one lake; isolation from the source is partial (P1 admixture proportion 0.524).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
