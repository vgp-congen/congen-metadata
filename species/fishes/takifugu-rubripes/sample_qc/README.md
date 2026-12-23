# *Takifugu rubripes* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**25 of 62** samples in the default cohort across 2 populations. **61 of 62** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **62** |  |
| Individual WGS of this species | **62** |  |
| Pass QC | **61** | −1 failed QC |
| Wild or possibly wild | **29** | −32 captive, bred line or unknown |
| Eligible for selection | **29** |  |
| Default cohort | **25** | −4 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **23** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Japan | 26 | 25 | 19 | 19 | 19 |
| China | 36 | 36 | 10 | 6 | 4 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>37 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [R01](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928601/) (SAMN10928601) | China | **Sample type** | type bred line |  |
| [R03](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928603/) (SAMN10928603) | China | **Sample type** | type bred line |  |
| [R04](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928604/) (SAMN10928604) | China | **Sample type** | type bred line |  |
| [R07](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928605/) (SAMN10928605) | China | **Sample type** | type bred line |  |
| [R08](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928606/) (SAMN10928606) | China | **Sample type** | type bred line | [DEC21](decisions.md#dec21) |
| [R09](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928607/) (SAMN10928607) | China | **Sample type** | type bred line |  |
| [R10](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928608/) (SAMN10928608) | China | **Sample type** | type bred line |  |
| [R11](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928609/) (SAMN10928609) | China | **Sample type** | type bred line |  |
| [R12](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928610/) (SAMN10928610) | China | **Sample type** | type bred line |  |
| [R14](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928612/) (SAMN10928612) | China | **Sample type** | type bred line |  |
| [R15](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928613/) (SAMN10928613) | China | **Sample type** | type bred line |  |
| [R16](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928614/) (SAMN10928614) | China | **Sample type** | type bred line |  |
| [R17](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928615/) (SAMN10928615) | China | **Sample type** | type bred line |  |
| [R18](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928616/) (SAMN10928616) | China | **Sample type** | type bred line |  |
| [R20](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928618/) (SAMN10928618) | China | **Sample type** | type bred line |  |
| [R21](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928619/) (SAMN10928619) | China | **Sample type** | type bred line |  |
| [R22](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928620/) (SAMN10928620) | China | **Sample type** | type bred line |  |
| [R23](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928621/) (SAMN10928621) | China | **Sample type** | type bred line |  |
| [R24](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928622/) (SAMN10928622) | China | **Sample type** | type bred line |  |
| [R25](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928623/) (SAMN10928623) | China | **Sample type** | type bred line |  |
| [R26](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928624/) (SAMN10928624) | China | **Sample type** | type bred line |  |
| [R27](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928625/) (SAMN10928625) | China | **Sample type** | type bred line |  |
| [R28](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928626/) (SAMN10928626) | China | **Sample type** | type bred line |  |
| [R29](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928627/) (SAMN10928627) | China | **Sample type** | type bred line |  |
| [R31](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928628/) (SAMN10928628) | China | **Sample type** | type bred line |  |
| [R32](https://www.ncbi.nlm.nih.gov/biosample/SAMN10928629/) (SAMN10928629) | China | **Sample type** | type bred line |  |
| [Tr_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN15194884/) (SAMN15194884) | China | **Relatedness** | Close relative of Tr_2 (high confidence). Tr_2 was kept |  |
| [Tr_6](https://www.ncbi.nlm.nih.gov/biosample/SAMN15194880/) (SAMN15194880) | China | **Relatedness** | Close relative of Tr_2 (high confidence). Tr_2 was kept |  |
| [Tr_7](https://www.ncbi.nlm.nih.gov/biosample/SAMN15194881/) (SAMN15194881) | China | **Relatedness** | Possible relative of Tr_2 (low confidence). Tr_2 was kept |  |
| [Tr_9](https://www.ncbi.nlm.nih.gov/biosample/SAMN15194883/) (SAMN15194883) | China | **Relatedness** | Close relative of Tr_2 (high confidence). Tr_2 was kept |  |
| [DH-Torafugu](https://www.ncbi.nlm.nih.gov/biosample/SAMD00019953/) (SAMD00019953) | Japan | **Sample type** | type bred line (possible) | [DEC20](decisions.md#dec20), [DEC22](decisions.md#dec22) |
| [DH-Torafugu-2](https://www.ncbi.nlm.nih.gov/biosample/SAMD00019985/) (SAMD00019985) | Japan | **Sample type** | type bred line (possible) | [DEC20](decisions.md#dec20), [DEC22](decisions.md#dec22) |
| [Resequencing data of wild torafugu UT07](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144299/) (SAMD00144299) | Japan | **QC failure** | duplicate of SAMD00108306 | [DEC9](decisions.md#dec9) |
| [WT-Torafugu](https://www.ncbi.nlm.nih.gov/biosample/SAMD00019954/) (SAMD00019954) | Japan | **Sample type** | type bred line (possible) |  |
| [WT-Torafugu-2](https://www.ncbi.nlm.nih.gov/biosample/SAMD00019986/) (SAMD00019986) | Japan | **Sample type** | type bred line (possible) |  |
| [WT-Torafugu-3](https://www.ncbi.nlm.nih.gov/biosample/SAMD00019987/) (SAMD00019987) | Japan | **Sample type** | type bred line (possible) |  |
| [fTakRub1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104384834/) (SAMEA104384834) | Japan | **Sample type** | type unknown | [DEC15](decisions.md#dec15), [DEC22](decisions.md#dec22) |

</details>

<details>
<summary>Samples in the default cohort (25)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Tr_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN15194875/) (SAMN15194875) | China | pass with notes |
| [Tr_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN15194876/) (SAMN15194876) | China | pass |
| [Tr_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN15194877/) (SAMN15194877) | China | pass with notes |
| [Tr_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN15194878/) (SAMN15194878) | China | pass |
| [Tr_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN15194879/) (SAMN15194879) | China | pass |
| [Tr_8](https://www.ncbi.nlm.nih.gov/biosample/SAMN15194882/) (SAMN15194882) | China | pass |
| [Father (Takifugu rubripes)](https://www.ncbi.nlm.nih.gov/biosample/SAMD00108306/) (SAMD00108306) | Japan | pass |
| [Resequencing data of wild torafugu UT01](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144293/) (SAMD00144293) | Japan | pass |
| [Resequencing data of wild torafugu UT02](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144294/) (SAMD00144294) | Japan | pass |
| [Resequencing data of wild torafugu UT03](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144295/) (SAMD00144295) | Japan | pass |
| [Resequencing data of wild torafugu UT04](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144296/) (SAMD00144296) | Japan | pass |
| [Resequencing data of wild torafugu UT05](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144297/) (SAMD00144297) | Japan | pass |
| [Resequencing data of wild torafugu UT06](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144298/) (SAMD00144298) | Japan | pass |
| [Resequencing data of wild torafugu UT08](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144300/) (SAMD00144300) | Japan | pass |
| [Resequencing data of wild torafugu UT09](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144301/) (SAMD00144301) | Japan | pass |
| [Resequencing data of wild torafugu UT10](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144302/) (SAMD00144302) | Japan | pass |
| [Resequencing data of wild torafugu UT11](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144303/) (SAMD00144303) | Japan | pass |
| [Resequencing data of wild torafugu UT12](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144304/) (SAMD00144304) | Japan | pass |
| [Resequencing data of wild torafugu UT14](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144306/) (SAMD00144306) | Japan | pass |
| [Resequencing data of wild torafugu UT15](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144307/) (SAMD00144307) | Japan | pass |
| [Resequencing data of wild torafugu UT16](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144308/) (SAMD00144308) | Japan | pass |
| [Resequencing data of wild torafugu UT17](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144309/) (SAMD00144309) | Japan | pass |
| [Resequencing data of wild torafugu UT18](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144310/) (SAMD00144310) | Japan | pass |
| [Resequencing data of wild torafugu UT19](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144311/) (SAMD00144311) | Japan | pass |
| [Resequencing data of wild torafugu UT20](https://www.ncbi.nlm.nih.gov/biosample/SAMD00144312/) (SAMD00144312) | Japan | pass |

</details>

## Open questions

2 questions are still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC8](decisions.md#dec8) | Is the record prefecture and shared point (Japan:Fukui 35.74 N 136.02 E; Japan:Aichi 34.59 N 137.03 E) of the commercially wild-caught fish their biological provenance? | interim: yes at the prefecture and shared point, location_basis record, with location_notes that the point marks the source area (possibly a landing area) and not a capture site | 20 |
| [DEC14](decisions.md#dec14) | What is the sample type of the market-bought WT-Torafugu, WT-Torafugu-2 and WT-Torafugu-3, and so of the doubled haploids of WT-1? | interim: bred line (possible) for all five; the doubled haploids follow WT-1 and would be captive if WT-1 was wild-caught | 5 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 55 pass · 6 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **23 of 25** samples in the default cohort.

**DH-Torafugu** (SAMD00019953) · pass with notes · outside the cohort  
flag: doubled haploid (mitotic gynogenesis, mother WT-1 SAMD00019954); flag: insufficient kinship information; DNA quality note: the few heterozygous calls are mostly allele-imbalanced, as expected for a doubled haploid

**DH-Torafugu-2** (SAMD00019985) · pass with notes · outside the cohort  
flag: doubled haploid (mitotic gynogenesis, mother WT-1 SAMD00019954); flag: insufficient kinship information; DNA quality note: the few heterozygous calls are mostly allele-imbalanced, as expected for a doubled haploid

**R08** (SAMN10928606) · pass with notes · outside the cohort  
DNA quality note: excess allele-imbalanced heterozygotes genome-wide for its group and depth, without excess other-allele reads at homozygotes; long runs of low heterozygosity

**Tr_1** (SAMN15194875) · pass with notes · in the default cohort  
DNA quality note: other-allele reads at homozygous calls about twice the Yellow Sea batch level, rising with cohort allele frequency, with heterozygote balance within the batch range

**Tr_3** (SAMN15194877) · pass with notes · in the default cohort  
DNA quality note: other-allele reads at homozygous calls about twice the Yellow Sea batch level, rising with cohort allele frequency, with heterozygote balance within the batch range

**fTakRub1** (SAMEA104384834) · pass with notes · outside the cohort  
10x; genome sample; DNA quality note: negative F and many private sites follow from being the assembly individual, linked-read coverage is uneven, heterozygote balance is ordinary

## Sampling locations

![Provenance: the Japanese wild-caught fish at their source prefectures (Fukui on the Sea of Japan, Aichi on the Pacific; points mark source areas, open question DEC8) and the Yellow Sea fish of possible hatchery origin at their sea site; cultured, market and reference fish have no provenance.](figures/map.png)

Provenance: the Japanese wild-caught fish at their source prefectures (Fukui on the Sea of Japan, Aichi on the Pacific; points mark source areas, open question [DEC8](decisions.md#dec8)) and the Yellow Sea fish of possible hatchery origin at their sea site; cultured, market and reference fish have no provenance.

32 of 62 samples have no coordinates and are not shown. Marker size shows the number of samples at a site.

## Population structure

![PC1 separates every Japanese fish from every Chinese fish; Chinese fish spread by family on PC2 and PC3, and the Yellow Sea fish overlap some Tanghai cultured fish, the kin links behind their wild (possible) type. Hollow markers are projected relatives and doubled haploids.](figures/pca.png)

PC1 separates every Japanese fish from every Chinese fish; Chinese fish spread by family on PC2 and PC3, and the Yellow Sea fish overlap some Tanghai cultured fish, the kin links behind their wild (possible) type. Hollow markers are projected relatives and doubled haploids.

49 fitted, 12 projected, 1 not in the PCA. 28,579 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Filtered KING against IBS0: the Japanese wild-caught fish are all unrelated, the Father and UT07 are one genome (KING 0.50, IBS0 0), and the Yellow Sea fish include a full-sib family plus a near-sibling, of which one is kept.](figures/relatedness.png)

Filtered KING against IBS0: the Japanese wild-caught fish are all unrelated, the Father and UT07 are one genome (KING 0.50, IBS0 0), and the Yellow Sea fish include a full-sib family plus a near-sibling, of which one is kept.

1891 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 49 within-population pairs with KING below -0.5 are drawn at -0.5.

[1891 of 1891 possible pairs (TSV)](kinship.tsv) among 62 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Filtered F against median genotype depth: doubled haploids sit near F 1 and the assembly individual near -0.2 by construction; inbred fish (F 0.1-0.2) occur in both Chinese collections, including Yellow Sea fish, while the Japanese wild fish are uniform.](figures/heterozygosity.png)

Filtered F against median genotype depth: doubled haploids sit near F 1 and the assembly individual near -0.2 by construction; inbred fish (F 0.1-0.2) occur in both Chinese collections, including Yellow Sea fish, while the Japanese wild fish are uniform.

62 of 62 samples have filtered estimates. Pipeline F is available for 62 of them.

## Populations

### Japan

26 samples. All Japanese fish: the 19 commercially wild-caught fish from Fukui (Sea of Japan coast) and Aichi (Pacific coast) [P2:Methods], the stored-sperm male (the same fish as UT07), the three market females and the doubled haploids of one of them [P4:Methods], and the assembly individual fTakRub1, whose origin is not recorded. They form one tight cluster on PC1 of the report PCA and the pipeline PCA, far from all Chinese fish; Fukui and Aichi fish do not separate, and the 19 wild-caught fish have no relatives. Market fish and fTakRub1 are placed by genetics only (fTakRub1 sits nearer the centre, as expected for the assembly individual, and its KING background is that of the Japanese fish). Membership says nothing about sample type or provenance.

### China

36 samples. All Chinese fish: 26 cultured fish of the Tanghai breeding base in Hebei [P1:Methods] and 10 fish sampled in the north Yellow Sea [P3:Sampling and DNA Extraction]. They separate from the Japanese fish on PC1 and overlap each other on PC2; the two collections are directly connected by kin (R07 with every Yellow Sea fish, Tr_3 with R12 and R17), so they are one broad group. Strong internal structure comes from sampled families in both collections (several sibships), not from separate populations. The stock origin of the breeding base is not described.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
