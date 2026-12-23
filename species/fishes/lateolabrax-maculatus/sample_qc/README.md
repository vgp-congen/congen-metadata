# *Lateolabrax maculatus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**99 of 105** samples in the default cohort across 3 populations. **101 of 105** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **105** |  |
| Individual WGS of this species | **102** | −3 pools, non-WGS or other species |
| Pass QC | **101** | −1 failed QC |
| Wild or possibly wild | **100** | −1 captive, bred line or unknown |
| Eligible for selection | **99** | −1 withheld (see below) |
| Default cohort | **99** |  |
| Strict subset (also `dna_quality = pass`) | **96** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Bohai (BH) | 37 | 37 | 36 | 35 | 35 |
| Intermediate (IM) | 34 | 34 | 34 | 34 | 34 |
| Beibu Gulf (BB) | 30 | 30 | 30 | 30 | 27 |
| *Unassigned* | 4 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [YT15](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882437/) (SAMN17882437) | Bohai (BH) | **DNA quality** | flag: DNA quality concern (allele-imbalanced excess heterozygotes and other-allele reads at homozygous calls). Check a read-level estimate of foreign reads against Bohai controls | [DEC10](decisions.md#dec10) |
| [testis](https://www.ncbi.nlm.nih.gov/biosample/SAMN04959071/) (SAMN04959071) | Bohai (BH) | **Sample type** | type bred line (possible) | [DEC13](decisions.md#dec13) |
| [LM_0001](https://www.ncbi.nlm.nih.gov/biosample/SAMN07654063/) (SAMN07654063) | — | **QC failure** | QC fail: reference homozygotes preferentially uncalled; spurious excess heterozygosity (F -0.20) | [DEC7](decisions.md#dec7), [DEC8](decisions.md#dec8), [DEC9](decisions.md#dec9) |
| [LM_OUC00001](https://www.ncbi.nlm.nih.gov/biosample/SAMN10473954/) (SAMN10473954) | — | **QC failure** | non-WGS: Hi-C/Chicago | [DEC14](decisions.md#dec14) |
| [LN_1_clean.fq](https://www.ncbi.nlm.nih.gov/biosample/SAMN14603947/) (SAMN14603947) | — | **QC failure** | pool-seq | [DEC19](decisions.md#dec19) |
| [LY_1_clean.fq](https://www.ncbi.nlm.nih.gov/biosample/SAMN14603948/) (SAMN14603948) | — | **QC failure** | pool-seq | [DEC19](decisions.md#dec19) |

<details>
<summary>Samples in the default cohort (99)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [FC10](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882357/) (SAMN17882357) | Beibu Gulf (BB) | pass |
| [FC12](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882358/) (SAMN17882358) | Beibu Gulf (BB) | pass |
| [FC17](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882359/) (SAMN17882359) | Beibu Gulf (BB) | pass |
| [FC23](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882360/) (SAMN17882360) | Beibu Gulf (BB) | pass |
| [FC26](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882361/) (SAMN17882361) | Beibu Gulf (BB) | pass with notes |
| [FC29](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882362/) (SAMN17882362) | Beibu Gulf (BB) | pass with notes |
| [FC4](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882355/) (SAMN17882355) | Beibu Gulf (BB) | pass |
| [FC41](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882363/) (SAMN17882363) | Beibu Gulf (BB) | pass |
| [FC42](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882364/) (SAMN17882364) | Beibu Gulf (BB) | pass |
| [FC6](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882356/) (SAMN17882356) | Beibu Gulf (BB) | pass |
| [HK10](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882372/) (SAMN17882372) | Beibu Gulf (BB) | pass |
| [HK11](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882373/) (SAMN17882373) | Beibu Gulf (BB) | pass |
| [HK15](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882374/) (SAMN17882374) | Beibu Gulf (BB) | pass |
| [HK2](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882365/) (SAMN17882365) | Beibu Gulf (BB) | pass |
| [HK4](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882366/) (SAMN17882366) | Beibu Gulf (BB) | pass |
| [HK5](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882367/) (SAMN17882367) | Beibu Gulf (BB) | pass |
| [HK6](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882368/) (SAMN17882368) | Beibu Gulf (BB) | pass |
| [HK7](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882369/) (SAMN17882369) | Beibu Gulf (BB) | pass |
| [HK8](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882370/) (SAMN17882370) | Beibu Gulf (BB) | pass |
| [HK9](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882371/) (SAMN17882371) | Beibu Gulf (BB) | pass |
| [TS17](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882407/) (SAMN17882407) | Beibu Gulf (BB) | pass |
| [TS23](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882408/) (SAMN17882408) | Beibu Gulf (BB) | pass with notes |
| [TS31](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882409/) (SAMN17882409) | Beibu Gulf (BB) | pass |
| [TS33](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882410/) (SAMN17882410) | Beibu Gulf (BB) | pass |
| [TS34](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882411/) (SAMN17882411) | Beibu Gulf (BB) | pass |
| [TS35](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882412/) (SAMN17882412) | Beibu Gulf (BB) | pass |
| [TS36](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882413/) (SAMN17882413) | Beibu Gulf (BB) | pass |
| [TS37](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882414/) (SAMN17882414) | Beibu Gulf (BB) | pass |
| [TS4](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882405/) (SAMN17882405) | Beibu Gulf (BB) | pass |
| [TS6](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882406/) (SAMN17882406) | Beibu Gulf (BB) | pass |
| [LY14](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882381/) (SAMN17882381) | Bohai (BH) | pass |
| [SZ22](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882393/) (SAMN17882393) | Bohai (BH) | pass |
| [SZ23](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882394/) (SAMN17882394) | Bohai (BH) | pass |
| [SZ3](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882390/) (SAMN17882390) | Bohai (BH) | pass |
| [SZ4](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882391/) (SAMN17882391) | Bohai (BH) | pass |
| [SZ5](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882392/) (SAMN17882392) | Bohai (BH) | pass |
| [TJ1](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882395/) (SAMN17882395) | Bohai (BH) | pass |
| [TJ10](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882402/) (SAMN17882402) | Bohai (BH) | pass |
| [TJ11](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882403/) (SAMN17882403) | Bohai (BH) | pass |
| [TJ12](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882404/) (SAMN17882404) | Bohai (BH) | pass |
| [TJ4](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882396/) (SAMN17882396) | Bohai (BH) | pass |
| [TJ5](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882397/) (SAMN17882397) | Bohai (BH) | pass |
| [TJ6](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882398/) (SAMN17882398) | Bohai (BH) | pass |
| [TJ7](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882399/) (SAMN17882399) | Bohai (BH) | pass |
| [TJ8](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882400/) (SAMN17882400) | Bohai (BH) | pass |
| [TJ9](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882401/) (SAMN17882401) | Bohai (BH) | pass |
| [WD40](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882415/) (SAMN17882415) | Bohai (BH) | pass |
| [WD41](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882416/) (SAMN17882416) | Bohai (BH) | pass |
| [WD44](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882417/) (SAMN17882417) | Bohai (BH) | pass |
| [WD45](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882418/) (SAMN17882418) | Bohai (BH) | pass |
| [WD46](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882419/) (SAMN17882419) | Bohai (BH) | pass |
| [WD47](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882420/) (SAMN17882420) | Bohai (BH) | pass |
| [WD48](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882421/) (SAMN17882421) | Bohai (BH) | pass |
| [WD49](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882422/) (SAMN17882422) | Bohai (BH) | pass |
| [WD50](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882423/) (SAMN17882423) | Bohai (BH) | pass |
| [WD51](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882424/) (SAMN17882424) | Bohai (BH) | pass |
| [YT11](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882434/) (SAMN17882434) | Bohai (BH) | pass |
| [YT13](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882435/) (SAMN17882435) | Bohai (BH) | pass |
| [YT14](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882436/) (SAMN17882436) | Bohai (BH) | pass |
| [YT16](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882438/) (SAMN17882438) | Bohai (BH) | pass |
| [YT17](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882439/) (SAMN17882439) | Bohai (BH) | pass |
| [YT3](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882430/) (SAMN17882430) | Bohai (BH) | pass |
| [YT4](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882431/) (SAMN17882431) | Bohai (BH) | pass |
| [YT5](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882432/) (SAMN17882432) | Bohai (BH) | pass |
| [YT9](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882433/) (SAMN17882433) | Bohai (BH) | pass |
| [DS1](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882350/) (SAMN17882350) | Intermediate (IM) | pass |
| [DS2](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882351/) (SAMN17882351) | Intermediate (IM) | pass |
| [DS3](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882352/) (SAMN17882352) | Intermediate (IM) | pass |
| [DS4](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882353/) (SAMN17882353) | Intermediate (IM) | pass |
| [DS5](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882354/) (SAMN17882354) | Intermediate (IM) | pass |
| [LS11](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882379/) (SAMN17882379) | Intermediate (IM) | pass |
| [LS2](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882375/) (SAMN17882375) | Intermediate (IM) | pass |
| [LS3](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882376/) (SAMN17882376) | Intermediate (IM) | pass |
| [LS7](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882377/) (SAMN17882377) | Intermediate (IM) | pass |
| [LS9](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882378/) (SAMN17882378) | Intermediate (IM) | pass |
| [LY21](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882382/) (SAMN17882382) | Intermediate (IM) | pass |
| [LY42](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882383/) (SAMN17882383) | Intermediate (IM) | pass |
| [LY43](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882384/) (SAMN17882384) | Intermediate (IM) | pass |
| [LY7](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882380/) (SAMN17882380) | Intermediate (IM) | pass |
| [ST16](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882385/) (SAMN17882385) | Intermediate (IM) | pass |
| [ST31](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882386/) (SAMN17882386) | Intermediate (IM) | pass |
| [ST32](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882387/) (SAMN17882387) | Intermediate (IM) | pass |
| [ST33](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882388/) (SAMN17882388) | Intermediate (IM) | pass |
| [ST34](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882389/) (SAMN17882389) | Intermediate (IM) | pass |
| [WZ1](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882425/) (SAMN17882425) | Intermediate (IM) | pass |
| [WZ21](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882426/) (SAMN17882426) | Intermediate (IM) | pass |
| [WZ22](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882427/) (SAMN17882427) | Intermediate (IM) | pass |
| [WZ24](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882428/) (SAMN17882428) | Intermediate (IM) | pass |
| [WZ26](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882429/) (SAMN17882429) | Intermediate (IM) | pass |
| [ZJ12](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882444/) (SAMN17882444) | Intermediate (IM) | pass |
| [ZJ3](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882440/) (SAMN17882440) | Intermediate (IM) | pass |
| [ZJ7](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882441/) (SAMN17882441) | Intermediate (IM) | pass |
| [ZJ8](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882442/) (SAMN17882442) | Intermediate (IM) | pass |
| [ZJ9](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882443/) (SAMN17882443) | Intermediate (IM) | pass |
| [ZS19](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882445/) (SAMN17882445) | Intermediate (IM) | pass |
| [ZS21](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882446/) (SAMN17882446) | Intermediate (IM) | pass |
| [ZS23](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882447/) (SAMN17882447) | Intermediate (IM) | pass |
| [ZS24](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882448/) (SAMN17882448) | Intermediate (IM) | pass |
| [ZS25](https://www.ncbi.nlm.nih.gov/biosample/SAMN17882449/) (SAMN17882449) | Intermediate (IM) | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 97 pass · 3 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **96 of 99** samples in the default cohort.

**FC26** (SAMN17882361) · pass with notes · in the default cohort  
DNA quality note: extra other-allele reads at homozygous calls without effect on called heterozygosity or kinship

**FC29** (SAMN17882362) · pass with notes · in the default cohort  
DNA quality note: extra other-allele reads at homozygous calls without effect on called heterozygosity or kinship

**TS23** (SAMN17882408) · pass with notes · in the default cohort  
DNA quality note: allele-balance shift and extra other-allele reads at homozygotes with slightly raised heterozygosity and kinship to its group (a milder form of the YT15 pattern)

**YT15** (SAMN17882437) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-imbalanced excess heterozygotes and other-allele reads at homozygous calls). Check a read-level estimate of foreign reads against Bohai controls

## Sampling locations

![Biological provenance: 13 coastal sites of Chen et al. 2023 from the Beibu Gulf to the Bohai Gulf; the Shenzhen fish and the Xiamen Bay genome fish are kept at country level as possible escapees.](figures/map.png)

Biological provenance: 13 coastal sites of Chen et al. 2023 from the Beibu Gulf to the Bohai Gulf; the Shenzhen fish and the Xiamen Bay genome fish are kept at country level as possible escapees.

10 of 105 samples have no coordinates and are not shown (Bohai (BH) 6, unassigned 4). Marker size shows the number of samples at a site.

## Population structure

![Report PCA of passing fish: three clusters (Beibu Gulf, intermediate coast, Bohai); the Shenzhen fish, LY14 and the Shanghai testis fish fall with Bohai; YT15 is left out for a DNA quality concern.](figures/pca.png)

Report PCA of passing fish: three clusters (Beibu Gulf, intermediate coast, Bohai); the Shenzhen fish, LY14 and the Shanghai testis fish fall with Bohai; YT15 is left out for a DNA quality concern.

100 fitted, 0 projected, 5 not in the PCA. 40,547 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Filtered F against median genotype depth: the mate-pair genome fish SAMN07654063 shows spurious excess heterozygosity because its reference homozygotes go uncalled; YT15 is the most heterozygous resequenced fish.](figures/heterozygosity.png)

Filtered F against median genotype depth: the mate-pair genome fish SAMN07654063 shows spurious excess heterozygosity because its reference homozygotes go uncalled; YT15 is the most heterozygous resequenced fish.

102 of 105 samples have filtered estimates. Pipeline F is available for 102 of them.

## Depth and missingness

![Depth against missingness: only the mate-pair genome fish and the Hi-C sample have high missingness; the two BSA pools fail as pools, not on these axes.](figures/qc.png)

Depth against missingness: only the mate-pair genome fish and the Hi-C sample have high missingness; the two BSA pools fail as pools, not on these axes.

105 of 105 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### Bohai (BH)

37 samples. Bohai population of Chen et al. 2023: the Wendeng, Yantai and Tianjin fish form one of three "highly differentiated" clusters in its PCA, trees and ancestry estimation [P1:Results]; the five Shenzhen fish "share a genetic ancestry that is very similar to that of the BH individuals" [P1:Discussion] and fall in this cluster in our report PCA (PC1 about -0.10, PC2 about +0.08). Added by our genetics only: LY14 (SAMN17882381), placed by the study with its site in IM, lies inside the BH cluster in both the pipeline and report PCA, and SAMN04959071 (Shanghai, origin unrecorded) also lies inside it. Membership is genetic, not provenance: the Shenzhen fish are possible escapees caught in the south

### Intermediate (IM)

34 samples. Intermediate population of Chen et al. 2023 (Zhanjiang to Lianyungang, East and South China Sea coast): "All other samples except the Shenzhen (SZ) samples belong to an intermediate population (IM)" [P1:Results]; at K=2 it appears as an admixture of BH and BB [P1:Results]. Internal structure: the Zhanjiang fish lie between IM and BB in our PCA and carry less BH ancestry [P1:Results]; kept in IM as the study does. LY14 is placed in BH (see there)

### Beibu Gulf (BB)

30 samples. Beibu Gulf population of Chen et al. 2023 (Fangchenggang, Tieshangang, Haikanggang), west of the Qiongzhou Strait; a separate cluster in the study's PCA, trees and ancestry estimation [P1:Results] and in our report PCA (PC1 about +0.13); the study links its separation to the Qiongzhou Strait barrier [P1:Discussion]

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
