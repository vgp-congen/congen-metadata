# *Acridotheres tristis* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance](provenance.json)

**81 of 84** samples in the default cohort across 5 populations. **82 of 84** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample QC](../sample_qc.tsv) · [Cohort membership](../unrelated.tsv) · [Populations](../populations.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **84** |  |
| Individual WGS of this species | **84** |  |
| Pass QC | **82** | −2 failed QC |
| Wild or possibly wild | **82** |  |
| Eligible for selection | **81** | −1 withheld (see below) |
| Default cohort | **81** |  |
| Strict subset (also `dna_quality = pass`) | **79** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| India native (IND: Other) | 20 | 20 | 20 | 19 | 18 |
| Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | 30 | 29 | 29 | 29 | 28 |
| New Zealand Other (Leigh, Great Barrier Island) | 16 | 16 | 16 | 16 | 16 |
| Cairns | 7 | 6 | 6 | 6 | 6 |
| South Africa | 8 | 8 | 8 | 8 | 8 |
| *Unassigned* | 3 | 3 | 3 | 3 | 3 |

For the default cohort, select rows with `in_set = yes` in [unrelated.tsv](../unrelated.tsv). Join tables on `sample_id`.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [J775](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980037/) (SAMN43980037) | Cairns | **QC failure** | duplicate of SAMN43980036 | [DEC6](decisions.md#dec6) |
| [J749](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980028/) (SAMN43980028) | India native (IND: Other) | **DNA quality** | flag: DNA quality concern (allele-balance tails and excess heterozygosity suggesting low-level mixed DNA). Check a read-based contamination estimate on the BAM against Maharashtra peers | [DEC3](decisions.md#dec3) |
| [J800](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980060/) (SAMN43980060) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | **QC failure** | QC fail: mixed DNA (widespread allele-balance distortion with excess heterozygosity) | [DEC2](decisions.md#dec2) |

<details>
<summary>Samples in the default cohort (81)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [J769](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980032/) (SAMN43980032) | Cairns | pass |
| [J770](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980033/) (SAMN43980033) | Cairns | pass |
| [J771](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980034/) (SAMN43980034) | Cairns | pass |
| [J773](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881513/) (SAMN38881513) | Cairns | pass |
| [J774](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980036/) (SAMN43980036) | Cairns | pass |
| [J776](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980038/) (SAMN43980038) | Cairns | pass |
| [J748](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881510/) (SAMN38881510) | India native (IND: Other) | pass |
| [J750](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980029/) (SAMN43980029) | India native (IND: Other) | pass |
| [J751](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980030/) (SAMN43980030) | India native (IND: Other) | pass |
| [J752](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980031/) (SAMN43980031) | India native (IND: Other) | pass |
| [J753](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881494/) (SAMN38881494) | India native (IND: Other) | pass with notes |
| [J754](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881495/) (SAMN38881495) | India native (IND: Other) | pass |
| [J755](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881496/) (SAMN38881496) | India native (IND: Other) | pass |
| [J756](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881497/) (SAMN38881497) | India native (IND: Other) | pass |
| [J757](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881498/) (SAMN38881498) | India native (IND: Other) | pass |
| [J758](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881499/) (SAMN38881499) | India native (IND: Other) | pass |
| [J759](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881500/) (SAMN38881500) | India native (IND: Other) | pass |
| [J760](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881501/) (SAMN38881501) | India native (IND: Other) | pass |
| [J761](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881502/) (SAMN38881502) | India native (IND: Other) | pass |
| [J762](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881503/) (SAMN38881503) | India native (IND: Other) | pass |
| [J763](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881504/) (SAMN38881504) | India native (IND: Other) | pass |
| [J764](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881505/) (SAMN38881505) | India native (IND: Other) | pass |
| [J766](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881506/) (SAMN38881506) | India native (IND: Other) | pass |
| [J767](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881507/) (SAMN38881507) | India native (IND: Other) | pass |
| [J768](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881508/) (SAMN38881508) | India native (IND: Other) | pass |
| [J726](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980009/) (SAMN43980009) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J727](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980010/) (SAMN43980010) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J728](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980011/) (SAMN43980011) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J729](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980012/) (SAMN43980012) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J730](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980013/) (SAMN43980013) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J731](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881522/) (SAMN38881522) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J732](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980014/) (SAMN43980014) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J733](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980015/) (SAMN43980015) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J742](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980023/) (SAMN43980023) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J743](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980024/) (SAMN43980024) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J744](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980025/) (SAMN43980025) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J745](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881509/) (SAMN38881509) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J746](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980026/) (SAMN43980026) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J747](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980027/) (SAMN43980027) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J777](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980039/) (SAMN43980039) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J778](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980040/) (SAMN43980040) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J779](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980041/) (SAMN43980041) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J780](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980042/) (SAMN43980042) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J781](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980043/) (SAMN43980043) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J782](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980044/) (SAMN43980044) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J783](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881512/) (SAMN38881512) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J784](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980045/) (SAMN43980045) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J793](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980054/) (SAMN43980054) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J794](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980055/) (SAMN43980055) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J795](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980056/) (SAMN43980056) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J796](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980057/) (SAMN43980057) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J797](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881511/) (SAMN38881511) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J798](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980058/) (SAMN43980058) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass |
| [J799](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980059/) (SAMN43980059) | Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | pass with notes |
| [J718](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881514/) (SAMN38881514) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J719](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881515/) (SAMN38881515) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J720](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881516/) (SAMN38881516) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J721](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881517/) (SAMN38881517) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J722](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881518/) (SAMN38881518) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J723](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881519/) (SAMN38881519) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J724](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881520/) (SAMN38881520) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J725](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881521/) (SAMN38881521) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J734](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980016/) (SAMN43980016) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J735](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881523/) (SAMN38881523) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J736](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980017/) (SAMN43980017) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J737](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980018/) (SAMN43980018) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J738](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980019/) (SAMN43980019) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J739](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980020/) (SAMN43980020) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J740](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980021/) (SAMN43980021) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J741](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980022/) (SAMN43980022) | New Zealand Other (Leigh, Great Barrier Island) | pass |
| [J785](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980046/) (SAMN43980046) | South Africa | pass |
| [J786](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980047/) (SAMN43980047) | South Africa | pass |
| [J787](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980048/) (SAMN43980048) | South Africa | pass |
| [J788](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980049/) (SAMN43980049) | South Africa | pass |
| [J789](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980050/) (SAMN43980050) | South Africa | pass |
| [J790](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980051/) (SAMN43980051) | South Africa | pass |
| [J791](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980052/) (SAMN43980052) | South Africa | pass |
| [J792](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980053/) (SAMN43980053) | South Africa | pass |
| [AcTrisAU](https://www.ncbi.nlm.nih.gov/biosample/SAMN32935147/) (SAMN32935147) | — | pass |
| [CM_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN27737813/) (SAMN27737813) | — | pass |
| [J772](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980035/) (SAMN43980035) | — | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 79 pass · 2 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample_qc.tsv](../sample_qc.tsv). That keeps **79 of 81** samples in the default cohort.

