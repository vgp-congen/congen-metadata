# Sample identity, DNA quality and population structure in the lesser white-fronted goose

## Sample identity corrections

> [!WARNING]
> **Eleven runs in [PRJEB40857](https://www.ebi.ac.uk/ena/browser/view/PRJEB40857) appear to be linked to the wrong BioSamples in the submitted ENA metadata.** Our sample sheet reproduces those links. The pipeline therefore combined two birds under SAMEA7456493. Exclude that genotype column from individual-level analyses. Use the crosswalk below when matching the remaining samples to the paper.

[Díez-del-Molino et al. (2020)](https://doi.org/10.1038/s41598-020-75315-y) sequenced 21 birds from Sweden, Russia and Norway. ENA holds 21 runs under 20 BioSamples. The laboratory IDs in the submitted FASTQ filenames match the BioSample aliases for the first ten runs. Beginning with ERR4691135, each alias corresponds to the preceding bird in the study's sequence of lab IDs.

In particular, ENA lists [ERR4691134](https://www.ebi.ac.uk/ena/browser/view/ERR4691134) and [ERR4691135](https://www.ebi.ac.uk/ena/browser/view/ERR4691135) as separate experiments under [SAMEA7456493](https://www.ebi.ac.uk/ena/browser/view/SAMEA7456493). Both carry the alias P7752_110. Their submitted files begin with `P7752_110_S14` and `P7752_111_S15`, respectively. The two runs remain available separately.

![Published coverage matches the observed run depths more closely under the filename identities. The PCA shows corrected countries and the museum specimens.](figures/identity.png)

Three checks support using the filenames to identify the birds.

- **Sequencing depth.** The ratio of observed depth to published coverage ranges from 0.82 to 0.90 by filename and from 0.49 to 1.36 by alias. We apportioned the combined sample's depth between runs by the number of sequenced bases.
- **Relatedness.** The filenames recover the published Russian sibling pair RUS13–RUS14 (KING 0.315). The pair identified by alias has KING −0.007.
- **Population structure.** SAMEA7456495, nominally Swedish, clusters with the Russian and Norwegian birds, consistent with its corrected identity as RUS13.

### Corrected sample crosswalk

We retain the submitted BioSample accessions and labels in the dataset. Our provenance and population assignments follow the inferred identities below. These corrections concern the public archive links. We have no evidence that the original study analysed the birds under the incorrect aliases.

| BioSample | Submitted lab ID | Run | Lab ID in filename | Published bird |
|---|---|---|---|---|
| SAMEA7456493 | P7752_110 | ERR4691134 | P7752_110 | SWE10 |
| SAMEA7456493 | P7752_110 | ERR4691135 | P7752_111 | SWE11 |
| SAMEA7456494 | P7752_111 | ERR4691136 | P7752_112 | SWE12 |
| SAMEA7456495 | P7752_112 | ERR4691137 | P7752_113 | RUS13 |
| SAMEA7456496 | P7752_113 | ERR4691138 | P7752_114 | RUS14 |
| SAMEA7456497 | P7752_114 | ERR4691139 | P7752_115 | RUS15 |
| SAMEA7456498 | P7752_115 | ERR4691140 | P7752_116 | RUS16 |
| SAMEA7456499 | P7752_116 | ERR4691141 | P7752_117 | RUS17 |
| SAMEA7456500 | P7752_117 | ERR4691142 | P7752_119 | NOR19 |
| SAMEA7456501 | P7752_119 | ERR4691143 | P7752_120 | NOR20 |
| SAMEA7456502 | P7752_120 | ERR4691144 | P7752_121 | NOR21 |
| SAMEA7456503 | P7752_121 | ERR4691145 | P7752_122 | NOR22 |

The inferred country changes for two samples. SAMEA7456495 moves from Sweden to Russia and SAMEA7456500 from Russia to Norway. The latter assignment rests on filenames and depth because the Russian and Norwegian birds are genetically very similar.

## Two individuals combined in one genotype sample

The two runs for SAMEA7456493 correspond to SWE10 and SWE11 and contribute approximately 54% and 46% of the sequenced bases. At sites where one bird is heterozygous and the other homozygous, combining their reads predicts allele fractions near 25% or 75%.

![The combined sample has excess heterozygotes near 25% and 75% alternate allele fractions. Separating reads by read group reveals larger allele differences than a control split by read name.](figures/read-groups.png)

The combined sample shows excess heterozygosity (filtered F = −0.418), a distorted allele-balance distribution and inflated apparent relatedness to numerous birds.

The BAM retains two read groups. We compared them over the first 467 kb of chromosome 1. We selected 681 biallelic positions with at least four reads supporting the less common allele and 8–32 reads in each group under both ways of splitting the reads.

At **313 sites**, one read group showed a single allele and the other showed both alleles in roughly balanced proportions (30–70%). Splitting the same reads by a hash of the read name, keeping mates together, gave **12 sites** with this pattern.

The results support two distinct genomes. Separate genotyping of the original runs could recover the individuals. We have not reconstructed their genotypes or assessed their quality separately.

### Other DNA quality observations

SWE04 (SAMEA7456487) and SWE05 (SAMEA7456488) have mild, widespread allele-balance abnormalities and elevated support for a second allele at homozygous sites. Neither shows a corresponding excess of heterozygous genotypes or substantial distortion of the heterozygote allele-balance distribution.

Both pass with DNA quality notes. For analyses sensitive to low levels of foreign DNA, consider repeating the analysis without these two birds.

## Discrepancies in published sex assignments

> [!IMPORTANT]
> The inferred sex column in Table 1 of Díez-del-Molino et al. (2020) appears to contain a labelling error. We recommend using the genomic assignments in Supplementary Figure S2.

We inferred sex from Z chromosome depth relative to autosomal depth, supported by W chromosome coverage. The genomic pattern agrees with the recorded sexes of all three museum specimens.

![For 19 individually genotyped birds, the genomic inference agrees with Supplementary Figure S2 in every case and with Table 1 only for SWE08.](figures/sex.png)

With identities matched by filename, Figure S2 agrees with our inference for all 19 individually genotyped birds. Table 1 agrees only for SWE08. Figure S2 also identifies SWE10 and SWE11 as male, consistent with the combined Z depth. The combined genotype cannot independently establish each bird's sex.

## Population structure and relatedness

| Population | Selected birds | Sampling history |
|---|---:|---|
| Swedish | 10 | Hudiksvall, a moulting and staging site of the Swedish breeding population |
| Russian–Norwegian | 8 | Russian birds captured as goslings on the breeding grounds and Norwegian birds sampled in Finnmark |

The Swedish birds form a differentiated group. Russian and Norwegian birds overlap closely in the PCA, consistent with the original study's finding of negligible genetic differentiation between them.

The Swedish population declined and received releases of captive-bred birds from 1981 to 1999. The Russian birds were subsequently held in captivity as founders of a conservation breeding programme. Their recorded provenance reflects their original wild collection locations.

### How unrelated is the default cohort?

We retain one individual from each of two confidently identified first-degree pairs. A further first-degree relationship reported in the original study involves SWE10, whose genotypes are combined with SWE11 in the failed sample.

Substantial background relatedness remains among the Swedish birds. SWE05 and SWE07 have an estimated KING kinship coefficient of 0.164. The evidence favours second-degree or more distant relatedness, with some uncertainty. Both remain in the cohort.

The Swedish cohort represents a small, historically inbred population. For analyses requiring minimal background relatedness, examine the pairwise estimates and test sensitivity to additional exclusions.

## Museum specimens and uncertain provenance

Three birds come from the Swedish Museum of Natural History. We matched [the study's specimen list](https://doi.org/10.1186/s12862-023-02103-3) to the museum records.

| Catalogue number | BioSample | Interpretation | Default cohort |
|---|---|---|---|
| 20106538 | SAMEA112262534 | Wild bird collected at Hudiksvall in July 2010 | Included |
| [20036732](https://www.gbif.org/occurrence/4995740551) | SAMEA112262532 | Adult female recorded from Sweden without collection date, locality or documented captive history | Excluded |
| 996391 | SAMEA112262533 | Recorded as captive, birthplace unknown | Excluded |

NRM 20036732 falls between the principal genetic groups. Its position cannot establish whether it was wild-born, captive-bred or part of a reinforcement programme. It passes QC and remains available with unknown origin and no population assignment.
