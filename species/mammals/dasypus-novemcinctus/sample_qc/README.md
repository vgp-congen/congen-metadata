# *Dasypus novemcinctus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**9 of 11** samples in the default cohort across 1 population. **10 of 11** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **11** |  |
| Individual WGS of this species | **11** |  |
| Pass QC | **10** | −1 failed QC |
| Wild or possibly wild | **10** |  |
| Eligible for selection | **9** | −1 withheld (see below) |
| Default cohort | **9** |  |
| Strict subset (also `dna_quality = pass`) | **9** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Arkansas-Louisiana (USA) | 5 | 5 | 5 | 5 | 5 |
| *Unassigned* | 6 | 5 | 5 | 4 | 4 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [DNO0001](https://www.ncbi.nlm.nih.gov/biosample/SAMN51799584/) (SAMN51799584) | — | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygosity and many sample-only alleles | [DEC10](decisions.md#dec10) |
| [DNO0003](https://www.ncbi.nlm.nih.gov/biosample/SAMN51799586/) (SAMN51799586) | — | **DNA quality** | flag: DNA quality concern (excess low-allele-fraction heterozygotes, many carrying alleles otherwise seen only in failed sample SAMN51799584). Check the contaminating fraction and its source in the reads before use | [DEC6](decisions.md#dec6) |

<details>
<summary>Samples in the default cohort (9)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Quadruplets 12-10](https://www.ncbi.nlm.nih.gov/biosample/SAMN13390506/) (SAMN13390506) | Arkansas-Louisiana (USA) | pass |
| [Quadruplets 15-50](https://www.ncbi.nlm.nih.gov/biosample/SAMN13390507/) (SAMN13390507) | Arkansas-Louisiana (USA) | pass |
| [Quadruplets 16-20](https://www.ncbi.nlm.nih.gov/biosample/SAMN13390508/) (SAMN13390508) | Arkansas-Louisiana (USA) | pass |
| [Quadruplets 16-30](https://www.ncbi.nlm.nih.gov/biosample/SAMN13390509/) (SAMN13390509) | Arkansas-Louisiana (USA) | pass |
| [Quadruplets 16-90](https://www.ncbi.nlm.nih.gov/biosample/SAMN13390510/) (SAMN13390510) | Arkansas-Louisiana (USA) | pass |
| [DNO0002](https://www.ncbi.nlm.nih.gov/biosample/SAMN51799585/) (SAMN51799585) | — | pass |
| [DNO6](https://www.ncbi.nlm.nih.gov/biosample/SAMN51799587/) (SAMN51799587) | — | pass |
| [H2316](https://www.ncbi.nlm.nih.gov/biosample/SAMN51799588/) (SAMN51799588) | — | pass |
| [H2317](https://www.ncbi.nlm.nih.gov/biosample/SAMN51799589/) (SAMN51799589) | — | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 9 pass · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **9 of 9** samples in the default cohort.

**DNO0003** (SAMN51799586) · pass with concern · outside the cohort  
flag: DNA quality concern (excess low-allele-fraction heterozygotes, many carrying alleles otherwise seen only in failed sample SAMN51799584). Check the contaminating fraction and its source in the reads before use

## Population structure

![The five quadruplet litters form one tight cluster; the Texas A&amp;M animals each sit apart on their own axis, so most variation here is between scattered individuals of unknown origin.](figures/pca.png)

The five quadruplet litters form one tight cluster; the Texas A&amp;M animals each sit apart on their own axis, so most variation here is between scattered individuals of unknown origin.

9 fitted, 0 projected, 2 not in the PCA. 63,531 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![SAMN51799584's strongly negative F marks its failed, mixed-looking genotypes; three Texas A&amp;M animals show higher F (population structure), not a quality problem.](figures/heterozygosity.png)

SAMN51799584's strongly negative F marks its failed, mixed-looking genotypes; three Texas A&amp;M animals show higher F (population structure), not a quality problem.

11 of 11 samples have filtered estimates. Pipeline F is available for 11 of them.

## Depth and missingness

![All samples are deep (16-33x) with low missingness; the failure and the DNA quality concern come from mapping and allele balance, not depth.](figures/qc.png)

All samples are deep (16-33x) with low missingness; the failure and the DNA quality concern come from mapping and allele balance, not depth.

11 of 11 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Kinship

![No related pairs: every pair is unrelated or distant, so no sample is left out for kinship.](figures/relatedness.png)

No related pairs: every pair is unrelated or distant, so no sample is left out for kinship.

55 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 6 measured samples are assigned to no population; their pairs are shown separately.

[55 of 55 possible pairs (TSV)](kinship.tsv) among 11 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### Arkansas-Louisiana (USA)

5 samples. Five mutually unrelated litters of wild mothers captured pregnant for the Arkansas facility that stocks the NHDP colony [P1:Methods], whose wild-caught females came from Louisiana and Arkansas [P4:Methods]; genetically one coherent cluster (filtered KING -0.03 to 0.02 among litters, tight group in the report PCA). Limitation: capture sites unknown, so the group is defined by a shared source and genetics, not mapped localities. The Texas A&amp;M animals stay unassigned: origin unknown and they form at least three small genetic groups (H2316/H2317 nearest to this cluster, DNO0002/DNO0003, DNO6), each too thin to define a population.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