**J749** (SAMN43980028) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance tails and excess heterozygosity suggesting low-level mixed DNA). Check a read-based contamination estimate on the BAM against Maharashtra peers

**J753** (SAMN38881494) · pass with notes · in the default cohort  
DNA quality note: a small second mode of heterozygote allele balance near 10-15% ALT from a low-input library suggests a trace of mixed DNA, while heterozygosity after standard genotype filters is only slightly above its peers

**J799** (SAMN43980059) · pass with notes · in the default cohort  
introduced population (Fiji); DNA quality note: heterozygote allele balance shifts toward the genotypes of J800 (failed, mixed DNA), suggesting a trace of cross-contamination, while heterozygosity and the allele-balance histogram are ordinary

## Sampling locations

![Native birds come from three Indian sites (Shil, Maharashtra, sampled in 1975 and 1983) and Assam; the introduced birds from Fiji, South Africa, eastern Australia and three New Zealand sites. Johannesburg birds were collected on the zoo grounds; J772 has no mapped origin.](figures/map.png)

Native birds come from three Indian sites (Shil, Maharashtra, sampled in 1975 and 1983) and Assam; the introduced birds from Fiji, South Africa, eastern Australia and three New Zealand sites. Johannesburg birds were collected on the zoo grounds; J772 has no mapped origin.

3 of 84 samples have no coordinates and are not shown (Cairns 2, unassigned 1). Marker size shows the number of samples at a site.

## Population structure

![South Africa alone defines PC1; New Zealand Other separates on PC2 and Cairns on PC3-PC4; the Maharashtra subpopulation A birds sit with Melbourne, Fiji and Napier, the invasion lineage they founded.](figures/pca.png)

South Africa alone defines PC1; New Zealand Other separates on PC2 and Cairns on PC3-PC4; the Maharashtra subpopulation A birds sit with Melbourne, Fiji and Napier, the invasion lineage they founded.

