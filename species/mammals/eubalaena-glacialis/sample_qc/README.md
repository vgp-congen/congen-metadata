# *Eubalaena glacialis* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**9 of 15** samples in the default cohort across 1 population. **14 of 15** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **15** |  |
| Individual WGS of this species | **15** |  |
| Pass QC | **14** | −1 failed QC |
| Wild or possibly wild | **14** |  |
| Eligible for selection | **11** | −3 withheld (see below) |
| Default cohort | **9** | −2 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **8** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Western North Atlantic right whale | 14 | 13 | 13 | 9 | 8 |
| *Unassigned* | 1 | 1 | 1 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Egl013-3qa](https://www.ncbi.nlm.nih.gov/biosample/SAMN32366530/) (SAMN32366530) | Western North Atlantic right whale | **DNA quality** | flag: DNA quality concern (excess private allele-imbalanced C&gt;A and T&gt;G heterozygotes, about 10% more heterozygous calls than peers after standard filters). Check calls made from the 2023 run SRR22863740 alone against depth-matched peers | [DEC3](decisions.md#dec3) |
| [Egl140-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN32366537/) (SAMN32366537) | Western North Atlantic right whale | **Relatedness** | Close relative of Egl312-1a (high confidence). Egl312-1a was kept | [DEC9](decisions.md#dec9) |
| [Egl276-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN32366532/) (SAMN32366532) | Western North Atlantic right whale | **Relatedness** | Close relative of Egl272-1 (high confidence). Egl272-1 was kept | [DEC4](decisions.md#dec4), [DEC9](decisions.md#dec9) |
| [Egl336_1b](https://www.ncbi.nlm.nih.gov/biosample/SAMN32366534/) (SAMN32366534) | Western North Atlantic right whale | **QC failure** | QC fail: excess allele-imbalanced private heterozygous calls on every autosome | [DEC2](decisions.md#dec2), [DEC10](decisions.md#dec10) |
| [Sample2475](https://www.ncbi.nlm.nih.gov/biosample/SAMN14122067/) (SAMN14122067) | Western North Atlantic right whale | **Reference animal** | genome individual (mapped assembly animal) | [DEC8](decisions.md#dec8) |
| [Egl_F68](https://www.ncbi.nlm.nih.gov/biosample/SAMN07201758/) (SAMN07201758) | — | **Ancestry** | flag: genetically divergent (another species or a highly structured population) | [DEC5](decisions.md#dec5), [DEC6](decisions.md#dec6), [DEC7](decisions.md#dec7) |

<details>
<summary>Samples in the default cohort (9)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Egl00252-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN32366527/) (SAMN32366527) | Western North Atlantic right whale | pass |
| [Egl183-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN32366531/) (SAMN32366531) | Western North Atlantic right whale | pass |
| [Egl254-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN32366528/) (SAMN32366528) | Western North Atlantic right whale | pass |
| [Egl272-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN32366538/) (SAMN32366538) | Western North Atlantic right whale | pass |
| [Egl308-1a](https://www.ncbi.nlm.nih.gov/biosample/SAMN32366529/) (SAMN32366529) | Western North Atlantic right whale | pass |
| [Egl312-1a](https://www.ncbi.nlm.nih.gov/biosample/SAMN32366533/) (SAMN32366533) | Western North Atlantic right whale | pass |
| [NA right whale](https://www.ncbi.nlm.nih.gov/biosample/SAMN37420687/) (SAMN37420687) | Western North Atlantic right whale | pass |
| [SID179132](https://www.ncbi.nlm.nih.gov/biosample/SAMN32366535/) (SAMN32366535) | Western North Atlantic right whale | pass |
| [SID181803](https://www.ncbi.nlm.nih.gov/biosample/SAMN32366536/) (SAMN32366536) | Western North Atlantic right whale | pass with notes |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 11 pass · 2 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **8 of 9** samples in the default cohort.

**Egl013-3qa** (SAMN32366530) · pass with concern · outside the cohort  
flag: DNA quality concern (excess private allele-imbalanced C&gt;A and T&gt;G heterozygotes, about 10% more heterozygous calls than peers after standard filters). Check calls made from the 2023 run SRR22863740 alone against depth-matched peers

**Egl276-1** (SAMN32366532) · pass with notes · outside the cohort  
DNA quality note: raw calls show excess private allele-imbalanced C&gt;A and T&gt;G heterozygotes, as in the other samples whose sheet input repeats the same reads, but after standard filters private and total heterozygote counts are in the peer range

**SID181803** (SAMN32366536) · pass with notes · in the default cohort  
DNA quality note: raw calls show excess private allele-imbalanced C&gt;A and T&gt;G heterozygotes, as in the other samples whose sheet input repeats the same reads, but after standard filters private and total heterozygote counts are in the peer range

## Sampling locations

![Sampling points of wild right whales: Bay of Fundy and Roseway Basin summer feeding areas, Cape Cod Bay and the Florida calving ground; the cell culture has no recorded origin and the KRTAP sample only 'Atlantic Ocean'.](figures/map.png)

Sampling points of wild right whales: Bay of Fundy and Roseway Basin summer feeding areas, Cape Cod Bay and the Florida calving ground; the cell culture has no recorded origin and the KRTAP sample only 'Atlantic Ocean'.

2 of 15 samples have no coordinates and are not shown (UC Riverside KRTAP project 1, Árnason et al. cell culture 1). Marker size shows the number of samples at a site.

## Kinship

![Two parent-offspring pairs (KING about 0.24, almost no opposite homozygotes) stand apart from second-degree ties near 0.12; one member of each parent-offspring pair is left out of the default cohort.](figures/relatedness.png)

Two parent-offspring pairs (KING about 0.24, almost no opposite homozygotes) stand apart from second-degree ties near 0.12; one member of each parent-offspring pair is left out of the default cohort.

105 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 1 measured samples are assigned to no population; their pairs are shown separately.

[105 of 105 possible pairs (TSV)](kinship.tsv) among 15 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![The divergent cell culture SAMN07201758 has strongly negative F (far more heterozygous and homozygous-ALT calls than any right whale); SAMN32366534 and SAMN32366530 sit below the other right whales because of excess false heterozygotes; the genome individual is highest.](figures/heterozygosity.png)

The divergent cell culture SAMN07201758 has strongly negative F (far more heterozygous and homozygous-ALT calls than any right whale); SAMN32366534 and SAMN32366530 sit below the other right whales because of excess false heterozygotes; the genome individual is highest.

15 of 15 samples have filtered estimates. Pipeline F is available for 15 of them.

## Population structure

![Report PCA of passing right whales: each axis is driven by single individuals or families, not by feeding or calving area. The divergent cell culture is projected (hollow) near the centre because the fitted SNPs are right whale polymorphisms; its divergence shows in the heterozygosity panel.](figures/pca.png)

Report PCA of passing right whales: each axis is driven by single individuals or families, not by feeding or calving area. The divergent cell culture is projected (hollow) near the centre because the fitted SNPs are right whale polymorphisms; its divergence shows in the heterozygosity panel.

10 fitted, 3 projected, 2 not in the PCA. 24,329 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Depth and missingness

![Depth against missingness: all samples pass the fixed criteria; SAMN32366534 fails by judgement and has the highest missingness for its depth.](figures/qc.png)

Depth against missingness: all samples pass the fixed criteria; SAMN32366534 fails by judgement and has the highest missingness for its depth.

15 of 15 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### Western North Atlantic right whale

14 samples. P1: the species has "an estimated 336 individuals remaining in a single population" and "there is only one extant population of North Atlantic right whale" [P1:Introduction, Discussion]; P1's 12 whales were sampled across the western North Atlantic range [P1:Methods]. In our data the 14 right whales share one background: apart from two parent-offspring pairs and a few weaker ties ([DEC1](decisions.md#dec1)), pairwise filtered KING centres on -0.005 with no clusters, and the report PCA shows no geographic split between Bay of Fundy, Roseway Basin, Cape Cod Bay and Florida samples (which are seasonal habitats of the same migratory population). SAMN07201758 is genetically divergent ([DEC5](decisions.md#dec5)) and unassigned. SAMN32366534 (QC fail) and SAMN32366530 (DNA quality concern) are members by sampling; their genotypes should not be used to judge structure.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
