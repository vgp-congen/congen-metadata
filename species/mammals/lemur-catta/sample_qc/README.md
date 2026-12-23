# *Lemur catta* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance](provenance.json)

**No default cohort.** None of the 12 samples is a wild or possibly wild sample that passes QC. **4 of 12** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample QC](../sample_qc.tsv) · [Cohort membership](../unrelated.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **12** |  |
| Individual WGS of this species | **12** |  |
| Pass QC | **4** | −8 failed QC |
| Wild or possibly wild | **0** | −4 captive, bred line or unknown |
| Eligible for selection | **0** |  |
| Default cohort | **0** |  |
| Strict subset (also `dna_quality = pass`) | **0** |  |

For the default cohort, select rows with `in_set = yes` in [unrelated.tsv](../unrelated.tsv). Join tables on `sample_id`.

| Outside the cohort | Category | Reason | Decisions |
| --- | --- | --- | --- |
| [0ef7b7cc-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533100/) (SAMEA5533100) | **Sample type** | type captive (possible) | [DEC6](decisions.md#dec6) |
| [0f31beae-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533102/) (SAMEA5533102) | **QC failure** | duplicate of SAMEA5533100 | [DEC6](decisions.md#dec6) |
| [0f4e6572-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533103/) (SAMEA5533103) | **QC failure** | duplicate of SAMEA5533100 | [DEC6](decisions.md#dec6) |
| [0f86a4b4-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533105/) (SAMEA5533105) | **QC failure** | duplicate of SAMEA5533100 | [DEC6](decisions.md#dec6) |
| [1015d670-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533110/) (SAMEA5533110) | **QC failure** | duplicate of SAMEA5533100 | [DEC6](decisions.md#dec6) |
| [112b4c0c-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533120/) (SAMEA5533120) | **QC failure** | duplicate of SAMEA5533122 | [DEC6](decisions.md#dec6) |
| [11470910-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533121/) (SAMEA5533121) | **QC failure** | duplicate of SAMEA5533122 | [DEC6](decisions.md#dec6) |
| [11629d92-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533122/) (SAMEA5533122) | **Sample type** | type captive (possible) | [DEC6](decisions.md#dec6) |
| [117d6ef6-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533123/) (SAMEA5533123) | **QC failure** | duplicate of SAMEA5533122 | [DEC6](decisions.md#dec6) |
| [11d25a38-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533126/) (SAMEA5533126) | **QC failure** | duplicate of SAMEA5533122 | [DEC6](decisions.md#dec6) |
| [PD_0620](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112483149/) (SAMEA112483149) | **Sample type** | type unknown | [DEC8](decisions.md#dec8) |
| [Ring-tailed lemur sample for G10K-VGP reference genome](https://www.ncbi.nlm.nih.gov/biosample/SAMN12621102/) (SAMN12621102) | **Sample type** | type captive | [DEC9](decisions.md#dec9), [DEC10](decisions.md#dec10) |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 3 pass · 1 pass with notes.

**Ring-tailed lemur sample for G10K-VGP reference genome** (SAMN12621102) · pass with notes · outside the cohort  
10x; genome sample; zoo animal; DNA quality note: genotypes at about 17% of panel sites with only reference reads are left uncalled, inflating heterozygosity and lowering F among called sites, and raw heterozygotes show excess allele imbalance on every autosome as expected for 10x linked reads, which standard filters mostly remove

## Kinship

![Ten of the twelve samples are five libraries each of two zoo animals (KING near 0.5); the filtered setting plotted here pushes the four distinct genomes to negative KING because duplicate copies distort the site filters (DEC1).](figures/relatedness.png)

Ten of the twelve samples are five libraries each of two zoo animals (KING near 0.5); the filtered setting plotted here pushes the four distinct genomes to negative KING because duplicate copies distort the site filters ([DEC1](decisions.md#dec1)).

66 pairs plotted. Each panel has its own scales. Dotted lines in the within-group panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[66 of 66 possible pairs](kinship.tsv) among 12 samples were measured. [Reviewed pairs](pairs.tsv) records the decisions.

## Depth and missingness

![All samples clear the depth and missingness criteria; the reference specimen's higher missingness comes from uncalled reference-homozygous genotypes in its 10x data.](figures/qc.png)

All samples clear the depth and missingness criteria; the reference specimen's higher missingness comes from uncalled reference-homozygous genotypes in its 10x data.

12 of 12 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F is shifted by the duplicate copies and, for the 10x reference, by uncalled homozygous genotypes; neither is a sample-quality failure.](figures/heterozygosity.png)

Filtered F is shifted by the duplicate copies and, for the 10x reference, by uncalled homozygous genotypes; neither is a sample-quality failure.

12 of 12 samples have filtered estimates. Pipeline F is available for 12 of them.

## Evidence and history

[Current decisions](decisions.md) · [Decision log](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