81 fitted, 0 projected, 3 not in the PCA. 42,524 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles](pca/pca_cohort.tsv) · [Scores](pca/pca.tsv) · [Axes](pca/pca_axes.tsv)

## Heterozygosity

![South African birds are the most homozygous (founder bottleneck), not a DNA problem; J800 (cross) shows excess heterozygosity from mixed DNA, and J749 a milder excess that keeps it out of the default cohort.](figures/heterozygosity.png)

South African birds are the most homozygous (founder bottleneck), not a DNA problem; J800 (cross) shows excess heterozygosity from mixed DNA, and J749 a milder excess that keeps it out of the default cohort.

84 of 84 samples have filtered estimates. Pipeline F is available for 84 of them.

## Depth and missingness

![Every bird passes both numerical criteria; the two failures are a mixed-DNA sample (DEC2) and a duplicate genome (DEC6). The 10x genome specimen has high missingness at 68x, expected for linked reads.](figures/qc.png)

Every bird passes both numerical criteria; the two failures are a mixed-DNA sample ([DEC2](decisions.md#dec2)) and a duplicate genome ([DEC6](decisions.md#dec6)). The 10x genome specimen has high missingness at 68x, expected for linked reads.

84 of 84 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Kinship

![One same-genome pair (J774/J775, one copy dropped) and six second-degree or weaker ties, recorded without cost; no first-degree pairs. J800 rows are inflated by mixed DNA.](figures/relatedness.png)

One same-genome pair (J774/J775, one copy dropped) and six second-degree or weaker ties, recorded without cost; no first-degree pairs. J800 rows are inflated by mixed DNA.

3486 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 3 measured samples are assigned to no population; their pairs are shown separately.

[3486 of 3486 possible pairs](kinship.tsv) among 84 samples were measured. [Reviewed pairs](pairs.tsv) records the decisions.

## Populations

### India native (IND: Other)

20 samples. Native-range birds from Tamil Nadu, Madhya Pradesh and Maharashtra (1983), which P3 groups as "IND: Other" [P3:Table S1.2 metadata_all_samples, M0298] and finds weakly differentiated (pairwise FST comparable to within-cluster values) [P3:Results]. In the report PCA they form one cluster (PC2 0.11-0.16, PC3 0.11-0.17) with Tamil Nadu slightly offset. Internal structure by site is small. Excludes the 1975 Maharashtra subpopulation A, which P3 separated by clustering.

### Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier)

30 samples. P3: "Maharashtra subpopulation A, Melbourne, Napier, and Fiji (Fig. 4, cluster 2C) show very low genetic differentiation (pairwise- F ST &lt; 0.05)", with Maharashtra subpopulation A the likely native source of these introductions [P3:Results] [P2:Introduction]. The report PCA places all four collections together (PC1 -0.07 to -0.04, PC3 -0.11 to -0.02). Each introduced population went through its own founding event (Melbourne 1862-1872, Fiji 1890-1900, Napier from Melbourne) [P5:Table I] [P2:Figure 1], so allele frequencies differ somewhat between collections; analysts testing invasion history may want to split by collection.

### New Zealand Other (Leigh, Great Barrier Island)

16 samples. P3 groups Leigh and Great Barrier Island with the other non-Napier New Zealand sites as "NZ: Other", a cluster separate from Napier on PC1 of its New Zealand PCA [P3:Results] [P3:Table S1.2 metadata_all_samples, M0006]; P2 describes NZ: Other and Napier as two independent introductions from Melbourne [P2:Figure 1]. In the report PCA both sites separate together on PC2 (-0.20 to -0.13). Great Barrier Island is weakly differentiated (FST 0.010-0.014) and holds several weak kinship ties around J741.

### Cairns

7 samples. Ewart et al. place Cairns in the Melbourne-derived cluster but with pairwise FST 0.071 from Melbourne [P6:Discussion]; in the report PCA the Cairns birds form their own group on PC3 and PC4 (PC4 0.30-0.33 against at most 0.13 for every other bird), so they are kept apart from the Maharashtra A lineage. Includes both copies of the J774/J775 genome; excludes J772, whose origin is unconfirmed and which does not cluster with Cairns.

### South Africa

8 samples. An introduction founded from an unsampled Indian source, highly differentiated from all other populations (P3: high pairwise FST with Hawaii and lower with IND: Other) [P3:Results] [P2:Figure 1]; it alone defines PC1 of the report PCA (0.28-0.33). Strong founder-effect homozygosity (filtered F 0.21-0.38) [P5:Abstract].

## Evidence and history

[Current decisions](decisions.md) · [Decision log](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
