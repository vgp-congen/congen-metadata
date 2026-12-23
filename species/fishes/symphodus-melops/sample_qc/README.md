# *Symphodus melops* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**13 of 15** samples in the default cohort across 3 populations. **14 of 15** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **15** |  |
| Individual WGS of this species | **15** |  |
| Pass QC | **14** | −1 failed QC |
| Wild or possibly wild | **14** |  |
| Eligible for selection | **13** | −1 withheld (see below) |
| Default cohort | **13** |  |
| Strict subset (also `dna_quality = pass`) | **10** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Skagerrak (southern Scandinavia) | 10 | 10 | 10 | 10 | 7 |
| Western Norway | 4 | 3 | 3 | 2 | 2 |
| British Isles | 1 | 1 | 1 | 1 | 1 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [ST41](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046589/) (SAMN06046589) | Western Norway | **DNA quality** | flag: DNA quality concern (allele-balance distortion with excess heterozygous calls across chromosomes). Check full-depth allele balance and a contamination estimate against ST43 and SM111 | [DEC6](decisions.md#dec6) |
| [ST48](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046596/) (SAMN06046596) | Western Norway | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygous calls | [DEC5](decisions.md#dec5) |

<details>
<summary>Samples in the default cohort (13)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [ARD8](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046554/) (SAMN06046554) | British Isles | pass |
| [GF01](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046563/) (SAMN06046563) | Skagerrak (southern Scandinavia) | pass |
| [GF02](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046564/) (SAMN06046564) | Skagerrak (southern Scandinavia) | pass |
| [GF03](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046565/) (SAMN06046565) | Skagerrak (southern Scandinavia) | pass |
| [GF04](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046566/) (SAMN06046566) | Skagerrak (southern Scandinavia) | pass |
| [GF05](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046567/) (SAMN06046567) | Skagerrak (southern Scandinavia) | pass |
| [GF07](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046568/) (SAMN06046568) | Skagerrak (southern Scandinavia) | pass |
| [GF23](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046569/) (SAMN06046569) | Skagerrak (southern Scandinavia) | pass with notes |
| [GF28](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046570/) (SAMN06046570) | Skagerrak (southern Scandinavia) | pass with notes |
| [GF38](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046571/) (SAMN06046571) | Skagerrak (southern Scandinavia) | pass |
| [GF49](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046572/) (SAMN06046572) | Skagerrak (southern Scandinavia) | pass with notes |
| [SM111](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046581/) (SAMN06046581) | Western Norway | pass |
| [ST43](https://www.ncbi.nlm.nih.gov/biosample/SAMN06046591/) (SAMN06046591) | Western Norway | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 10 pass · 3 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **10 of 13** samples in the default cohort.

**GF23** (SAMN06046569) · pass with notes · in the default cohort  
DNA quality note: mildly excess allele-imbalanced heterozygotes and other-allele reads at homozygotes compared with the other GF fish of the same lane, mostly removed by standard filters, and kinship with other fish reads higher than theirs

**GF28** (SAMN06046570) · pass with notes · in the default cohort  
DNA quality note: mildly excess allele-imbalanced heterozygotes and other-allele reads at homozygotes compared with the other GF fish of the same lane, mostly removed by standard filters, and kinship with other fish reads higher than theirs

**GF49** (SAMN06046572) · pass with notes · in the default cohort  
DNA quality note: mildly excess allele-imbalanced heterozygotes and other-allele reads at homozygotes compared with the other GF fish of the same lane, mostly removed by standard filters, and kinship with other fish reads higher than theirs

**ST41** (SAMN06046589) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance distortion with excess heterozygous calls across chromosomes). Check full-depth allele balance and a contamination estimate against ST43 and SM111

## Sampling locations

![Collection points of the three study populations: one Scottish fish, ten Swedish Skagerrak fish at one point and four western Norwegian fish at two points (58.96° N and 63.46° N).](figures/map.png)

Collection points of the three study populations: one Scottish fish, ten Swedish Skagerrak fish at one point and four western Norwegian fish at two points (58.96° N and 63.46° N).

Marker size shows the number of samples at a site.

## Population structure

![PC1 separates the single British Isles fish and PC2 the western Norwegian fish from the Skagerrak cluster; ST48 (failed) and ST41 (DNA quality concern) are not plotted.](figures/pca.png)

PC1 separates the single British Isles fish and PC2 the western Norwegian fish from the Skagerrak cluster; ST48 (failed) and ST41 (DNA quality concern) are not plotted.

13 fitted, 0 projected, 2 not in the PCA. 37,674 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Skagerrak fish are the most homozygous and the British fish the least, as published; ST48 (failed) and to a lesser degree ST41 (concern) are far more heterozygous than ST43, sampled at the same point and sequenced in the same lane.](figures/heterozygosity.png)

Skagerrak fish are the most homozygous and the British fish the least, as published; ST48 (failed) and to a lesser degree ST41 (concern) are far more heterozygous than ST43, sampled at the same point and sequenced in the same lane.

15 of 15 samples have filtered estimates. Pipeline F is available for 15 of them.

## Populations

### Skagerrak (southern Scandinavia)

10 samples. The study's own assignment: "Southern population: EG*, AR*, TV*, GF*" [D1:usage notes]. The Skagerrak coast (southern Norway and Sweden, including Gulmarsfjord) is one genetically homogeneous group (FST 0.003) separated from western Norway by a major break (FST 0.107) [P4:Results; Table 1]. In our data the GF fish form one cluster on pipeline PC2 and their KING with western fish is -0.08 to -0.29 against 0.01-0.11 among themselves (kinship/pairs_stats.tsv). All ten come from one Swedish sampling point, so within-Skagerrak structure is not represented.

### Western Norway

4 samples. The study's own assignment: "Western population: SM*, NH*, ST*" [D1:usage notes]; west of the Jæren genetic break, with higher diversity than the Skagerrak [P4:Results; Discussion]. Pipeline PC2 separates these four from the GF fish. Residual structure: SM111 (63.46° N, near Smøla) lies north of a weaker break near 62° N reported with markers chosen for the south-west contrast [P6:Discussion] and differs somewhat from south-western samples in microsatellites [P4:Results]; pipeline PC4 separates SM111 from the three ST fish, but with four fish, two of them DNA-quality-affected, this is not a basis for a split. The ST fish (58.96° N 5.73° E) are near Stavanger, the western site closest to the break, where backcrosses with southern fish were reported in 2016 samples [P5:Results].

### British Isles

1 samples. The study's own assignment: "British Isles population: ARD*" [D1:usage notes]. A major North Sea break separates Atlantic (including UK) from Scandinavian corkwing, pairwise FST 0.137-0.194 with Skagerrak samples, with higher diversity in the Atlantic [P7:Results]. ARD8 alone defines pipeline PC1 and has KING -0.75 to -0.90 with every Scandinavian fish. One fish only.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
