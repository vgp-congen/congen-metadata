# *Aulonocara stuartgranti* · Sample QC

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Provenance (JSON)](provenance.json)

**4 of 35** samples in the default cohort across 4 populations. **34 of 35** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **35** |  |
| Individual WGS of this species | **35** |  |
| Pass QC | **34** | −1 failed QC |
| Wild or possibly wild | **4** | −30 captive, bred line or unknown |
| Eligible for selection | **4** |  |
| Default cohort | **4** |  |
| Strict subset (also `dna_quality = pass`) | **4** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Nkhata Bay | 3 | 3 | 3 | 3 | 3 |
| Cape Maclear (Thumbi West) | 1 | 1 | 1 | 1 | 1 |
| Cambridge lab stock | 24 | 23 | 0 | 0 | 0 |
| Usisya lab strain | 6 | 6 | 0 | 0 | 0 |
| *Unassigned* | 1 | 1 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>31 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [90297](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844138/) (SAMEA115844138) | Cambridge lab stock | **QC failure** | QC fail: mixed DNA (excess allele-imbalanced heterozygotes on all chromosomes) | [DEC6](decisions.md#dec6) |
| [90298](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844139/) (SAMEA115844139) | Cambridge lab stock | **Sample type** | type captive |  |
| [90299](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844140/) (SAMEA115844140) | Cambridge lab stock | **Sample type** | type captive |  |
| [90308](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844149/) (SAMEA115844149) | Cambridge lab stock | **Sample type** | type captive |  |
| [90309](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844150/) (SAMEA115844150) | Cambridge lab stock | **Sample type** | type captive |  |
| [90310](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844151/) (SAMEA115844151) | Cambridge lab stock | **Sample type** | type captive |  |
| [90319](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844160/) (SAMEA115844160) | Cambridge lab stock | **Sample type** | type captive |  |
| [90320](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844161/) (SAMEA115844161) | Cambridge lab stock | **Sample type** | type captive |  |
| [90321](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844162/) (SAMEA115844162) | Cambridge lab stock | **Sample type** | type captive |  |
| [90330](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844171/) (SAMEA115844171) | Cambridge lab stock | **Sample type** | type captive |  |
| [90331](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844172/) (SAMEA115844172) | Cambridge lab stock | **Sample type** | type captive |  |
| [90332](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844173/) (SAMEA115844173) | Cambridge lab stock | **DNA quality** | flag: DNA quality concern (low-level second-allele reads at homozygous sites and allele-balance tails, consistent with a minor DNA mixture). Check a read-level contamination estimate from the BAM against population allele frequencies | [DEC7](decisions.md#dec7), [DEC17](decisions.md#dec17) |
| [90342](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844183/) (SAMEA115844183) | Cambridge lab stock | **Sample type** | type captive |  |
| [90343](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844184/) (SAMEA115844184) | Cambridge lab stock | **Sample type** | type captive |  |
| [90344](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844185/) (SAMEA115844185) | Cambridge lab stock | **Sample type** | type captive |  |
| [90354](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844195/) (SAMEA115844195) | Cambridge lab stock | **Sample type** | type captive |  |
| [90355](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844196/) (SAMEA115844196) | Cambridge lab stock | **Sample type** | type captive |  |
| [90356](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844197/) (SAMEA115844197) | Cambridge lab stock | **Sample type** | type captive |  |
| [90366](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844207/) (SAMEA115844207) | Cambridge lab stock | **Sample type** | type captive |  |
| [90367](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844208/) (SAMEA115844208) | Cambridge lab stock | **Sample type** | type captive |  |
| [90368](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844209/) (SAMEA115844209) | Cambridge lab stock | **Sample type** | type captive |  |
| [90378](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844219/) (SAMEA115844219) | Cambridge lab stock | **Sample type** | type captive |  |
| [90379](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844220/) (SAMEA115844220) | Cambridge lab stock | **Sample type** | type captive | [DEC17](decisions.md#dec17) |
| [90380](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844221/) (SAMEA115844221) | Cambridge lab stock | **Sample type** | type captive |  |
| [A__stuartgranti_female_offspring_1-sc-2016623](https://www.ncbi.nlm.nih.gov/biosample/SAMEA2661292/) (SAMEA2661292) | Usisya lab strain | **Sample type** | type captive |  |
| [A__stuartgranti_female_offspring_2-sc-2016625](https://www.ncbi.nlm.nih.gov/biosample/SAMEA2661294/) (SAMEA2661294) | Usisya lab strain | **Sample type** | type captive |  |
| [Aulonocara_stuartgranti__Usisya___father_-sc-2013-01-28T12:01:21Z-1530727](https://www.ncbi.nlm.nih.gov/biosample/SAMEA1920096/) (SAMEA1920096) | Usisya lab strain | **Sample type** | type captive (possible) | [DEC10](decisions.md#dec10) |
| [Aulonocara_stuartgranti__Usisya___mother_-sc-2013-01-28T12:01:22Z-1530728](https://www.ncbi.nlm.nih.gov/biosample/SAMEA1920097/) (SAMEA1920097) | Usisya lab strain | **Sample type** | type captive (possible) |  |
| [Aulonocara_stuartgranti__Usisya___offspring_-sc-2013-01-28T12:01:23Z-1530729](https://www.ncbi.nlm.nih.gov/biosample/SAMEA1920098/) (SAMEA1920098) | Usisya lab strain | **Sample type** | type captive |  |
| [ERS23795754](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806133/) (SAMEA117806133) | Usisya lab strain | **Sample type** | type captive (possible) | [DEC10](decisions.md#dec10), [DEC11](decisions.md#dec11) |
| [Aulonocara_stuartgranti__maisoni_-sc-2012-12-14T14:26:39Z-1512704](https://www.ncbi.nlm.nih.gov/biosample/SAMEA1877489/) (SAMEA1877489) | — | **DNA quality** | flag: DNA quality concern (low-level second-allele reads at homozygous sites and skewed shared heterozygotes, consistent with a minor DNA mixture). Check a read-level contamination estimate from the BAM against population allele frequencies | [DEC4](decisions.md#dec4), [DEC8](decisions.md#dec8), [DEC12](decisions.md#dec12) |

</details>

<details>
<summary>Samples in the default cohort (4)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [ERS23795720](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806099/) (SAMEA117806099) | Cape Maclear (Thumbi West) | pass |
| [ERS23795108](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117805487/) (SAMEA117805487) | Nkhata Bay | pass |
| [ERS23795168](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117805547/) (SAMEA117805547) | Nkhata Bay | pass |
| [ERS23795169](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117805548/) (SAMEA117805548) | Nkhata Bay | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 32 pass · 2 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **4 of 4** samples in the default cohort.

**90332** (SAMEA115844173) · pass with concern · outside the cohort  
lab stock; flag: DNA quality concern (low-level second-allele reads at homozygous sites and allele-balance tails, consistent with a minor DNA mixture). Check a read-level contamination estimate from the BAM against population allele frequencies

**Aulonocara_stuartgranti__maisoni_-sc-2012-12-14T14:26:39Z-1512704** (SAMEA1877489) · pass with concern · outside the cohort  
recorded subspecies: maisoni; flag: DNA quality concern (low-level second-allele reads at homozygous sites and skewed shared heterozygotes, consistent with a minor DNA mixture). Check a read-level contamination estimate from the BAM against population allele frequencies

## Population structure

![Genetic structure of the passing, non-concern fish: the Cambridge lab stock, the Usisya lab strain, Nkhata Bay and Cape Maclear separate clearly; only the four wild fish form the default cohort.](figures/pca.png)

Genetic structure of the passing, non-concern fish: the Cambridge lab stock, the Usisya lab strain, Nkhata Bay and Cape Maclear separate clearly; only the four wild fish form the default cohort.

11 fitted, 21 projected, 3 not in the PCA. 38,216 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Filtered KING against IBS0: the recorded Usisya trio anchors parent-offspring and full-sib values, the two lab-stock full-sib families sit with them, and the four wild fish are unrelated.](figures/relatedness.png)

Filtered KING against IBS0: the recorded Usisya trio anchors parent-offspring and full-sib values, the two lab-stock full-sib families sit with them, and the four wild fish are unrelated.

595 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 1 measured samples are assigned to no population; their pairs are shown separately.

[595 of 595 possible pairs (TSV)](kinship.tsv) among 35 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Filtered F against median genotype depth: SAMEA115844138 stands far below its sibs (excess skewed heterozygotes from mixed DNA), while the inbred lab fish, especially the Bangor aquaria fish, sit high; the wild fish are ordinary.](figures/heterozygosity.png)

Filtered F against median genotype depth: SAMEA115844138 stands far below its sibs (excess skewed heterozygotes from mixed DNA), while the inbred lab fish, especially the Bangor aquaria fish, sit high; the wild fish are ordinary.

35 of 35 samples have filtered estimates. Pipeline F is available for 35 of them.

## Sampling locations

![Only the three Nkhata Bay fish have coordinates; the Thumbi West fish and the Usisya-origin lab fish have places without points, and the Cambridge lab stock has no wild origin.](figures/map.png)

Only the three Nkhata Bay fish have coordinates; the Thumbi West fish and the Usisya-origin lab fish have places without points, and the Cambridge lab stock has no wild origin.

32 of 35 samples have no coordinates and are not shown (Cambridge lab stock 24, Usisya lab strain 6, Cape Maclear (Thumbi West) 1, unassigned 1). Marker size shows the number of samples at a site.

## Tree

![Tree](figures/tree.png)

## Populations

### Nkhata Bay

3 samples. Wild fish from two neighbouring reefs at Nkhata Bay (Kampango Point, Viking Reef) [P2:Table S1]. Mutually unrelated (filtered KING -0.04 to -0.01) but strongly differentiated from every other fish here (KING -0.11 to -0.40, kinship/pairs_stats.tsv) and tightly clustered on the GenomeArk PCA. Limitation: three fish from one site cluster.

### Cape Maclear (Thumbi West)

1 samples. Single wild fish from Thumbi West, Lake Malawi National Park, which P2 lists as a separate form, Aulonocara "stuartgranti-cape-maclear" [P2:Table S1]. Filtered KING -0.24 to -0.29 with the Nkhata Bay fish, as differentiated as the lab stocks are from them, and on its own GenomeArk PCA axis; kept apart from Nkhata Bay on that evidence, not on geography.

### Cambridge lab stock

24 samples. Captive laboratory stock sampled at the Cambridge aquarium in 2024 [BP(PRJEB48145)]: two full-sib families ([DEC9](decisions.md#dec9)) plus two second-degree relatives, separated from all other fish on GenomeArk PC1. Wild origin of the stock undocumented. Family structure dominates any analysis of this group.

### Usisya lab strain

6 samples. Lab-held fish recorded from or assigned to the Usisya region ([R(SAMEA1920096):sample description="Usisya region"] [P3:Table S1]): the mutation-rate trio, two further offspring of the same pair and a Bangor aquaria fish that is a second-degree relative of the trio father ([DEC10](decisions.md#dec10)); they cluster together on GenomeArk PC2. Includes captive-bred offspring; one family dominates.

[Sample notes for *Aulonocara stuartgranti*](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
