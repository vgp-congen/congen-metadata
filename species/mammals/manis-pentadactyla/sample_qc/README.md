# *Manis pentadactyla* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**55 of 60** samples in the default cohort across 5 populations. **55 of 60** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **60** |  |
| Individual WGS of this species | **59** | −1 pools, non-WGS or other species |
| Pass QC | **55** | −4 failed QC |
| Wild or possibly wild | **55** |  |
| Eligible for selection | **55** |  |
| Default cohort | **55** |  |
| Strict subset (also `dna_quality = pass`) | **52** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Taiwan Northern | 12 | 12 | 12 | 12 | 12 |
| Taiwan non-Northern | 22 | 20 | 20 | 20 | 17 |
| Mainland MPB1 (Yunnan) | 14 | 12 | 12 | 12 | 12 |
| MPA lineage (Hu et al. MPB) | 8 | 8 | 8 | 8 | 8 |
| MPB2 (east and south China) | 3 | 3 | 3 | 3 | 3 |
| *Unassigned* | 1 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [MP10](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464726/) (SAMN11464726) | Mainland MPB1 (Yunnan) | **QC failure** | duplicate of SAMN11464725 | [DEC10](decisions.md#dec10) |
| [zh01](https://www.ncbi.nlm.nih.gov/biosample/SAMN04155648/) (SAMN04155648) | Mainland MPB1 (Yunnan) | **QC failure** | duplicate of SAMN11464727 | [DEC9](decisions.md#dec9) |
| [MPP11](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044518/) (SAMN43044518) | Taiwan non-Northern | **QC failure** | duplicate of SAMN43044519 | [DEC11](decisions.md#dec11) |
| [MPP29](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044536/) (SAMN43044536) | Taiwan non-Northern | **QC failure** | QC fail: widespread allele-balance distortion | [DEC12](decisions.md#dec12) |
| [MP20](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464812/) (SAMN11464812) | — | **QC failure** | other species: Manis javanica | [DEC2](decisions.md#dec2), [DEC3](decisions.md#dec3) |

<details>
<summary>Samples in the default cohort (55)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [MP15](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464731/) (SAMN11464731) | MPA lineage (Hu et al. MPB) | pass |
| [MP16](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464732/) (SAMN11464732) | MPA lineage (Hu et al. MPB) | pass |
| [MP17](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464733/) (SAMN11464733) | MPA lineage (Hu et al. MPB) | pass |
| [MP18](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464734/) (SAMN11464734) | MPA lineage (Hu et al. MPB) | pass |
| [MP19](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464735/) (SAMN11464735) | MPA lineage (Hu et al. MPB) | pass |
| [MP21](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464736/) (SAMN11464736) | MPA lineage (Hu et al. MPB) | pass |
| [MP22](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464737/) (SAMN11464737) | MPA lineage (Hu et al. MPB) | pass |
| [MP23](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464738/) (SAMN11464738) | MPA lineage (Hu et al. MPB) | pass |
| [MP-LG](https://www.ncbi.nlm.nih.gov/biosample/SAMN41491307/) (SAMN41491307) | MPB2 (east and south China) | pass |
| [MP95](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044541/) (SAMN43044541) | MPB2 (east and south China) | pass |
| [MP96](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044542/) (SAMN43044542) | MPB2 (east and south China) | pass |
| [MP01](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464718/) (SAMN11464718) | Mainland MPB1 (Yunnan) | pass |
| [MP02](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464719/) (SAMN11464719) | Mainland MPB1 (Yunnan) | pass |
| [MP03](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464720/) (SAMN11464720) | Mainland MPB1 (Yunnan) | pass |
| [MP04](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464721/) (SAMN11464721) | Mainland MPB1 (Yunnan) | pass |
| [MP05](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464722/) (SAMN11464722) | Mainland MPB1 (Yunnan) | pass |
| [MP06](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464723/) (SAMN11464723) | Mainland MPB1 (Yunnan) | pass |
| [MP08](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464724/) (SAMN11464724) | Mainland MPB1 (Yunnan) | pass |
| [MP09](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464725/) (SAMN11464725) | Mainland MPB1 (Yunnan) | pass |
| [MP11](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464727/) (SAMN11464727) | Mainland MPB1 (Yunnan) | pass |
| [MP12](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464728/) (SAMN11464728) | Mainland MPB1 (Yunnan) | pass |
| [MP13](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464729/) (SAMN11464729) | Mainland MPB1 (Yunnan) | pass |
| [MP14](https://www.ncbi.nlm.nih.gov/biosample/SAMN11464730/) (SAMN11464730) | Mainland MPB1 (Yunnan) | pass |
| [154806](https://www.ncbi.nlm.nih.gov/biosample/SAMN01943338/) (SAMN01943338) | Taiwan Northern | pass |
| [MPP07](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044514/) (SAMN43044514) | Taiwan Northern | pass |
| [MPP08](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044515/) (SAMN43044515) | Taiwan Northern | pass |
| [MPP15](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044522/) (SAMN43044522) | Taiwan Northern | pass |
| [MPP16](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044523/) (SAMN43044523) | Taiwan Northern | pass |
| [MPP20](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044527/) (SAMN43044527) | Taiwan Northern | pass |
| [MPP21](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044528/) (SAMN43044528) | Taiwan Northern | pass |
| [MPP25](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044532/) (SAMN43044532) | Taiwan Northern | pass |
| [MPP28](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044535/) (SAMN43044535) | Taiwan Northern | pass |
| [MPP30](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044537/) (SAMN43044537) | Taiwan Northern | pass |
| [MPP31](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044538/) (SAMN43044538) | Taiwan Northern | pass |
| [MPP32](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044539/) (SAMN43044539) | Taiwan Northern | pass |
| [MPP01](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044508/) (SAMN43044508) | Taiwan non-Northern | pass with notes |
| [MPP02](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044509/) (SAMN43044509) | Taiwan non-Northern | pass with notes |
| [MPP03](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044510/) (SAMN43044510) | Taiwan non-Northern | pass with notes |
| [MPP04](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044511/) (SAMN43044511) | Taiwan non-Northern | pass |
| [MPP05](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044512/) (SAMN43044512) | Taiwan non-Northern | pass |
| [MPP06](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044513/) (SAMN43044513) | Taiwan non-Northern | pass |
| [MPP09](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044516/) (SAMN43044516) | Taiwan non-Northern | pass |
| [MPP10](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044517/) (SAMN43044517) | Taiwan non-Northern | pass |
| [MPP12](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044519/) (SAMN43044519) | Taiwan non-Northern | pass |
| [MPP13](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044520/) (SAMN43044520) | Taiwan non-Northern | pass |
| [MPP14](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044521/) (SAMN43044521) | Taiwan non-Northern | pass |
| [MPP17](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044524/) (SAMN43044524) | Taiwan non-Northern | pass |
| [MPP18](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044525/) (SAMN43044525) | Taiwan non-Northern | pass |
| [MPP19](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044526/) (SAMN43044526) | Taiwan non-Northern | pass |
| [MPP22](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044529/) (SAMN43044529) | Taiwan non-Northern | pass |
| [MPP23](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044530/) (SAMN43044530) | Taiwan non-Northern | pass |
| [MPP24](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044531/) (SAMN43044531) | Taiwan non-Northern | pass |
| [MPP26](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044533/) (SAMN43044533) | Taiwan non-Northern | pass |
| [MPP27](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044534/) (SAMN43044534) | Taiwan non-Northern | pass |
| [MPP33](https://www.ncbi.nlm.nih.gov/biosample/SAMN43044540/) (SAMN43044540) | Taiwan non-Northern | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 52 pass · 3 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **52 of 55** samples in the default cohort.

**MPP01** (SAMN43044508) · pass with notes · in the default cohort  
flag: anomalous pattern in QC review (missingness high for depth); DNA quality note: few genotypes pass standard filters because coverage is uneven (median genotype depth well below mean depth), while the called genotypes have ordinary allele balance

**MPP02** (SAMN43044509) · pass with notes · in the default cohort  
flag: anomalous pattern in QC review (missingness high for depth); DNA quality note: few genotypes pass standard filters because coverage is uneven (median genotype depth well below mean depth), while the called genotypes have ordinary allele balance

**MPP03** (SAMN43044510) · pass with notes · in the default cohort  
flag: anomalous pattern in QC review (missingness high for depth); DNA quality note: few genotypes pass standard filters because coverage is uneven (median genotype depth well below mean depth), while the called genotypes have ordinary allele balance

## Sampling locations

![Road-kill localities on Taiwan come from Zhai et al.; mainland animals have province-level origin (Yunnan, Zhejiang, Hainan) or none (seized or rescued), so most of the mainland is not on the map.](figures/map.png)

Road-kill localities on Taiwan come from Zhai et al.; mainland animals have province-level origin (Yunnan, Zhejiang, Hainan) or none (seized or rescued), so most of the mainland is not on the map.

35 of 60 samples have no coordinates and are not shown (Mainland MPB1 (Yunnan) 14, MPA lineage (Hu et al. MPB) 8, Taiwan non-Northern 5, Taiwan Northern 4, MPB2 (east and south China) 3, unassigned 1). Marker size shows the number of samples at a site.

## Population structure

![PC1 separates the divergent MPA lineage (seized animals, likely Myanmar), PC2 Taiwan from the mainland, PC3 Northern from non-Northern Taiwan and PC4 east China (MP95, MP-LG, MP96) from Yunnan.](figures/pca.png)

PC1 separates the divergent MPA lineage (seized animals, likely Myanmar), PC2 Taiwan from the mainland, PC3 Northern from non-Northern Taiwan and PC4 east China (MP95, MP-LG, MP96) from Yunnan.

55 fitted, 0 projected, 5 not in the PCA. 18,790 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Taiwan animals sit at filtered F 0.65-0.82 against a mainland-dominated panel, at about 10x depth; this reflects island diversity, not sample quality. MPP29 (lower F) fails for distorted allele balance.](figures/heterozygosity.png)

Taiwan animals sit at filtered F 0.65-0.82 against a mainland-dominated panel, at about 10x depth; this reflects island diversity, not sample quality. MPP29 (lower F) fails for distorted allele balance.

59 of 60 samples have filtered estimates. Pipeline F is available for 59 of them.

## Kinship

![Within-group backgrounds differ (Taiwan pairs near KING -0.3); three same-genome pairs sit at 0.5, and MPP17-MPP26 (0.15) is the only elevated non-duplicate pair, recorded but not separated.](figures/relatedness.png)

Within-group backgrounds differ (Taiwan pairs near KING -0.3); three same-genome pairs sit at 0.5, and MPP17-MPP26 (0.15) is the only elevated non-duplicate pair, recorded but not separated.

1711 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 49 within-population pairs with KING below -0.5 are drawn at -0.5.

[1711 of 1711 possible pairs (TSV)](kinship.tsv) among 59 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Depth and missingness

![All samples pass the depth and missingness criteria; the reviewer-flagged Taiwan samples MPP01-MPP03 have missingness high for their depth (few genotypes pass filters).](figures/qc.png)

All samples pass the depth and missingness criteria; the reviewer-flagged Taiwan samples MPP01-MPP03 have missingness high for their depth (few genotypes pass filters).

60 of 60 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### Taiwan Northern

12 samples. Zhai et al. assign these animals to the Northern population of the Taiwan subspecies, isolated from the non-Northern population by the Xueshan and Central Mountain Ranges, with a more severe bottleneck and proposed as a separate conservation unit [P2:Abstract] [P3:Table S1]; MPE899 is their MPP34 (Northern) [P3:Table S2]. Report PCA: positive PC3, apart from non-Northern Taiwan; SAMN43044535 (MPP28) is intermediate. Could be combined with Taiwan non-Northern as one island population if a single Taiwan group is wanted.

### Taiwan non-Northern

22 samples. Zhai et al. genetic population "non-Northern" for these animals (central, southern and eastern Taiwan) [P3:Table S1], with a distinct, less severe demographic history [P2:Abstract]. Report PCA: negative PC3; SAMN43044512 (MPP05, Taichung) is intermediate. Includes the duplicate SAMN43044518 and the failing SAMN43044536 (membership is independent of QC).

### Mainland MPB1 (Yunnan)

14 samples. Zhai et al. Table S2 assign Hu et al. MP01-MP14 to population MPB1 [P3:Table S2]; Hu et al. place the Yunnan known-origin animals in their lineage MPA [P1:Results, Revealing population identity]. Report PCA: high PC2 cluster, with a gradient on PC4 between the 1990-2000 known-origin specimens and the 2016-2017 seized animals. SAMN04155648 is the same animal as SAMN11464727 ([DEC9](decisions.md#dec9)).

### MPA lineage (Hu et al. MPB)

8 samples. Hu et al. describe a "highly diverged" Chinese pangolin population seized on the Sino-Burmese border that "very likely" originates from Myanmar (their MPB) [P1:Results, Revealing population identity]; Zhai et al. Table S2 list MP15-MP23 as population MPA [P3:Table S2]. Report PCA: PC1 (46% of fitted variance) separates these eight from all other animals. Geographic origin not established (seized animals).

### MPB2 (east and south China)

3 samples. Zhai et al. assign MP95 (Zhejiang) and MP96 (Hainan) to population MPB2, the group of their east and south China samples (Guangdong, Hainan, Fujian, Jiangxi, Zhejiang and others) [P3:Table S1] [P3:Table S2]. SAMN41491307 (MP-LG, rescued in Guangdong, origin unknown) is added by extrapolation from our data: it clusters with MP95 on PC4 of the report PCA and its highest filtered KING partners are MP95 and MP96 (pairs.tsv). Only three animals; MP96 lies toward MPB1 on PC4.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
