# *Lycaon pictus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**17 of 28** samples in the default cohort across 3 populations. **27 of 28** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **28** |  |
| Individual WGS of this species | **28** |  |
| Pass QC | **27** | −1 failed QC |
| Wild or possibly wild | **24** | −3 captive, bred line or unknown |
| Eligible for selection | **22** | −2 withheld (see below) |
| Default cohort | **17** | −5 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **14** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| MTP managed metapopulation (South Africa) | 10 | 9 | 9 | 5 | 5 |
| Free-roaming (FRM), northern South Africa and southern Zimbabwe | 10 | 10 | 10 | 8 | 8 |
| Kruger National Park (KNP) | 1 | 1 | 1 | 1 | 1 |
| *Unassigned* | 7 | 7 | 4 | 3 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [FRM01](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885749/) (SAMN50885749) | Free-roaming (FRM), northern South Africa and southern Zimbabwe | **Relatedness** | Close relative of FRM03 (high confidence). FRM03 was kept |  |
| [FRM02](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885750/) (SAMN50885750) | Free-roaming (FRM), northern South Africa and southern Zimbabwe | **Relatedness** | Close relative of FRM03 (high confidence). FRM03 was kept |  |
| [MTP03](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885741/) (SAMN50885741) | MTP managed metapopulation (South Africa) | **Relatedness** | Close relative of MTP05 (high confidence) via SAMN50885741/SAMN50885742. MTP05 was kept |  |
| [MTP04](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885742/) (SAMN50885742) | MTP managed metapopulation (South Africa) | **QC failure** | duplicate of SAMN50885743 | [DEC7](decisions.md#dec7) |
| [MTP07](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885745/) (SAMN50885745) | MTP managed metapopulation (South Africa) | **DNA quality** | flag: DNA quality concern (broadened heterozygote allele balance and raised allele-balance shift). Check for a second genome with read-level allele fractions at homozygous sites against batch peers | [DEC6](decisions.md#dec6) |
| [MTP08](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885746/) (SAMN50885746) | MTP managed metapopulation (South Africa) | **Relatedness** | Possible relative of MTP05 (low confidence) via SAMN50885742/SAMN50885746. MTP05 was kept |  |
| [MTP10](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885748/) (SAMN50885748) | MTP managed metapopulation (South Africa) | **Relatedness** | Close relative of MTP01 (high confidence). MTP01 was kept |  |
| [Eureka](https://www.ncbi.nlm.nih.gov/biosample/SAMN09917480/) (SAMN09917480) | — | **Sample type** | type captive | [DEC1](decisions.md#dec1), [DEC16](decisions.md#dec16), [DEC18](decisions.md#dec18) |
| [LPIC000001](https://www.ncbi.nlm.nih.gov/biosample/SAMN19522958/) (SAMN19522958) | — | **Sample type** | type captive (possible) |  |
| [LPIC000002](https://www.ncbi.nlm.nih.gov/biosample/SAMN19522959/) (SAMN19522959) | — | **Sample type** | type captive (possible) |  |
| [Sister 2](https://www.ncbi.nlm.nih.gov/biosample/SAMN09917479/) (SAMN09917479) | — | **DNA quality** | flag: DNA quality concern (excess private low allele-fraction transversion heterozygotes). Check in the BAM whether the ALT reads at these sites come from 10x barcode or read-start artefacts before use | [DEC1](decisions.md#dec1), [DEC4](decisions.md#dec4) |

<details>
<summary>Samples in the default cohort (17)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [FRM03](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885751/) (SAMN50885751) | Free-roaming (FRM), northern South Africa and southern Zimbabwe | pass |
| [FRM04](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885752/) (SAMN50885752) | Free-roaming (FRM), northern South Africa and southern Zimbabwe | pass |
| [FRM05](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885753/) (SAMN50885753) | Free-roaming (FRM), northern South Africa and southern Zimbabwe | pass |
| [FRM06](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885754/) (SAMN50885754) | Free-roaming (FRM), northern South Africa and southern Zimbabwe | pass |
| [FRM07](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885755/) (SAMN50885755) | Free-roaming (FRM), northern South Africa and southern Zimbabwe | pass |
| [FRM08](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885756/) (SAMN50885756) | Free-roaming (FRM), northern South Africa and southern Zimbabwe | pass |
| [FRM09](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885757/) (SAMN50885757) | Free-roaming (FRM), northern South Africa and southern Zimbabwe | pass |
| [FRM10](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885758/) (SAMN50885758) | Free-roaming (FRM), northern South Africa and southern Zimbabwe | pass |
| [RKW481_SF5](https://www.ncbi.nlm.nih.gov/biosample/SAMN09924608/) (SAMN09924608) | Kruger National Park (KNP) | pass |
| [MTP01](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885739/) (SAMN50885739) | MTP managed metapopulation (South Africa) | pass |
| [MTP02](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885740/) (SAMN50885740) | MTP managed metapopulation (South Africa) | pass |
| [MTP05](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885743/) (SAMN50885743) | MTP managed metapopulation (South Africa) | pass |
| [MTP06](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885744/) (SAMN50885744) | MTP managed metapopulation (South Africa) | pass |
| [MTP09](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885747/) (SAMN50885747) | MTP managed metapopulation (South Africa) | pass |
| [Kenya (WDF20)](https://www.ncbi.nlm.nih.gov/biosample/SAMN04312209/) (SAMN04312209) | — | pass with notes |
| [Sister 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN09917439/) (SAMN09917439) | — | pass with notes |
| [South Africa (Ananku)](https://www.ncbi.nlm.nih.gov/biosample/SAMN04312208/) (SAMN04312208) | — | pass with notes |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 21 pass · 4 pass with notes · 2 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **14 of 17** samples in the default cohort.

**Eureka** (SAMN09917480) · pass with notes · outside the cohort  
captive facility; 10x; DNA quality note: shares the 10x libraries' excess of private, allele-imbalanced heterozygotes (811 private transversion heterozygotes against at most 182 in non-10x libraries) and an allele-balance shift near Sister 2's, and its heterozygosity, the cohort's highest, falls to ordinary without the 10x-private sites; flag: anomalous pattern in QC review (missingness high for depth)

**Kenya (WDF20)** (SAMN04312209) · pass with notes · in the default cohort  
DNA quality note: read depths are counted in pairs at many sites, so effective depth is below nominal, and heterozygotes are under-called at above-median depth (same-site heterozygosity against a deep control 0.95 at DP 8-9, 0.60 at DP 18-30), and the raised missingness is coverage dropout; flag: anomalous pattern in QC review (missingness high for depth)

**MTP07** (SAMN50885745) · pass with concern · outside the cohort  
reintroduced population (managed metapopulation, South African private reserves); flag: DNA quality concern (broadened heterozygote allele balance and raised allele-balance shift). Check for a second genome with read-level allele fractions at homozygous sites against batch peers

**Sister 1** (SAMN09917439) · pass with notes · in the default cohort  
10x; DNA quality note: shares the 10x libraries' excess of private, allele-imbalanced heterozygotes at a lower level than Sister 2 (499 private transversion heterozygotes against at most 182 in non-10x libraries), with ordinary heterozygosity, allele-balance shift and kinship; flag: anomalous pattern in QC review (missingness high for depth)

**Sister 2** (SAMN09917479) · pass with concern · outside the cohort  
10x; flag: DNA quality concern (excess private low allele-fraction transversion heterozygotes). Check in the BAM whether the ALT reads at these sites come from 10x barcode or read-start artefacts before use; flag: anomalous pattern in QC review (missingness high for depth)

**South Africa (Ananku)** (SAMN04312208) · pass with notes · in the default cohort  
reintroduced population (Hluhluwe-Imfolozi Park); DNA quality note: heterozygotes are under-called at above-median depth (same-site heterozygosity against a deep control 0.95 at DP 8-9, 0.67 at DP 13-17), so heterozygosity and F depend on the depth filter, and the raised missingness is coverage dropout; flag: anomalous pattern in QC review (missingness high for depth)

## Kinship

![Filtered KING against IBS0: one same-genome MTP pair (KING 0.47, IBS0 0), first-degree pairs at 0.21-0.31 including the documented Hwange sisters, and the low-depth (6-8x) PRJNA1313134 pairs whose weaker ties drive most exclusions from the default set.](figures/relatedness.png)

Filtered KING against IBS0: one same-genome MTP pair (KING 0.47, IBS0 0), first-degree pairs at 0.21-0.31 including the documented Hwange sisters, and the low-depth (6-8x) PRJNA1313134 pairs whose weaker ties drive most exclusions from the default set.

378 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 7 measured samples are assigned to no population; their pairs are shown separately.

[378 of 378 possible pairs (TSV)](kinship.tsv) among 28 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Population structure

![Report PCA of passing animals: PC1 separates the Zimbabwean free-roaming cluster and PC2 the managed metapopulation; PC3 reflects single families. Unassigned animals (grey) are the Hwange sister, the Kruger female, the US centre animal and the two Rennes-collection animals; hollow points are relatives projected onto the fit.](figures/pca.png)

Report PCA of passing animals: PC1 separates the Zimbabwean free-roaming cluster and PC2 the managed metapopulation; PC3 reflects single families. Unassigned animals (grey) are the Hwange sister, the Kruger female, the US centre animal and the two Rennes-collection animals; hollow points are relatives projected onto the fit.

20 fitted, 5 projected, 3 not in the PCA. 41,343 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Depth and missingness

![Depth against missingness: the two 2016 HiSeq 2500 genomes fail on missingness for their depth; the three 10x genomes have similar missingness at 21-49x but pass because missingness reasons do not count for linked reads.](figures/qc.png)

Depth against missingness: the two 2016 HiSeq 2500 genomes fail on missingness for their depth; the three 10x genomes have similar missingness at 21-49x but pass because missingness reasons do not count for linked reads.

28 of 28 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F against median genotype depth, with pipeline F beside it: Sister 2 (10x) has strongly negative pipeline F from excess low allele-fraction heterozygotes that filtering mostly removes; the 6-8x PRJNA1313134 samples have few retained genotypes.](figures/heterozygosity.png)

Filtered F against median genotype depth, with pipeline F beside it: Sister 2 (10x) has strongly negative pipeline F from excess low allele-fraction heterozygotes that filtering mostly removes; the 6-8x PRJNA1313134 samples have few retained genotypes.

28 of 28 samples have filtered estimates. Pipeline F is available for 28 of them.

## Populations

### MTP managed metapopulation (South Africa)

10 samples. The study's managed metapopulation in private reserves, founded by reintroductions [P5:Introduction]; P5 found MTP individuals "formed a distinct cluster" in its IBS tree [P5:Results]. Here filtered KING within MTP is -0.08 to +0.05 for unrelated pairs and negative against all FRM samples (kinship/pairs_stats.tsv). Contains one same-genome pair (SAMN50885742, SAMN50885743) and a first-degree family. P5 treats MTP as one of its three populations (best K = 3; FST 0.055 against KNP) [P5:Results]. Residual structure: the first-degree families MTP01-MTP10 and MTP03-MTP05-MTP08 drive PC3 and PC4 of the report PCA, and MTP01 and MTP10 sit near FRM01-FRM03 on PC1 and PC2 (pca/pca.tsv). [DEC17](decisions.md#dec17).

### Free-roaming (FRM), northern South Africa and southern Zimbabwe

10 samples. P5's free-roaming population, "persisting outside protected areas" [P5:Introduction], sampled "in Waterberg and Limpopo (South Africa) and in the Savé Valley Conservancy (Zimbabwe)"; the southern Zimbabwe population "serves as the source of natural dispersers entering South Africa" [P5:Methods], and P5 analyses FRM as one of three populations (best K = 3; FST 0.075 against KNP) [P5:Results]. P5 names these animals FRM1-FRM10 directly (record titles FRM01-FRM10). Residual structure: FRM04-FRM10 form a drifted cluster with raised background kinship (KING about -0.01 to +0.09 between untied pairs) that PC1 separates; FRM04 is recorded in South Africa but sits in this cluster. FRM01-FRM03 are one first-degree family, about as far from the cluster (median KING -0.092) as from MTP (-0.069) (kinship/pairs_stats.tsv); one family cannot show whether the South African free-roaming dogs differ as a population, so they are not split off. Their record dates (2020-2021) and EWT field numbers sit outside P5's FRM sampling period and beside the MTP series, which leaves their place uncertain ([DEC13](decisions.md#dec13)). [DEC17](decisions.md#dec17).

### Kruger National Park (KNP)

1 samples. The female belonged to the Skukuza pack in Kruger National Park [P3:Methods]. P5 treats KNP, "the fenced and demographically stochastic population in Kruger National Park", as one of three populations with its own genetic signature (FST 0.055 against MTP, 0.075 against FRM) [P5:Introduction] [P5:Results]. Assigned from her provenance, not by P5, whose Kruger genomes are not on the sheet; one genome cannot test the grouping here (median KING -0.057 against MTP, -0.14 against the Zimbabwean cluster; kinship/pairs_stats.tsv). [DEC17](decisions.md#dec17).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
