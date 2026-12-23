# *Dryobates pubescens* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**20 of 21** samples in the default cohort across 3 populations. **21 of 21** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **21** |  |
| Individual WGS of this species | **21** |  |
| Pass QC | **21** |  |
| Wild or possibly wild | **21** |  |
| Eligible for selection | **20** | −1 withheld (see below) |
| Default cohort | **20** |  |
| Strict subset (also `dna_quality = pass`) | **20** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| East | 16 | 16 | 16 | 15 | 15 |
| Rocky Mountains | 2 | 2 | 2 | 2 | 2 |
| Pacific Northwest | 2 | 2 | 2 | 2 | 2 |
| *Unassigned* | 1 | 1 | 1 | 1 | 1 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Downy Woodpecker sample for G10K-VGP reference genome](https://www.ncbi.nlm.nih.gov/biosample/SAMN12629497/) (SAMN12629497) | East | **Reference animal** | genome individual (mapped assembly animal) | [DEC2](decisions.md#dec2), [DEC3](decisions.md#dec3) |

<details>
<summary>Samples in the default cohort (20)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Dpub_601435](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575279/) (SAMN48575279) | East | pass |
| [Dpub_601512](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575280/) (SAMN48575280) | East | pass |
| [Dpub_601603](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575281/) (SAMN48575281) | East | pass |
| [Dpub_602089](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575282/) (SAMN48575282) | East | pass |
| [Dpub_636213](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575283/) (SAMN48575283) | East | pass |
| [Dpub_636216](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575284/) (SAMN48575284) | East | pass |
| [Dpub_641490](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575285/) (SAMN48575285) | East | pass |
| [Dpub_651003](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575286/) (SAMN48575286) | East | pass |
| [Dpub_652991](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575287/) (SAMN48575287) | East | pass |
| [Dpub_653015](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575288/) (SAMN48575288) | East | pass |
| [Dryobates_pubescens_15939](https://www.ncbi.nlm.nih.gov/biosample/SAMN09081280/) (SAMN09081280) | East | pass |
| [PP-MW-11](https://www.ncbi.nlm.nih.gov/biosample/SAMN32543607/) (SAMN32543607) | East | pass |
| [PP-MW-18](https://www.ncbi.nlm.nih.gov/biosample/SAMN32543608/) (SAMN32543608) | East | pass |
| [PP-SE-02](https://www.ncbi.nlm.nih.gov/biosample/SAMN32543654/) (SAMN32543654) | East | pass |
| [PP-SE-12](https://www.ncbi.nlm.nih.gov/biosample/SAMN32543658/) (SAMN32543658) | East | pass |
| [PP-NW-16](https://www.ncbi.nlm.nih.gov/biosample/SAMN32543631/) (SAMN32543631) | Pacific Northwest | pass |
| [PP-NW-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN32543625/) (SAMN32543625) | Pacific Northwest | pass |
| [PP-SR-17](https://www.ncbi.nlm.nih.gov/biosample/SAMN32543619/) (SAMN32543619) | Rocky Mountains | pass |
| [PP-SR-21](https://www.ncbi.nlm.nih.gov/biosample/SAMN32543622/) (SAMN32543622) | Rocky Mountains | pass |
| [BGI_N307](https://www.ncbi.nlm.nih.gov/biosample/SAMN02314405/) (SAMN02314405) | — | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 20 pass · 1 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **20 of 20** samples in the default cohort.

**Downy Woodpecker sample for G10K-VGP reference genome** (SAMN12629497) · pass with notes · outside the cohort  
10x; genome sample; DNA quality note: about a fifth of genotypes missing, almost all at homozygous sites, with an ordinary heterozygote count, so heterozygosity per called site and F are biased

## Sampling locations

![Nine birds have coordinates: East birds from Minnesota, Louisiana and North Carolina, two Pacific Northwest and two Southern Rockies birds; the ten Virginia and Maryland birds (county only), the Montana B10K bird and the KU tissue are listed below the map.](figures/map.png)

Nine birds have coordinates: East birds from Minnesota, Louisiana and North Carolina, two Pacific Northwest and two Southern Rockies birds; the ten Virginia and Maryland birds (county only), the Montana B10K bird and the KU tissue are listed below the map.

12 of 21 samples have no coordinates and are not shown (East 11, unassigned 1). Marker size shows the number of samples at a site.

## Population structure

![PC1 separates the western birds (Rocky Mountains, Montana and, less strongly, the Pacific Northwest) from the East and PC2 the Pacific Northwest, matching the clusters of Moreira et al.; PC3 is structure within the East.](figures/pca.png)

PC1 separates the western birds (Rocky Mountains, Montana and, less strongly, the Pacific Northwest) from the East and PC2 the Pacific Northwest, matching the clusters of Moreira et al.; PC3 is structure within the East.

21 fitted, 0 projected, 0 not in the PCA. 42,477 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![The 10x genome individual's strongly negative F comes from genotypes missing at homozygous sites, not extra heterozygotes; the Southern Rockies bird SAMN32543619 is the most homozygous; the 7-9x birds keep fewer genotypes after filtering.](figures/heterozygosity.png)

The 10x genome individual's strongly negative F comes from genotypes missing at homozygous sites, not extra heterozygotes; the Southern Rockies bird SAMN32543619 is the most homozygous; the 7-9x birds keep fewer genotypes after filtering.

21 of 21 samples have filtered estimates. Pipeline F is available for 21 of them.

## Kinship

![No pair is related: every filtered KING is at most 0.003; negative values reflect population structure and the genome individual's missing homozygous genotypes.](figures/relatedness.png)

No pair is related: every filtered KING is at most 0.003; negative values reflect population structure and the genome individual's missing homozygous genotypes.

210 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 1 measured samples are assigned to no population; their pairs are shown separately.

[210 of 210 possible pairs (TSV)](kinship.tsv) among 21 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### East

16 samples. P3 assigns the Midwest (MW) and Southeast (SE) samples to one genetic cluster, 'East (NE, SE, and MW)', with low internal FST (0.03-0.06) [P3:Results]; the four MW and SE birds are direct assignments. Extrapolated by genetics: the ten Virginia and Maryland birds, the North Carolina genome individual and the KU tissue (no locality) sit with them on report PCA PC1 (0.01 to 0.17 against -0.16 to -0.63 for western birds) and PC2, and their median filtered KING with MW and SE birds (-0.009 to -0.038) is far above that with Rocky Mountain birds (-0.12 to -0.16). Internal structure remains: PC3 separates the Maryland birds from the Midwest birds and the KU tissue, and PC4 separates Louisiana; the KU tissue takes extreme PC3 and PC4 values at 9x depth

### Rocky Mountains

2 samples. Both are P3's Southern Rockies (SR) birds, which P3 places in its 'Rocky Mountains (SR and NR)' cluster [P3:Results]; direct assignment. They separate from the East on report PCA PC1 (-0.63, -0.46) and from the Pacific Northwest on PC2. SAMN32543619 has low heterozygosity (filtered F 0.19), which makes its KING negative with everyone. Only two birds; the Wyoming (NR) part of the cluster is not in this dataset

### Pacific Northwest

2 samples. Both are P3's Pacific Northwest (NW) birds, a separate cluster in P3, which notes that in the downy woodpecker 'the Pacific Northwest population fell more closely related to the Eastern group than the Western group' [P3:Results]; direct assignment. They separate on report PCA PC2 (-0.63, -0.65). Only two birds

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
