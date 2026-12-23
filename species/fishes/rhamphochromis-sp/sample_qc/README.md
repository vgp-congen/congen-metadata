# *Rhamphochromis sp* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**10 of 11** samples in the default cohort across 1 population. **11 of 11** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **11** |  |
| Individual WGS of this species | **11** |  |
| Pass QC | **11** |  |
| Wild or possibly wild | **10** | −1 captive, bred line or unknown |
| Eligible for selection | **10** |  |
| Default cohort | **10** |  |
| Strict subset (also `dna_quality = pass`) | **10** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Lake Chilingali | 10 | 10 | 10 | 10 | 10 |
| *Unassigned* | 1 | 1 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [ERS23795918](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806297/) (SAMEA117806297) | — | **Sample type** | type captive | [DEC1](decisions.md#dec1), [DEC9](decisions.md#dec9) |

<details>
<summary>Samples in the default cohort (10)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [BR_6A](https://www.ncbi.nlm.nih.gov/biosample/SAMN47584600/) (SAMN47584600) | Lake Chilingali | pass |
| [BR_6C](https://www.ncbi.nlm.nih.gov/biosample/SAMN47584601/) (SAMN47584601) | Lake Chilingali | pass |
| [ERS23795910](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806289/) (SAMEA117806289) | Lake Chilingali | pass |
| [ERS23795911](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806290/) (SAMEA117806290) | Lake Chilingali | pass |
| [ERS23795912](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806291/) (SAMEA117806291) | Lake Chilingali | pass |
| [ERS23795913](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806292/) (SAMEA117806292) | Lake Chilingali | pass |
| [ERS23795914](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806293/) (SAMEA117806293) | Lake Chilingali | pass |
| [ERS23795915](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806294/) (SAMEA117806294) | Lake Chilingali | pass |
| [ERS23795916](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806295/) (SAMEA117806295) | Lake Chilingali | pass |
| [ERS23795917](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806296/) (SAMEA117806296) | Lake Chilingali | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 11 pass.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **10 of 10** samples in the default cohort.

## Population structure

![Ten wild Lake Chilingali fish (2004 and 2009) and the one aquarium-strain fish (pink): look for whether the captive fish or either sequencing batch sits apart from the wild cluster.](figures/pca.png)

Ten wild Lake Chilingali fish (2004 and 2009) and the one aquarium-strain fish (pink): look for whether the captive fish or either sequencing batch sits apart from the wild cluster.

11 fitted, 0 projected, 0 not in the PCA. 49,342 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Filtered KING against IBS0 for all 55 pairs: no pair approaches second degree, so no wild sample is left out for kinship; the aquarium fish's pairs form the low-KING tail.](figures/relatedness.png)

Filtered KING against IBS0 for all 55 pairs: no pair approaches second degree, so no wild sample is left out for kinship; the aquarium fish's pairs form the low-KING tail.

55 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 1 measured samples are assigned to no population; their pairs are shown separately.

[55 of 55 possible pairs (TSV)](kinship.tsv) among 11 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Filtered F against median genotype depth, with pipeline F beside it: the two 9x Yang et al. fish look inbred in pipeline F only because of heterozygote dropout; after filtering they match the 2009 fish, while the captive fish keeps a real heterozygosity deficit.](figures/heterozygosity.png)

Filtered F against median genotype depth, with pipeline F beside it: the two 9x Yang et al. fish look inbred in pipeline F only because of heterozygote dropout; after filtering they match the 2009 fish, while the captive fish keeps a real heterozygosity deficit.

11 of 11 samples have filtered estimates. Pipeline F is available for 11 of them.

## Sampling locations

![All samples trace to Lake Chilingali, Malawi (the two 2004 records misstate the country as Tanzania); the captive fish is placed at its founders' lake.](figures/map.png)

All samples trace to Lake Chilingali, Malawi (the two 2004 records misstate the country as Tanzania); the captive fish is placed at its founders' lake.

Marker size shows the number of samples at a site.

## Populations

### Lake Chilingali

10 samples. The species' only known population, in one small satellite lake (about 5 km long) west of Nkhotakota, Malawi, now believed extinct in the wild [P3:MC858] [P4:Part 1]. The 2004 (Yang et al.) and 2009 (Blumer et al.) samples form one genetic group: filtered KING -0.015 to 0.036 across years and sequencing batches, report PCA nearly flat (PC1-PC4 each 10-11% of variance), the two 2004 fish sitting together at one edge, as expected of their separate, shallower batch rather than a population split, since their kinship with the 2009 fish matches that among 2009 fish. The single aquarium-strain fish (SAMEA117806297) is left unassigned: a captive, drifted stock (filtered KING -0.054 to -0.079 against all ten), not part of the wild population sample.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
