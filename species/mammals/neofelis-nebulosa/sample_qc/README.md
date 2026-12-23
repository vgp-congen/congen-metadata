# *Neofelis nebulosa* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**2 of 31** samples in the default cohort. **23 of 31** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **31** |  |
| Individual WGS of this species | **30** | −1 pools, non-WGS or other species |
| Pass QC | **23** | −7 failed QC |
| Wild or possibly wild | **2** | −21 captive, bred line or unknown |
| Eligible for selection | **2** |  |
| Default cohort | **2** |  |
| Strict subset (also `dna_quality = pass`) | **2** |  |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>29 samples outside the default cohort</summary>

| Outside the cohort | Category | Reason | Decisions |
| --- | --- | --- | --- |
| [Hannibal](https://www.ncbi.nlm.nih.gov/biosample/SAMN40727539/) (SAMN40727539) | **Sample type** | type captive | [DEC12](decisions.md#dec12) |
| [Jao Chu](https://www.ncbi.nlm.nih.gov/biosample/SAMN40727540/) (SAMN40727540) | **Sample type** | type captive | [DEC12](decisions.md#dec12) |
| [Mainland Clouded Leopard](https://www.ncbi.nlm.nih.gov/biosample/SAMN12307471/) (SAMN12307471) | **QC failure** | QC fail: widespread false heterozygous calls absent from both parents (11% of filtered heterozygotes, all autosomes) | [DEC13](decisions.md#dec13), [DEC25](decisions.md#dec25), [DEC26](decisions.md#dec26) |
| [Neofelis_nebulosa](https://www.ncbi.nlm.nih.gov/biosample/SAMN14352199/) (SAMN14352199) | **QC failure** | QC fail: depth below 5× (4.0×) | [DEC13](decisions.md#dec13) |
| [Neofelis_nebulosa_nebulosa-S1](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324407/) (SAMN32324407) | **Sample type** | type captive (possible) |  |
| [Neofelis_nebulosa_nebulosa-S10](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324416/) (SAMN32324416) | **Sample type** | type captive (possible) |  |
| [Neofelis_nebulosa_nebulosa-S11](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324417/) (SAMN32324417) | **Sample type** | type captive (possible) | [DEC11](decisions.md#dec11) |
| [Neofelis_nebulosa_nebulosa-S12](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324418/) (SAMN32324418) | **Sample type** | type captive (possible) |  |
| [Neofelis_nebulosa_nebulosa-S13](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324419/) (SAMN32324419) | **Sample type** | type captive (possible) |  |
| [Neofelis_nebulosa_nebulosa-S14](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324420/) (SAMN32324420) | **Sample type** | type captive (possible) |  |
| [Neofelis_nebulosa_nebulosa-S15](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324421/) (SAMN32324421) | **QC failure** | duplicate of SAMN32324417 | [DEC11](decisions.md#dec11) |
| [Neofelis_nebulosa_nebulosa-S16](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324422/) (SAMN32324422) | **Sample type** | type captive (possible) | [DEC22](decisions.md#dec22) |
| [Neofelis_nebulosa_nebulosa-S17](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324423/) (SAMN32324423) | **Sample type** | type captive (possible) | [DEC22](decisions.md#dec22) |
| [Neofelis_nebulosa_nebulosa-S18](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324424/) (SAMN32324424) | **Sample type** | type captive (possible) | [DEC22](decisions.md#dec22) |
| [Neofelis_nebulosa_nebulosa-S19](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324425/) (SAMN32324425) | **Sample type** | type captive (possible) |  |
| [Neofelis_nebulosa_nebulosa-S2](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324408/) (SAMN32324408) | **QC failure** | duplicate of SAMN32324409 | [DEC10](decisions.md#dec10) |
| [Neofelis_nebulosa_nebulosa-S20_genomic_2nd](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324426/) (SAMN32324426) | **Sample type** | type captive (possible) | [DEC14](decisions.md#dec14) |
| [Neofelis_nebulosa_nebulosa-S4](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324410/) (SAMN32324410) | **Sample type** | type unknown | [DEC20](decisions.md#dec20) |
| [Neofelis_nebulosa_nebulosa-S6](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324412/) (SAMN32324412) | **Sample type** | type captive (possible) |  |
| [Neofelis_nebulosa_nebulosa-S7](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324413/) (SAMN32324413) | **Sample type** | type captive (possible) |  |
| [Neofelis_nebulosa_nebulosa-S8](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324414/) (SAMN32324414) | **Sample type** | type captive (possible) |  |
| [Neofelis_nebulosa_nebulosa-S9](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324415/) (SAMN32324415) | **Sample type** | type captive (possible) | [DEC22](decisions.md#dec22) |
| [Neofelis_nebulosa_nebulosa-genomic_HIC](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324429/) (SAMN32324429) | **QC failure** | non-WGS: Hi-C/Chicago | [DEC8](decisions.md#dec8), [DEC14](decisions.md#dec14) |
| [SB1181](https://www.ncbi.nlm.nih.gov/biosample/SAMN38116531/) (SAMN38116531) | **Sample type** | type captive | [DEC15](decisions.md#dec15) |
| [SB1276](https://www.ncbi.nlm.nih.gov/biosample/SAMN38116528/) (SAMN38116528) | **QC failure** | duplicate of SAMN40727540 | [DEC12](decisions.md#dec12) |
| [SB1278](https://www.ncbi.nlm.nih.gov/biosample/SAMN38116529/) (SAMN38116529) | **QC failure** | duplicate of SAMN40727539 | [DEC12](decisions.md#dec12) |
| [SB1434](https://www.ncbi.nlm.nih.gov/biosample/SAMN46900642/) (SAMN46900642) | **QC failure** | duplicate of SAMN40727541 | [DEC12](decisions.md#dec12) |
| [SB1887](https://www.ncbi.nlm.nih.gov/biosample/SAMN38116526/) (SAMN38116526) | **Sample type** | type captive |  |
| [Ta Moon](https://www.ncbi.nlm.nih.gov/biosample/SAMN40727541/) (SAMN40727541) | **Sample type** | type captive | [DEC12](decisions.md#dec12) |

</details>

<details>
<summary>Samples in the default cohort (2)</summary>

| Sample | DNA quality |
| --- | --- |
| [Neofelis_nebulosa_nebulosa-S3](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324409/) (SAMN32324409) | pass |
| [Neofelis_nebulosa_nebulosa-S5](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324411/) (SAMN32324411) | pass |

</details>

## Open questions

1 question is still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC19](decisions.md#dec19) | Are the P1 animals sampled at Hekou (S3, with its copy S2) and Ruili (S5) wild-born? | interim: wild (possible) for all three, so SAMN32324409 and SAMN32324411 form the default cohort; the alternative reading, unknown, would leave the cohort empty | 3 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 23 pass.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **2 of 2** samples in the default cohort.

## Population structure

![Axes follow source collections and captive families, not geography: the P1 China-sampled animals (including the two default-cohort animals from Hekou and Ruili) cluster together, the NZCBI colony sits apart, and the museum (UK) animals split into family clusters; PC3 is driven by a single museum animal (SAMN32324420).](figures/pca.png)

Axes follow source collections and captive families, not geography: the P1 China-sampled animals (including the two default-cohort animals from Hekou and Ruili) cluster together, the NZCBI colony sits apart, and the museum (UK) animals split into family clusters; PC3 is driven by a single museum animal (SAMN32324420).

20 fitted, 3 projected, 8 not in the PCA. 58,560 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Documented relatives behave as expected: the NZCBI trio (parent-offspring near KING 0.24 with almost no opposite homozygotes), and same-genome copies at 0.5 (three course re-uploads, two pairs of P1 records and Sa Ming = CL1); no relative of either default-cohort animal is in the data.](figures/relatedness.png)

Documented relatives behave as expected: the NZCBI trio (parent-offspring near KING 0.24 with almost no opposite homozygotes), and same-genome copies at 0.5 (three course re-uploads, two pairs of P1 records and Sa Ming = CL1); no relative of either default-cohort animal is in the data.

435 pairs plotted. Each panel has its own scales. Dotted lines in the within-group panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 17 within-group pairs with KING below -0.5 are drawn at -0.5.

[435 of 435 possible pairs (TSV)](kinship.tsv) among 30 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![The museum (UK) animals are much more homozygous (filtered F 0.09-0.46) than the China-sampled and NZCBI animals (about 0.0-0.13) at similar depth, consistent with inbred captive stock; the strongly negative F of Sa Ming (SAMN12307471) comes from its mate-pair library, which fails QC.](figures/heterozygosity.png)

The museum (UK) animals are much more homozygous (filtered F 0.09-0.46) than the China-sampled and NZCBI animals (about 0.0-0.13) at similar depth, consistent with inbred captive stock; the strongly negative F of Sa Ming (SAMN12307471) comes from its mate-pair library, which fails QC.

30 of 31 samples have filtered estimates. Pipeline F is available for 30 of them.

## Depth and missingness

![All samples meet the depth and missingness criteria except CL1 (3.97x); Sa Ming fails on reviewer calls (PCA and heterozygosity) despite ordinary depth, and the Hi-C library of S20 fails as non-WGS.](figures/qc.png)

All samples meet the depth and missingness criteria except CL1 (3.97x); Sa Ming fails on reviewer calls (PCA and heterozygosity) despite ordinary depth, and the Hi-C library of S20 fails as non-WGS.

31 of 31 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
