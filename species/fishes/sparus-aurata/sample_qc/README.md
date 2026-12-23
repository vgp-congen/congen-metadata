# *Sparus aurata* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance](provenance.json)

**No default cohort.** None of the 75 samples is a wild or possibly wild sample that passes QC. **3 of 75** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample QC](../sample_qc.tsv) · [Cohort membership](../unrelated.tsv) · [Populations](../populations.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **75** |  |
| Individual WGS of this species | **18** | −57 pools, non-WGS or other species |
| Pass QC | **3** | −15 failed QC |
| Wild or possibly wild | **0** | −3 captive, bred line or unknown |
| Eligible for selection | **0** |  |
| Default cohort | **0** |  |
| Strict subset (also `dna_quality = pass`) | **0** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Atlantic (wild) | 6 | 0 | 0 | 0 | 0 |
| Mediterranean (wild) | 24 | 0 | 0 | 0 | 0 |
| *Unassigned* | 45 | 3 | 0 | 0 | 0 |

For the default cohort, select rows with `in_set = yes` in [unrelated.tsv](../unrelated.tsv). Join tables on `sample_id`.

<details>
<summary>75 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Sbr_wild_1_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325180/) (SAMEA7325180) | Atlantic (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_1_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325181/) (SAMEA7325181) | Atlantic (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_2_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325182/) (SAMEA7325182) | Atlantic (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_2_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325183/) (SAMEA7325183) | Atlantic (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_3_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325184/) (SAMEA7325184) | Atlantic (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_3_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325185/) (SAMEA7325185) | Atlantic (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_10_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325198/) (SAMEA7325198) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_10_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325199/) (SAMEA7325199) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_11_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325200/) (SAMEA7325200) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_11_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325201/) (SAMEA7325201) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_12_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325202/) (SAMEA7325202) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_12_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325203/) (SAMEA7325203) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_13_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325204/) (SAMEA7325204) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_13_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325205/) (SAMEA7325205) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_14_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325206/) (SAMEA7325206) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_14_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325207/) (SAMEA7325207) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_15_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325208/) (SAMEA7325208) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_15_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325209/) (SAMEA7325209) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_4_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325186/) (SAMEA7325186) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_4_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325187/) (SAMEA7325187) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_5_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325188/) (SAMEA7325188) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_5_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325189/) (SAMEA7325189) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_6_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325190/) (SAMEA7325190) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_6_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325191/) (SAMEA7325191) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_7_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325192/) (SAMEA7325192) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_7_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325193/) (SAMEA7325193) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_8_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325194/) (SAMEA7325194) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_8_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325195/) (SAMEA7325195) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_9_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325196/) (SAMEA7325196) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Sbr_wild_9_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325197/) (SAMEA7325197) | Mediterranean (wild) | **QC failure** | pool-seq |  |
| [Disop1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA8065503/) (SAMEA8065503) | — | **QC failure** | pool-seq |  |
| [Dorada-G_3_S2_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172394/) (SAMN12172394) | — | **QC failure** | duplicate of SAMN12172412 | [DEC8](decisions.md#dec8) |
| [Dorada-G_3_S2_L002](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172395/) (SAMN12172395) | — | **QC failure** | duplicate of SAMN12172412 |  |
| [Dorada-G_3_S2_L003](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172396/) (SAMN12172396) | — | **QC failure** | duplicate of SAMN12172412 |  |
| [Dorada-G_3_S2_L004](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172397/) (SAMN12172397) | — | **QC failure** | duplicate of SAMN12172412 |  |
| [Dorada-G_S2_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172398/) (SAMN12172398) | — | **QC failure** | duplicate of SAMN12172412 |  |
| [Dorada-G_S2_L002](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172399/) (SAMN12172399) | — | **QC failure** | duplicate of SAMN12172412 |  |
| [Dorada-G_S2_L003](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172400/) (SAMN12172400) | — | **QC failure** | duplicate of SAMN12172412 |  |
| [Dorada-G_S2_L004](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172401/) (SAMN12172401) | — | **QC failure** | duplicate of SAMN12172412 |  |
| [Dorada_P_3_S1_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172406/) (SAMN12172406) | — | **QC failure** | duplicate of SAMN12172412 |  |
| [Dorada_P_3_S1_L002](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172407/) (SAMN12172407) | — | **QC failure** | duplicate of SAMN12172412 |  |
| [Dorada_P_3_S1_L003](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172408/) (SAMN12172408) | — | **QC failure** | duplicate of SAMN12172412 |  |
| [Dorada_P_3_S1_L004](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172409/) (SAMN12172409) | — | **QC failure** | duplicate of SAMN12172412 |  |
| [Dorada_P_S1_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172410/) (SAMN12172410) | — | **QC failure** | duplicate of SAMN12172412 |  |
| [Dorada_P_S1_L002](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172411/) (SAMN12172411) | — | **QC failure** | duplicate of SAMN12172412 |  |
| [Dorada_P_S1_L003](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172412/) (SAMN12172412) | — | **Sample type** | type bred line (possible) |  |
| [Dorada_P_S1_L004](https://www.ncbi.nlm.nih.gov/biosample/SAMN12172413/) (SAMN12172413) | — | **QC failure** | duplicate of SAMN12172412 |  |
| [Pool B1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6240470/) (SAMEA6240470) | — | **QC failure** | pool-seq |  |
| [SAFR1](https://www.ncbi.nlm.nih.gov/biosample/SAMN38739610/) (SAMN38739610) | — | **QC failure** | pool-seq |  |
| [SANF1F](https://www.ncbi.nlm.nih.gov/biosample/SAMN38739612/) (SAMN38739612) | — | **QC failure** | pool-seq |  |
| [SANF2F](https://www.ncbi.nlm.nih.gov/biosample/SAMN38739614/) (SAMN38739614) | — | **QC failure** | pool-seq |  |
| [SAPH1F](https://www.ncbi.nlm.nih.gov/biosample/SAMN38739616/) (SAMN38739616) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_10_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325158/) (SAMEA7325158) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_10_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325159/) (SAMEA7325159) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_11_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325160/) (SAMEA7325160) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_11_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325161/) (SAMEA7325161) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_12_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325162/) (SAMEA7325162) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_1_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325142/) (SAMEA7325142) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_1_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325143/) (SAMEA7325143) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_2_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325144/) (SAMEA7325144) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_2_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325145/) (SAMEA7325145) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_3_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325146/) (SAMEA7325146) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_3_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325147/) (SAMEA7325147) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_4_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325149/) (SAMEA7325149) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_5_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325150/) (SAMEA7325150) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_5_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325151/) (SAMEA7325151) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_6_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325152/) (SAMEA7325152) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_7_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325153/) (SAMEA7325153) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_8_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325154/) (SAMEA7325154) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_8_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325155/) (SAMEA7325155) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_9_pool1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325156/) (SAMEA7325156) | — | **QC failure** | pool-seq |  |
| [Sbr_farm_9_pool2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7325157/) (SAMEA7325157) | — | **QC failure** | pool-seq |  |
| [fSpaAur1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104384835/) (SAMEA104384835) | — | **Sample type** | type unknown | [DEC7](decisions.md#dec7) |
| [larva_199](https://www.ncbi.nlm.nih.gov/biosample/SAMN07965931/) (SAMN07965931) | — | **Sample type** | type bred line (possible) | [DEC6](decisions.md#dec6) |
| [pool A1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6240348/) (SAMEA6240348) | — | **QC failure** | pool-seq |  |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 3 pass.

## Depth and missingness

![Depth against missingness for all 75 samples: the 57 pools (crosses, failing as pool-seq) sit at high depth and low missingness; the 18 individual-genome records are the reference fish, a doubled-haploid larva and 16 lane files of one IATS male, none of them wild](figures/qc.png)

Depth against missingness for all 75 samples: the 57 pools (crosses, failing as pool-seq) sit at high depth and low missingness; the 18 individual-genome records are the reference fish, a doubled-haploid larva and 16 lane files of one IATS male, none of them wild

75 of 75 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Kinship

![Filtered KING against IBS0 for the 18 individual-genome records: the 16 lane files of the IATS male have almost no opposite homozygotes (one genome); KING itself is depressed by this composition and meaningless for the doubled haploid](figures/relatedness.png)

Filtered KING against IBS0 for the 18 individual-genome records: the 16 lane files of the IATS male have almost no opposite homozygotes (one genome); KING itself is depressed by this composition and meaningless for the doubled haploid

153 pairs plotted. Each panel has its own scales. 18 measured samples are assigned to no population; their pairs are shown separately.

[153 of 153 possible pairs](kinship.tsv) among 18 samples were measured. [Reviewed pairs](pairs.tsv) records the decisions.

## Populations

### Atlantic (wild)

6 samples. P4 genotyped individuals of the same wild populations on the array: "Wild individuals segregate into two closely bound Mediterranean and Atlantic clusters, which is consistent with previous findings indicating a low genetic differentiation between regions" [P4:Discussion 4.2]. These pools come from the Atlantic populations Sbr_wild_1-3 (France, Spain) of P4 Table 1 [P4:Table 1]. Assignment is by the study's population, not by our genotypes (all are pools, excluded from kinship and PCA). Differentiation from the Mediterranean group is low; analysts may combine the two

### Mediterranean (wild)

24 samples. P4 genotyped individuals of the same wild populations on the array: "Wild individuals segregate into two closely bound Mediterranean and Atlantic clusters, which is consistent with previous findings indicating a low genetic differentiation between regions" [P4:Discussion 4.2]. These pools come from the Mediterranean populations Sbr_wild_4-15 (Spain, Tunisia, Italy, Greece, Turkey) of P4 Table 1 [P4:Table 1]. Internal structure was not resolved by P4; a few escapees may be included. Farmed pools are left unassigned (farm stocks, not natural populations)

## Evidence and history

[Current decisions](decisions.md) · [Decision log](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
