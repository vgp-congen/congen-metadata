# *Eublepharis macularius* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance](provenance.json)

**No default cohort.** None of the 26 samples is a wild or possibly wild sample that passes QC. **6 of 26** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample QC](../sample_qc.tsv) · [Cohort membership](../unrelated.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **26** |  |
| Individual WGS of this species | **8** | −18 pools, non-WGS or other species |
| Pass QC | **6** | −2 failed QC |
| Wild or possibly wild | **0** | −6 captive, bred line or unknown |
| Eligible for selection | **0** |  |
| Default cohort | **0** |  |
| Strict subset (also `dna_quality = pass`) | **0** |  |

For the default cohort, select rows with `in_set = yes` in [unrelated.tsv](../unrelated.tsv). Join tables on `sample_id`.

<details>
<summary>26 samples outside the default cohort</summary>

| Outside the cohort | Category | Reason | Decisions |
| --- | --- | --- | --- |
| [Bell_offspring_Hom](https://www.ncbi.nlm.nih.gov/biosample/SAMN46889298/) (SAMN46889298) | **QC failure** | QC fail: mixed DNA: pool-like allele balance and heterozygosity on all chromosomes | [DEC10](decisions.md#dec10) |
| [Bell_offspring_Pool-Het](https://www.ncbi.nlm.nih.gov/biosample/SAMN46889297/) (SAMN46889297) | **QC failure** | pool-seq |  |
| [Bell_offspring_Pool-Hom](https://www.ncbi.nlm.nih.gov/biosample/SAMN46889296/) (SAMN46889296) | **QC failure** | pool-seq |  |
| [Bell_parent_Het](https://www.ncbi.nlm.nih.gov/biosample/SAMN46889295/) (SAMN46889295) | **Sample type** | type bred line | [DEC10](decisions.md#dec10) |
| [Bell_parent_Hom](https://www.ncbi.nlm.nih.gov/biosample/SAMN46889294/) (SAMN46889294) | **QC failure** | pool-seq |  |
| [BreedingPedigree_RADseq](https://www.ncbi.nlm.nih.gov/biosample/SAMN19217408/) (SAMN19217408) | **QC failure** | pool-seq; non-WGS: RAD/GBS; QC fail: missingness above 0.50 (f_miss 0.94); depth below 5× (0.7×) |  |
| [LemonFrost_pool_wgs](https://www.ncbi.nlm.nih.gov/biosample/SAMN19217405/) (SAMN19217405) | **QC failure** | pool-seq |  |
| [MackSnow_Females](https://www.ncbi.nlm.nih.gov/biosample/SAMN35723122/) (SAMN35723122) | **QC failure** | pool-seq |  |
| [MackSnow_offspring](https://www.ncbi.nlm.nih.gov/biosample/SAMN35723124/) (SAMN35723124) | **QC failure** | pool-seq |  |
| [MackSuperSnow_Male](https://www.ncbi.nlm.nih.gov/biosample/SAMN35723121/) (SAMN35723121) | **Sample type** | type bred line |  |
| [MrFrosty_wgs](https://www.ncbi.nlm.nih.gov/biosample/SAMN19217404/) (SAMN19217404) | **Sample type** | type bred line |  |
| [Mss_Offspring](https://www.ncbi.nlm.nih.gov/biosample/SAMN35723123/) (SAMN35723123) | **QC failure** | pool-seq |  |
| [Normal_pool_wgs](https://www.ncbi.nlm.nih.gov/biosample/SAMN19217407/) (SAMN19217407) | **QC failure** | pool-seq |  |
| [Rain_offspring_Pool-Het](https://www.ncbi.nlm.nih.gov/biosample/SAMN46889293/) (SAMN46889293) | **QC failure** | pool-seq |  |
| [Rain_offspring_Pool-Hom](https://www.ncbi.nlm.nih.gov/biosample/SAMN46889292/) (SAMN46889292) | **QC failure** | pool-seq |  |
| [Rain_parent_Het](https://www.ncbi.nlm.nih.gov/biosample/SAMN46889291/) (SAMN46889291) | **Sample type** | type bred line |  |
| [Rain_parent_Hom](https://www.ncbi.nlm.nih.gov/biosample/SAMN46889290/) (SAMN46889290) | **QC failure** | pool-seq |  |
| [Skin_transcriptome_mutant](https://www.ncbi.nlm.nih.gov/biosample/SAMN19217410/) (SAMN19217410) | **QC failure** | pool-seq; non-WGS: RNA-seq; QC fail: missingness above 0.50 (f_miss 0.82) |  |
| [Skin_transcriptome_wildtype](https://www.ncbi.nlm.nih.gov/biosample/SAMN19217409/) (SAMN19217409) | **QC failure** | pool-seq; non-WGS: RNA-seq; QC fail: missingness above 0.50 (f_miss 0.80) |  |
| [SuperLemonFrost_pool_wgs](https://www.ncbi.nlm.nih.gov/biosample/SAMN19217406/) (SAMN19217406) | **QC failure** | pool-seq |  |
| [TG1477](https://www.ncbi.nlm.nih.gov/biosample/SAMN05601430/) (SAMN05601430) | **Sample type** | type bred line (possible) | [DEC3](decisions.md#dec3) |
| [Tremp_offspring_Hom](https://www.ncbi.nlm.nih.gov/biosample/SAMN46889289/) (SAMN46889289) | **QC failure** | QC fail: mixed DNA: pool-like allele balance and heterozygosity on all chromosomes | [DEC10](decisions.md#dec10) |
| [Tremp_offspring_Pool-Het](https://www.ncbi.nlm.nih.gov/biosample/SAMN46889288/) (SAMN46889288) | **QC failure** | pool-seq |  |
| [Tremp_offspring_Pool-Hom](https://www.ncbi.nlm.nih.gov/biosample/SAMN46889287/) (SAMN46889287) | **QC failure** | pool-seq |  |
| [Tremp_parent_Het](https://www.ncbi.nlm.nih.gov/biosample/SAMN46889286/) (SAMN46889286) | **QC failure** | pool-seq |  |
| [Tremp_parent_Hom](https://www.ncbi.nlm.nih.gov/biosample/SAMN46889285/) (SAMN46889285) | **Sample type** | type bred line | [DEC10](decisions.md#dec10) |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 6 pass.

## Depth and missingness

![Depth against missingness: the RAD-seq and RNA-seq runs fail the numerical criteria; every other library has ordinary depth and missingness, so the other 15 pools and the 2 mixed-DNA libraries fail on design or genotype evidence, not on these metrics.](figures/qc.png)

Depth against missingness: the RAD-seq and RNA-seq runs fail the numerical criteria; every other library has ordinary depth and missingness, so the other 15 pools and the 2 mixed-DNA libraries fail on design or genotype evidence, not on these metrics.

26 of 26 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F against median genotype depth for the 8 singly sequenced libraries: the two documented single embryos (F near -0.6) sit far from the six adults (F 0.00 to 0.10) at similar depth, the excess heterozygosity of mixed DNA; pipeline F (right) shows the same split.](figures/heterozygosity.png)

Filtered F against median genotype depth for the 8 singly sequenced libraries: the two documented single embryos (F near -0.6) sit far from the six adults (F 0.00 to 0.10) at similar depth, the excess heterozygosity of mixed DNA; pipeline F (right) shows the same split.

8 of 26 samples have filtered estimates. Pipeline F is available for 8 of them.

## Evidence and history

[Current decisions](decisions.md) · [Decision log](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
