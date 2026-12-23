# *Acridotheres tristis* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Provenance (JSON)](provenance.json)

**81 of 84** samples in the default cohort across 5 populations. **82 of 84** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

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
| Native India (excluding Maharashtra A) | 21 | 21 | 21 | 20 | 19 |
| Maharashtra A lineage | 32 | 31 | 31 | 31 | 30 |
| New Zealand Other (Leigh, Great Barrier Island) | 16 | 16 | 16 | 16 | 16 |
| Cairns | 7 | 6 | 6 | 6 | 6 |
| South Africa | 8 | 8 | 8 | 8 | 8 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [J775](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980037/) (SAMN43980037) | Cairns | **QC failure** | duplicate of SAMN43980036 | [DEC6](decisions.md#dec6) |
| [J800](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980060/) (SAMN43980060) | Maharashtra A lineage | **QC failure** | QC fail: mixed DNA (widespread allele-balance distortion with excess heterozygosity) | [DEC2](decisions.md#dec2) |
| [J749](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980028/) (SAMN43980028) | Native India (excluding Maharashtra A) | **DNA quality** | flag: DNA quality concern (allele-balance tails and excess heterozygosity suggesting low-level mixed DNA). Check a read-based contamination estimate on the BAM against Maharashtra peers | [DEC3](decisions.md#dec3) |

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
| [AcTrisAU](https://www.ncbi.nlm.nih.gov/biosample/SAMN32935147/) (SAMN32935147) | Maharashtra A lineage | pass |
| [J726](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980009/) (SAMN43980009) | Maharashtra A lineage | pass |
| [J727](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980010/) (SAMN43980010) | Maharashtra A lineage | pass |
| [J728](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980011/) (SAMN43980011) | Maharashtra A lineage | pass |
| [J729](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980012/) (SAMN43980012) | Maharashtra A lineage | pass |
| [J730](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980013/) (SAMN43980013) | Maharashtra A lineage | pass |
| [J731](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881522/) (SAMN38881522) | Maharashtra A lineage | pass |
| [J732](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980014/) (SAMN43980014) | Maharashtra A lineage | pass |
| [J733](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980015/) (SAMN43980015) | Maharashtra A lineage | pass |
| [J742](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980023/) (SAMN43980023) | Maharashtra A lineage | pass |
| [J743](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980024/) (SAMN43980024) | Maharashtra A lineage | pass |
| [J744](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980025/) (SAMN43980025) | Maharashtra A lineage | pass |
| [J745](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881509/) (SAMN38881509) | Maharashtra A lineage | pass |
| [J746](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980026/) (SAMN43980026) | Maharashtra A lineage | pass |
| [J747](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980027/) (SAMN43980027) | Maharashtra A lineage | pass |
| [J772](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980035/) (SAMN43980035) | Maharashtra A lineage | pass |
| [J777](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980039/) (SAMN43980039) | Maharashtra A lineage | pass |
| [J778](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980040/) (SAMN43980040) | Maharashtra A lineage | pass |
| [J779](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980041/) (SAMN43980041) | Maharashtra A lineage | pass |
| [J780](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980042/) (SAMN43980042) | Maharashtra A lineage | pass |
| [J781](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980043/) (SAMN43980043) | Maharashtra A lineage | pass |
| [J782](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980044/) (SAMN43980044) | Maharashtra A lineage | pass |
| [J783](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881512/) (SAMN38881512) | Maharashtra A lineage | pass |
| [J784](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980045/) (SAMN43980045) | Maharashtra A lineage | pass |
| [J793](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980054/) (SAMN43980054) | Maharashtra A lineage | pass |
| [J794](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980055/) (SAMN43980055) | Maharashtra A lineage | pass |
| [J795](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980056/) (SAMN43980056) | Maharashtra A lineage | pass |
| [J796](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980057/) (SAMN43980057) | Maharashtra A lineage | pass |
| [J797](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881511/) (SAMN38881511) | Maharashtra A lineage | pass |
| [J798](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980058/) (SAMN43980058) | Maharashtra A lineage | pass |
| [J799](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980059/) (SAMN43980059) | Maharashtra A lineage | pass with notes |
| [CM_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN27737813/) (SAMN27737813) | Native India (excluding Maharashtra A) | pass |
| [J748](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881510/) (SAMN38881510) | Native India (excluding Maharashtra A) | pass |
| [J750](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980029/) (SAMN43980029) | Native India (excluding Maharashtra A) | pass |
| [J751](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980030/) (SAMN43980030) | Native India (excluding Maharashtra A) | pass |
| [J752](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980031/) (SAMN43980031) | Native India (excluding Maharashtra A) | pass |
| [J753](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881494/) (SAMN38881494) | Native India (excluding Maharashtra A) | pass with notes |
| [J754](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881495/) (SAMN38881495) | Native India (excluding Maharashtra A) | pass |
| [J755](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881496/) (SAMN38881496) | Native India (excluding Maharashtra A) | pass |
| [J756](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881497/) (SAMN38881497) | Native India (excluding Maharashtra A) | pass |
| [J757](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881498/) (SAMN38881498) | Native India (excluding Maharashtra A) | pass |
| [J758](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881499/) (SAMN38881499) | Native India (excluding Maharashtra A) | pass |
| [J759](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881500/) (SAMN38881500) | Native India (excluding Maharashtra A) | pass |
| [J760](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881501/) (SAMN38881501) | Native India (excluding Maharashtra A) | pass |
| [J761](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881502/) (SAMN38881502) | Native India (excluding Maharashtra A) | pass |
| [J762](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881503/) (SAMN38881503) | Native India (excluding Maharashtra A) | pass |
| [J763](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881504/) (SAMN38881504) | Native India (excluding Maharashtra A) | pass |
| [J764](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881505/) (SAMN38881505) | Native India (excluding Maharashtra A) | pass |
| [J766](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881506/) (SAMN38881506) | Native India (excluding Maharashtra A) | pass |
| [J767](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881507/) (SAMN38881507) | Native India (excluding Maharashtra A) | pass |
| [J768](https://www.ncbi.nlm.nih.gov/biosample/SAMN38881508/) (SAMN38881508) | Native India (excluding Maharashtra A) | pass |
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

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 79 pass · 2 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **79 of 81** samples in the default cohort.

**J749** (SAMN43980028) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance tails and excess heterozygosity suggesting low-level mixed DNA). Check a read-based contamination estimate on the BAM against Maharashtra peers

**J753** (SAMN38881494) · pass with notes · in the default cohort  
DNA quality note: a small second mode of heterozygote allele balance near 10-15% ALT from a low-input library suggests a trace of mixed DNA, while heterozygosity after standard genotype filters is only slightly above its peers

**J799** (SAMN43980059) · pass with notes · in the default cohort  
introduced population (Fiji); DNA quality note: allele balance shifts in comparison with J800 (mixed DNA). J799 has ordinary heterozygosity and no excess of low-level matches to alleles specific to J800 among the Fiji birds

## Sampling locations

![The two Maharashtra collections share an approximate point near Mumbai. The 1975 birds belong to Maharashtra A and the 1983 birds to Native India, along with CM_2 in Assam. J772 has no confirmed locality within Australia.](figures/map.png)

The two Maharashtra collections share an approximate point near Mumbai. The 1975 birds belong to Maharashtra A and the 1983 birds to Native India, along with CM_2 in Assam. J772 has no confirmed locality within Australia.

3 of 84 samples have no coordinates and are not shown (Cairns 2, Maharashtra A lineage 1). Marker size shows the number of samples at a site.

## Population structure

![South Africa separates on PC1, Leigh and Great Barrier Island on PC2, and Cairns on PC3 and PC4. Napier stays in the broad Maharashtra A lineage with Melbourne, Fiji, AcTrisAU and J772. Separate founding histories matter for demographic analyses.](figures/pca.png)

South Africa separates on PC1, Leigh and Great Barrier Island on PC2, and Cairns on PC3 and PC4. Napier stays in the broad Maharashtra A lineage with Melbourne, Fiji, AcTrisAU and J772. Separate founding histories matter for demographic analyses.

81 fitted, 0 projected, 3 not in the PCA. 42,524 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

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

3486 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[3486 of 3486 possible pairs (TSV)](kinship.tsv) among 84 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Fiji alleles

![Fiji alleles](figures/fiji-alleles.png)

## Populations

### Native India (excluding Maharashtra A)

21 samples. P3 grouped Tamil Nadu, Madhya Pradesh and the 1983 Maharashtra birds as “IND: Other” and found isolation by distance across native India after excluding Maharashtra A [P3:Results]. Tamil Nadu shows some internal structure. We include CM_2 from Assam [P4:Methods] by judgement. Its position extends the Indian PCA cluster toward the other groups. With no northeastern peers, geographic structure and admixture cannot be distinguished. The six Maharashtra A birds from 1975 cluster separately.

### Maharashtra A lineage

32 samples. P3 cluster 2C includes Maharashtra A, Melbourne, Fiji and Napier [P3:Fig. 4]. We include AcTrisAU and J772 by PCA affinity. Newcastle lies in a Sydney-derived group [P6:Results], and J772’s exact origin is unknown. Neither assignment identifies a founding source. Against Maharashtra A and Melbourne plus these two birds, Hudson FST is 0.025 for Fiji and 0.034 for Napier ([DEC14](decisions.md#dec14)). These collections have separate founder histories [P2:Fig. 1]. Analyse them separately when estimating recent effective population size.

### New Zealand Other (Leigh, Great Barrier Island)

16 samples. P3 groups Leigh and Great Barrier Island with the other non-Napier New Zealand sites as "NZ: Other", a cluster separate from Napier on PC1 of its New Zealand PCA [P3:Results] [P3:Table S1.2 metadata_all_samples, M0006]; P2 describes NZ: Other and Napier as two independent introductions from Melbourne [P2:Figure 1]. In the report PCA both sites separate together on PC2 (-0.20 to -0.13). Great Barrier Island is weakly differentiated (FST 0.010-0.014) and holds several weak kinship ties around J741.

### Cairns

7 samples. Cairns has Melbourne-related ancestry but separates on PC3 and PC4. Hudson FST against the same 16 birds used for Napier is 0.066, about twice the Napier estimate ([DEC14](decisions.md#dec14)). P6 reports FST of 0.071 against Melbourne [P6:Discussion]. Both J774 and J775 belong here, with J774 retained as the single representative. J772 falls outside this cluster.

### South Africa

8 samples. An introduction founded from an unsampled Indian source, highly differentiated from all other populations (P3: high pairwise FST with Hawaii and lower with IND: Other) [P3:Results] [P2:Figure 1]; it alone defines PC1 of the report PCA (0.28-0.33). Strong founder-effect homozygosity (filtered F 0.21-0.38) [P5:Abstract].

[Evidence of mixed DNA in the Fiji sample J800](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
