# Sample notes for *Camelus dromedarius*

## Bactrian ancestry in Iranian dromedaries

[Ming et al. (2020)](https://doi.org/10.1038/s42003-019-0734-6) reported Bactrian introgression in at least one Iranian dromedary. We used two documented dromedary × Bactrian hybrids to identify 15,530 QC markers. Both hybrids were heterozygous at each marker, and none of the 98 comparison dromedaries carried the alternate allele among at least 40 calls per site. The panel lacks a pure Bactrian comparison animal.

**Sample_192** (`SAMN06759211`) carries the Bactrian-associated allele at 89.7% of 15,162 callable markers. It is heterozygous at 72.6% and homozygous for that allele at 17.0%. Long stretches of both genotypes across the autosomes support recent hybrid ancestry. These percentages describe the selected markers and cannot directly measure genome-wide ancestry.

![Dense runs of Bactrian-associated markers across 36 autosomes in five distinct Iranian genomes. Sample_192 has extensive runs with two copies of the marker allele.](figures/tracts.png)

The other four distinct Iranian dromedary genomes carry the allele at 5.7–9.9% of callable markers, almost always as heterozygotes. We record introgression in all four. The thinned QC panel leaves the timing uncertain. In Sample_199, an apparent 55 Mb span on chromosome 14 includes a 10 Mb gap between called markers. Splitting runs wherever the gap exceeds 2 Mb reduces its longest span on any chromosome to 11.1 Mb.

**Count each of these pairs once.** Two pairs treated as distinct animals in [Khalkhali-Evrigh et al. (2022)](https://doi.org/10.1038/s41598-022-14376-7) appear to represent the same genome within each pair. Neither pair has an opposite homozygote in the jointly called, filtered QC panel.

| Retained record | Duplicate record | Jointly called sites |
|---|---|---:|
| Sample_194 / ID1 (`SAMN06759212`) | Sample_200 / ID4 (`SAMN06759214`) | 47,159 |
| Sample_199 / ID3 (`SAMN06759213`) | ID2 (`SAMN25390691`) | 45,060 |

## Parental origin of the reference assembly

The assembly used for mapping, **mCamDro1.pat** (`GCA_036321535.1`), is labelled paternal. Both recorded parents were sequenced. At 2,288 autosomal QC sites where they are homozygous for different alleles, the reference matches the father, mCamDro2 (`SAMN39296381`), at 1,703 sites (74.4%) and the mother, mCamDro3 (`SAMN39296382`), at 585 sites (25.6%).

![Reference matches to the recorded parents along the 36 autosomes. Several chromosomes contain long runs matching each parent.](figures/parents.png)

All 20 informative sites on chromosome 36 match the mother. Other chromosomes show changes in which parent matches the reference. Because these markers are unevenly distributed, the percentage of maternal matches cannot tell us how much of the assembly is maternal. Analyses that require a consistently paternal haplotype should verify parental origin in the regions they use. The cause of these patterns remains unresolved.

## Population structure on the Arabian Peninsula

All 109 samples are domestic animals, so the default wild cohort is empty. Of the 101 samples passing QC, seven Awarik camels from southwest Saudi Arabia separate clearly on PC1. [Bahbahani et al. (2024)](https://doi.org/10.1016/j.animal.2024.101098) also observed this separation.

![Population PCA highlighting the seven Awarik camels and the remaining structure among Arabian Peninsula animals.](figures/arabian.png)

The metadata separate Awarik from the broader Arabian Peninsula group. Within the latter, PC2 shows a gradient between Omani and Kuwaiti or Saudi samples. Analyses that assume a homogeneous population should check sensitivity to this structure. Sampling places and herd information are in `location_notes`.

## Sequencing runs to check before reanalysis

- **Repeated reads in PRJNA276064.** For nine camels (`SAMN03365955` through `SAMN03365963`), the sample sheet includes raw and aligned versions of the same library, as documented in [Fitak et al. (2020)](https://doi.org/10.1038/s42003-020-1039-5). Duplicate rates are 40–45%. When remapping, use the raw runs once and omit the aligned copies. Drom820 (`SAMN03365963`) also includes a small Y-aligned subset, `SRR8352543`.
- **Targui camel Jamal (`SAMN04455907`).** The current calls use only three mate-pair runs (`SRR3202816`–`SRR3202818`) and fail QC at 3.2× mean depth with 57% missing genotypes. Four PCR-free runs (`SRR3202812`–`SRR3202815`) from the [original sequencing project](https://doi.org/10.1371/journal.pone.0216679) were omitted. Reprocessing those reads could recover this animal for analysis.
