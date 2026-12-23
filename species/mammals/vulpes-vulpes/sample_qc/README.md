# *Vulpes vulpes* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**23 of 43** samples in the default cohort across 6 populations. **43 of 43** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **43** |  |
| Individual WGS of this species | **43** |  |
| Pass QC | **43** |  |
| Wild or possibly wild | **30** | −13 captive, bred line or unknown |
| Eligible for selection | **26** | −4 withheld (see below) |
| Default cohort | **23** | −3 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **22** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Western North American montane lineage | 23 | 23 | 23 | 16 | 15 |
| Eastern North American lineage | 4 | 4 | 4 | 4 | 4 |
| Alaska (northern refugial lineage) | 1 | 1 | 1 | 1 | 1 |
| Eurasia | 9 | 9 | 1 | 1 | 1 |
| North Africa | 1 | 1 | 1 | 1 | 1 |
| North American farm-bred stock | 5 | 5 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [VVUL000007](https://www.ncbi.nlm.nih.gov/biosample/SAMN19522960/) (SAMN19522960) | Eurasia | **Sample type** | type unknown |  |
| [VVUL000008](https://www.ncbi.nlm.nih.gov/biosample/SAMN19522961/) (SAMN19522961) | Eurasia | **Sample type** | type unknown |  |
| [VVULXX000001](https://www.ncbi.nlm.nih.gov/biosample/SAMN19522950/) (SAMN19522950) | Eurasia | **Sample type** | type unknown |  |
| [VVULXX000002](https://www.ncbi.nlm.nih.gov/biosample/SAMN19522951/) (SAMN19522951) | Eurasia | **Sample type** | type unknown |  |
| [VVULXX000003](https://www.ncbi.nlm.nih.gov/biosample/SAMN19522952/) (SAMN19522952) | Eurasia | **Sample type** | type unknown |  |
| [VVULXX000004](https://www.ncbi.nlm.nih.gov/biosample/SAMN19522953/) (SAMN19522953) | Eurasia | **Sample type** | type unknown |  |
| [VVULXX000005](https://www.ncbi.nlm.nih.gov/biosample/SAMN19522954/) (SAMN19522954) | Eurasia | **Sample type** | type unknown |  |
| [VVULXX000006](https://www.ncbi.nlm.nih.gov/biosample/SAMN19522955/) (SAMN19522955) | Eurasia | **Sample type** | type unknown |  |
| [Red fox (Vulpes vulpes) color morph (gold)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47229188/) (SAMN47229188) | North American farm-bred stock | **Sample type** | type bred line |  |
| [Red fox (Vulpes vulpes) color morph (marble)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47229189/) (SAMN47229189) | North American farm-bred stock | **Sample type** | type bred line |  |
| [Red fox (Vulpes vulpes) color morph (pearl cross)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47229186/) (SAMN47229186) | North American farm-bred stock | **Sample type** | type bred line |  |
| [Red fox (Vulpes vulpes) color morph (silver white mark)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47229187/) (SAMN47229187) | North American farm-bred stock | **Sample type** | type bred line |  |
| [Reef](https://www.ncbi.nlm.nih.gov/biosample/SAMN06553695/) (SAMN06553695) | North American farm-bred stock | **Sample type** | type bred line | [DEC5](decisions.md#dec5), [DEC6](decisions.md#dec6), [DEC15](decisions.md#dec15) |
| [LAS_F02](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533629/) (SAMN43533629) | Western North American montane lineage | **DNA quality** | flag: DNA quality concern (broad allele-balance shift with excess allele-imbalanced private heterozygotes and missingness high for its depth). Check contamination and allele balance per library in the BAMs before use |  |
| [LAS_F03](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533630/) (SAMN43533630) | Western North American montane lineage | **DNA quality** | flag: DNA quality concern (broad allele-balance shift with excess allele-imbalanced private heterozygotes and missingness high for its depth). Check contamination and allele balance per library in the BAMs before use |  |
| [LAS_F05](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533631/) (SAMN43533631) | Western North American montane lineage | **DNA quality** | flag: DNA quality concern (broad allele-balance shift with excess allele-imbalanced private heterozygotes and missingness high for its depth). Check contamination and allele balance per library in the BAMs before use |  |
| [LAS_M01](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533632/) (SAMN43533632) | Western North American montane lineage | **DNA quality** | flag: DNA quality concern (broad allele-balance shift with excess allele-imbalanced private heterozygotes and missingness high for its depth). Check contamination and allele balance per library in the BAMs before use | [DEC10](decisions.md#dec10) |
| [ORC_S18-2062](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533637/) (SAMN43533637) | Western North American montane lineage | **Relatedness** | Close relative of ORC_S18-2069 (moderate confidence). ORC_S18-2069 was kept | [DEC13](decisions.md#dec13) |
| [WAC_S10-0583](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533654/) (SAMN43533654) | Western North American montane lineage | **Relatedness** | Close relative of WAC_S10-0511 (high confidence). WAC_S10-0511 was kept | [DEC12](decisions.md#dec12) |
| [WAC_S11-0716](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533656/) (SAMN43533656) | Western North American montane lineage | **Relatedness** | Close relative of WAC_S10-0511 (high confidence). WAC_S10-0511 was kept | [DEC12](decisions.md#dec12) |

<details>
<summary>Samples in the default cohort (23)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [AK_S12-1159](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533624/) (SAMN43533624) | Alaska (northern refugial lineage) | pass |
| [ECAN_S14-0358](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533625/) (SAMN43533625) | Eastern North American lineage | pass |
| [ECAN_S14-0407](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533626/) (SAMN43533626) | Eastern North American lineage | pass |
| [ECAN_S14-0430](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533627/) (SAMN43533627) | Eastern North American lineage | pass |
| [VT_F12-232](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533652/) (SAMN43533652) | Eastern North American lineage | pass |
| [RUS_S12-0237](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533649/) (SAMN43533649) | Eurasia | pass |
| [1092](https://www.ncbi.nlm.nih.gov/biosample/SAMN34035552/) (SAMN34035552) | North Africa | pass |
| [LAS_F01](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533628/) (SAMN43533628) | Western North American montane lineage | pass with notes |
| [ORC_S13-2559](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533633/) (SAMN43533633) | Western North American montane lineage | pass |
| [ORC_S17-2543](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533634/) (SAMN43533634) | Western North American montane lineage | pass |
| [ORC_S17-2544](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533635/) (SAMN43533635) | Western North American montane lineage | pass |
| [ORC_S18-2068](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533638/) (SAMN43533638) | Western North American montane lineage | pass |
| [ORC_S18-2069](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533639/) (SAMN43533639) | Western North American montane lineage | pass |
| [ORC_S18-2071](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533640/) (SAMN43533640) | Western North American montane lineage | pass |
| [RM_S13-0649](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533642/) (SAMN43533642) | Western North American montane lineage | pass |
| [RM_S13-1169](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533643/) (SAMN43533643) | Western North American montane lineage | pass |
| [RM_S13-2260](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533644/) (SAMN43533644) | Western North American montane lineage | pass |
| [RM_S13-2269](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533645/) (SAMN43533645) | Western North American montane lineage | pass |
| [RM_S18-2063](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533648/) (SAMN43533648) | Western North American montane lineage | pass |
| [SN_S11-0008](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533650/) (SAMN43533650) | Western North American montane lineage | pass |
| [SV_S10-0170](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533651/) (SAMN43533651) | Western North American montane lineage | pass |
| [WAC_S10-0511](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533653/) (SAMN43533653) | Western North American montane lineage | pass |
| [WAC_S20-1700](https://www.ncbi.nlm.nih.gov/biosample/SAMN43533657/) (SAMN43533657) | Western North American montane lineage | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 37 pass · 2 pass with notes · 4 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **22 of 23** samples in the default cohort.

**LAS_F01** (SAMN43533628) · pass with notes · in the default cohort  
DNA quality note: missingness high for its depth and most of its few private heterozygotes allele-imbalanced, as in the other Lassen samples, while its allele-balance shift is within the range of other samples

**LAS_F02** (SAMN43533629) · pass with concern · outside the cohort  
flag: DNA quality concern (broad allele-balance shift with excess allele-imbalanced private heterozygotes and missingness high for its depth). Check contamination and allele balance per library in the BAMs before use

**LAS_F03** (SAMN43533630) · pass with concern · outside the cohort  
flag: DNA quality concern (broad allele-balance shift with excess allele-imbalanced private heterozygotes and missingness high for its depth). Check contamination and allele balance per library in the BAMs before use

**LAS_F05** (SAMN43533631) · pass with concern · outside the cohort  
flag: DNA quality concern (broad allele-balance shift with excess allele-imbalanced private heterozygotes and missingness high for its depth). Check contamination and allele balance per library in the BAMs before use

**LAS_M01** (SAMN43533632) · pass with concern · outside the cohort  
flag: DNA quality concern (broad allele-balance shift with excess allele-imbalanced private heterozygotes and missingness high for its depth). Check contamination and allele balance per library in the BAMs before use

**Reef** (SAMN06553695) · pass with notes · outside the cohort  
mate pair; flag: deliberate cross (F1 of an aggressive-strain female and a tame-strain male); DNA quality note: mostly long-insert mate-pair libraries, with missingness high for its depth and a modest allele-balance shift, as expected from mate-pair chimeras and duplicates

## Sampling locations

![Wild foxes come from the western US mountains, eastern Canada and Vermont, Alaska, Yamal and Morocco; the Rennes, colour-morph and farm foxes have no wild origin and are not mapped.](figures/map.png)

Wild foxes come from the western US mountains, eastern Canada and Vermont, Alaska, Yamal and Morocco; the Rennes, colour-morph and farm foxes have no wild origin and are not mapped.

13 of 43 samples have no coordinates and are not shown (Eurasia 8, North American farm-bred stock 5). Marker size shows the number of samples at a site.

## Population structure

![PC1 splits Old World from North American foxes; PC2 and PC3 separate the farm-bred stock, eastern lineage, Oregon Cascades and the other montane foxes. Lassen samples with a DNA quality concern are left out.](figures/pca.png)

PC1 splits Old World from North American foxes; PC2 and PC3 separate the farm-bred stock, eastern lineage, Oregon Cascades and the other montane foxes. Lassen samples with a DNA quality concern are left out.

36 fitted, 3 projected, 4 not in the PCA. 45,534 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Three WAC foxes form one family and two ORC foxes are full-sibling-like: one member of each first-degree group stays in the default cohort.](figures/relatedness.png)

Three WAC foxes form one family and two ORC foxes are full-sibling-like: one member of each first-degree group stays in the default cohort.

903 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 75 within-population pairs with KING below -0.5 are drawn at -0.5.

[903 of 903 possible pairs (TSV)](kinship.tsv) among 43 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Depth and missingness

![Missingness against depth: the Lassen samples sit above the trend for their depth, one of the signals behind their DNA quality concern; no sample fails the fixed criteria.](figures/qc.png)

Missingness against depth: the Lassen samples sit above the trend for their depth, one of the signals behind their DNA quality concern; no sample fails the fixed criteria.

43 of 43 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F against depth: the Pacific mountain foxes, Lassen and Sierra Nevada above all, are far more homozygous than the Old World foxes, at every depth; F is measured against cohort-wide allele frequencies, so it mixes population structure with small-population drift.](figures/heterozygosity.png)

Filtered F against depth: the Pacific mountain foxes, Lassen and Sierra Nevada above all, are far more homozygous than the Old World foxes, at every depth; F is measured against cohort-wide allele frequencies, so it mixes population structure with small-population drift.

43 of 43 samples have filtered estimates. Pipeline F is available for 43 of them.

## Populations

### Western North American montane lineage

23 samples. P1 montane lineage: four subspecies (V. v. necator LAS/ORC/SN, V. v. cascadensis WAC, V. v. macroura RM, V. v. patwin SV) [P1:Methods]; "When we down-sampled to ≤2 unrelated samples per montane population, all montane samples except the SN individual collapsed into a single group", substructure "primarily driven by drift due to recent small effective sizes rather than long-term divergence" [P1:Results]. One group with strong residual drift structure: the Pacific mountain isolates, especially Lassen (separate on PC4 of the QC PCA), are small inbred populations, and WAC and ORC include families (pairs.tsv); analyses of within-population diversity should treat LAS, ORC, WAC and SN separately.

### Eastern North American lineage

4 samples. P1 eastern refugial lineage samples (Newfoundland/Quebec and Vermont) [P1:Methods], basal to the montane group in P1 [P1:Results]; they cluster together in the QC PCA (PC4), apart from the montane foxes.

### Alaska (northern refugial lineage)

1 samples. P1 uses this fox to represent the third northern refugial lineage in North America [P1:Methods]; intermediate on PC1 of the QC PCA and on no other group's axis. One sample.

### Eurasia

9 samples. Old World red foxes: PC1 of the QC PCA separates them from all North American foxes; P1 uses the Yamal fox as the Eurasian outgroup to North American foxes [P1:Methods]. The eight Rennes foxes are assigned from genetics alone (their origin is unknown, samples.tsv) and form a tight cluster; the Yamal fox has its own axis (PC3), so the group spans unsampled Eurasian structure.

### North Africa

1 samples. P4 assigns ID 1092 to its North African red fox whole-genome cluster ("vulpes NthAfrica") [P4:Supplementary Data Genomics_METADATA], a lineage P4 dates as diverging from Eurasian populations about 78 kya; the sample has its own axis (PC2) in the QC PCA. One sample.

### North American farm-bred stock

5 samples. Captive fur-farm-derived foxes: Reef descends from strains selected from conventional farm-bred foxes, a farm population that "originated from foxes from Eastern Canada" [P3:Methods]; the colour-morph foxes are captive ranch colour lines [P5:Table S8]. All five cluster together near the eastern lineage on PC4 of the QC PCA but have a separate breeding history; kept apart from the wild eastern lineage. Not wild samples.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
