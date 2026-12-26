# Sample notes for *Balaenoptera musculus*

## Unusual heterozygosity in four individuals

[Wolf et al. (2025)](https://doi.org/10.1111/mec.17619) reported unusually high heterozygosity in individuals 5810, 23982 and 42284, suggesting possible hybridisation. They also adjusted their runs of homozygosity analysis for these individuals and 23984.

All four show an excess of private C→A/G→T heterozygous calls with strongly imbalanced allele depths in our QC dataset. This pattern is consistent with oxidative DNA damage during sample handling or library preparation, although the underlying mechanism remains unconfirmed.

![Private C→A/G→T heterozygotes surviving standard filters in the four biopsies and the effect of omitting these calls on heterozygosity in Western Australian whales.](figures/damage.png)

The effect is strongest in 23982 (`SAMN34171317`), where excluding private C→A/G→T calls brings heterozygosity within the range of other Western Australian individuals. This sample is withheld from the default cohort. The remaining three are retained with DNA quality notes.

Analyses sensitive to rare variants, individual heterozygosity or runs of homozygosity should examine their sensitivity to these samples. The observed pattern does not exclude genuine hybrid ancestry.

## Population structure in the eastern Pacific

Three individuals sampled south of the equator, off Peru and Ecuador (11896, 12001 and 12026), group together in a PCA restricted to the 14 eastern Pacific biopsies.

![The Peru and Ecuador biopsies cluster at one end of Pacific PC1 after excluding C→A/G→T variants. Vertical lines span the 21 fits that omit one autosome at a time.](figures/pacific.png)

The separation persists after excluding C→A/G→T variants and when omitting each autosome in turn. All three individuals were collected in November 1998, limiting our ability to distinguish geographic structure from collection effects.

We retain a single eastern Pacific population. Analyses assuming a homogeneous population should consider sensitivity to the inclusion of these three individuals.
