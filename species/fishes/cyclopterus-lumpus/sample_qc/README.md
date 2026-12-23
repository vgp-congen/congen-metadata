# *Cyclopterus lumpus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**64 of 66** samples in the default cohort across 2 populations. **66 of 66** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **66** |  |
| Individual WGS of this species | **66** |  |
| Pass QC | **66** |  |
| Wild or possibly wild | **64** | −2 captive, bred line or unknown |
| Eligible for selection | **64** |  |
| Default cohort | **64** |  |
| Strict subset (also `dna_quality = pass`) | **64** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Norwegian coast | 64 | 64 | 64 | 64 | 64 |
| Northwest Atlantic | 2 | 2 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Atl_lmp](https://www.ncbi.nlm.nih.gov/biosample/SAMN23286145/) (SAMN23286145) | Northwest Atlantic | **DNA quality** | flag: DNA quality concern (allele-imbalanced heterozygotes in both directions on every chromosome, excess heterozygosity after strict filters and frequency-dependent other-allele reads at homozygotes, from an undocumented library with very uneven coverage). Check a read-level contamination estimate and the library structure, including insert sizes and read-filter failures, against SAMN12629502 and Norwegian controls | [DEC8](decisions.md#dec8), [DEC18](decisions.md#dec18), [DEC19](decisions.md#dec19) |
| [Lumpfish sample for G10K-VGP reference genome](https://www.ncbi.nlm.nih.gov/biosample/SAMN12629502/) (SAMN12629502) | Northwest Atlantic | **Sample type** | type bred line (possible) | [DEC5](decisions.md#dec5), [DEC6](decisions.md#dec6), [DEC7](decisions.md#dec7), [DEC13](decisions.md#dec13), [DEC19](decisions.md#dec19) |

<details>
<summary>Samples in the default cohort (64)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [N21F01](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524662/) (SAMN46524662) | Norwegian coast | pass |
| [N21F04](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524663/) (SAMN46524663) | Norwegian coast | pass |
| [N21F05](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524664/) (SAMN46524664) | Norwegian coast | pass |
| [N21F14](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524665/) (SAMN46524665) | Norwegian coast | pass |
| [N21F15](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524666/) (SAMN46524666) | Norwegian coast | pass |
| [N21F19](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524667/) (SAMN46524667) | Norwegian coast | pass |
| [N21F21](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524668/) (SAMN46524668) | Norwegian coast | pass |
| [N21F25](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524669/) (SAMN46524669) | Norwegian coast | pass |
| [N21F32](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524670/) (SAMN46524670) | Norwegian coast | pass |
| [N21F36](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524671/) (SAMN46524671) | Norwegian coast | pass |
| [N21F37](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524672/) (SAMN46524672) | Norwegian coast | pass |
| [N21F42](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524673/) (SAMN46524673) | Norwegian coast | pass |
| [N21F43](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524674/) (SAMN46524674) | Norwegian coast | pass |
| [N21F54](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524675/) (SAMN46524675) | Norwegian coast | pass |
| [N21F55](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524676/) (SAMN46524676) | Norwegian coast | pass |
| [N21F57](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524677/) (SAMN46524677) | Norwegian coast | pass |
| [N21F58](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524678/) (SAMN46524678) | Norwegian coast | pass |
| [N21F60](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524679/) (SAMN46524679) | Norwegian coast | pass |
| [N22S01](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524680/) (SAMN46524680) | Norwegian coast | pass |
| [N22S02](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524681/) (SAMN46524681) | Norwegian coast | pass |
| [N22S03](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524682/) (SAMN46524682) | Norwegian coast | pass |
| [N22S04](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524683/) (SAMN46524683) | Norwegian coast | pass |
| [N22S06](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524684/) (SAMN46524684) | Norwegian coast | pass |
| [N22S08](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524685/) (SAMN46524685) | Norwegian coast | pass |
| [N22S09](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524686/) (SAMN46524686) | Norwegian coast | pass |
| [N22S11](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524687/) (SAMN46524687) | Norwegian coast | pass |
| [N22S12](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524688/) (SAMN46524688) | Norwegian coast | pass |
| [N22S13](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524689/) (SAMN46524689) | Norwegian coast | pass |
| [S21F01](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524690/) (SAMN46524690) | Norwegian coast | pass |
| [S21F02](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524691/) (SAMN46524691) | Norwegian coast | pass |
| [S21F03](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524692/) (SAMN46524692) | Norwegian coast | pass |
| [S21F04](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524693/) (SAMN46524693) | Norwegian coast | pass |
| [S21F06](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524694/) (SAMN46524694) | Norwegian coast | pass |
| [S21F08](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524695/) (SAMN46524695) | Norwegian coast | pass |
| [S21F09](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524696/) (SAMN46524696) | Norwegian coast | pass |
| [S21F10](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524697/) (SAMN46524697) | Norwegian coast | pass |
| [S21F11](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524698/) (SAMN46524698) | Norwegian coast | pass |
| [S21F12](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524699/) (SAMN46524699) | Norwegian coast | pass |
| [S21F16](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524700/) (SAMN46524700) | Norwegian coast | pass |
| [S21F21](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524701/) (SAMN46524701) | Norwegian coast | pass |
| [S21F23](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524702/) (SAMN46524702) | Norwegian coast | pass |
| [S21F25](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524703/) (SAMN46524703) | Norwegian coast | pass |
| [S21F26](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524704/) (SAMN46524704) | Norwegian coast | pass |
| [S21F28](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524705/) (SAMN46524705) | Norwegian coast | pass |
| [S21F30](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524706/) (SAMN46524706) | Norwegian coast | pass |
| [S21F34](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524707/) (SAMN46524707) | Norwegian coast | pass |
| [S21S08](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524708/) (SAMN46524708) | Norwegian coast | pass |
| [S21S13](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524709/) (SAMN46524709) | Norwegian coast | pass |
| [S21S15](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524710/) (SAMN46524710) | Norwegian coast | pass |
| [S21S20](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524711/) (SAMN46524711) | Norwegian coast | pass |
| [S21S21](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524712/) (SAMN46524712) | Norwegian coast | pass |
| [S21S29](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524713/) (SAMN46524713) | Norwegian coast | pass |
| [S21S30](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524714/) (SAMN46524714) | Norwegian coast | pass |
| [S21S39_b](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524715/) (SAMN46524715) | Norwegian coast | pass |
| [S22S01](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524716/) (SAMN46524716) | Norwegian coast | pass |
| [S22S10](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524717/) (SAMN46524717) | Norwegian coast | pass |
| [S22S15](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524718/) (SAMN46524718) | Norwegian coast | pass |
| [S22S17](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524719/) (SAMN46524719) | Norwegian coast | pass |
| [S22S22](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524720/) (SAMN46524720) | Norwegian coast | pass |
| [S22S23](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524721/) (SAMN46524721) | Norwegian coast | pass |
| [S22S26](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524722/) (SAMN46524722) | Norwegian coast | pass |
| [S22S28](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524723/) (SAMN46524723) | Norwegian coast | pass |
| [S22S32_b](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524724/) (SAMN46524724) | Norwegian coast | pass |
| [S22S38](https://www.ncbi.nlm.nih.gov/biosample/SAMN46524725/) (SAMN46524725) | Norwegian coast | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 64 pass · 1 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **64 of 64** samples in the default cohort.

**Atl_lmp** (SAMN23286145) · pass with concern · outside the cohort  
flag: PCA outlier; flag: DNA quality concern (allele-imbalanced heterozygotes in both directions on every chromosome, excess heterozygosity after strict filters and frequency-dependent other-allele reads at homozygotes, from an undocumented library with very uneven coverage). Check a read-level contamination estimate and the library structure, including insert sizes and read-filter failures, against SAMN12629502 and Norwegian controls

**Lumpfish sample for G10K-VGP reference genome** (SAMN12629502) · pass with notes · outside the cohort  
10x; genome sample; flag: PCA outlier; DNA quality note: 17% of QC sites uncalled despite read support and excess allele-imbalanced raw heterozygotes, which standard genotype filters remove

## Sampling locations

![All 64 wild fish come from two Norwegian spawning grounds 800 km apart (one site point per ground from the paper); the Canadian reference fish has a country but no coordinates.](figures/map.png)

All 64 wild fish come from two Norwegian spawning grounds 800 km apart (one site point per ground from the paper); the Canadian reference fish has a country but no coordinates.

2 of 66 samples have no coordinates and are not shown (Memorial University genome fish Atl_lmp 1, VGP reference fish fCycLum1 1). Marker size shows the number of samples at a site.

## Population structure

![PC2 partly separates spring from autumn spawners at both grounds, as the source paper found; PC1 is pulled by the single fitted Canadian fish (the genome sample, Northwest Atlantic).](figures/pca.png)

PC2 partly separates spring from autumn spawners at both grounds, as the source paper found; PC1 is pulled by the single fitted Canadian fish (the genome sample, Northwest Atlantic).

65 fitted, 0 projected, 1 not in the PCA. 21,062 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Depth and missingness

![The Norwegian fish sit at 11-27x depth and 0.13-0.18 missingness; the two Canadian fish have higher missingness despite higher depth, the pattern the reviewers flagged.](figures/qc.png)

The Norwegian fish sit at 11-27x depth and 0.13-0.18 missingness; the two Canadian fish have higher missingness despite higher depth, the pattern the reviewers flagged.

66 of 66 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Kinship

![The 2016 Norwegian pairs form one unrelated cloud, so no wild fish is pruned; the single high pair is the two Canadian fish, neither of which is a candidate.](figures/relatedness.png)

The 2016 Norwegian pairs form one unrelated cloud, so no wild fish is pruned; the single high pair is the two Canadian fish, neither of which is a candidate.

2145 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[2145 of 2145 possible pairs (TSV)](kinship.tsv) among 66 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### Norwegian coast

64 samples. Spawning females from Namdal and Sørøya, 800 km apart [P1:Methods 2.1]. P1 found no significant differentiation between localities (AMOVA, p 0.58) and divergence between spring and autumn spawners concentrated in genomic islands on three chromosomes, with most of the genome and the mitogenome undifferentiated and gene flow likely [P1:Results 3.2] [P1:Discussion 4.3]; in our panel the 2016 pairs form one kinship background ([DEC11](decisions.md#dec11)). One population with internal seasonal structure: analyses of selection or spawning time should separate spring (N22S, S21S, S22S) and autumn (N21F, S21F) spawners, and P1 reports a library-protocol axis (low-input libraries).

### Northwest Atlantic

2 samples. The two Canadian fish (Newfoundland facility stock; records in Canada) group with each other and separate strongly from all Norwegian fish (filtered KING with Norwegian fish -0.30 to -0.15; with each other 0.23, [DEC12](decisions.md#dec12)). Too few, possibly related and of captive or bred origin; one is the genome sample and the other fails QC, so the group is descriptive only.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
