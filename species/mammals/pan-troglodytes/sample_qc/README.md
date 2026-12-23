# *Pan troglodytes* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance](provenance.json)

**No default cohort.** None of the 10 samples is a wild or possibly wild sample that passes QC. **10 of 10** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample QC](../sample_qc.tsv) · [Cohort membership](../unrelated.tsv) · [Populations](../populations.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **10** |  |
| Individual WGS of this species | **10** |  |
| Pass QC | **10** |  |
| Wild or possibly wild | **0** | −10 captive, bred line or unknown |
| Eligible for selection | **0** |  |
| Default cohort | **0** |  |
| Strict subset (also `dna_quality = pass`) | **0** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Western (P. t. verus) | 4 | 4 | 0 | 0 | 0 |
| Eastern (P. t. schweinfurthii) | 1 | 1 | 0 | 0 | 0 |
| *Unassigned* | 5 | 5 | 0 | 0 | 0 |

For the default cohort, select rows with `in_set = yes` in [unrelated.tsv](../unrelated.tsv). Join tables on `sample_id`.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [2003](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084325/) (SAMN53084325) | Eastern (P. t. schweinfurthii) | **Sample type** | type captive (possible) | [DEC7](decisions.md#dec7) |
| [1031](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084319/) (SAMN53084319) | Western (P. t. verus) | **Sample type** | type captive (possible) | [DEC7](decisions.md#dec7) |
| [1034](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084320/) (SAMN53084320) | Western (P. t. verus) | **Sample type** | type captive (possible) |  |
| [1059](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084321/) (SAMN53084321) | Western (P. t. verus) | **Sample type** | type captive (possible) |  |
| [1064](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084322/) (SAMN53084322) | Western (P. t. verus) | **Sample type** | type captive (possible) |  |
| [1076](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084323/) (SAMN53084323) | — | **Sample type** | type captive | [DEC7](decisions.md#dec7) |
| [1078](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084324/) (SAMN53084324) | — | **Sample type** | type captive | [DEC7](decisions.md#dec7) |
| [2047](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084326/) (SAMN53084326) | — | **Sample type** | type captive | [DEC7](decisions.md#dec7) |
| [2059](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084327/) (SAMN53084327) | — | **Sample type** | type captive | [DEC7](decisions.md#dec7) |
| [2073](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084328/) (SAMN53084328) | — | **Sample type** | type captive | [DEC7](decisions.md#dec7) |

## Open questions

1 question is still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC4](decisions.md#dec4) | Were the five pedigree founders 1031, 1034, 1059, 1064 and 2003 born in the wild or in captivity? | interim: captive (possible), type_basis judgement, note origin unknown: may be wild-born or captive-bred; out of the default cohort. A colony record, the North American chimpanzee studbook or the authors could give each founder's birthplace: a documented wild birth would make that founder wild and a default-cohort candidate | 5 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 10 pass.

## Heterozygosity

![Filtered F follows ancestry, not DNA quality: Western founders near +0.40, Eastern founder 2003 and the backcross offspring near -0.05 to -0.19, Western x Eastern F1s near -0.60 (grey = admixed offspring, unassigned); pipeline F (right) shows the same order behind the reviewers' het_f flags.](figures/heterozygosity.png)

Filtered F follows ancestry, not DNA quality: Western founders near +0.40, Eastern founder 2003 and the backcross offspring near -0.05 to -0.19, Western x Eastern F1s near -0.60 (grey = admixed offspring, unassigned); pipeline F (right) shows the same order behind the reviewers' het_f flags.

10 of 10 samples have filtered estimates. Pipeline F is available for 10 of them.

## Kinship

![Confirmed parent-offspring pairs sit at IBS0 near zero across a wide KING range, because KING is shifted by Western/Eastern ancestry; read relatives by IBS0 here. The recorded father-daughter pair 2059-1076 sits with second-degree pairs, not parent-offspring.](figures/relatedness.png)

Confirmed parent-offspring pairs sit at IBS0 near zero across a wide KING range, because KING is shifted by Western/Eastern ancestry; read relatives by IBS0 here. The recorded father-daughter pair 2059-1076 sits with second-degree pairs, not parent-offspring.

45 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 5 measured samples are assigned to no population; their pairs are shown separately.

[45 of 45 possible pairs](kinship.tsv) among 10 samples were measured. [Reviewed pairs](pairs.tsv) records the decisions.

## Populations

### Western (P. t. verus)

4 samples. The source assigned founders 1031, 1034, 1059 and 1064 to the Western subspecies: they "clustered with the labelled Western samples" in a PCA with 49 published chimpanzees [P1:Methods] [P1:Supplementary Table 3]. Our data agree: the six pairs among them have 2118-2424 opposite homozygotes (IBS0 0.030-0.034) against 16131-16274 with the Eastern founder 2003, and nearly identical filtered F (0.40-0.41). A recognised subspecies with its own demographic history ([DEC9](decisions.md#dec9))

### Eastern (P. t. schweinfurthii)

1 samples. The source assigned founder 2003 to the Eastern subspecies: it "clustered with the Eastern samples" in the same PCA [P1:Methods] [P1:Supplementary Table 3]. It shares 16131-16274 opposite homozygotes with each Western founder, about seven times the within-Western level. Single sample; F1 and backcross offspring are admixed and left unassigned ([DEC9](decisions.md#dec9))

## Evidence and history

[Current decisions](decisions.md) · [Decision log](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
