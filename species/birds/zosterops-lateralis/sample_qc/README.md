# *Zosterops lateralis* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**12 of 12** samples in the default cohort across 2 populations. **12 of 12** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **12** |  |
| Individual WGS of this species | **12** |  |
| Pass QC | **12** |  |
| Wild or possibly wild | **12** |  |
| Eligible for selection | **12** |  |
| Default cohort | **12** |  |
| Strict subset (also `dna_quality = pass`) | **11** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Eastern Australia | 7 | 7 | 7 | 7 | 7 |
| South and Western Australia | 5 | 5 | 5 | 5 | 4 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>Samples in the default cohort (12)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [QA-19960115-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN48554544/) (SAMN48554544) | Eastern Australia | pass |
| [QA-19960115-03](https://www.ncbi.nlm.nih.gov/biosample/SAMN48554546/) (SAMN48554546) | Eastern Australia | pass |
| [QA-19980603-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN48554541/) (SAMN48554541) | Eastern Australia | pass |
| [SA-20060105-03](https://www.ncbi.nlm.nih.gov/biosample/SAMN48554562/) (SAMN48554562) | Eastern Australia | pass |
| [VA-20060212-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN48554555/) (SAMN48554555) | Eastern Australia | pass |
| [VA-20060212-02](https://www.ncbi.nlm.nih.gov/biosample/SAMN48554556/) (SAMN48554556) | Eastern Australia | pass |
| [VA-20060218-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN48554557/) (SAMN48554557) | Eastern Australia | pass |
| [SA-20060105-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN48554560/) (SAMN48554560) | South and Western Australia | pass |
| [SA-20060105-02](https://www.ncbi.nlm.nih.gov/biosample/SAMN48554561/) (SAMN48554561) | South and Western Australia | pass |
| [SA-20060112-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN48554559/) (SAMN48554559) | South and Western Australia | pass |
| [WA-NA-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN48554613/) (SAMN48554613) | South and Western Australia | pass |
| [WA-NA-02](https://www.ncbi.nlm.nih.gov/biosample/SAMN48554614/) (SAMN48554614) | South and Western Australia | pass with notes |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 11 pass · 1 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **11 of 12** samples in the default cohort.

**WA-NA-02** (SAMN48554614) · pass with notes · in the default cohort  
recorded subspecies: chloronotus; DNA quality note: uneven depth by chromosome class (macrochromosomes below and GC-rich microchromosomes well above its median depth): unfiltered calls under-call heterozygotes, and depth-filtered calls are ordinary but fewer than in the other birds

## Sampling locations

![Capture sites from the study table: eastern birds in Queensland and Victoria, southern-western birds near Adelaide and in south-western Western Australia (the record says Perth). DP196, caught near Adelaide, is coloured with the eastern population it groups with genetically.](figures/map.png)

Capture sites from the study table: eastern birds in Queensland and Victoria, southern-western birds near Adelaide and in south-western Western Australia (the record says Perth). DP196, caught near Adelaide, is coloured with the eastern population it groups with genetically.

Marker size shows the number of samples at a site.

## Population structure

![Genetic structure of the 12 wild birds, all fitted: the Adelaide and Western Australian birds separate from the eastern birds, and Adelaide bird DP196 falls among the eastern birds.](figures/pca.png)

Genetic structure of the 12 wild birds, all fitted: the Adelaide and Western Australian birds separate from the eastern birds, and Adelaide bird DP196 falls among the eastern birds.

12 fitted, 0 projected, 0 not in the PCA. 44,580 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Filtered F rises from east to west because F is measured against cohort allele frequencies dominated by eastern birds: population structure, not inbreeding or poor DNA. DP196 matches the eastern birds; SE526 is the shallowest bird.](figures/heterozygosity.png)

Filtered F rises from east to west because F is measured against cohort allele frequencies dominated by eastern birds: population structure, not inbreeding or poor DNA. DP196 matches the eastern birds; SE526 is the shallowest bird.

12 of 12 samples have filtered estimates. Pipeline F is available for 12 of them.

## Kinship

![Every pair sits at or below KING 0: no close or distant relatives were found, so no bird is left out of the default cohort.](figures/relatedness.png)

Every pair sits at or below KING 0: no close or distant relatives were found, so no bird is left out of the default cohort.

66 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[66 of 66 possible pairs (TSV)](kinship.tsv) among 12 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### Eastern Australia

7 samples. P1 reports overlapping genetic profiles among widely separated eastern Australian sites (Queensland, New South Wales, Victoria) and its assignment test mixes them [P1:Table S3]. Here Queensland and Victoria differ little (Hudson FST 0.011, investigations/fst_groups.py) and pair as closely across states as within them (filtered KING). Includes DP196 (SAMN48554562), recorded at Adelaide but genetically eastern: its highest-KING partners, F and position on the pipeline PCA all match the eastern birds; this membership is genetic, its provenance stays Adelaide (calls.md [DEC6](decisions.md#dec6)). Residual structure: Queensland B70 and B81 sit apart on pipeline PC1-PC2.

### South and Western Australia

5 samples. P1: Western Australia and South Australia samples clustered together in PCA, admixture and assignment tests (Results 3.2), and its assignment test places three of four South Australia birds with Western Australia and all three Western Australia birds with South Australia [P1:Table S3]. Here these five birds separate from the eastern group (Hudson FST 0.060 for Adelaide and 0.115 for Western Australia against the east, 0.031 between Adelaide and Western Australia) and share higher filtered F against the cohort frequencies. Limitation: only five birds; P1 also reports gene flow across the mainland, so the boundary with the east is a broad cline as much as a break.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
