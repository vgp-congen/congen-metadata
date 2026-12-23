# *Myotis myotis* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**7 of 11** samples in the default cohort across 1 population. **8 of 11** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **11** |  |
| Individual WGS of this species | **10** | −1 pools, non-WGS or other species |
| Pass QC | **8** | −2 failed QC |
| Wild or possibly wild | **8** |  |
| Eligible for selection | **7** | −1 withheld (see below) |
| Default cohort | **7** |  |
| Strict subset (also `dna_quality = pass`) | **7** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Moravia (Czech Republic) | 7 | 7 | 7 | 7 | 7 |
| *Unassigned* | 4 | 1 | 1 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [MMY243_Myotis_myotis](https://www.ncbi.nlm.nih.gov/biosample/SAMN37977959/) (SAMN37977959) | — | **QC failure** | QC fail: widespread allele-balance distortion with excess low-fraction private heterozygotes | [DEC4](decisions.md#dec4) |
| [MMY4_Myotis_myotis](https://www.ncbi.nlm.nih.gov/biosample/SAMN37977960/) (SAMN37977960) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.52); depth below 5× (3.7×) | [DEC5](decisions.md#dec5) |
| [MyoMyo_1_DISCOVAR](https://www.ncbi.nlm.nih.gov/biosample/SAMN07678038/) (SAMN07678038) | — | **Reference animal** | genome individual (mapped assembly animal) | [DEC2](decisions.md#dec2) |
| [Myotis myotis (Greater mouse-eared bat) for Bat1K reference genome](https://www.ncbi.nlm.nih.gov/biosample/SAMN14734277/) (SAMN14734277) | — | **QC failure** | non-WGS: Hi-C/Chicago | [DEC2](decisions.md#dec2), [DEC3](decisions.md#dec3) |

<details>
<summary>Samples in the default cohort (7)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Myomyo03](https://www.ncbi.nlm.nih.gov/biosample/SAMN38777302/) (SAMN38777302) | Moravia (Czech Republic) | pass |
| [Myomyo04](https://www.ncbi.nlm.nih.gov/biosample/SAMN38777300/) (SAMN38777300) | Moravia (Czech Republic) | pass |
| [Myomyo05](https://www.ncbi.nlm.nih.gov/biosample/SAMN38777303/) (SAMN38777303) | Moravia (Czech Republic) | pass |
| [Myomyo06](https://www.ncbi.nlm.nih.gov/biosample/SAMN38777301/) (SAMN38777301) | Moravia (Czech Republic) | pass |
| [Myomyo07](https://www.ncbi.nlm.nih.gov/biosample/SAMN38777304/) (SAMN38777304) | Moravia (Czech Republic) | pass |
| [Myomyo09](https://www.ncbi.nlm.nih.gov/biosample/SAMN38777305/) (SAMN38777305) | Moravia (Czech Republic) | pass |
| [Myomyo_12](https://www.ncbi.nlm.nih.gov/biosample/SAMN38777296/) (SAMN38777296) | Moravia (Czech Republic) | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 8 pass.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **7 of 7** samples in the default cohort.

## Heterozygosity

![SAMN37977959 (Brittany, 16x) has far lower F than every bat at its depth: excess heterozygotes from distorted allele balance, failed by judgement. SAMN37977960 is shallow and genetically divergent. The F of about 0.3 shared by ordinary bats comes from panel sites polymorphic only because of SAMN37977960 (falls to 0.00-0.07 without them), not inbreeding.](figures/heterozygosity.png)

SAMN37977959 (Brittany, 16x) has far lower F than every bat at its depth: excess heterozygotes from distorted allele balance, failed by judgement. SAMN37977960 is shallow and genetically divergent. The F of about 0.3 shared by ordinary bats comes from panel sites polymorphic only because of SAMN37977960 (falls to 0.00-0.07 without them), not inbreeding.

10 of 11 samples have filtered estimates. Pipeline F is available for 10 of them.

## Depth and missingness

![Depth against missingness: SAMN37977960 fails both fixed criteria; SAMN37977959 has more missing genotypes than bats of lower depth (the reviewer flag) and fails by judgement on allele balance. The Hi-C library of the reference bat fails on data type, not on these metrics.](figures/qc.png)

Depth against missingness: SAMN37977960 fails both fixed criteria; SAMN37977959 has more missing genotypes than bats of lower depth (the reviewer flag) and fails by judgement on allele balance. The Hi-C library of the reference bat fails on data type, not on these metrics.

11 of 11 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Population structure

![Eight passing bats fitted. PC1 separates the single French bat (US100, the genome individual) from the seven Czech bats; PC2 and further axes each isolate one Czech bat with near-equal variance, so the Czech hibernation-site sample has no internal structure.](figures/pca.png)

Eight passing bats fitted. PC1 separates the single French bat (US100, the genome individual) from the seven Czech bats; PC2 and further axes each isolate one Czech bat with near-equal variance, so the Czech hibernation-site sample has no internal structure.

8 fitted, 0 projected, 3 not in the PCA. 46,146 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Populations

### Moravia (Czech Republic)

7 samples. Seven bats wing-punched at one hibernation site, Simon a Juda Mine, Moravia, on 2018-03-20 [P4:Table S1]. They form one coherent genetic group with no internal structure: in the report PCA the French bat alone defines PC1 and PC2-PC4 each isolate a single Czech bat with near-equal variance shares (14.3-14.5%), and all 21 pairs have filtered KING -0.043 to -0.024 ([DEC1](decisions.md#dec1)). A hibernation site gathers bats from a wide catchment, so this is a regional sample. The French bats are left unassigned: one passing animal (the genome individual) cannot show whether Brittany and Moravia differ enough to separate, and no source here gives a published grouping ([DEC12](decisions.md#dec12))

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
