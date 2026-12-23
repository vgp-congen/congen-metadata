# *Monodon monoceros* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**60 of 65** samples in the default cohort across 2 populations. **61 of 65** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **65** |  |
| Individual WGS of this species | **64** | −1 pools, non-WGS or other species |
| Pass QC | **61** | −3 failed QC |
| Wild or possibly wild | **61** |  |
| Eligible for selection | **61** |  |
| Default cohort | **60** | −1 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **57** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Baffin Bay | 51 | 49 | 49 | 48 | 48 |
| Northern Hudson Bay | 11 | 11 | 11 | 11 | 9 |
| *Unassigned* | 3 | 1 | 1 | 1 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [94_RAHM_IQ_162](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748525/) (SAMN37748525) | Baffin Bay | **QC failure** | duplicate with conflicting metadata: SAMN37748583 | [DEC2](decisions.md#dec2) |
| [B96_393_SB](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748575/) (SAMN37748575) | Baffin Bay | **Relatedness** | Close relative of B96_392_SB (high confidence). B96_392_SB was kept | [DEC3](decisions.md#dec3) |
| [RA_HM_IQ_121](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748583/) (SAMN37748583) | Baffin Bay | **QC failure** | duplicate with conflicting metadata: SAMN37748525 | [DEC2](decisions.md#dec2) |
| [NGI_Narwhal_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN10872456/) (SAMN10872456) | — | **QC failure** | non-WGS: Hi-C/Chicago | [DEC4](decisions.md#dec4) |
| [Narwhal](https://www.ncbi.nlm.nih.gov/biosample/SAMN10519625/) (SAMN10519625) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.63); depth below 5× (1.6×) | [DEC5](decisions.md#dec5) |

<details>
<summary>Samples in the default cohort (60)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [94_RAHM_IQ_152](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748524/) (SAMN37748524) | Baffin Bay | pass |
| [94_RAHM_IQ_241_GF](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748526/) (SAMN37748526) | Baffin Bay | pass |
| [94_RAHM_IQ_243_GF](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748527/) (SAMN37748527) | Baffin Bay | pass |
| [94_RAHM_IQ_244_GF](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748528/) (SAMN37748528) | Baffin Bay | pass |
| [ARAB_04_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748529/) (SAMN37748529) | Baffin Bay | pass |
| [ARAB_04_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748530/) (SAMN37748530) | Baffin Bay | pass |
| [ARAB_08_1163](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748531/) (SAMN37748531) | Baffin Bay | pass |
| [ARAB_08_1164](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748532/) (SAMN37748532) | Baffin Bay | pass |
| [ARAB_10_1221](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748533/) (SAMN37748533) | Baffin Bay | pass |
| [ARAB_10_1223](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748534/) (SAMN37748534) | Baffin Bay | pass |
| [ARAB_99_1005](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748535/) (SAMN37748535) | Baffin Bay | pass |
| [ARAB_99_1006](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748536/) (SAMN37748536) | Baffin Bay | pass |
| [ARBI_05_1092](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748537/) (SAMN37748537) | Baffin Bay | pass |
| [ARBI_05_1093](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748538/) (SAMN37748538) | Baffin Bay | pass |
| [ARCR_07_1065](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748539/) (SAMN37748539) | Baffin Bay | pass |
| [ARCR_07_1070](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748540/) (SAMN37748540) | Baffin Bay | pass |
| [ARGF_01_1068](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748541/) (SAMN37748541) | Baffin Bay | pass |
| [ARGF_01_1082](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748542/) (SAMN37748542) | Baffin Bay | pass |
| [ARGF_01_1088](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748543/) (SAMN37748543) | Baffin Bay | pass |
| [ARGF_07_1121](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748544/) (SAMN37748544) | Baffin Bay | pass |
| [ARGF_07_1125](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748545/) (SAMN37748545) | Baffin Bay | pass |
| [ARGF_07_1127](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748546/) (SAMN37748546) | Baffin Bay | pass |
| [ARGF_07_1131](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748547/) (SAMN37748547) | Baffin Bay | pass |
| [ARIG_06_1222](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748548/) (SAMN37748548) | Baffin Bay | pass |
| [ARIQ_DFO_11_1071](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748549/) (SAMN37748549) | Baffin Bay | pass |
| [ARPB_xx_1091](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748550/) (SAMN37748550) | Baffin Bay | pass |
| [ARPB_xx_1095](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748551/) (SAMN37748551) | Baffin Bay | pass |
| [ARPB_xx_1100](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748552/) (SAMN37748552) | Baffin Bay | pass |
| [ARPG_19_1614](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748553/) (SAMN37748553) | Baffin Bay | pass |
| [ARPI_04_1184](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748554/) (SAMN37748554) | Baffin Bay | pass |
| [ARPI_08_0082](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748555/) (SAMN37748555) | Baffin Bay | pass |
| [ARPI_17_1336](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748556/) (SAMN37748556) | Baffin Bay | pass |
| [ARRE_02_1094](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748562/) (SAMN37748562) | Baffin Bay | pass |
| [ARRE_02_1106](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748563/) (SAMN37748563) | Baffin Bay | pass |
| [ARRE_06_1144](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748564/) (SAMN37748564) | Baffin Bay | pass |
| [ARRE_06_1146](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748565/) (SAMN37748565) | Baffin Bay | pass |
| [ARRE_06_1157](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748566/) (SAMN37748566) | Baffin Bay | pass |
| [ARRE_06_1158](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748567/) (SAMN37748567) | Baffin Bay | pass |
| [ARRE_06_1159](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748568/) (SAMN37748568) | Baffin Bay | pass |
| [ARRE_12_1295](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748570/) (SAMN37748570) | Baffin Bay | pass |
| [ARSB_09_1050](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748571/) (SAMN37748571) | Baffin Bay | pass |
| [ARSB_09_1053](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748572/) (SAMN37748572) | Baffin Bay | pass |
| [B96_392_SB](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748574/) (SAMN37748574) | Baffin Bay | pass |
| [B96_394_SB](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748576/) (SAMN37748576) | Baffin Bay | pass |
| [B96_398_SB](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748577/) (SAMN37748577) | Baffin Bay | pass |
| [IMM_82_M1](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748580/) (SAMN37748580) | Baffin Bay | pass |
| [MM_AB_87_005](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748581/) (SAMN37748581) | Baffin Bay | pass |
| [PI_92_009_MM](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748582/) (SAMN37748582) | Baffin Bay | pass |
| [ARRB_16_1379](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748557/) (SAMN37748557) | Northern Hudson Bay | pass |
| [ARRB_99_1001](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748558/) (SAMN37748558) | Northern Hudson Bay | pass |
| [ARRB_99_1026](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748559/) (SAMN37748559) | Northern Hudson Bay | pass |
| [ARRB_xx_1421](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748560/) (SAMN37748560) | Northern Hudson Bay | pass |
| [ARRB_xx_1457](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748561/) (SAMN37748561) | Northern Hudson Bay | pass |
| [FMMM_RB_005_93](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748578/) (SAMN37748578) | Northern Hudson Bay | pass |
| [FMMM_RB_011_93](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748579/) (SAMN37748579) | Northern Hudson Bay | pass |
| [NGI_white_narwhal_skin](https://www.ncbi.nlm.nih.gov/biosample/SAMN29855413/) (SAMN29855413) | Northern Hudson Bay | pass |
| [RBMM01](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748584/) (SAMN37748584) | Northern Hudson Bay | pass with notes |
| [RBMM02](https://www.ncbi.nlm.nih.gov/biosample/SAMN37748585/) (SAMN37748585) | Northern Hudson Bay | pass with notes |
| [S_20_00708](https://www.ncbi.nlm.nih.gov/biosample/SAMN33394077/) (SAMN33394077) | Northern Hudson Bay | pass |
| [MonMon_3_DISCOVAR](https://www.ncbi.nlm.nih.gov/biosample/SAMN07678023/) (SAMN07678023) | — | pass with notes |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 58 pass · 3 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **57 of 60** samples in the default cohort.

**MonMon_3_DISCOVAR** (SAMN07678023) · pass with notes · in the default cohort  
DNA quality note: heterozygote allele balance is more dispersed than in the rest of the cohort, with fewer heterozygotes than its peers. It is the only 2x250 bp DISCOVAR library, so library effects and an unsampled stock cannot be separated

**RBMM01** (SAMN37748584) · pass with notes · in the default cohort  
DNA quality note: heterozygote allele balance is more dispersed than in depth-matched cohort peers (about twice the share of low-tail heterozygotes, genome-wide), with ordinary heterozygote counts, homozygote other-allele reads and kinship

**RBMM02** (SAMN37748585) · pass with notes · in the default cohort  
DNA quality note: heterozygote allele balance is more dispersed than in depth-matched cohort peers (about twice the share of low-tail heterozygotes, genome-wide), with ordinary heterozygote counts, homozygote other-allele reads and kinship

## Sampling locations

![Harvest communities of the Canadian samples (one point per community) plus the Naujaat white narwhal; the Repulse Bay, Uummannaq and Zoonomia animals have no coordinates.](figures/map.png)

Harvest communities of the Canadian samples (one point per community) plus the Naujaat white narwhal; the Repulse Bay, Uummannaq and Zoonomia animals have no coordinates.

5 of 65 samples have no coordinates and are not shown (Baffin Bay 2, unassigned 2, Northern Hudson Bay 1). Marker size shows the number of samples at a site.

## Population structure

![Structure is weak (about 2% of variance per axis): PC1 separates northern Hudson Bay from Baffin Bay animals and the unassigned Zoonomia genome is pinned at the edge.](figures/pca.png)

Structure is weak (about 2% of variance per axis): PC1 separates northern Hudson Bay from Baffin Bay animals and the unassigned Zoonomia genome is pinned at the edge.

60 fitted, 1 projected, 4 not in the PCA. 49,400 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![One same-genome pair (both dropped) and one parent-offspring pair (one kept) stand apart; every other pair is background.](figures/relatedness.png)

One same-genome pair (both dropped) and one parent-offspring pair (one kept) stand apart; every other pair is background.

1953 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 1 measured samples are assigned to no population; their pairs are shown separately.

[1953 of 2016 possible pairs (TSV)](kinship.tsv) among 64 samples were measured. 63 pairs have no usable measurement; a missing pair is not evidence that two samples are unrelated. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Filtered F against median genotype depth shows no depth-driven heterozygote loss; northern Hudson Bay animals and the lone DISCOVAR genome sit at the high end.](figures/heterozygosity.png)

Filtered F against median genotype depth shows no depth-driven heterozygote loss; northern Hudson Bay animals and the lone DISCOVAR genome sit at the high end.

63 of 65 samples have filtered estimates. Pipeline F is available for 63 of them.

## Populations

### Baffin Bay

51 samples. P2 assigns every one of these harvesting communities to its western Baffin Island (Grise Fiord, Resolute, Spence Bay) or eastern Baffin Island (Pangnirtung, Broughton Island, Clyde River, Pond Inlet, Arctic Bay, Pelly Bay, Igloolik) subgroup [P2:Results, Population structure], and notes Canada assesses these narwhals as one Baffin Bay population [P2:Discussion]. The two subgroups are combined because differentiation is very low (pairwise FST up to 0.007, [P2:Table S5]), it follows isolation by distance, and Kugaaruk and Igloolik look admixed [P2:Discussion]; in the report PCA they overlap, with Grise Fiord at one end of PC2. Residual west-east structure may matter for fine-scale analyses. The duplicate pair SAMN37748525/SAMN37748583 is included because both of its recorded communities fall in this population.

### Northern Hudson Bay

11 samples. P2 identifies northern Hudson Bay (Naujaat/Repulse Bay) as a separate subgroup [P2:Results, Population structure] with higher inbreeding (FROH) and a much smaller contemporary Ne (395 vs 3,620 and 5,587 for the Baffin Island subgroups) [P2:Results, Measures of genetic diversity] [P2:Table 1] and notes it is assessed as a separate genetic population [P2:Discussion]. The nine de Greef Repulse Bay samples are P2's direct assignment; S_20_00708 (Repulse Bay 2001, [P4:Table S1]) and the white narwhal (Naujaat, [R(SAMN29855413):geo_loc_name]) are added by locality and both sit with the Repulse Bay samples on PC1 of the report PCA (PC1 -0.20 and -0.13 against a Repulse Bay mean of -0.19 and Baffin Bay means of 0.02-0.05).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
