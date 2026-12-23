# *Ovis canadensis* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**6 of 17** samples in the default cohort across 2 populations. **11 of 17** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **17** |  |
| Individual WGS of this species | **11** | −6 pools, non-WGS or other species |
| Pass QC | **11** |  |
| Wild or possibly wild | **6** | −5 captive, bred line or unknown |
| Eligible for selection | **6** |  |
| Default cohort | **6** |  |
| Strict subset (also `dna_quality = pass`) | **6** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Rocky Mountain bighorn | 15 | 9 | 6 | 6 | 6 |
| Desert bighorn | 2 | 2 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [OviCan_1_DISCOVAR](https://www.ncbi.nlm.nih.gov/biosample/SAMN07678102/) (SAMN07678102) | Desert bighorn | **Sample type** | type unknown | [DEC7](decisions.md#dec7) |
| [Sample2891](https://www.ncbi.nlm.nih.gov/biosample/SAMN37320017/) (SAMN37320017) | Desert bighorn | **Sample type** | type unknown | [DEC8](decisions.md#dec8) |
| [NT](https://www.ncbi.nlm.nih.gov/biosample/SAMN03387930/) (SAMN03387930) | Rocky Mountain bighorn | **QC failure** | pool-seq |  |
| [OCAN_OCAN1](https://www.ncbi.nlm.nih.gov/biosample/SAMN01000746/) (SAMN01000746) | Rocky Mountain bighorn | **Sample type** | type unknown |  |
| [OCAN_OCAN2](https://www.ncbi.nlm.nih.gov/biosample/SAMN01000748/) (SAMN01000748) | Rocky Mountain bighorn | **Sample type** | type unknown |  |
| [OCAN_OCAN3](https://www.ncbi.nlm.nih.gov/biosample/SAMN01000747/) (SAMN01000747) | Rocky Mountain bighorn | **Sample type** | type unknown |  |
| [SRCR](https://www.ncbi.nlm.nih.gov/biosample/SAMN03387929/) (SAMN03387929) | Rocky Mountain bighorn | **QC failure** | pool-seq |  |
| [SRGD](https://www.ncbi.nlm.nih.gov/biosample/SAMN03387928/) (SAMN03387928) | Rocky Mountain bighorn | **QC failure** | pool-seq |  |
| [ST](https://www.ncbi.nlm.nih.gov/biosample/SAMN03387931/) (SAMN03387931) | Rocky Mountain bighorn | **QC failure** | pool-seq |  |
| [WBN](https://www.ncbi.nlm.nih.gov/biosample/SAMN03387932/) (SAMN03387932) | Rocky Mountain bighorn | **QC failure** | pool-seq |  |
| [WBO](https://www.ncbi.nlm.nih.gov/biosample/SAMN03387933/) (SAMN03387933) | Rocky Mountain bighorn | **QC failure** | pool-seq |  |

<details>
<summary>Samples in the default cohort (6)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [bighorn1](https://www.ncbi.nlm.nih.gov/biosample/SAMN21500164/) (SAMN21500164) | Rocky Mountain bighorn | pass |
| [bighorn11](https://www.ncbi.nlm.nih.gov/biosample/SAMN21500165/) (SAMN21500165) | Rocky Mountain bighorn | pass |
| [bighorn2](https://www.ncbi.nlm.nih.gov/biosample/SAMN21500166/) (SAMN21500166) | Rocky Mountain bighorn | pass |
| [bighorn3](https://www.ncbi.nlm.nih.gov/biosample/SAMN21500167/) (SAMN21500167) | Rocky Mountain bighorn | pass |
| [bighorn4](https://www.ncbi.nlm.nih.gov/biosample/SAMN21500168/) (SAMN21500168) | Rocky Mountain bighorn | pass |
| [bighorn5](https://www.ncbi.nlm.nih.gov/biosample/SAMN21500169/) (SAMN21500169) | Rocky Mountain bighorn | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 7 pass · 4 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **6 of 6** samples in the default cohort.

**OCAN_OCAN1** (SAMN01000746) · pass with notes · outside the cohort  
DNA quality note: heterozygote allele balance at typical depth is broader and skewed toward the reference allele compared with the PRJNA764308 bighorns, as in all three 2012 ISGC libraries (about 10x, 100-bp reads), while homozygote other-allele reads are ordinary

**OCAN_OCAN2** (SAMN01000748) · pass with notes · outside the cohort  
DNA quality note: heterozygote allele balance at typical depth is broader and skewed toward the reference allele compared with the PRJNA764308 bighorns, as in all three 2012 ISGC libraries (about 10x, 100-bp reads), while homozygote other-allele reads are ordinary

**OCAN_OCAN3** (SAMN01000747) · pass with notes · outside the cohort  
DNA quality note: heterozygote allele balance at typical depth is broader and skewed toward the reference allele compared with the PRJNA764308 bighorns, as in all three 2012 ISGC libraries (about 10x, 100-bp reads), while homozygote other-allele reads are ordinary

**OviCan_1_DISCOVAR** (SAMN07678102) · pass with notes · outside the cohort  
subspecies given by source paper: cremnobates (Peninsular bighorn sheep); DNA quality note: heterozygote allele balance is broader than in the other individually sequenced bighorns at similar or higher depth (2x250 PCR-free library), while homozygote other-allele reads are ordinary

## Population structure

![PC1 separates the two desert bighorns from the Rocky Mountain animals; PC2 separates the ISGC animals and bighorn11 from the other five Chen et al. bighorns, so the default cohort samples more than one herd but mostly one.](figures/pca.png)

PC1 separates the two desert bighorns from the Rocky Mountain animals; PC2 separates the ISGC animals and bighorn11 from the other five Chen et al. bighorns, so the default cohort samples more than one herd but mostly one.

11 fitted, 0 projected, 6 not in the PCA. 48,465 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Two weaker ties link bighorn4 to bighorn2 and bighorn3, well above the background of the other Chen et al. pairs; neither is first-degree, so all six stay in the default cohort.](figures/relatedness.png)

Two weaker ties link bighorn4 to bighorn2 and bighorn3, well above the background of the other Chen et al. pairs; neither is first-degree, so all six stay in the default cohort.

55 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 1 within-population pairs with KING below -0.5 are drawn at -0.5.

[55 of 55 possible pairs (TSV)](kinship.tsv) among 11 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Filtered F is near zero for five Chen et al. bighorns and higher for bighorn11, the ISGC animals and the desert bighorns, reflecting distance from the Montana-dominated allele frequencies rather than DNA quality; all are 9-25x.](figures/heterozygosity.png)

Filtered F is near zero for five Chen et al. bighorns and higher for bighorn11, the ISGC animals and the desert bighorns, reflecting distance from the Montana-dominated allele frequencies rather than DNA quality; all are 9-25x.

11 of 17 samples have filtered estimates.

## Sampling locations

![Only the six Chen et al. bighorns have coordinates, one point shared by all six in western Montana; the pools have site names only and the others have no recorded origin.](figures/map.png)

Only the six Chen et al. bighorns have coordinates, one point shared by all six in western Montana; the pools have site names only and the others have no recorded origin.

11 of 17 samples have no coordinates and are not shown. Marker size shows the number of samples at a site.

## Populations

### Rocky Mountain bighorn

15 samples. Major structure: PC1 of the report PCA (21% of variance) separates the two desert bighorns from all other individually genotyped animals, which group together (pca/pca.tsv). The six Montana-point bighorns of P1 and the three ISGC animals fall on this side; the six PRJNA277231 pools are assigned from their source study, which resequenced "wild Rocky Mountain bighorn sheep" from Montana and Wyoming herds [D1:abstract], and are not in the PCA. Residual structure that matters for analysis: herds are strongly differentiated; PC2 (13%) separates SAMN01000746, SAMN01000748 and SAMN21500165 from the other five P1 animals, and PC4 sets SAMN01000747 apart. Filtered KING between these subgroups is -0.17 to -0.34, against about 0 within the five P1 animals. The ISGC animals have no recorded origin, so their membership rests on genetics alone.

### Desert bighorn

2 samples. Both carry desert bighorn subspecies names, O. c. nelsoni in the record of SAMN37320017 and O. c. cremnobates for SAMN07678102 in its source study [P2:Supplementary Table 1], and both sit far from the Rocky Mountain group on PC1 of the report PCA (pca/pca.tsv). Limitations: only two animals, separated from each other on PC3, so structure within the desert lineage is unresolved; neither has a known origin.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
