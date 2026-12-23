# *Geothlypis trichas* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**11 of 25** samples in the default cohort across 2 populations. **12 of 25** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **25** |  |
| Individual WGS of this species | **12** | −13 pools, non-WGS or other species |
| Pass QC | **12** |  |
| Wild or possibly wild | **12** |  |
| Eligible for selection | **11** | −1 withheld (see below) |
| Default cohort | **11** |  |
| Strict subset (also `dna_quality = pass`) | **11** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| West | 9 | 9 | 9 | 9 | 9 |
| East | 3 | 3 | 3 | 2 | 2 |
| *Unassigned* | 13 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Common yellowthroat sample for G10K-VGP reference genome](https://www.ncbi.nlm.nih.gov/biosample/SAMN12631222/) (SAMN12631222) | East | **Reference animal** | genome individual (mapped assembly animal) | [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5), [DEC6](decisions.md#dec6) |
| [Common_yellowthroat_AZ_pool.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN43438091/) (SAMN43438091) | — | **QC failure** | pool-seq |  |
| [Common_yellowthroat_FL_pool.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN43438092/) (SAMN43438092) | — | **QC failure** | pool-seq |  |
| [Common_yellowthroat_NY_pool.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN43438094/) (SAMN43438094) | — | **QC failure** | pool-seq |  |
| [Common_yellowthroat_WI_female_pool.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN43438096/) (SAMN43438096) | — | **QC failure** | pool-seq |  |
| [Common_yellowthroat_WI_pool.bam](https://www.ncbi.nlm.nih.gov/biosample/SAMN43438095/) (SAMN43438095) | — | **QC failure** | pool-seq |  |
| [NYHIBib](https://www.ncbi.nlm.nih.gov/biosample/SAMN19678190/) (SAMN19678190) | — | **QC failure** | pool-seq |  |
| [NYHIMask](https://www.ncbi.nlm.nih.gov/biosample/SAMN19678191/) (SAMN19678191) | — | **QC failure** | pool-seq |  |
| [NYLOBib](https://www.ncbi.nlm.nih.gov/biosample/SAMN19678192/) (SAMN19678192) | — | **QC failure** | pool-seq |  |
| [NYLOMask](https://www.ncbi.nlm.nih.gov/biosample/SAMN19678193/) (SAMN19678193) | — | **QC failure** | pool-seq |  |
| [WIHIBib](https://www.ncbi.nlm.nih.gov/biosample/SAMN19678194/) (SAMN19678194) | — | **QC failure** | pool-seq |  |
| [WIHIMask](https://www.ncbi.nlm.nih.gov/biosample/SAMN19678195/) (SAMN19678195) | — | **QC failure** | pool-seq |  |
| [WILOBib](https://www.ncbi.nlm.nih.gov/biosample/SAMN19678196/) (SAMN19678196) | — | **QC failure** | pool-seq |  |
| [WILOMask](https://www.ncbi.nlm.nih.gov/biosample/SAMN19678197/) (SAMN19678197) | — | **QC failure** | pool-seq |  |

<details>
<summary>Samples in the default cohort (11)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [98N2051](https://www.ncbi.nlm.nih.gov/biosample/SAMN55383075/) (SAMN55383075) | East | pass |
| [OBY_07](https://www.ncbi.nlm.nih.gov/biosample/SAMN55383117/) (SAMN55383117) | East | pass |
| [17N01020](https://www.ncbi.nlm.nih.gov/biosample/SAMN55383022/) (SAMN55383022) | West | pass |
| [17N02625](https://www.ncbi.nlm.nih.gov/biosample/SAMN55383031/) (SAMN55383031) | West | pass |
| [17N02626](https://www.ncbi.nlm.nih.gov/biosample/SAMN55383032/) (SAMN55383032) | West | pass |
| [17N02642](https://www.ncbi.nlm.nih.gov/biosample/SAMN55383037/) (SAMN55383037) | West | pass |
| [17N02661](https://www.ncbi.nlm.nih.gov/biosample/SAMN55383039/) (SAMN55383039) | West | pass |
| [17N02809](https://www.ncbi.nlm.nih.gov/biosample/SAMN55383042/) (SAMN55383042) | West | pass |
| [17N02810](https://www.ncbi.nlm.nih.gov/biosample/SAMN55383043/) (SAMN55383043) | West | pass |
| [17N02811](https://www.ncbi.nlm.nih.gov/biosample/SAMN55383044/) (SAMN55383044) | West | pass |
| [17N02817](https://www.ncbi.nlm.nih.gov/biosample/SAMN55383046/) (SAMN55383046) | West | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 11 pass · 1 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **11 of 11** samples in the default cohort.

**Common yellowthroat sample for G10K-VGP reference genome** (SAMN12631222) · pass with notes · outside the cohort  
genome sample; 10x; flag: PCA outlier; DNA quality note: the 10x linked-read data show more allele-imbalanced heterozygotes than the conventional WGS birds, on few sites and spread across partners, a protocol effect that one 10x sample cannot calibrate

## Sampling locations

![Pools from New York, Wisconsin, Florida and Arizona fail as pool-seq; the 11 usable birds are nine western breeding birds (Alaska to California and Wyoming) and two eastern birds (Quebec, Florida).](figures/map.png)

Pools from New York, Wisconsin, Florida and Arizona fail as pool-seq; the 11 usable birds are nine western breeding birds (Alaska to California and Wyoming) and two eastern birds (Quebec, Florida).

4 of 25 samples have no coordinates and are not shown (unassigned 4). Marker size shows the number of samples at a site.

## Population structure

![PC1 (25%) separates the eastern birds, including the Wisconsin reference, from the western ones; the two Wyoming birds sit slightly toward the East. PC2 and PC3 each pick out one of the three eastern birds.](figures/pca.png)

PC1 (25%) separates the eastern birds, including the Wisconsin reference, from the western ones; the two Wyoming birds sit slightly toward the East. PC2 and PC3 each pick out one of the three eastern birds.

12 fitted, 0 projected, 13 not in the PCA. 28,422 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Eastern birds look more heterozygous (negative F) because the SNP panel was ascertained in a VCF dominated by eastern pools: compare F within East or West, not across.](figures/heterozygosity.png)

Eastern birds look more heterozygous (negative F) because the SNP panel was ascertained in a VCF dominated by eastern pools: compare F within East or West, not across.

12 of 25 samples have filtered estimates. Pipeline F is available for 12 of them.

## Depth and missingness

![Every individual bird passes depth and missingness; the 10x reference has more missingness for its depth than the others, and the pools (crosses) fail as pool-seq whatever their metrics.](figures/qc.png)

Every individual bird passes depth and missingness; the 10x reference has more missingness for its depth than the others, and the pools (crosses) fail as pool-seq whatever their metrics.

25 of 25 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### West

9 samples. Western clade of the common yellowthroat. P4 finds "the primary genetic division exists between the eastern and western clades" of polyphyletic origin, with "weaker and more clinal variation across the western migratory populations (AK, NV, AB, BC, MT, WY, NM)" [P4:Discussion]; all nine birds are listed under Region West in P5 Table S1 (direct assignment) [P5:Table S1]. Our genetics agree: within-West filtered KING median -0.045 against -0.53 East-West, and PC1 of the report PCA separates them. Residual structure: the two Wyoming birds sit slightly toward the East on PC1 and lead PC4, consistent with P4's clinal western variation; the resident western populations (CA, AZ) that P4 finds distinct are not sampled here.

### East

3 samples. Eastern clade. P4 assigns the Quebec migrant and the Florida resident to Region East [P5:Table S1]; within the East P4 separates a southeastern resident cluster (FL, AL) from northern migrants with "some admixture present in New York and Quebec" [P4:Results], so this group holds internal structure. The Wisconsin reference female (not sampled by P4) is added by extrapolation: Wisconsin lies in the range of G. t. trichas, "the most widespread eastern subspecies" [P3:Abstract], and the reference groups with the two eastern birds on PC1 of the report PCA and in filtered KING (-0.025 and -0.037 against -0.27 to -0.71 with western birds). Only three birds: eastern diversity is thinly sampled.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
