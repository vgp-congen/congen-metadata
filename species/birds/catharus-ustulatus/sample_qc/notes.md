# Sample notes for *Catharus ustulatus*

## Population structure and hybrid ancestry

The default cohort contains five coastal birds, four inland birds and 24 birds sampled in the Coast Mountains hybrid zone between the two subspecies groups.

The hybrid-zone birds span nearly the entire coastal–inland ancestry gradient. PC1 from the autosomal QC panel correlates closely with published estimates of coastal ancestry (r = 0.992 across 23 birds with matching estimates from [Justen et al. (2025)](https://doi.org/10.1038/s41467-025-63188-6) and [Blain et al. (2025)](https://doi.org/10.1093/molbev/msaf044)).

The hybrid-zone designation describes the sampling population. Analyses assuming a single randomly mating population should account for individual ancestry and geographic structure within this group.

![The 33 default cohort birds span the coastal–inland ancestry gradient. PC1 closely tracks published coastal ancestry for 23 hybrid-zone birds.](figures/populations.png)

## Uneven genome coverage

Several libraries in PRJNA979932 have pronounced variation in coverage across chromosomes, with particularly poor representation of microchromosomes. Mean sequencing depth can substantially overstate the coverage available for analysis.

Across 11 birds sequenced at 17.7–29.4×, the proportion of uncalled QC sites on chromosomes 20–40 ranges from 2.9% to 61.0%. Differences between sequencing libraries from the same individual support a technical explanation. GC-dependent coverage is a plausible contributor.

Check shared callable regions before comparing diversity, heterozygosity or demographic history across individuals.

![Missing genotypes by chromosome group for 11 high-depth libraries and an earlier mate-pair replicate. The fraction of uncalled sites increases on smaller chromosomes in several libraries.](figures/coverage.png)
