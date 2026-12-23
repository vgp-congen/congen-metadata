# *Muntiacus reevesi* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**61 of 65** samples in the default cohort across 5 populations. **63 of 65** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **65** |  |
| Individual WGS of this species | **64** | −1 pools, non-WGS or other species |
| Pass QC | **63** | −1 failed QC |
| Wild or possibly wild | **61** | −2 captive, bred line or unknown |
| Eligible for selection | **61** |  |
| Default cohort | **61** |  |
| Strict subset (also `dna_quality = pass`) | **55** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Dabieshan (DB) | 9 | 8 | 8 | 8 | 6 |
| Wannan-Jiulingshan-Wuyishan (WJW) | 27 | 27 | 27 | 27 | 23 |
| Wulingshan (WL) | 8 | 8 | 8 | 8 | 8 |
| Dabashan (BA) | 9 | 9 | 9 | 9 | 9 |
| Qinling (QL) | 9 | 9 | 9 | 9 | 9 |
| *Unassigned* | 3 | 2 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [DB-4](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047262/) (SAMN38047262) | Dabieshan (DB) | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygosity | [DEC13](decisions.md#dec13) |
| [Chinese muntjac](https://www.ncbi.nlm.nih.gov/biosample/SAMN08714475/) (SAMN08714475) | — | **Sample type** | type unknown | [DEC10](decisions.md#dec10), [DEC11](decisions.md#dec11) |
| [Chinese muntjac](https://www.ncbi.nlm.nih.gov/biosample/SAMN15339013/) (SAMN15339013) | — | **QC failure** | non-WGS: Hi-C/Chicago | [DEC5](decisions.md#dec5), [DEC6](decisions.md#dec6) |
| [Muntiacus reevesi fibroblast cell line](https://www.ncbi.nlm.nih.gov/biosample/SAMN11611988/) (SAMN11611988) | — | **Sample type** | type unknown | [DEC7](decisions.md#dec7), [DEC8](decisions.md#dec8), [DEC9](decisions.md#dec9) |

<details>
<summary>Samples in the default cohort (61)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Ba-10](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047250/) (SAMN38047250) | Dabashan (BA) | pass |
| [Ba-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047251/) (SAMN38047251) | Dabashan (BA) | pass |
| [Ba-3](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047252/) (SAMN38047252) | Dabashan (BA) | pass |
| [Ba-4](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047253/) (SAMN38047253) | Dabashan (BA) | pass |
| [Ba-5](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047254/) (SAMN38047254) | Dabashan (BA) | pass |
| [Ba-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047255/) (SAMN38047255) | Dabashan (BA) | pass |
| [Ba-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047256/) (SAMN38047256) | Dabashan (BA) | pass |
| [Ba-8](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047257/) (SAMN38047257) | Dabashan (BA) | pass |
| [Ba-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047258/) (SAMN38047258) | Dabashan (BA) | pass |
| [DB-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047259/) (SAMN38047259) | Dabieshan (DB) | pass |
| [DB-10](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047260/) (SAMN38047260) | Dabieshan (DB) | pass with notes |
| [DB-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047261/) (SAMN38047261) | Dabieshan (DB) | pass with notes |
| [DB-5](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047263/) (SAMN38047263) | Dabieshan (DB) | pass |
| [DB-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047264/) (SAMN38047264) | Dabieshan (DB) | pass |
| [DB-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047265/) (SAMN38047265) | Dabieshan (DB) | pass |
| [DB-8](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047266/) (SAMN38047266) | Dabieshan (DB) | pass |
| [DB-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047267/) (SAMN38047267) | Dabieshan (DB) | pass |
| [Qin-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047278/) (SAMN38047278) | Qinling (QL) | pass |
| [Qin-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047279/) (SAMN38047279) | Qinling (QL) | pass |
| [Qin-3](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047280/) (SAMN38047280) | Qinling (QL) | pass |
| [Qin-4](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047281/) (SAMN38047281) | Qinling (QL) | pass |
| [Qin-5](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047282/) (SAMN38047282) | Qinling (QL) | pass |
| [Qin-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047283/) (SAMN38047283) | Qinling (QL) | pass |
| [Qin-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047284/) (SAMN38047284) | Qinling (QL) | pass |
| [Qin-8](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047285/) (SAMN38047285) | Qinling (QL) | pass |
| [Qin-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047286/) (SAMN38047286) | Qinling (QL) | pass |
| [J-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047268/) (SAMN38047268) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [J-10](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047269/) (SAMN38047269) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [J-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047270/) (SAMN38047270) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [J-3](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047271/) (SAMN38047271) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [J-4](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047272/) (SAMN38047272) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [J-5](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047273/) (SAMN38047273) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [J-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047274/) (SAMN38047274) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [J-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047275/) (SAMN38047275) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [J-8](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047276/) (SAMN38047276) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [J-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047277/) (SAMN38047277) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [WN-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047295/) (SAMN38047295) | Wannan-Jiulingshan-Wuyishan (WJW) | pass with notes |
| [WN-10](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047296/) (SAMN38047296) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [WN-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047297/) (SAMN38047297) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [WN-3](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047298/) (SAMN38047298) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [WN-5](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047299/) (SAMN38047299) | Wannan-Jiulingshan-Wuyishan (WJW) | pass with notes |
| [WN-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047300/) (SAMN38047300) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [WN-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047301/) (SAMN38047301) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [WN-8](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047302/) (SAMN38047302) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [WN-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047303/) (SAMN38047303) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [WY-10](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047304/) (SAMN38047304) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [WY-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047305/) (SAMN38047305) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [WY-4](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047306/) (SAMN38047306) | Wannan-Jiulingshan-Wuyishan (WJW) | pass with notes |
| [WY-5](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047307/) (SAMN38047307) | Wannan-Jiulingshan-Wuyishan (WJW) | pass with notes |
| [WY-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047308/) (SAMN38047308) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [WY-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047309/) (SAMN38047309) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [WY-8](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047310/) (SAMN38047310) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [WY-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047311/) (SAMN38047311) | Wannan-Jiulingshan-Wuyishan (WJW) | pass |
| [WL-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047287/) (SAMN38047287) | Wulingshan (WL) | pass |
| [WL-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047288/) (SAMN38047288) | Wulingshan (WL) | pass |
| [WL-3](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047289/) (SAMN38047289) | Wulingshan (WL) | pass |
| [WL-4](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047290/) (SAMN38047290) | Wulingshan (WL) | pass |
| [WL-5](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047291/) (SAMN38047291) | Wulingshan (WL) | pass |
| [WL-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047292/) (SAMN38047292) | Wulingshan (WL) | pass |
| [WL-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047293/) (SAMN38047293) | Wulingshan (WL) | pass |
| [WL-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047294/) (SAMN38047294) | Wulingshan (WL) | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 55 pass · 8 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **55 of 61** samples in the default cohort.

**Chinese muntjac** (SAMN08714475) · pass with notes · outside the cohort  
mate pair; DNA quality note: shallow mate-pair data (median genotype depth 6) give about a third of the usual filtered calls, and long homozygous segments, not dropout, give its high F

**DB-10** (SAMN38047260) · pass with notes · in the default cohort  
DNA quality note: raw calls show excess allele-imbalanced heterozygotes and stray reads at homozygous calls, with raised missingness and fewer proper pairs, and standard filters remove most

**DB-2** (SAMN38047261) · pass with notes · in the default cohort  
DNA quality note: raw calls show excess allele-imbalanced heterozygotes and stray reads at homozygous calls, with raised missingness and fewer proper pairs, and standard filters remove most

**Muntiacus reevesi fibroblast cell line** (SAMN11611988) · pass with notes · outside the cohort  
10x; flag: DNA from cultured cells; DNA quality note: long homozygous segments, including whole chromosomes, give filtered F 0.62, which inbreeding fits, though loss of heterozygosity in culture is not excluded

**WN-1** (SAMN38047295) · pass with notes · in the default cohort  
DNA quality note: other-allele reads at homozygous calls rise with population allele frequency (slope about ten times the project median), while heterozygosity and kinship are ordinary

**WN-5** (SAMN38047299) · pass with notes · in the default cohort  
DNA quality note: raw calls show excess allele-imbalanced heterozygotes and stray reads at homozygous calls, with raised missingness and fewer proper pairs, and standard filters remove most

**WY-4** (SAMN38047306) · pass with notes · in the default cohort  
DNA quality note: raw calls show excess allele-imbalanced heterozygotes and stray reads at homozygous calls, with raised missingness and fewer proper pairs, and standard filters remove most

**WY-5** (SAMN38047307) · pass with notes · in the default cohort  
DNA quality note: raw calls show excess allele-imbalanced heterozygotes and stray reads at homozygous calls, with raised missingness and fewer proper pairs, and standard filters remove most

## Sampling locations

![Sampling points of the 62 wild animals, coloured by the five populations of the source paper; WL-1 and WN-1 have no point because their coordinates conflict with their population labels.](figures/map.png)

Sampling points of the 62 wild animals, coloured by the five populations of the source paper; WL-1 and WN-1 have no point because their coordinates conflict with their population labels.

5 of 65 samples have no coordinates and are not shown (unassigned 3, Wannan-Jiulingshan-Wuyishan (WJW) 1, Wulingshan (WL) 1). Marker size shows the number of samples at a site.

## Population structure

![PC1 separates the eastern (Dabieshan, WJW) from the western (Wulingshan, Dabashan, Qinling) lineage; PC2 is driven by the two inbred non-project samples; PC3 and PC4 split Wulingshan from Qinling and Dabieshan from WJW.](figures/pca.png)

PC1 separates the eastern (Dabieshan, WJW) from the western (Wulingshan, Dabashan, Qinling) lineage; PC2 is driven by the two inbred non-project samples; PC3 and PC4 split Wulingshan from Qinling and Dabieshan from WJW.

63 fitted, 0 projected, 2 not in the PCA. 54,206 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Depth and missingness

![Depth against missingness: every sample passes the fixed criteria; DB-4 fails by judgement and five samples with raised missingness carry DNA quality notes.](figures/qc.png)

Depth against missingness: every sample passes the fixed criteria; DB-4 fails by judgement and five samples with raised missingness carry DNA quality notes.

65 of 65 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F against depth: wild samples cluster at F 0-0.17 by population; the two inbred non-project samples stand at about 0.5-0.6 and DB-4 below zero from excess heterozygotes.](figures/heterozygosity.png)

Filtered F against depth: wild samples cluster at F 0-0.17 by population; the two inbred non-project samples stand at about 0.5-0.6 and DB-4 below zero from excess heterozygotes.

64 of 65 samples have filtered estimates. Pipeline F is available for 64 of them.

## Populations

### Dabieshan (DB)

9 samples. Eastern lineage population "DB" of the source paper, which places DB and WJW in the eastern lineage [D1:abstract]; the nine Dabieshan samples form their own cluster on the second axis of the pipeline PCA and have within-population kinship near zero (median filtered KING -0.025) but KING about -0.075 with the WJW samples. Includes DB-4, which fails QC.

### Wannan-Jiulingshan-Wuyishan (WJW)

27 samples. Eastern lineage population "WJW" of the source paper [D1:abstract]; reading WJW as the Wannan, Jiulingshan and Wuyishan samples is our inference from the acronym and the genetics: the 27 samples form one cluster in the pipeline PCA and KING between these sites (medians -0.030 to -0.046) is as high as within them (-0.015 to -0.039). Spans about 600 km of south-eastern China with no internal break. WN-1 belongs here by its population label and genotypes although its record coordinates conflict.

### Wulingshan (WL)

8 samples. Western lineage population "WL" of the source paper [D1:abstract]; a distinct cluster on the third pipeline PCA axis with internal structure (WL-1, WL-5 and WL-7 at its extreme; within-population KING median -0.075). WL-1 belongs here by label and genotypes although its record coordinates conflict.

### Dabashan (BA)

9 samples. Western lineage population "BA" of the source paper [D1:abstract], which also analyses Qinling and Dabashan together ("the QL-BA population") for local adaptation; the nine samples form their own cluster on the fourth pipeline PCA axis, closest to Qinling (KING with Qinling median -0.082, within Dabashan -0.022).

### Qinling (QL)

9 samples. Western lineage population "QL" of the source paper [D1:abstract]; a distinct cluster on the third and fourth pipeline PCA axes, closest to Dabashan. Qin-5 and Qin-7 are recorded as more distant relatives.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
