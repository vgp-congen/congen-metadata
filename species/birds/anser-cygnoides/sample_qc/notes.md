# Sample composition, ancestry and sex chromosomes in the swan goose

## What does the default cohort represent?

> [!IMPORTANT]
> All seven selected birds have uncertain wild provenance. None has a documented collection locality or capture history. The cohort represents the undomesticated swan goose lineage. Its geographic coverage is unknown.

Among the 302 samples, ten individual genomes cluster together apart from domestic breeds. The full dataset also includes greylag geese, pooled sequencing and non-WGS libraries.

![The ten undomesticated geese separate from domestic birds on PC4. Mean depth, inferred sex and selection are shown for each bird.](figures/swan-cohort.png)

Five birds (G_SW_1–5) are labelled “Wild swan goose” in BioSample. [Wen et al. (2023)](https://doi.org/10.1186/s40104-022-00826-9) describe four others (SG1–4) as wild ancestors of domestic geese. Neither description establishes wild birth or capture.

SG1, SG2 and SG3 form a close family consistent with a parent and two offspring. We retain SG2, the individual with the greatest sequencing depth. A further bird [supplied by a zoo](https://doi.org/10.1038/srep32961) clusters with these nine birds. Its birthplace is unknown and we exclude it from the default cohort.

| Selected birds | Project | Mean depth per bird | Inferred sex |
|---|---|---|---|
| G_SW_1–5 | PRJNA813978 | 27–29× | Five female |
| SG2, SG4 | PRJNA767757 | 9–10× | Two male |

Sequencing project, coverage and sex coincide in these seven birds. Their genetic similarity supports a single broad ancestry group. The small sample, unknown origins and differences in sequencing depth limit inferences about geographic structure and recent demographic history.

## Chromosome 36 behaves as sex-linked sequence

> [!WARNING]
> **Exclude chromosome 36 (CM079412.1), together with Z and W, from ordinary autosomal analyses of the Taihu reference GCA_040182565.1.** Selecting all numbered chromosomes would include sex-linked sequence.

![The two groups inferred from Z depth separate completely by heterozygosity on chromosome 36.](figures/swan-36.png)

Across 229 individual genomes, birds with female-like Z depth have 37–55% heterozygous calls at the 156 chromosome 36 QC markers. Birds with male-like Z depth have 0–7.4%. These percentages describe calls at selected SNPs.

Comparison with the greylag goose reference GCA_964211835.1 suggests that chromosome 36 is predominantly W-derived. Read mapping in four individuals also indicates that homologous Z sequence contributes to apparent heterozygosity in females. The precise assembly structure remains unresolved.

The autosomal QC, kinship and report PCA analyses already exclude chromosome 36, Z and W. The distributed VCF retains them.

### Recorded sex

Among 148 individual genomes with recorded sex, 41 show a conflicting pattern of Z depth and chromosome 36 heterozygosity. These include 39 recorded males with female-like patterns and two recorded females with male-like patterns.

Most discrepancies occur in PRJNA722049 (22) and PRJNA662026 (16). SG3 is the only affected wild candidate. Its exclusion from the default cohort follows from relatedness. We preserve the submitted metadata. Verify sex independently before undertaking sex-specific analyses.

## Greylag goose ancestry in domestic breeds

The dataset includes 36 Landes geese recorded under *Anser cygnoides*. [Breed history](https://doi.org/10.1186/s12864-021-07822-9) and genetic differentiation identify these as domestic greylag geese (*Anser anser*). We exclude them from the focal species analysis.

Two additional domestic birds show evidence of ancestry from both species.

![Landes-type genotypes in the Tianfu maternal line and Sichuan White CB01 compared with CB02 and a swan goose.](figures/swan-hybrids.png)

We examined 2,197 autosomal SNPs with an allele-frequency difference of at least 90 percentage points between the Landes and swan goose reference groups. We held the birds shown here out of both reference groups when selecting markers.

- **Tianfu maternal line (SAMN13281505)** carries a mosaic of heterozygous and homozygous Landes-type genotypes, consistent with the [breed’s documented composite ancestry](https://doi.org/10.1186/s12864-021-07822-9). The [maternal-line individual](https://doi.org/10.1093/gigascience/giaa114) need not match the ancestry proportions reported for the meat breed.
- **Sichuan White CB01 (SAMN16538650)** carries long stretches of heterozygous genotypes, including most markers on chromosomes 4, 5 and 16, with only nine Landes-type homozygotes. This pattern is consistent with relatively recent hybrid ancestry and possible backcrossing. The individual crossing history is undocumented.

Both birds pass QC with hybrid flags. The markers were selected for differentiation. Their allele proportions give only a rough indication of genome-wide ancestry.

## DNA quality in domestic geese

![Two high-coverage outliers differ in read support at homozygotes. A comparison within the Gang breed shows no unique source for the excess reads.](figures/swan-dna.png)

Two high-coverage domestic genomes have pronounced allele-balance abnormalities.

- **G_GE_3 (SAMN26533449)** fails QC. Widespread allele-balance distortion, excess heterozygosity and unusually frequent reads supporting a second allele at homozygous sites together strongly suggest mixed DNA. The strongest individual match, G_GE_2, is also a relative. The within-breed comparison does not identify a donor.
- **BGI_Goose (SAMN01830643)** passes with concern. Allele-balance distortion is pronounced, but supporting evidence for mixture is weaker. We recommend examining the 2013 and 2015 libraries separately before use.

Neither bird contributes to the default cohort.
