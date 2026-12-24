# *Anser fabalis* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Provenance (JSON)](provenance.json)

**8 of 10** samples in the default cohort across 1 population. **10 of 10** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **10** |  |
| Individual WGS of this species | **10** |  |
| Pass QC | **10** |  |
| Wild or possibly wild | **8** | −2 captive, bred line or unknown |
| Eligible for selection | **8** |  |
| Default cohort | **8** |  |
| Strict subset (also `dna_quality = pass`) | **5** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Taiga Bean Goose, Fennoscandian migrants | 8 | 8 | 8 | 8 | 5 |
| *Unassigned* | 2 | 2 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [AnFa01U01](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104378308/) (SAMEA104378308) | — | **Sample type** | type captive | [DEC3](decisions.md#dec3) |
| [AnSe01U01](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104378310/) (SAMEA104378310) | — | **Sample type** | type captive (possible) | [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5) |

<details>
<summary>Samples in the default cohort (8)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [AnFa01U02](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505024/) (SAMEA6505024) | Taiga Bean Goose, Fennoscandian migrants | pass |
| [AnFa01U03](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505025/) (SAMEA6505025) | Taiga Bean Goose, Fennoscandian migrants | pass with notes |
| [AnFa01U04](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505026/) (SAMEA6505026) | Taiga Bean Goose, Fennoscandian migrants | pass with notes |
| [AnFa01U05](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505027/) (SAMEA6505027) | Taiga Bean Goose, Fennoscandian migrants | pass |
| [AnFa01U06](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505028/) (SAMEA6505028) | Taiga Bean Goose, Fennoscandian migrants | pass |
| [AnFa01U07](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505029/) (SAMEA6505029) | Taiga Bean Goose, Fennoscandian migrants | pass |
| [AnFa01U08](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505030/) (SAMEA6505030) | Taiga Bean Goose, Fennoscandian migrants | pass |
| [AnFa01U09](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505031/) (SAMEA6505031) | Taiga Bean Goose, Fennoscandian migrants | pass with notes |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 6 pass · 4 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **5 of 8** samples in the default cohort.

**AnFa01U01** (SAMEA104378308) · pass with notes · outside the cohort  
captive facility; DNA quality note: inbred genome (filtered F 0.26, runs of homozygosity up to 40 Mb) carrying whole-chromosome stretches identical to the reference assembly haplotype, so homozygous-ALT calls are about 40% below peers

**AnFa01U03** (SAMEA6505025) · pass with notes · in the default cohort  
DNA quality note: Severe GC-related coverage bias. Despite mean depth 27.1×, median genotype depth is 6× and chromosomes 1–7 have 3–5× coverage with heterozygote dropout. Only 11% of panel genotypes survive standard kinship filters. Check callability and compare results with and without this bird.

**AnFa01U04** (SAMEA6505026) · pass with notes · in the default cohort  
DNA quality note: GC-skewed coverage leaves chromosomes 1-7 at 7-10× (median genotype depth 11×), so standard depth filters keep 43% of panel genotypes, and its mapping rate is the lowest of the cohort

**AnFa01U09** (SAMEA6505031) · pass with notes · in the default cohort  
DNA quality note: GC-skewed coverage leaves chromosomes 1-7 at 6-8× (median genotype depth 9×), so standard depth filters keep 31% of panel genotypes and unfiltered calls lose heterozygotes

## Heterozygosity

![Filtered F against median genotype depth: the captive AnFa01U01 is inbred at full depth, while pipeline F for the GC-skewed 2020 libraries (AnFa01U03, U09, U04) mostly reflects heterozygote loss at low depth and disappears after depth filtering.](figures/heterozygosity.png)

Filtered F against median genotype depth: the captive AnFa01U01 is inbred at full depth, while pipeline F for the GC-skewed 2020 libraries (AnFa01U03, U09, U04) mostly reflects heterozygote loss at low depth and disappears after depth filtering.

10 of 10 samples have filtered estimates. Pipeline F is available for 10 of them.

## Population structure

![PC1 separates the captive Tundra Bean Goose (AnSe01U01) and PC2 separates the inbred captive Taiga Bean Goose (AnFa01U01). The eight remaining birds form no clear subgroups.](figures/pca.png)

PC1 separates the captive Tundra Bean Goose (AnSe01U01) and PC2 separates the inbred captive Taiga Bean Goose (AnFa01U01). The eight remaining birds form no clear subgroups.

10 fitted, 0 projected, 0 not in the PCA. 72,722 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Filtered KING against IBS0: no relatives; the inbred AnFa01U01 has a shifted row with every partner and the Tundra Bean Goose sits just outside the Taiga background.](figures/relatedness.png)

Filtered KING against IBS0: no relatives; the inbred AnFa01U01 has a shifted row with every partner and the Tundra Bean Goose sits just outside the Taiga background.

45 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 2 measured samples are assigned to no population; their pairs are shown separately.

[45 of 45 possible pairs (TSV)](kinship.tsv) among 10 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Depth

![Depth](figures/depth.png)

## U01

![U01](figures/u01.png)

## Z

![Z](figures/z.png)

## Populations

### Taiga Bean Goose, Fennoscandian migrants

8 samples. Seven Taiga Bean Geese (AnFa01U03–U09) were sampled on migration in Finland [P1:Table S1]. The eighth (AnFa01U02, NRM 20006268) is a museum specimen of possible wild origin with no documented collection locality [D4:20006268] ([DEC6](decisions.md#dec6)). Its genetic similarity to the Finnish migrants supports grouping it with them. The group name describes the seven known migrants. Breeding origins are unknown [P1:Results]. P1 saw only weak structure within the taxon (PC2) and nuclear microsatellites show no structure among Central flyway breeding regions (FST 0.002-0.005) [P5]. Our eight birds form one undifferentiated group (filtered KING -0.002 to -0.040 among all pairs, no pair or bird stands apart; kinship/pairs_stats.tsv). SAMEA6505025 passes with a coverage note ([DEC14](decisions.md#dec14)). The captive birds SAMEA104378308 (unknown, inbred captive stock) and SAMEA104378310 (Tundra Bean Goose) are left unassigned ([DEC12](decisions.md#dec12)).

[Sample provenance, coverage and sex chromosomes in the taiga bean goose](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
