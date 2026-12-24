# Sample quality, inbreeding and relatedness in golden eagles

The default cohort contains 17 European golden eagles from [PRJDB13385](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB13385), the sequencing project associated with [Sato et al. (2023)](https://doi.org/10.1093/biolinnean/blad172).

| Population | Individuals | Sampling locations |
|---|---:|---|
| Scotland | 5 | Scotland |
| Central/South Europe | 10 | Switzerland (9), Italy (1) |
| Northern Europe | 2 | Norway (1), Latvia (1) |

**Two individuals, L11 and GR44, were deposited as part of the original sequencing project but are absent from the published analysis and its supplementary sample table.** The authors give no reason for their omission. Both have unusual genomic characteristics, described below. We retain both in the default cohort.

## DNA quality in the Latvian eagle

> [!WARNING]
> L11 (SAMD00454457) carries an excess of potentially artifactual heterozygous calls. Exercise caution when using this individual for analyses of rare variants, mutation spectra or individual genetic diversity. Standard genotype filters reduce the signal but do not eliminate it.

L11 is the only feather-derived sample in the dataset. Its overall sequencing depth, genotype completeness and filtered heterozygosity are broadly comparable to those of other continental European eagles.

However, L11 has an unusual number of private heterozygous calls supported by relatively few alternate reads. The excess is particularly pronounced for C→A and G→T substitutions.

![Allele imbalance under alternative genotype filters and stability of continental population structure](figures/l11-continental.png)

Of 422 allele-imbalanced private C→A or G→T heterozygotes in L11, 418 survive a genotype quality threshold of 20 and 218 survive the full set of standard kinship genotype filters.

### Evidence from sequencing reads

We examined targeted BAM alignments from L11 and the Norwegian eagle N-62 (SAMD00454458).

![Read orientation and overlapping mate support in the Latvian and Norwegian golden eagles](figures/eagle-bam.png)

Two effects are apparent.

- **Evidence of oxidative DNA damage.** At private C→A and G→T heterozygotes with low alternate allele support, 71% of alternate-supporting DNA fragments in L11 and 85% in N-62 have the read-pair orientation predicted for oxidative damage ([Costello et al. 2013](https://doi.org/10.1093/nar/gks1443)). Balanced heterozygotes show little orientation bias. Both birds show this signature, although L11 has more than four times as many candidate sites (392 versus 89).
- **Overlapping paired-end reads.** At 50 of 100 selected low-balance heterozygotes in L11, the VCF reports two alternate reads and both observations in the BAM come from a single DNA fragment. This occurs at only five of 100 sites in N-62. Seven such calls in L11 survive standard genotype filtering.

These observations suggest that DNA damage and overlapping reads contribute to the excess of unusual calls in L11. We found no compelling evidence of a substantial DNA mixture. The data cannot establish when the damage occurred or how the genotype caller weighted overlapping reads.

The BAM comparison deliberately sampled unusual genotypes and cannot estimate genome-wide error rates. For each bird we selected 64 low-balance C→A or G→T calls, 36 low-balance calls of other types and 32 balanced C→A or G→T calls. Low balance means fewer than 35% of allele reads supported the alternate allele.

### Population assignment

L11 and N-62 separate together from the Swiss and Italian birds in a continental European PCA. Their placement persists after standard genotype filtering and removal of all C→A and G→T substitutions.

We therefore retain L11 as **pass with notes** and assign it to Northern Europe alongside N-62. Sato et al. assigned N-62 to this group. We extend that assignment to L11 on the basis of its geographic origin and genetic similarity.

With only two individuals from widely separated localities, this grouping represents broad genetic ancestry. Its suitability for population-level demographic analyses remains uncertain.

## Extensive homozygosity in a Swiss eagle

GR44 (SAMD00454455) has substantially lower heterozygosity than the other eight Swiss eagles. Its estimated inbreeding coefficient on the filtered QC panel is 0.333, compared with 0.04–0.11 among the other Swiss birds and 0.21–0.28 among the Scottish birds.

![Heterozygosity in five-megabase windows across Swiss eagles, with an expanded view of chromosome 2 in GR44](figures/gr44-windows.png)

The reduction is concentrated in long genomic intervals. On chromosome 2, GR44 has very few heterozygous calls across much of the chromosome, with heterozygosity returning to levels typical of other Swiss birds near its end. Similar patterns occur on several other chromosomes.

The result persists under stricter depth and genotype quality filters. Other Swiss birds sequenced at comparable depth have substantially higher heterozygosity, and GR44's allele balance is ordinary.

The pattern is consistent with extensive runs of homozygosity arising from shared ancestry between its parents. The thinned QC panel cannot establish the precise extent or age of these runs, or identify a particular pedigree.

**GR44 passes QC and remains in the default cohort.** Researchers comparing inbreeding or genetic diversity among European populations should examine the influence of this individual. Its presence alone cannot establish the prevalence of severe inbreeding in Swiss golden eagles.

## The reference individual and its Scottish relative

The [reference genome](https://doi.org/10.12688/wellcomeopenres.16631.1) was assembled from a female golden eagle found dead near Fort Augustus, Scotland. The variant dataset includes a 10x Genomics linked-read library from this individual, bAquChr1 (SAMEA994725).

![Depth sensitivity of heterozygosity and pairwise relatedness involving the Scottish reference individual](figures/reference-c17.png)

The reference bird has approximately 30% more heterozygous calls than the other Scottish birds at jointly called, filtered sites. Of 1,258 private heterozygotes with at least ten reads, 93% show substantial allele imbalance. The excess occurs across all 26 autosomes and is particularly sensitive to minimum genotype depth.

The linked-read library is a possible explanation, although no comparable library is available to test this directly. **The reference individual fails sample QC.**

The reference bird also appears to be a close relative of C17 (SAMD00454450).

| Measure | Reference and C17 |
|---|---:|
| KING kinship coefficient | 0.219 |
| Jointly filtered SNPs | 33,350 |
| Opposite homozygotes | 227 (0.68%) |

These results are consistent with a first-degree relationship. The precise relationship remains uncertain.

C17 passes QC and remains in the default cohort. No similarly close relationship was identified between any two retained individuals.
