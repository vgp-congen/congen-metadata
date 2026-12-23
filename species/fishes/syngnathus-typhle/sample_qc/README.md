# *Syngnathus typhle* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**25 of 26** samples in the default cohort across 3 populations. **26 of 26** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **26** |  |
| Individual WGS of this species | **26** |  |
| Pass QC | **26** |  |
| Wild or possibly wild | **26** |  |
| Eligible for selection | **25** | −1 withheld (see below) |
| Default cohort | **25** |  |
| Strict subset (also `dna_quality = pass`) | **24** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Western Norway | 9 | 9 | 9 | 8 | 7 |
| Egersund | 3 | 3 | 3 | 3 | 3 |
| Skagerrak and Danish Straits | 14 | 14 | 14 | 14 | 14 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [SYN56](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921795/) (SAMEA10921795) | Western Norway | **DNA quality** | flag: DNA quality concern (genome-wide excess of allele-imbalanced heterozygotes). Check REF-read fractions at homozygous-ALT calls in the full call set and the mitochondrial reads for a second contributor | [DEC7](decisions.md#dec7), [DEC13](decisions.md#dec13) |

<details>
<summary>Samples in the default cohort (25)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [SYN3](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921733/) (SAMEA10921733) | Egersund | pass |
| [SYN4](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921735/) (SAMEA10921735) | Egersund | pass |
| [SYN5](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921781/) (SAMEA10921781) | Egersund | pass |
| [SYN248](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921767/) (SAMEA10921767) | Skagerrak and Danish Straits | pass |
| [SYN250](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921769/) (SAMEA10921769) | Skagerrak and Danish Straits | pass |
| [SYN251](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921771/) (SAMEA10921771) | Skagerrak and Danish Straits | pass |
| [SYN66](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921745/) (SAMEA10921745) | Skagerrak and Danish Straits | pass |
| [SYN67](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921747/) (SAMEA10921747) | Skagerrak and Danish Straits | pass |
| [SYN68](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921749/) (SAMEA10921749) | Skagerrak and Danish Straits | pass |
| [SYN69](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921751/) (SAMEA10921751) | Skagerrak and Danish Straits | pass |
| [SYN70](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921753/) (SAMEA10921753) | Skagerrak and Danish Straits | pass |
| [SYN71](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921755/) (SAMEA10921755) | Skagerrak and Danish Straits | pass |
| [SYN73](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921757/) (SAMEA10921757) | Skagerrak and Danish Straits | pass |
| [SYN90](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921759/) (SAMEA10921759) | Skagerrak and Danish Straits | pass |
| [SYN93](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921763/) (SAMEA10921763) | Skagerrak and Danish Straits | pass |
| [Syngnathus_typhle_DM176](https://www.ncbi.nlm.nih.gov/biosample/SAMN14333275/) (SAMN14333275) | Skagerrak and Danish Straits | pass |
| [Syty](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5563360/) (SAMEA5563360) | Skagerrak and Danish Straits | pass |
| [SYN45](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921737/) (SAMEA10921737) | Western Norway | pass |
| [SYN46](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921739/) (SAMEA10921739) | Western Norway | pass |
| [SYN47](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921741/) (SAMEA10921741) | Western Norway | pass |
| [SYN48](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921743/) (SAMEA10921743) | Western Norway | pass |
| [SYN51](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921789/) (SAMEA10921789) | Western Norway | pass with notes |
| [SYN54](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921777/) (SAMEA10921777) | Western Norway | pass |
| [SYN55](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921793/) (SAMEA10921793) | Western Norway | pass |
| [SYN58](https://www.ncbi.nlm.nih.gov/biosample/SAMEA10921779/) (SAMEA10921779) | Western Norway | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 24 pass · 1 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **24 of 25** samples in the default cohort.

**SYN51** (SAMEA10921789) · pass with notes · in the default cohort  
DNA quality note: raised allele-balance shift and high-ALT heterozygote tail without excess heterozygosity

**SYN56** (SAMEA10921795) · pass with concern · outside the cohort  
flag: DNA quality concern (genome-wide excess of allele-imbalanced heterozygotes). Check REF-read fractions at homozygous-ALT calls in the full call set and the mitochondrial reads for a second contributor

## Population structure

![Western Norway, Egersund and the Skagerrak and Danish Straits samples separate; axis 3 splits Skagerrak fish by a shared chromosome 5 haplotype, not by place](figures/pca.png)

Western Norway, Egersund and the Skagerrak and Danish Straits samples separate; axis 3 splits Skagerrak fish by a shared chromosome 5 haplotype, not by place

25 fitted, 0 projected, 1 not in the PCA. 25,921 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Egersund fish are the most homozygous (a low-diversity population); SYN56 alone shows excess heterozygosity, matching its DNA quality concern](figures/heterozygosity.png)

Egersund fish are the most homozygous (a low-diversity population); SYN56 alone shows excess heterozygosity, matching its DNA quality concern

26 of 26 samples have filtered estimates. Pipeline F is available for 26 of them.

## Depth and missingness

![All 26 samples pass the depth and missingness criteria; the Kiel genome specimen is sequenced about 16 times deeper than the rest](figures/qc.png)

All 26 samples pass the depth and missingness criteria; the Kiel genome specimen is sequenced about 16 times deeper than the rest

26 of 26 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### Western Norway

9 samples. West-coast fish from Stavanger, Manger (the paper's Bergen) and Ålesund. Knutsen et al. 2022 describe a notable genetic break between Skagerrak and western samples [P1:4] and, from WGS, "a decline in effective population size in the western sample with an onset about 1000 years bp" [P1:3.2]. In the report PCA these nine sit on the western side of axis 1, and axis 4 runs from Stavanger through Manger to Ålesund, a north-south gradient kept as internal structure. Pairwise FST among western localities is high (0.027-0.11, [P1:3.4]), so analyses should allow for local drift.

### Egersund

3 samples. The three Egersund fish form their own axis 2 in the report PCA, and their filtered KING with other western fish (median -0.12) is as low as between the Skagerrak and the west (-0.10). Knutsen et al. 2022 call the Egersund sample "somewhat of an outsider" in their PCA and report its genetic diversity as the lowest (HE 0.0626) [P1:3.4]. Kept apart from Western Norway as a substantially differentiated local population. The three are not close relatives (KING -0.023 to 0.000).

### Skagerrak and Danish Straits

14 samples. The 12 Norwegian Skagerrak fish (Søgne, Lillesand, Tvedestrand, Hvaler) form the "dense southern (Skagerrak) cluster" of Knutsen et al. 2022 [P1:3.4]. Drewalowski et al. 2026 place Helsingør, the source of SAMN14333275, in a Danish Straits cluster spanning Kristineberg on the Swedish Skagerrak to Guldborgsund in the western Baltic [P4:Results]; the Kiel Fjord specimen SAMEA5563360 lies inside that range but was not sampled by them (extrapolation). In this cohort the Kiel and Øresund samples are each other's closest partners and sit among the Skagerrak fish on axes 1 and 3 of the report PCA; their KING with them (median -0.040 and -0.058) is close to Skagerrak-Skagerrak values (-0.034). Axis 3 splits five Skagerrak carriers of a divergent chromosome 5 haplotype from the rest; that is one region, not a population boundary (calls.md). Drewalowski et al. separate Kristineberg from the other Danish Straits sites at finer resolution, so substructure is likely.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
