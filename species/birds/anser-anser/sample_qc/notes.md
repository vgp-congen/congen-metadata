# Coverage, sex metadata and population structure in the greylag goose

## Why can a 22× genome have so little usable coverage?

> [!WARNING]
> **Nine of the 13 default cohort birds have strongly GC-dependent coverage.** Mean depth substantially overstates the coverage available across much of their genomes. Check which regions are callable across birds before estimating diversity, inbreeding, linkage disequilibrium or demographic history.

All four Iranian birds, the Greek bird and four of the five Finnish birds show this effect. The most affected are AnAn01U05, AnAn01U06 and AnAn01U09. We abbreviate their labels to U05, U06 and U09 below.

![Two birds with similar mean coverage differ in chromosome depth and the proportion of sites with fewer than eight reads](figures/two-greylags.png)

U01 and U05 came from the same sequencing project and have nearly identical mean coverage. U01 has about 21× depth across most chromosomes. U05 has median depth around 3× on its largest chromosomes and over 60× on some GC-rich microchromosomes.

### Can the high-depth regions be used?

We examined reads and unthinned variant calls in 16 intervals covering approximately 1 Mb on four autosomes. The depth analysis included invariant positions and positions with no reads.

![Observed depth in U01 and U05 by local GC content and predicted U05 depth along a chromosome 9 interval](figures/gc-and-depth.png)

GC content in 1,024 bp neighborhoods explained 69% of the variation in log-transformed U05 depth when we predicted coverage on chromosomes held out of the fit. Median depth rose from 1.2× at 35–40% GC to 88.4× at 55–60% GC. U01 remained close to 22× across the same intervals.

Many high-depth genotypes in U05 have strong read support. Mapping quality helps distinguish useful regions from problematic ones.

![Two chromosome 9 peaks respond differently to mapping quality and proper pairing checks](figures/mapping-comparison.png)

In the first example, the highest peak falls from 344× to 29× after requiring properly paired reads with mapping quality of at least 30. In the second, coverage remains at 287× and 233 of 241 examined high-depth heterozygotes have 30–70% alternate allele support. These examples illustrate why depth alone cannot establish whether a genotype is reliable.

### Implications for analysis

The kinship filters require at least eight reads and at most three times each bird’s median genotype depth. For U05, this leaves a narrow range of 8–15 reads.

Of 74,733 autosomal QC sites passing site-level filters, only 3,587 retain genotypes in at least 11 of the 13 wild birds. Removing the upper depth limit alone increases that count to 19,327. We have not validated all the additional genotypes.

These counts describe the thinned QC panel. The distributed full VCF has not been subjected to these kinship filters.

All nine birds remain in the default cohort. Their adequately covered regions appear broadly informative, although much of the genome is genuinely shallow in the most affected individuals. For population comparisons, check that filtering leaves comparable genomic regions in each group. Coverage bias differs systematically among sampling localities.

## Which recorded sexes conflict with the genomic evidence?

> [!WARNING]
> Twelve birds recorded as male in BioSample have genomic patterns consistent with females. Verify sex independently before using the submitted metadata for sex-specific analyses.

| Samples | BioSample accessions | Recorded sex | Genomic inference |
|---|---|---|---|
| RM2–RM10 | SAMN18744284–SAMN18744292 | Male | Female (ZW) |
| YL3 | SAMN21928429 | Male | Female (ZW) |
| LD1, LD3 | SAMN21928430, SAMN21928432 | Male | Female (ZW) |

These birds have Z chromosome depth approximately 38–47% of autosomal depth, low Z heterozygosity and calls at most W chromosome QC sites.

For the Roman geese, [Yang et al. (2022), Table 1a](https://doi.org/10.1016/j.gene.2022.146612) report one male and nine females in the original ten-bird flock. All nine represented here show the female genomic pattern. The study gives no individual sex assignments.

We preserved the original metadata. The autosomal QC and relatedness analyses exclude Z and W.

## Why does the Greek bird have its own population?

[AnAn01U09](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262526/) was collected at Miliónas, near Little Prespa Lake in northwestern Greece. The lakes support a small, resident greylag population with a history of demographic isolation.

[Bounas et al. (2018)](https://doi.org/10.1186/s40657-018-0139-0) found evidence of a population bottleneck and a single mitochondrial haplotype, E7, among all 51 birds they sequenced.

![U09 separates from both wild groups in the report PCA and in an analysis restricted to jointly called sites](figures/prespa.png)

U09 falls near the eastern birds on PC3 but separates strongly on PC4. Its separation persists in a wild-only PCA using jointly called markers and when omitting each autosome in turn.

U09’s mitochondrial sequence is consistent with E7’s position in the [published haplotype network](https://doi.org/10.3390/genes9070367). Another haplotype, E8, is also one mutation from E6. We could not confirm the exact haplotype.

We assign U09 to the Prespa Lakes population based on collection locality, documented population history and autosomal evidence. Individual residency remains unconfirmed.
