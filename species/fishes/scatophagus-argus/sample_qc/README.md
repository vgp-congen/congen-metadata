# *Scatophagus argus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**1 of 12** samples in the default cohort across 1 population. **10 of 12** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **12** |  |
| Individual WGS of this species | **11** | −1 pools, non-WGS or other species |
| Pass QC | **10** | −1 failed QC |
| Wild or possibly wild | **1** | −9 captive, bred line or unknown |
| Eligible for selection | **1** |  |
| Default cohort | **1** |  |
| Strict subset (also `dna_quality = pass`) | **0** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| South China | 10 | 9 | 1 | 1 | 0 |
| *Unassigned* | 2 | 1 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Scatophagus argus muscle for genome seqeuncing and Hic](https://www.ncbi.nlm.nih.gov/biosample/SAMN15158754/) (SAMN15158754) | South China | **QC failure** | non-WGS: Hi-C/Chicago | [DEC5](decisions.md#dec5), [DEC10](decisions.md#dec10) |
| [WGS of Scatophagus argus:adult female_1 blood Illumina](https://www.ncbi.nlm.nih.gov/biosample/SAMN16236978/) (SAMN16236978) | South China | **Sample type** | type bred line (possible) | [DEC9](decisions.md#dec9) |
| [WGS of Scatophagus argus:adult female_2 blood Illumina](https://www.ncbi.nlm.nih.gov/biosample/SAMN16242204/) (SAMN16242204) | South China | **Sample type** | type bred line (possible) | [DEC9](decisions.md#dec9) |
| [WGS of Scatophagus argus:adult female_3 blood Illumina](https://www.ncbi.nlm.nih.gov/biosample/SAMN16253045/) (SAMN16253045) | South China | **Sample type** | type bred line (possible) | [DEC9](decisions.md#dec9) |
| [WGS of Scatophagus argus:adult male_1 blood Illumina](https://www.ncbi.nlm.nih.gov/biosample/SAMN16268311/) (SAMN16268311) | South China | **Sample type** | type bred line (possible) |  |
| [WGS of Scatophagus argus:adult male_2 blood Illumina](https://www.ncbi.nlm.nih.gov/biosample/SAMN16287476/) (SAMN16287476) | South China | **Sample type** | type bred line (possible) | [DEC9](decisions.md#dec9) |
| [WGS of Scatophagus argus:adult male_3 blood Illumina](https://www.ncbi.nlm.nih.gov/biosample/SAMN16361240/) (SAMN16361240) | South China | **Sample type** | type bred line (possible) | [DEC9](decisions.md#dec9) |
| [female Scatophagus argus](https://www.ncbi.nlm.nih.gov/biosample/SAMN12541485/) (SAMN12541485) | South China | **Sample type** | type bred line (possible) | [DEC10](decisions.md#dec10) |
| [male Scatophagus argus](https://www.ncbi.nlm.nih.gov/biosample/SAMN12541486/) (SAMN12541486) | South China | **Sample type** | type bred line (possible) |  |
| [Scatophagus argus](https://www.ncbi.nlm.nih.gov/biosample/SAMN33355758/) (SAMN33355758) | — | **QC failure** | QC fail: widespread allele-balance distortion (minority reads at about 14% in half of heterozygous calls) | [DEC14](decisions.md#dec14) |
| [Spotted scat sample for G10K-VGP reference genome](https://www.ncbi.nlm.nih.gov/biosample/SAMN12623616/) (SAMN12623616) | — | **Sample type** | type unknown | [DEC8](decisions.md#dec8), [DEC12](decisions.md#dec12) |

<details>
<summary>Samples in the default cohort (1)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [BH201905310003](https://www.ncbi.nlm.nih.gov/biosample/SAMN17189441/) (SAMN17189441) | South China | pass with notes |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 9 pass · 1 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **0 of 1** samples in the default cohort.

**BH201905310003** (SAMN17189441) · pass with notes · in the default cohort  
DNA quality note: heterozygote allele balance leans toward the Chinese cohort's commoner allele (allele-balance shift 0.067 vs 0.009-0.018 in other Chinese samples) but homozygous calls carry no extra other-allele reads, and heterozygosity and kinship are ordinary, with no sign of mixed DNA

## Population structure

![Six unrelated QC-passing South China fish fit the axes and their eigenvalues are nearly equal (PC1-PC4 20-21% each), so no shared structure appears: PC1 only sets the shallow wild Beibu Bay fish apart from the farm fish; full siblings and the divergent Singapore reference are projected, the reference near the centre because these axes are fitted within the cluster.](figures/pca.png)

Six unrelated QC-passing South China fish fit the axes and their eigenvalues are nearly equal (PC1-PC4 20-21% each), so no shared structure appears: PC1 only sets the shallow wild Beibu Bay fish apart from the farm fish; full siblings and the divergent Singapore reference are projected, the reference near the centre because these axes are fitted within the cluster.

6 fitted, 4 projected, 2 not in the PCA. 26,869 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Within the South China cluster, four pairs among the blood fish are full siblings (one trio, one pair) and every other pair is unrelated; pairs with the two divergent samples have strongly negative KING.](figures/relatedness.png)

Within the South China cluster, four pairs among the blood fish are full siblings (one trio, one pair) and every other pair is unrelated; pairs with the two divergent samples have strongly negative KING.

55 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 2 measured samples are assigned to no population; their pairs are shown separately.

[55 of 55 possible pairs (TSV)](kinship.tsv) among 11 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Depth and missingness

![Depth and missingness are ordinary except the Hi-C library (high missingness, fails as non-WGS) and the shallow reference and Beibu Bay fish; SAMN33355758 passes both numerical criteria but fails by judgement for widespread allele-balance distortion (DEC14).](figures/qc.png)

Depth and missingness are ordinary except the Hi-C library (high missingness, fails as non-WGS) and the shallow reference and Beibu Bay fish; SAMN33355758 passes both numerical criteria but fails by judgement for widespread allele-balance distortion ([DEC14](decisions.md#dec14)).

12 of 12 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![The Chinese fish share a positive F because the cohort mixes them with two divergent samples; the reference's negative F reflects its own private variation, and SAMN33355758's pipeline F of -0.70 (right) becomes +0.32 once the allele-balance filter removes its skewed heterozygotes (left).](figures/heterozygosity.png)

The Chinese fish share a positive F because the cohort mixes them with two divergent samples; the reference's negative F reflects its own private variation, and SAMN33355758's pipeline F of -0.70 (right) becomes +0.32 once the allele-balance filter removes its skewed heterozygotes (left).

11 of 12 samples have filtered estimates. Pipeline F is available for 11 of them.

## Populations

### South China

10 samples. One genetic cluster: every unrelated pair among these ten has filtered IBS0 0.020-0.022 and KING -0.022 to -0.005 (kinship/pairs_stats.tsv; the Hi-C library SAMN15158754 by opposite homozygotes at DP &gt;= 8, investigations/hic_identity.py), including the wild Beibu Bay fish SAMN17189441 against the Guangdong Ocean University farm fish, while the Singapore reference and SAMN33355758 lie far outside it (IBS0 0.15-0.29). Limitations: nine of the ten are farm stock of unknown wild origin (the group's broodstock has included wild fish from offshore Zhuhai and the Taiwan Strait [P5:Methods, Mapping family and phenotypic data]), with two full-sib sets; only one wild fish; finer structure along the South China coast cannot be tested with these samples. SAMN12623616 and SAMN33355758 are left unassigned (single divergent samples of unknown origin).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
