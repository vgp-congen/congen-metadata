# *Grus americana* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**25 of 57** samples in the default cohort across 2 populations. **39 of 57** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **57** |  |
| Individual WGS of this species | **57** |  |
| Pass QC | **39** | −18 failed QC |
| Wild or possibly wild | **29** | −10 captive, bred line or unknown |
| Eligible for selection | **26** | −3 withheld (see below) |
| Default cohort | **25** | −1 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **25** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| modern (post-bottleneck) | 41 | 39 | 29 | 25 | 25 |
| historical (pre-bottleneck, 1867–1893) | 16 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>32 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Grus27863](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096730/) (SAMEA116096730) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [Grus29585](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096731/) (SAMEA116096731) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [Grus71441](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096732/) (SAMEA116096732) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [Grus71442](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096733/) (SAMEA116096733) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [MCZ-110714](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096734/) (SAMEA116096734) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [MCZ-205536](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096735/) (SAMEA116096735) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [MCZ-220028](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096736/) (SAMEA116096736) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [MCZ-301262](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096737/) (SAMEA116096737) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [MCZ-301263](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096738/) (SAMEA116096738) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [MCZ-35730](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096739/) (SAMEA116096739) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [MCZ-42510](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096740/) (SAMEA116096740) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [MCZ-42511](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096741/) (SAMEA116096741) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [MCZ-4456](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096742/) (SAMEA116096742) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [MCZ-46872](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096743/) (SAMEA116096743) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [MCZ-46873](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096744/) (SAMEA116096744) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [MCZ-72973](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096745/) (SAMEA116096745) | historical (pre-bottleneck, 1867–1893) | **QC failure** | QC fail: pervasive spurious transition heterozygotes consistent with DNA damage |  |
| [Animal sample from Grus americana (whooping crane) for VGP genome, bGruAme1](https://www.ncbi.nlm.nih.gov/biosample/SAMN32775697/) (SAMN32775697) | modern (post-bottleneck) | **Sample type** | type captive | [DEC10](decisions.md#dec10) |
| [B10K-DU-012-65](https://www.ncbi.nlm.nih.gov/biosample/SAMN12253918/) (SAMN12253918) | modern (post-bottleneck) | **Sample type** | type captive | [DEC6](decisions.md#dec6) |
| [EB18_S91](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096700/) (SAMEA116096700) | modern (post-bottleneck) | **Relatedness** | Close relative of EB16_S89 (moderate confidence). EB16_S89 was kept | [DEC14](decisions.md#dec14) |
| [EB24_S96](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096706/) (SAMEA116096706) | modern (post-bottleneck) | **Sample type** | type captive |  |
| [EB26_S98](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096708/) (SAMEA116096708) | modern (post-bottleneck) | **Sample type** | type captive |  |
| [EB27_S99](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096709/) (SAMEA116096709) | modern (post-bottleneck) | **Sample type** | type captive |  |
| [EB28_S100](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096710/) (SAMEA116096710) | modern (post-bottleneck) | **QC failure** | duplicate of SAMN32775745 | [DEC13](decisions.md#dec13), [DEC15](decisions.md#dec15) |
| [EB29_S101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096711/) (SAMEA116096711) | modern (post-bottleneck) | **Sample type** | type captive |  |
| [EB31_S103](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096714/) (SAMEA116096714) | modern (post-bottleneck) | **DNA quality** | flag: DNA quality concern (allele depths suggest a small share of reads from another whooping crane). Check a read-based contamination estimate on the BAM before use | [DEC9](decisions.md#dec9), [DEC15](decisions.md#dec15) |
| [EB33_S105](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096716/) (SAMEA116096716) | modern (post-bottleneck) | **Sample type** | type captive |  |
| [EB34_S106](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096717/) (SAMEA116096717) | modern (post-bottleneck) | **Sample type** | type captive |  |
| [EB37_S108](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096719/) (SAMEA116096719) | modern (post-bottleneck) | **Sample type** | type captive |  |
| [EB42_S113](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096725/) (SAMEA116096725) | modern (post-bottleneck) | **Sample type** | type captive |  |
| [EB7_S118](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096727/) (SAMEA116096727) | modern (post-bottleneck) | **QC failure** | duplicate of SAMEA116096695 | [DEC12](decisions.md#dec12) |
| [Maternal sample from Grus americana (whooping crane) for VGP genome, bGruAme1](https://www.ncbi.nlm.nih.gov/biosample/SAMN32775744/) (SAMN32775744) | modern (post-bottleneck) | **Reference animal** | parent of the genome individual (trio parent) | [DEC3](decisions.md#dec3) |
| [Paternal sample from Grus americana (whooping crane) for VGP genome, bGruAme1](https://www.ncbi.nlm.nih.gov/biosample/SAMN32775745/) (SAMN32775745) | modern (post-bottleneck) | **Reference animal** | parent of the genome individual (trio parent) | [DEC13](decisions.md#dec13), [DEC15](decisions.md#dec15) |

</details>

<details>
<summary>Samples in the default cohort (25)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [EB11_S84](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096693/) (SAMEA116096693) | modern (post-bottleneck) | pass |
| [EB12_S85](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096694/) (SAMEA116096694) | modern (post-bottleneck) | pass |
| [EB13_S86](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096695/) (SAMEA116096695) | modern (post-bottleneck) | pass |
| [EB14_S87](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096696/) (SAMEA116096696) | modern (post-bottleneck) | pass |
| [EB15_S88](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096697/) (SAMEA116096697) | modern (post-bottleneck) | pass |
| [EB16_S89](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096698/) (SAMEA116096698) | modern (post-bottleneck) | pass |
| [EB17_S90](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096699/) (SAMEA116096699) | modern (post-bottleneck) | pass |
| [EB19_S92](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096701/) (SAMEA116096701) | modern (post-bottleneck) | pass |
| [EB1_S114](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096702/) (SAMEA116096702) | modern (post-bottleneck) | pass |
| [EB20_S93](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096703/) (SAMEA116096703) | modern (post-bottleneck) | pass |
| [EB21_S94](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096704/) (SAMEA116096704) | modern (post-bottleneck) | pass |
| [EB22_S95](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096705/) (SAMEA116096705) | modern (post-bottleneck) | pass |
| [EB25_S97](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096707/) (SAMEA116096707) | modern (post-bottleneck) | pass |
| [EB2_S115](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096712/) (SAMEA116096712) | modern (post-bottleneck) | pass |
| [EB30_S102](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096713/) (SAMEA116096713) | modern (post-bottleneck) | pass |
| [EB32_S104](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096715/) (SAMEA116096715) | modern (post-bottleneck) | pass |
| [EB35_S107](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096718/) (SAMEA116096718) | modern (post-bottleneck) | pass |
| [EB38_S109](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096720/) (SAMEA116096720) | modern (post-bottleneck) | pass |
| [EB39_S110](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096721/) (SAMEA116096721) | modern (post-bottleneck) | pass |
| [EB3_S116](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096722/) (SAMEA116096722) | modern (post-bottleneck) | pass |
| [EB40_S111](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096723/) (SAMEA116096723) | modern (post-bottleneck) | pass |
| [EB41_S112](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096724/) (SAMEA116096724) | modern (post-bottleneck) | pass |
| [EB6_S117](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096726/) (SAMEA116096726) | modern (post-bottleneck) | pass |
| [EB8_S119](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096728/) (SAMEA116096728) | modern (post-bottleneck) | pass |
| [EB9_S83](https://www.ncbi.nlm.nih.gov/biosample/SAMEA116096729/) (SAMEA116096729) | modern (post-bottleneck) | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 37 pass · 1 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **25 of 25** samples in the default cohort.

**Animal sample from Grus americana (whooping crane) for VGP genome, bGruAme1** (SAMN32775697) · pass with notes · outside the cohort  
genome sample; 10x; captive breeding programme; DNA quality note: linked-read calls leave 32% of QC sites uncalled and give more heterozygotes than its parents and full sibling, but no excess of Mendelian-impossible heterozygotes

**EB31_S103** (SAMEA116096714) · pass with concern · outside the cohort  
hatched in captivity from a wild-collected egg, held at the International Crane Foundation; flag: DNA quality concern (allele depths suggest a small share of reads from another whooping crane). Check a read-based contamination estimate on the BAM before use

## Sampling locations

![Where the birds came from: wild AWBP birds at Aransas NWR or Wood Buffalo NP, founders and captive-bred birds placed at the WBNP founder origin, EMP birds at Necedah NWR, and the 1867–1893 museum specimens across the former range (these fail QC on DNA damage).](figures/map.png)

Where the birds came from: wild AWBP birds at Aransas NWR or Wood Buffalo NP, founders and captive-bred birds placed at the WBNP founder origin, EMP birds at Necedah NWR, and the 1867–1893 museum specimens across the former range (these fail QC on DNA damage).

38 of 57 samples have no coordinates and are not shown (AWBP wild birds 19, ICF captive-bred birds 8, ICF founders hatched from wild eggs 6, EMP eggs from Necedah NWR 4, B10K Florida released bird 1). Marker size shows the number of samples at a site.

## Population structure

![Genetic structure of the passing modern birds: wild AWBP, wild-egg founders, captive-bred and EMP birds intermix and no axis explains more than 6% of variance, so the modern birds form one population; parent–offspring and sibling sets are projected (hollow).](figures/pca.png)

Genetic structure of the passing modern birds: wild AWBP, wild-egg founders, captive-bred and EMP birds intermix and no axis explains more than 6% of variance, so the modern birds form one population; parent–offspring and sibling sets are projected (hollow).

32 fitted, 6 projected, 19 not in the PCA. 7,968 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Filtered KING against IBS0: two same-genome pairs (0 opposite homozygotes), the recorded trio and captive families at parent–offspring level, and one wild full-sibling pair (EB16/EB18, one left out). The EB30/EB31 tie (KING 0.18) is recorded only; EB31 has a DNA quality concern.](figures/relatedness.png)

Filtered KING against IBS0: two same-genome pairs (0 opposite homozygotes), the recorded trio and captive families at parent–offspring level, and one wild full-sibling pair (EB16/EB18, one left out). The EB30/EB31 tie (KING 0.18) is recorded only; EB31 has a DNA quality concern.

1596 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 11 within-population pairs with KING below -0.5 are drawn at -0.5.

[1596 of 1596 possible pairs (TSV)](kinship.tsv) among 57 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Filtered F against genotype depth: modern birds cluster near F 0.5 at 9–25x, while the museum specimens sit far below (negative F) because damage creates spurious transition heterozygotes; that is why they fail, not higher real diversity. The 10x reference bird sits lower than its parents.](figures/heterozygosity.png)

Filtered F against genotype depth: modern birds cluster near F 0.5 at 9–25x, while the museum specimens sit far below (negative F) because damage creates spurious transition heterozygotes; that is why they fail, not higher real diversity. The 10x reference bird sits lower than its parents.

57 of 57 samples have filtered estimates. Pipeline F is available for 57 of them.

## Depth and missingness

![Depth against missingness: every bird passes the fixed criteria; the 16 museum specimens fail by judgement on DNA damage and two modern copies fail as duplicates.](figures/qc.png)

Depth against missingness: every bird passes the fixed criteria; the 16 museum specimens fail by judgement on DNA damage and two modern copies fail as duplicates.

57 of 57 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### modern (post-bottleneck)

41 samples. All birds sampled 2002-2020: the wild Aransas–Wood Buffalo population grew from about 16 birds in 1941, the captive flock was founded from its eggs, and the reintroduced EMP and Florida birds come from captive breeding [P1:Introduction] [P1:Methods 2.2.1]. In the report PCA (7,968 sites) wild, founder, captive-bred and EMP birds intermix with no axis above 6% of variance; residual structure is family sampling (captive families, the trio). Captive and wild groups carry some private variation [P1:Results], so analysts may split wild AWBP from captive-derived birds.

### historical (pre-bottleneck, 1867–1893)

16 samples. Museum toe pads from Kansas, South Dakota, Illinois, Indiana, Texas and Florida that P1 treats as "representing the pre‐20th‐century bottleneck population" [P1:Methods 2.2.2], before the collapse to about 20 birds; assigned from the study, not from our genetics, because their QC-VCF genotypes fail on DNA damage ([DEC8](decisions.md#dec8)).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
