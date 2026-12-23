# *Rhinolophus affinis* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**22 of 24** samples in the default cohort across 3 populations. **22 of 24** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **24** |  |
| Individual WGS of this species | **24** |  |
| Pass QC | **22** | −2 failed QC |
| Wild or possibly wild | **22** |  |
| Eligible for selection | **22** |  |
| Default cohort | **22** |  |
| Strict subset (also `dna_quality = pass`) | **22** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| R. a. himalayanus | 15 | 13 | 13 | 13 | 13 |
| R. a. hainanus | 5 | 5 | 5 | 5 | 5 |
| R. a. macrurus | 4 | 4 | 4 | 4 | 4 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Rhinolophus_affinis-S4](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257755/) (SAMN41257755) | R. a. himalayanus | **QC failure** | duplicate of SAMN19821493 | [DEC2](decisions.md#dec2) |
| [Rhinolophus_affinis-S5](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257756/) (SAMN41257756) | R. a. himalayanus | **QC failure** | duplicate of SAMN19821494 | [DEC3](decisions.md#dec3) |

<details>
<summary>Samples in the default cohort (22)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Rhinolophus_affinis-S10](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257761/) (SAMN41257761) | R. a. hainanus | pass |
| [Rhinolophus_affinis-S6](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257757/) (SAMN41257757) | R. a. hainanus | pass |
| [Rhinolophus_affinis-S7](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257758/) (SAMN41257758) | R. a. hainanus | pass |
| [Rhinolophus_affinis-S8](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257759/) (SAMN41257759) | R. a. hainanus | pass |
| [Rhinolophus_affinis-S9](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257760/) (SAMN41257760) | R. a. hainanus | pass |
| [190116](https://www.ncbi.nlm.nih.gov/biosample/SAMN19821493/) (SAMN19821493) | R. a. himalayanus | pass |
| [190117](https://www.ncbi.nlm.nih.gov/biosample/SAMN19821494/) (SAMN19821494) | R. a. himalayanus | pass |
| [Rhinolophus_affinis-S1](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257752/) (SAMN41257752) | R. a. himalayanus | pass |
| [Rhinolophus_affinis-S13](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257764/) (SAMN41257764) | R. a. himalayanus | pass |
| [Rhinolophus_affinis-S14](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257765/) (SAMN41257765) | R. a. himalayanus | pass |
| [Rhinolophus_affinis-S17](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257768/) (SAMN41257768) | R. a. himalayanus | pass |
| [Rhinolophus_affinis-S18](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257769/) (SAMN41257769) | R. a. himalayanus | pass |
| [Rhinolophus_affinis-S19](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257770/) (SAMN41257770) | R. a. himalayanus | pass |
| [Rhinolophus_affinis-S2](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257753/) (SAMN41257753) | R. a. himalayanus | pass |
| [Rhinolophus_affinis-S20](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257771/) (SAMN41257771) | R. a. himalayanus | pass |
| [Rhinolophus_affinis-S21](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257772/) (SAMN41257772) | R. a. himalayanus | pass |
| [Rhinolophus_affinis-S3](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257754/) (SAMN41257754) | R. a. himalayanus | pass |
| [snnu_ganglab_R.affinis](https://www.ncbi.nlm.nih.gov/biosample/SAMN36405434/) (SAMN36405434) | R. a. himalayanus | pass |
| [Rhinolophus_affinis-S11](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257762/) (SAMN41257762) | R. a. macrurus | pass |
| [Rhinolophus_affinis-S12](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257763/) (SAMN41257763) | R. a. macrurus | pass |
| [Rhinolophus_affinis-S15](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257766/) (SAMN41257766) | R. a. macrurus | pass |
| [Rhinolophus_affinis-S16](https://www.ncbi.nlm.nih.gov/biosample/SAMN41257767/) (SAMN41257767) | R. a. macrurus | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 22 pass.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **22 of 22** samples in the default cohort.

## Sampling locations

![Three subspecies in China: R. a. himalayanus in Anhui and Yunnan (most resequenced bats lack a published site and show only under China), R. a. macrurus with no site below country, R. a. hainanus on Hainan; one point, the Yunnan capture cave of P1's genome bat.](figures/map.png)

Three subspecies in China: R. a. himalayanus in Anhui and Yunnan (most resequenced bats lack a published site and show only under China), R. a. macrurus with no site below country, R. a. hainanus on Hainan; one point, the Yunnan capture cave of P1's genome bat.

23 of 24 samples have no coordinates and are not shown (R. a. himalayanus 14, R. a. hainanus 5, R. a. macrurus 4). Marker size shows the number of samples at a site.

## Population structure

![PC1 (41%) separates himalayanus from the macrurus and hainanus bats and PC2 (11%) separates hainanus from macrurus, as in P1; PC3 (4%) splits the himalayanus bats of the Anhui area from those of Yunnan. All 22 fitted bats are the default cohort, so this is the structure users must model.](figures/pca.png)

PC1 (41%) separates himalayanus from the macrurus and hainanus bats and PC2 (11%) separates hainanus from macrurus, as in P1; PC3 (4%) splits the himalayanus bats of the Anhui area from those of Yunnan. All 22 fitted bats are the default cohort, so this is the structure users must model.

22 fitted, 0 projected, 2 not in the PCA. 50,488 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Only two pairs stand out, both at KING 0.50 with no opposite homozygotes: the S4 and S5 re-deposits of 190116 and 190117, which are dropped as duplicates. Every other pair is unrelated; pairs between subspecies fall far below zero.](figures/relatedness.png)

Only two pairs stand out, both at KING 0.50 with no opposite homozygotes: the S4 and S5 re-deposits of 190116 and 190117, which are dropped as duplicates. Every other pair is unrelated; pairs between subspecies fall far below zero.

276 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[276 of 276 possible pairs (TSV)](kinship.tsv) among 24 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Filtered F separates subspecies, not good and bad samples: hainanus bats sit near 0.51 because their island population is less diverse than the cohort average, the others near 0.30, at similar depths (11-20x).](figures/heterozygosity.png)

Filtered F separates subspecies, not good and bad samples: hainanus bats sit near 0.51 because their island population is less diverse than the cohort average, the others near 0.30, at similar depths (11-20x).

24 of 24 samples have filtered estimates. Pipeline F is available for 24 of them.

## Populations

### R. a. himalayanus

15 samples. P1's mainland subspecies sampled in Yunnan and eastern China (12 resequenced bats) [P1:Table S1] [P1:Figure 1A], plus P2's Anhui bats (the same animals as rows 4-5) [P2:Table 1] and P1's Yunnan genome bat, which P1 does not assign but which groups genetically with these bats and comes from inside P1's mapped himalayanus range. P1 dates its split from the macrurus-hainanus lineage to 0.7-0.9 Ma and finds K=2 separates it from the other two [P1:Population diversities]. In our data the group is one cluster (filtered KING -0.08 to 0.00 within; -0.93 median with macrurus, -1.64 with hainanus) with mild residual east-west structure: Anhui-area bats (S1-S5, S13, S14, 190116, 190117) against Yunnan-area bats (S17-S21 and the genome bat), KING about -0.06 between and -0.01 to -0.02 within; treat as isolation by distance within one population (calls.md, Populations). Two members are duplicate copies that fail QC (SAMN41257755, SAMN41257756).

### R. a. hainanus

5 samples. P1's island-endemic subspecies of Hainan, five bats (Table S1 rows 6-10) [P1:Table S1], diverged from macrurus about 0.3 Ma and bottlenecked, with lower heterozygosity [P1:Population diversities]. In our data a tight, low-diversity cluster (filtered F 0.50-0.52 against cohort frequencies; KING -0.66 with macrurus, -1.64 with himalayanus), no relatives within it.

### R. a. macrurus

4 samples. P1's southern mainland subspecies, four bats (Table S1 rows 11, 12, 15, 16) [P1:Table S1], sister to hainanus [P1:Population diversities]. In our data a distinct cluster (KING -0.66 with hainanus, -0.93 with himalayanus), closest of the three to the Guangxi-derived reference (homozygous-ALT rate 0.06). Only four bats; within-group KING -0.06 to -0.01.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
