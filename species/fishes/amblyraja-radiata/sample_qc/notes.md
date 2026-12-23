> [!WARNING]
> **Autosome filtering for GCA_010909765.2** — Exclude chromosome 46 (`CM021411.1`), the X chromosome in thorny skate. The sequence labelled X (`CM021409.1`, SUPER_44) is autosomal. Keeping all numbered chromosomes would retain the X and drop an autosome.

# Chromosome assignments and population structure in thorny skate

## Which chromosome should I exclude?

For an autosome-only analysis, use the sequence accessions above. To reproduce the sample QC results exactly, exclude **both** sequences. The original kinship and PCA analyses set both aside while the discrepancy was unresolved and used the other 47 assembled chromosomes.

[Niwa et al. (2025), Results and Fig. S2](https://doi.org/10.1073/pnas.2513676122), identified chromosome 46 as X and the original X as an autosome. Our QC VCF shows the same pattern. On chromosome 46, median read depth relative to the autosomes was **0.42–0.60 in 26 males** and **0.88–1.06 in 21 females**. Heterozygosity also separated the sexes completely. On the sequence labelled X, both measures overlapped. These data do not locate any pseudoautosomal boundary.

![Depth and heterozygosity by recorded sex on the labelled X and chromosome 46](figures/skate-x.png)

The three open diamonds show skates without a sex entry in the original QC comparison. The published analysis used some of the same GenomeArk specimens, including the reference. The two datasets therefore overlap.

## Why does PC2 split the Northwest Atlantic skates?

The split tracks a size-associated supergene on chromosome 2 (`CM021367.1`, 17–48 Mb) described by [Lesturgie et al. (2025)](https://doi.org/10.1038/s41467-025-56126-z). Its HB haplotype reflects historical introgression. Carrying HB is insufficient evidence of a recent hybrid or membership in a separate population.

Among the 20 Northwest Atlantic skates used to fit the report PCA, the correlation between local PC1 and genome-wide PC2 was **0.977**. Removing the 441 interval SNPs from the 31,898 report SNPs and refitting reduced that correlation to **0.378**. The east–west Atlantic split on PC1 was essentially unchanged (correlation **0.99985**). PC axes can rotate after refitting. The comparison shows how much the regional pattern depends on this interval.

![PCA with and without the chromosome 2 interval, alongside the local PCA comparison](figures/skate-supergene.png)

## Inferred supergene genotypes

**We inferred these assignments from the thinned QC VCF.** The paper corroborates the group counts and several individual calls. The table includes all 50 skates, including those outside the default cohort. These are research annotations, separate from sample QC and population assignments.

| Skates | Inferred genotype | Count | Sample labels |
|---|---|---:|---|
| Northwest Atlantic study | HB/HB | 9 | GN19235, GN19242, GN19244, GN19258, GN19262, GN19342, GN19357, GN19387, GN21821 |
| Northwest Atlantic study | HB/HS | 2 | GN19146, GN19147 |
| Northwest Atlantic study | HS/HS | 10 | GN19133, GN19140, GN19163, GN19247, GN19254, GN19289, GN19292, GN19333, GN19413, GN21822 |
| Northeast Atlantic, projected | HS/HS | 28 | GN17911, GN17919, GN17920, GN17923, GN17927, GN17937, GN17945, GN17946, GN17954, GN17970, GN17982, GN18018, GN18025, GN18026, GN18027, GN18036, GN18041, GN21134, GN21141, GN21156, GN21160, GN21165, GN21190, GN21194, GN21209, GN21211, GN21218, GN21823 |
| Northwest Atlantic reference, projected | HS/HS | 1 | sAmbRad1 (SAMN09948523) |

**How we inferred them.** We fit local PCA on the 21 Northwest Atlantic study animals using 400 interval SNPs that varied in this group and had calls in at least 90% of them. We used the gaps between three distinct PC1 clusters and oriented the axis using GN19258, a published HB/HB individual. We projected the other 29 skates onto that axis. All 50 assignments stayed the same when we analyzed each half of the interval separately and when we used 713 informative interval SNPs without the genome-wide PCA filters. Projections, especially for animals with QC concerns, merit extra care if a result depends on one genotype.

**Comparison with the paper.** Our 9, 2 and 10 Northwest Atlantic study animals match Fig. 2C. The Methods name GN19146 and GN19147 as the heterozygotes. Supplementary Data 1 lists GN19147 as HB/HS, GN19258 and GN19262 as HB/HB, and 13 matching Northeast Atlantic skates as HS/HS. The Discussion identifies the reference as HS/HS. These comparisons use overlapping specimens and the published calls helped label the clusters. Matching totals alone cannot verify each remaining individual.
