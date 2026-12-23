# *Pseudophryne corroboree* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**19 of 20** samples in the default cohort across 2 populations. **20 of 20** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **20** |  |
| Individual WGS of this species | **20** |  |
| Pass QC | **20** |  |
| Wild or possibly wild | **20** |  |
| Eligible for selection | **20** |  |
| Default cohort | **19** | −1 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **19** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Manjar | 4 | 4 | 4 | 4 | 4 |
| Non-Manjar founders | 16 | 16 | 16 | 15 | 15 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [08UCPB11](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463417/) (SAMN40463417) | Non-Manjar founders | **Relatedness** | Close relative of 08UCPB10 (high confidence). 08UCPB10 was kept | [DEC10](decisions.md#dec10) |

<details>
<summary>Samples in the default cohort (19)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [09MJ31](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463418/) (SAMN40463418) | Manjar | pass |
| [11MJA01](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463421/) (SAMN40463421) | Manjar | pass |
| [B40180](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463431/) (SAMN40463431) | Manjar | pass |
| [B40185](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463432/) (SAMN40463432) | Manjar | pass |
| [08UCPB10](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463416/) (SAMN40463416) | Non-Manjar founders | pass |
| [09UJ12](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463419/) (SAMN40463419) | Non-Manjar founders | pass |
| [09UO05](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463420/) (SAMN40463420) | Non-Manjar founders | pass |
| [11SP60](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463422/) (SAMN40463422) | Non-Manjar founders | pass |
| [12HH32](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463423/) (SAMN40463423) | Non-Manjar founders | pass |
| [A80091](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463424/) (SAMN40463424) | Non-Manjar founders | pass |
| [A80100](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463425/) (SAMN40463425) | Non-Manjar founders | pass |
| [A80101](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463426/) (SAMN40463426) | Non-Manjar founders | pass |
| [A90355](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463427/) (SAMN40463427) | Non-Manjar founders | pass |
| [A90359](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463428/) (SAMN40463428) | Non-Manjar founders | pass |
| [B00699](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463429/) (SAMN40463429) | Non-Manjar founders | pass |
| [B10735](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463430/) (SAMN40463430) | Non-Manjar founders | pass |
| [B40302](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463433/) (SAMN40463433) | Non-Manjar founders | pass |
| [B40303](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463434/) (SAMN40463434) | Non-Manjar founders | pass |
| [B40307](https://www.ncbi.nlm.nih.gov/biosample/SAMN40463435/) (SAMN40463435) | Non-Manjar founders | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 20 pass.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **19 of 19** samples in the default cohort.

## Kinship

![Filtered KING against IBS0 for every founder pair: the Upper Cool Plains full siblings (KING 0.25), two second-degree pairs and a five-founder second-degree family (0.10-0.16) and one Manjar pair (0.08) stand clear of the background; only the full siblings cost a sample in the default subset.](figures/relatedness.png)

Filtered KING against IBS0 for every founder pair: the Upper Cool Plains full siblings (KING 0.25), two second-degree pairs and a five-founder second-degree family (0.10-0.16) and one Manjar pair (0.08) stand clear of the background; only the full siblings cost a sample in the default subset.

190 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[190 of 190 possible pairs (TSV)](kinship.tsv) among 20 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Population structure

![PC1 (16%) separates the four Manjar founders and PC2 (8%) sets apart the Upper Cool Plains siblings, 09UO05 and 12HH32 within the non-Manjar founders; the hollow marker is a full sibling projected after fitting.](figures/pca.png)

PC1 (16%) separates the four Manjar founders and PC2 (8%) sets apart the Upper Cool Plains siblings, 09UO05 and 12HH32 within the non-Manjar founders; the hollow marker is a full sibling projected after fitting.

19 fitted, 1 projected, 0 not in the PCA. 54,269 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Negative F in the Manjar founders and high F in 09UO05 and 12HH32 at ordinary depth reflect population structure against pooled allele frequencies, not genotype dropout; no founder looks unusual for its depth.](figures/heterozygosity.png)

Negative F in the Manjar founders and high F in 09UO05 and 12HH32 at ordinary depth reflect population structure against pooled allele frequencies, not genotype dropout; no founder looks unusual for its depth.

20 of 20 samples have filtered estimates. Pipeline F is available for 20 of them.

## Depth and missingness

![All 20 founders pass both fixed criteria (depth 11.5-27.2x, missingness 0.09-0.14); B00699 has about double the reads, which a reviewer noted but is not a QC problem.](figures/qc.png)

All 20 founders pass both fixed criteria (depth 11.5-27.2x, missingness 0.09-0.14); B00699 has about double the reads, which a reviewer noted but is not a QC problem.

20 of 20 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### Manjar

4 samples. The four Manjar founders form their own cluster on PC1 of the report PCA (scores -0.33 to -0.48 against -0.03 or higher for every other founder; 16.2% of variance) and are near KING 0 with each other but -0.18 to -0.56 with all other founders. Manjar is a documented founder population that an earlier SNP study found the most differentiated and most heterozygous of four studied [P3:Results 3.4]. Hudson FST to the other founders 0.106 (0.152 against the ten core non-Manjar founders on sites called in 80% of founders; investigations/group_fst.py), and each Manjar founder is about equally distant from every non-Manjar founder (mean allele difference 0.38-0.40). Contains one second-to-third-degree pair (SAMN40463431/SAMN40463432), recorded. Its negative F partly reflects private variation ([DEC14](decisions.md#dec14)).

### Non-Manjar founders

16 samples. All 16 founders not from Manjar: sites Snakey Plain, Ogilivies Quarry, Upper Ogilvies, Jugumba FT, Upper Jugumba, Far Dargals, Hell Hole, Dargals Saddle, Upper Cool Plains and two unknown. They share one side of PC1 of the report PCA (16% of variance; Manjar alone on the other) and are equally distant from Manjar (mean allele difference 0.387-0.394 each). The source paper reports low differentiation within and between founder subpopulations, which the breeding programme manages as one unit [P1:Discussion] ([DEC13](decisions.md#dec13)). Internal structure: a tight core of ten (SAMN40463422, SAMN40463424-SAMN40463430, SAMN40463434, SAMN40463435; Hudson F_ST of each against the other nine at most 0.002) with SAMN40463419 (09UJ12) and SAMN40463433 (B40302) at its edge (F_ST to the core 0.058 and 0.084), and four founders on separate branches set apart on PC2 and PC4: the Upper Cool Plains full siblings SAMN40463416/SAMN40463417, SAMN40463420 (09UO05, F 0.35) and SAMN40463423 (12HH32, F 0.30). These four do not form a group (09UO05 against 12HH32 F_ST 0.230) but are each nearer the core (0.335-0.343) than Manjar. Each branch is one animal or one sibling pair, and another Hell Hole founder (SAMN40463428) is in the core. Analysts may prefer to treat these four separately or leave them out of analyses that assume one homogeneous population (investigations/group_fst.py). The published split of Cool Plains, Jagumba and Snakey Plains [P3:Results 3.4] was assigned to other, egg-collected colony frogs and is not recovered here (Jugumba against Snakey Plain F_ST 0.045), so it is not used. The core holds one five-founder second-degree family and two second-degree pairs, all recorded (pairs.tsv).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
