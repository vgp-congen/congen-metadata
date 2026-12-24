# Population structure and sample quality in *Astatotilapia calliptera*

The default cohort contains 122 individuals from four population groups.

| Population | Individuals |
|---|---:|
| Lake Masoko | 103 |
| Lake Malawi catchment | 11 |
| Lake Kingiri | 5 |
| Other Tanzanian population (PRJEB48921) | 3 |

All 149 individuals pass sample QC. The default cohort excludes 24 captive individuals and three individuals with DNA quality concerns.

**Lake Masoko accounts for 84% of the default cohort.** The other populations are substantially differentiated from Lake Masoko and from one another. Researchers should account for this sampling imbalance and population structure in downstream analyses.

## Evidence of low-level cross-sample contamination

> [!WARNING]
> Three Lake Masoko individuals have unusual allele-depth distributions consistent with low-level contamination. All three are excluded from the default cohort.

| BioSample | Original sample ID | Recorded ecomorph | Potential contributor |
|---|---|---|---|
| SAMEA4828455 | cichl187580083 | Intermediate | SAMEA4828410 |
| SAMEA4828576 | cichl187580204 | Littoral | Unresolved |
| SAMEA4828436 | cichl187580064 | Benthic | SAMEA4828435 |

All three individuals have an excess of reads carrying unexpected alleles at homozygous genotype calls. The frequency of these reads increases with the frequency of the unexpected allele in the Lake Masoko population.

We tested whether particular individuals among the other 105 Lake Masoko fish could account for these reads.

![Matching unexpected reads to potential contributors using rare and common variants](figures/matches.png)

Two individuals have distinctive matches to other sequencing libraries. The same potential contributors rank first in separate analyses of rare and common variants, and in analyses of alternating sets of chromosomes.

All three affected individuals were processed on library plate DN536390J.

- **SAMEA4828436 and SAMEA4828435** occupy adjacent wells (D7 and C7). Their submitted sequencing filenames also indicate a shared sequencing run and lane.
- **SAMEA4828455 and SAMEA4828410** occupy wells G9 and D4. Their submitted filenames indicate different sequencing runs, raising the possibility of contamination before sequencing.
- **SAMEA4828576** has no similarly distinctive match. Only 36 of the 96 individuals on this library plate are represented in the present dataset.

### Sensitivity to genotype filtering

![Candidate contributor matches among strongly imbalanced, balanced and filtered heterozygotes](figures/balance.png)

The potential contributors disproportionately carry rare alleles observed in strongly imbalanced heterozygous calls.

| Affected individual | Matching potential contributor | Median match to other individuals |
|---|---:|---:|
| SAMEA4828455 | 31.6% (31/98) | 7.8% |
| SAMEA4828436 | 27.4% (23/84) | 5.5% |

Here, rare alleles have a frequency below 10% in Lake Masoko, and strongly imbalanced heterozygotes have fewer than 20% of allele reads supporting the rare allele.

The enrichment disappears among balanced heterozygotes and among heterozygotes surviving standard QC site and genotype filters.

These observations support low-level cross-sample contamination. The precise source, mechanism and mixture fraction remain uncertain.

All three individuals may be useful following appropriate genotype filtering and independent evaluation of contamination. Exercise particular caution for analyses of rare variants, admixture, relatedness and individual genetic diversity.

## Population structure within Lake Masoko

Lake Masoko is a small Tanzanian crater lake containing genetically differentiated benthic and littoral ecomorphs undergoing incipient speciation ([Malinsky et al. 2015](https://doi.org/10.1126/science.aac9927)).

We retain Lake Masoko as a single population because the ecomorphs exhibit substantial variation in ancestry and ongoing gene flow.

![Published genetic PCA and unusual allele reads in Lake Masoko](figures/masoko.png)

The genetic PCA coordinates above come from Supplementary Table 1 of [Munby et al. (2021)](https://doi.org/10.1101/2021.08.05.455235), matched to all 106 Lake Masoko individuals by sequencing accession. Colours indicate the ecomorph phenotype recorded in BioSample.

The three DNA quality concerns remain unusual when compared with individuals of similar genetic ancestry.

### Ecomorph assignments

The sample metadata preserves the submitted ecomorph labels and, where available, capture depths.

| Recorded ecomorph | Sequenced | Default cohort |
|---|---:|---:|
| Benthic | 30 | 29 |
| Intermediate | 30 | 29 |
| Littoral | 46 | 45 |

Recorded phenotype and genetic ancestry are imperfectly correlated. For example, 19 of the 30 individuals recorded as Intermediate fall within the low-PC1 genetic group defined by Munby et al.

Researchers investigating ecological divergence, population structure or recent effective population size should consider the original study's genetic classifications and assess whether pooling ecomorphs is appropriate.

## Other population and provenance considerations

**Lake Malawi catchment.** The eleven selected individuals represent multiple river, lake and dam localities. Genetic variation follows a broad geographic gradient, with limited sampling at individual sites. This population assignment represents broad geographic ancestry.

**Itupi River.** SAMEA3388877 and SAMEA3388878 are classified as `wild (possible)`. Their records identify the lower and upper Itupi River, respectively. A laboratory strain derived from this river is also documented, and we cannot exclude captive birth. Researchers requiring confirmed wild provenance can remove these two individuals.

**Other Tanzanian population.** The three individuals from [PRJEB48921](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB48921) form a distinct genetic cluster. Their precise sampling locality remains unknown.

Supplementary Table S1 of [Blumer et al. (2025)](https://doi.org/10.1126/science.adr9961) associates one of these accessions, SAMEA12814437, with *Copadichromis mloto*. The BioSample and BioProject records, sequencing volume and genetic placement support an accession error in the supplementary table. We retain this individual as *A. calliptera*.

## Chromosome-specific considerations

> [!NOTE]
> Chromosome 3 (OZ206494.1) contains approximately 20% of the SNPs in the thinned QC VCF despite spanning approximately 85 Mb. It has reduced sequencing depth, elevated missingness and more imbalanced heterozygous calls than most other chromosomes.

Only approximately 40% of chromosome 3 SNPs survive the standard QC site filters, compared with 50–63% on other chromosomes. Researchers should examine mapping quality and site reliability on this chromosome before interpreting unusual patterns of diversity or differentiation.

The DNA quality findings described above persist when chromosome 3 is excluded.

### Sex determination

[Munby et al. (2021)](https://doi.org/10.1101/2021.08.05.455235) identified three segregating XY sex-determining systems in Lake Masoko, involving loci on chromosomes 7 and 19.

These chromosomes otherwise recombine and show similar overall sequencing depth and heterozygosity between recorded males and females in this dataset. All 22 assembled chromosomes were therefore retained for sample QC and kinship analysis.
