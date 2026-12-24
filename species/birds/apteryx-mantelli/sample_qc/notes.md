# DNA quality, sex chromosomes and population structure in the North Island brown kiwi

## Three individuals share an unusual sequence signal

> [!WARNING]
> KW04 and KW05 fail DNA quality screening. KW16 shows a weaker version of the same pattern and passes with concern. All three are excluded from the default cohort.

Three individuals from [Bemmels et al. (2021)](https://doi.org/10.1098/rspb.2021.2362) show an excess of heterozygous genotypes supported by relatively few alternate reads.

| Individual | BioSample | Lineage | Collection year | DNA quality |
|---|---|---|---:|---|
| KW04 | SAMN20169429 | Northland | 1991 | Fail |
| KW05 | SAMN20169430 | Northland | 1988 | Fail |
| KW16 | SAMN20169439 | Taranaki | 1989 | Pass with concern |

KW04 and KW05 have approximately 1.8 and 3.3 times the heterozygosity of comparison individuals at jointly called, filtered sites. Both show widespread distortion across the autosomes, affecting estimates of heterozygosity, population structure and relatedness.

![KW04 and KW05 have many heterozygotes with little alternate allele support. Of seven birds tested separately, KW16 most often carries the same unusual alleles.](figures/dna.png)

We identified 1,507 autosomal SNPs where KW04 and KW05 both carry heterozygous calls with low alternate allele support, while a separate background group carries only reference genotypes.

We then examined seven individuals that played no role in selecting these sites. Restricting comparisons to sites with 6–14 allele reads, KW16 showed alternate allele support at 55 of 1,068 sites (5.15%), compared with 15 of 6,783 observations (0.22%) across the other six individuals.

### Evidence from sequencing reads

We examined BAM alignments at 104 targeted sites, including all 69 sites with any alternate allele support in KW16 across all depths and 35 randomly selected sites from the remainder.

![Alternate reads carry more mismatches elsewhere on the same fragment. Three haplotypes occur together in KW04 and KW16 at a chromosome 12 locus.](figures/bam.png)

Reads supporting the alternate allele carry a median of seven to eight additional high-quality mismatches against the reference. Reference-supporting reads have a median of zero. Among the three affected individuals, 130 of 480 alternate-supporting fragments have an unmapped mate, compared with none of 2,397 reference-supporting fragments.

At several additional positions we observed two ordinary kiwi haplotypes alongside a third, divergent sequence. The chromosome 12 example above illustrates this pattern.

These findings are difficult to explain through ordinary diploid ancestry alone. DNA from an additional source and mismapping of homologous or duplicated sequence remain plausible explanations. We could neither identify the source nor establish whether the affected samples shared a sequencing lane.

We selected the targeted sites to investigate this signal. They cannot provide a genome-wide estimate of contamination.

### Implications for genotype filtering

> [!IMPORTANT]
> Highly divergent reads can produce heterozygous genotype calls even when only one read supports the alternate allele. Genotype quality filtering alone may retain some of these calls.

KW16 shows much less distortion than KW04 and KW05. Its filtered relatedness estimates and population assignment appear ordinary.

At 8,606 suspicious sites identified independently of KW16 using KW05 and background individuals, KW16 carries 285 heterozygous calls. Requiring genotype quality ≥20 retains 184 of these calls. Requiring alternate allele fractions between 20% and 80% retains 66.

Researchers wishing to include KW16 should evaluate sensitivity to allele-balance filtering and to excluding the individual. The appropriate filtering strategy may depend on sequencing depth and the intended analysis.

## Sex chromosome interpretation

> [!IMPORTANT]
> Chromosome-wide sequencing depth provides little separation between the inferred sexes in this dataset. Heterozygosity along the Z chromosome provides a much clearer signal.

The reference assembly is male (ZZ) and lacks an assembled W chromosome. Across the 18 distinct individuals, heterozygosity on chromosome Z (CM071251.1) separates the birds into two groups. We used the higher-coverage library for kiwi 73.

![Between approximately 25 and 70 Mb on Z, nine birds including kiwi 73 have much higher heterozygosity than the other nine. The depth distributions overlap.](figures/z.png)

The difference is concentrated between approximately 25 and 70 Mb. Across this interval, the nine individuals in the upper group are heterozygous at approximately 69–74% of called QC SNPs, compared with 1–7% in the lower group.

At **1,726 of 5,263 SNPs** in this interval, all nine individuals in the upper group are heterozygous and all nine in the lower group are homozygous for the reference allele.

The upper group includes kiwi 73, a documented female. The pattern is consistent with reads from homologous W chromosome sequence mapping to Z in females. The two groups have much more similar heterozygosity at either end of the chromosome.

| Provisional sex | Individuals |
|---|---|
| Female (ZW) | Kiwi 73, KW03, KW05, KW06, KW13, KW16, KW18, KW19, KW20 |
| Male (ZZ) | KW01, KW04, KW09, KW10, KW11, KW12, KW14, KW15, KW17 |

These assignments are inferred from the QC VCF, apart from the recorded sex of kiwi 73. The approximate boundaries describe the observed pattern and should not be interpreted as established recombination boundaries.

## Kiwi 73 and the earlier genome assembly

Two BioSamples, SAMEA2554516 and SAMEA2554517, represent different sequencing libraries from the same female embryo used in the original [Le Duc et al. (2015)](https://doi.org/10.1186/s13059-015-0711-4) genome assembly. The current dataset uses a different individual as its reference.

The two libraries share 2,338 heterozygous calls (97% of the smaller heterozygote count), with just one opposite homozygote among 21,975 jointly filtered sites. We retain the higher-coverage library, SAMEA2554516.

The paper describes this embryo as originating from the far north of North Island and sampled in 1986 through Operation Nest Egg. However, the [programme began in 1994](https://www.doc.govt.nz/globalassets/documents/science-and-technical/sfc259.pdf), and [Rainbow Springs reports](https://www.scoop.co.nz/stories/CU0708/S00389.htm) that eggs incubated there before 1995 came from captive breeding birds.

We retain kiwi 73 as `wild (possible)`. Its genetic placement and heterozygosity are consistent with the other Northland individuals. The reported geographic origin may describe parental provenance if the egg was laid in captivity.

**Researchers wishing to exclude this uncertain specimen can remove SAMEA2554516 from the default cohort.**

## Population structure and sampling

The default cohort contains 15 individuals representing four lineages identified by Bemmels et al. (2021).

| Population | Individuals |
|---|---:|
| Northland | 3 |
| Coromandel | 3 |
| Eastern | 5 |
| Taranaki | 4 |

The four lineages are clearly differentiated in the autosomal PCA. Consider population structure before combining them for demographic or diversity analyses.

The three Coromandel birds have elevated mutual kinship (filtered KING 0.026–0.052), consistent with distant relatedness or shared ancestry in a small population. All three are retained.

The original study included both wild and captive birds without identifying their status individually. We retain the reported sampling localities and classify most individuals as possibly wild.
