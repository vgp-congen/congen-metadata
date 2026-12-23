# *Cuculus canorus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**248 of 323** samples in the default cohort across 3 populations. **306 of 323** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **323** |  |
| Individual WGS of this species | **321** | −2 pools, non-WGS or other species |
| Pass QC | **306** | −15 failed QC |
| Wild or possibly wild | **306** |  |
| Eligible for selection | **303** | −3 withheld (see below) |
| Default cohort | **248** | −55 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **230** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Western Eurasia | 193 | 183 | 183 | 164 | 148 |
| Eastern Asia | 105 | 101 | 101 | 71 | 71 |
| Southwest China (bakeri) | 21 | 20 | 20 | 11 | 11 |
| *Unassigned* | 4 | 2 | 2 | 2 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>75 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [106_CB_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589867/) (SAMN14589867) | Eastern Asia | **Relatedness** | Possible relative of 108_CB_ORW_CHN_F (low confidence). 108_CB_ORW_CHN_F was kept (and 1 more kept relatives) |  |
| [107_CB_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589868/) (SAMN14589868) | Eastern Asia | **Relatedness** | Close relative of 005_CB_ORW_CHN_M (moderate confidence). 005_CB_ORW_CHN_M was kept |  |
| [109_CB_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589870/) (SAMN14589870) | Eastern Asia | **Relatedness** | Close relative of 110_CB_ORW_CHN_F (high confidence). 110_CB_ORW_CHN_F was kept |  |
| [168_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520249/) (SAMN18520249) | Eastern Asia | **Relatedness** | Close relative of 197_CC_ORW_CHN_F (high confidence). 197_CC_ORW_CHN_F was kept |  |
| [170_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520251/) (SAMN18520251) | Eastern Asia | **Relatedness** | Close relative of 165_CC_ORW_CHN_M (high confidence). 165_CC_ORW_CHN_M was kept |  |
| [171_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520252/) (SAMN18520252) | Eastern Asia | **Relatedness** | Close relative of 236_CC_ORW_CHN_M (high confidence). 236_CC_ORW_CHN_M was kept |  |
| [172_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520253/) (SAMN18520253) | Eastern Asia | **Relatedness** | Close relative of 197_CC_ORW_CHN_F (high confidence). 197_CC_ORW_CHN_F was kept |  |
| [174_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520255/) (SAMN18520255) | Eastern Asia | **Relatedness** | Close relative of 236_CC_ORW_CHN_M (high confidence). 236_CC_ORW_CHN_M was kept |  |
| [176_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520257/) (SAMN18520257) | Eastern Asia | **Relatedness** | Close relative of 197_CC_ORW_CHN_F (moderate confidence). 197_CC_ORW_CHN_F was kept |  |
| [177_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520258/) (SAMN18520258) | Eastern Asia | **Relatedness** | Close relative of 167_CC_ORW_CHN_M (high confidence). 167_CC_ORW_CHN_M was kept |  |
| [178_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520259/) (SAMN18520259) | Eastern Asia | **Relatedness** | Close relative of 166_CC_ORW_CHN_M (high confidence). 166_CC_ORW_CHN_M was kept |  |
| [188_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520269/) (SAMN18520269) | Eastern Asia | **Relatedness** | Close relative of 187_CC_ORW_CHN_F (high confidence). 187_CC_ORW_CHN_F was kept | [DEC15](decisions.md#dec15) |
| [190_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520271/) (SAMN18520271) | Eastern Asia | **Relatedness** | Close relative of 187_CC_ORW_CHN_F (high confidence). 187_CC_ORW_CHN_F was kept |  |
| [191_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520272/) (SAMN18520272) | Eastern Asia | **Relatedness** | Close relative of 187_CC_ORW_CHN_F (high confidence). 187_CC_ORW_CHN_F was kept |  |
| [192_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520273/) (SAMN18520273) | Eastern Asia | **QC failure** | duplicate of SAMN18520269 | [DEC15](decisions.md#dec15) |
| [198_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520279/) (SAMN18520279) | Eastern Asia | **Relatedness** | Close relative of 197_CC_ORW_CHN_F (high confidence). 197_CC_ORW_CHN_F was kept |  |
| [200_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520281/) (SAMN18520281) | Eastern Asia | **Relatedness** | Close relative of 235_CC_ORW_CHN_M (high confidence). 235_CC_ORW_CHN_M was kept |  |
| [201_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520282/) (SAMN18520282) | Eastern Asia | **Relatedness** | Close relative of 197_CC_ORW_CHN_F (high confidence). 197_CC_ORW_CHN_F was kept |  |
| [203_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520284/) (SAMN18520284) | Eastern Asia | **Relatedness** | Close relative of 197_CC_ORW_CHN_F (high confidence). 197_CC_ORW_CHN_F was kept |  |
| [204_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520285/) (SAMN18520285) | Eastern Asia | **Relatedness** | Close relative of 207_CC_ORW_CHN_F (high confidence). 207_CC_ORW_CHN_F was kept |  |
| [206_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520287/) (SAMN18520287) | Eastern Asia | **Relatedness** | Close relative of 165_CC_ORW_CHN_M (high confidence). 165_CC_ORW_CHN_M was kept |  |
| [210_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520291/) (SAMN18520291) | Eastern Asia | **QC failure** | duplicate of SAMN18520290 | [DEC17](decisions.md#dec17), [DEC22](decisions.md#dec22) |
| [234_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521670/) (SAMN18521670) | Eastern Asia | **Relatedness** | Close relative of 187_CC_ORW_CHN_F (high confidence). 187_CC_ORW_CHN_F was kept |  |
| [237_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521673/) (SAMN18521673) | Eastern Asia | **QC failure** | QC fail: mixed DNA (allele-balance shift toward SAMN18521677, Z heterozygosity in a female) |  |
| [238_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521674/) (SAMN18521674) | Eastern Asia | **Relatedness** | Close relative of 236_CC_ORW_CHN_M (high confidence). 236_CC_ORW_CHN_M was kept |  |
| [239_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521675/) (SAMN18521675) | Eastern Asia | **QC failure** | QC fail: mixed DNA (allele-balance shift toward SAMN18520290, Z heterozygosity in a female) |  |
| [241_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521677/) (SAMN18521677) | Eastern Asia | **Relatedness** | Close relative of 197_CC_ORW_CHN_F (high confidence). 197_CC_ORW_CHN_F was kept |  |
| [242_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521678/) (SAMN18521678) | Eastern Asia | **Relatedness** | Close relative of 209_CC_ORW_CHN_F (high confidence). 209_CC_ORW_CHN_F was kept |  |
| [243_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521679/) (SAMN18521679) | Eastern Asia | **Relatedness** | Close relative of 236_CC_ORW_CHN_M (high confidence). 236_CC_ORW_CHN_M was kept |  |
| [265_CC_DRD_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559711/) (SAMN18559711) | Eastern Asia | **Relatedness** | Close relative of 267_CC_DRD_RUS_M (high confidence). 267_CC_DRD_RUS_M was kept |  |
| [269_CC_TBW_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559715/) (SAMN18559715) | Eastern Asia | **Relatedness** | Close relative of 271_CC_TBW_RUS_M (high confidence). 271_CC_TBW_RUS_M was kept |  |
| [272_CC_TBW_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559718/) (SAMN18559718) | Eastern Asia | **DNA quality** | flag: DNA quality concern (Z heterozygosity in a female with an allele-balance shift, possible low-level mixed DNA). Check Z-linked read allele fractions in the BAM against other female embryos |  |
| [292_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559738/) (SAMN18559738) | Eastern Asia | **DNA quality** | flag: DNA quality concern (allele-balance shift with other-allele reads at homozygous calls, possible low-level contamination). Check read allele fractions in the BAM against Sakhalin muscle samples |  |
| [394_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559840/) (SAMN18559840) | Eastern Asia | **Relatedness** | Close relative of 142_CC_UNK_RUS_M (high confidence). 142_CC_UNK_RUS_M was kept |  |
| [004_CB_ATP_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427325/) (SAMN14427325) | Southwest China (bakeri) | **Relatedness** | Close relative of 003_CB_ATP_CHN_M (moderate confidence). 003_CB_ATP_CHN_M was kept |  |
| [179_CB_GBC_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520260/) (SAMN18520260) | Southwest China (bakeri) | **Relatedness** | Close relative of 213_CB_GBC_CHN_F (high confidence). 213_CB_GBC_CHN_F was kept |  |
| [181_CB_GBC_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520262/) (SAMN18520262) | Southwest China (bakeri) | **Relatedness** | Close relative of 213_CB_GBC_CHN_F (high confidence). 213_CB_GBC_CHN_F was kept |  |
| [211_CB_GBC_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520292/) (SAMN18520292) | Southwest China (bakeri) | **Relatedness** | Close relative of 213_CB_GBC_CHN_F (high confidence). 213_CB_GBC_CHN_F was kept |  |
| [212_CB_GBC_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520293/) (SAMN18520293) | Southwest China (bakeri) | **Relatedness** | Close relative of 213_CB_GBC_CHN_F (high confidence). 213_CB_GBC_CHN_F was kept |  |
| [214_CB_GBC_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520295/) (SAMN18520295) | Southwest China (bakeri) | **Relatedness** | Close relative of 213_CB_GBC_CHN_F (high confidence). 213_CB_GBC_CHN_F was kept |  |
| [216_CB_GBC_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520297/) (SAMN18520297) | Southwest China (bakeri) | **Relatedness** | Close relative of 213_CB_GBC_CHN_F (high confidence). 213_CB_GBC_CHN_F was kept |  |
| [228_CB_GBC_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521664/) (SAMN18521664) | Southwest China (bakeri) | **Relatedness** | Close relative of 213_CB_GBC_CHN_F (high confidence). 213_CB_GBC_CHN_F was kept |  |
| [245_CB_OMR_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521681/) (SAMN18521681) | Southwest China (bakeri) | **Relatedness** | Possible relative of 215_CB_GBC_CHN_F (low confidence). 215_CB_GBC_CHN_F was kept |  |
| [246_CB_ASC_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521682/) (SAMN18521682) | Southwest China (bakeri) | **QC failure** | duplicate of SAMN18520298 | [DEC16](decisions.md#dec16) |
| [023_CC_RED_FIN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427344/) (SAMN14427344) | Western Eurasia | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion, excess heterozygosity, Z heterozygosity in a female) |  |
| [027_CC_BRA_FIN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427348/) (SAMN14427348) | Western Eurasia | **Relatedness** | Close relative of 084_CC_BRA_FIN_M (high confidence). 084_CC_BRA_FIN_M was kept |  |
| [028_CC_BRA_FIN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427349/) (SAMN14427349) | Western Eurasia | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion, excess heterozygosity, Z heterozygosity in a female) |  |
| [040_CC_ERW_DNK_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427361/) (SAMN14427361) | Western Eurasia | **Relatedness** | Close relative of 037_CC_ERW_DNK_M (high confidence). 037_CC_ERW_DNK_M was kept |  |
| [064_CC_GRW_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589825/) (SAMN14589825) | Western Eurasia | **QC failure** | duplicate of SAMN14589838 | [DEC14](decisions.md#dec14) |
| [073_CC_MSH_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589834/) (SAMN14589834) | Western Eurasia | **Relatedness** | Close relative of 072_CC_MSH_BGR_F (high confidence). 072_CC_MSH_BGR_F was kept |  |
| [075_CC_MSH_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589836/) (SAMN14589836) | Western Eurasia | **Relatedness** | Close relative of 071_CC_GRW_BGR_F (high confidence). 071_CC_GRW_BGR_F was kept (and 1 more kept relatives) |  |
| [079_CC_MSH_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589840/) (SAMN14589840) | Western Eurasia | **Relatedness** | Close relative of 071_CC_GRW_BGR_F (high confidence). 071_CC_GRW_BGR_F was kept (and 1 more kept relatives) |  |
| [088_CC_RED_FIN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589849/) (SAMN14589849) | Western Eurasia | **Relatedness** | Close relative of 010_CC_RED_FIN_F (high confidence). 010_CC_RED_FIN_F was kept |  |
| [090_CC_RED_FIN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589851/) (SAMN14589851) | Western Eurasia | **Relatedness** | Close relative of 025_CC_RED_FIN_F (high confidence). 025_CC_RED_FIN_F was kept |  |
| [091_CC_RED_FIN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589852/) (SAMN14589852) | Western Eurasia | **Relatedness** | Close relative of 010_CC_RED_FIN_F (high confidence). 010_CC_RED_FIN_F was kept |  |
| [092_CC_RED_FIN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589853/) (SAMN14589853) | Western Eurasia | **Relatedness** | Close relative of 087_CC_RED_FIN_M (moderate confidence). 087_CC_RED_FIN_M was kept |  |
| [093_CC_RED_FIN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589854/) (SAMN14589854) | Western Eurasia | **Relatedness** | Close relative of 021_CC_RED_FIN_F (high confidence). 021_CC_RED_FIN_F was kept (and 1 more kept relatives) |  |
| [101_CC_ERW_SPA_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589862/) (SAMN14589862) | Western Eurasia | **Relatedness** | Possible relative of 102_CC_ERW_SPA_F (low confidence). 102_CC_ERW_SPA_F was kept |  |
| [103_CC_ERW_SPA_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589864/) (SAMN14589864) | Western Eurasia | **Relatedness** | Close relative of 102_CC_ERW_SPA_F (high confidence). 102_CC_ERW_SPA_F was kept |  |
| [115_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN15783693/) (SAMN15783693) | Western Eurasia | **DNA quality** | flag: DNA quality concern (allele-balance shift with excess heterozygosity, possible low-level mixed DNA). Check read allele fractions at heterozygous sites in the BAM against clean BTO feather samples |  |
| [117_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN15783695/) (SAMN15783695) | Western Eurasia | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion, excess heterozygosity, W-linked calls in a male) |  |
| [122_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824930/) (SAMN16824930) | Western Eurasia | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygosity |  |
| [128_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824936/) (SAMN16824936) | Western Eurasia | **QC failure** | QC fail: mixed DNA (allele-balance shift toward SAMN16824937, excess heterozygosity) |  |
| [129_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824937/) (SAMN16824937) | Western Eurasia | **QC failure** | QC fail: mixed DNA (allele-balance shift toward SAMN16824936, excess heterozygosity) |  |
| [137_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824945/) (SAMN16824945) | Western Eurasia | **QC failure** | QC fail: mixed DNA (allele-balance shift toward SAMN16824938, excess heterozygosity) |  |
| [139_CC_BTO_BLR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824947/) (SAMN16824947) | Western Eurasia | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygosity |  |
| [146_CC_GRW_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824909/) (SAMN16824909) | Western Eurasia | **Relatedness** | Close relative of 067_CC_GRW_BGR_M (high confidence). 067_CC_GRW_BGR_M was kept |  |
| [147_CC_GRW_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824910/) (SAMN16824910) | Western Eurasia | **Relatedness** | Close relative of 068_CC_GRW_BGR_F (high confidence). 068_CC_GRW_BGR_F was kept |  |
| [148_CC_MSH_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824911/) (SAMN16824911) | Western Eurasia | **Relatedness** | Close relative of 071_CC_GRW_BGR_F (moderate confidence). 071_CC_GRW_BGR_F was kept (and 1 more kept relatives) |  |
| [149_CC_GRW_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824912/) (SAMN16824912) | Western Eurasia | **Relatedness** | Close relative of 060_CC_GRW_BGR_F (high confidence). 060_CC_GRW_BGR_F was kept |  |
| [152_CC_GRW_CZE_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824915/) (SAMN16824915) | Western Eurasia | **Relatedness** | Close relative of 156_CC_GRW_CZE_M (high confidence). 156_CC_GRW_CZE_M was kept |  |
| [155_CC_GRW_CZE_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824918/) (SAMN16824918) | Western Eurasia | **Relatedness** | Close relative of 151_CC_GRW_CZE_F (high confidence). 151_CC_GRW_CZE_F was kept |  |
| [BGI_N303](https://www.ncbi.nlm.nih.gov/biosample/SAMN02298149/) (SAMN02298149) | Western Eurasia | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygosity | [DEC2](decisions.md#dec2), [DEC6](decisions.md#dec6) |
| [251_CC_BRA_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559697/) (SAMN18559697) | — | **QC failure** | other species: Cuculus optatus | [DEC5](decisions.md#dec5) |
| [302_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559748/) (SAMN18559748) | — | **QC failure** | other species: Cuculus optatus | [DEC4](decisions.md#dec4) |

</details>

<details>
<summary>Samples in the default cohort (248)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [001_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427322/) (SAMN14427322) | Eastern Asia | pass |
| [002_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427323/) (SAMN14427323) | Eastern Asia | pass |
| [003_CB_ATP_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427324/) (SAMN14427324) | Eastern Asia | pass |
| [005_CB_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427326/) (SAMN14427326) | Eastern Asia | pass |
| [104_CB_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589865/) (SAMN14589865) | Eastern Asia | pass |
| [105_CB_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589866/) (SAMN14589866) | Eastern Asia | pass |
| [108_CB_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589869/) (SAMN14589869) | Eastern Asia | pass |
| [110_CB_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589871/) (SAMN14589871) | Eastern Asia | pass |
| [142_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824927/) (SAMN16824927) | Eastern Asia | pass |
| [143_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824928/) (SAMN16824928) | Eastern Asia | pass |
| [159_CC_UNK_MON_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824922/) (SAMN16824922) | Eastern Asia | pass |
| [160_CC_UNK_MON_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824923/) (SAMN16824923) | Eastern Asia | pass |
| [161_CC_UNK_MON_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824924/) (SAMN16824924) | Eastern Asia | pass |
| [162_CC_UNK_MON_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824925/) (SAMN16824925) | Eastern Asia | pass |
| [164_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520245/) (SAMN18520245) | Eastern Asia | pass |
| [165_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520246/) (SAMN18520246) | Eastern Asia | pass |
| [166_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520247/) (SAMN18520247) | Eastern Asia | pass |
| [167_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520248/) (SAMN18520248) | Eastern Asia | pass |
| [169_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520250/) (SAMN18520250) | Eastern Asia | pass |
| [173_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520254/) (SAMN18520254) | Eastern Asia | pass |
| [175_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520256/) (SAMN18520256) | Eastern Asia | pass |
| [186_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520267/) (SAMN18520267) | Eastern Asia | pass |
| [187_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520268/) (SAMN18520268) | Eastern Asia | pass |
| [189_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520270/) (SAMN18520270) | Eastern Asia | pass |
| [193_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520274/) (SAMN18520274) | Eastern Asia | pass |
| [194_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520275/) (SAMN18520275) | Eastern Asia | pass |
| [195_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520276/) (SAMN18520276) | Eastern Asia | pass |
| [196_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520277/) (SAMN18520277) | Eastern Asia | pass |
| [197_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520278/) (SAMN18520278) | Eastern Asia | pass |
| [199_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520280/) (SAMN18520280) | Eastern Asia | pass |
| [202_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520283/) (SAMN18520283) | Eastern Asia | pass |
| [205_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520286/) (SAMN18520286) | Eastern Asia | pass |
| [207_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520288/) (SAMN18520288) | Eastern Asia | pass |
| [208_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520289/) (SAMN18520289) | Eastern Asia | pass |
| [209_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520290/) (SAMN18520290) | Eastern Asia | pass |
| [231_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521667/) (SAMN18521667) | Eastern Asia | pass |
| [232_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521668/) (SAMN18521668) | Eastern Asia | pass |
| [235_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521671/) (SAMN18521671) | Eastern Asia | pass |
| [236_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521672/) (SAMN18521672) | Eastern Asia | pass |
| [240_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521676/) (SAMN18521676) | Eastern Asia | pass |
| [244_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521680/) (SAMN18521680) | Eastern Asia | pass |
| [250_CC_MWB_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559696/) (SAMN18559696) | Eastern Asia | pass |
| [259_CC_SRT_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559705/) (SAMN18559705) | Eastern Asia | pass |
| [260_CC_SRT_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559706/) (SAMN18559706) | Eastern Asia | pass |
| [261_CC_BFB_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559707/) (SAMN18559707) | Eastern Asia | pass |
| [262_CC_BFB_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559708/) (SAMN18559708) | Eastern Asia | pass |
| [264_CC_DRD_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559710/) (SAMN18559710) | Eastern Asia | pass |
| [266_CC_DRD_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559712/) (SAMN18559712) | Eastern Asia | pass |
| [267_CC_DRD_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559713/) (SAMN18559713) | Eastern Asia | pass |
| [268_CC_TBW_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559714/) (SAMN18559714) | Eastern Asia | pass |
| [270_CC_TBW_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559716/) (SAMN18559716) | Eastern Asia | pass |
| [271_CC_TBW_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559717/) (SAMN18559717) | Eastern Asia | pass |
| [273_CC_TBW_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559719/) (SAMN18559719) | Eastern Asia | pass |
| [276_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559722/) (SAMN18559722) | Eastern Asia | pass |
| [277_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559723/) (SAMN18559723) | Eastern Asia | pass |
| [282_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559728/) (SAMN18559728) | Eastern Asia | pass |
| [283_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559729/) (SAMN18559729) | Eastern Asia | pass |
| [284_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559730/) (SAMN18559730) | Eastern Asia | pass |
| [285_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559731/) (SAMN18559731) | Eastern Asia | pass |
| [286_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559732/) (SAMN18559732) | Eastern Asia | pass |
| [288_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559734/) (SAMN18559734) | Eastern Asia | pass |
| [289_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559735/) (SAMN18559735) | Eastern Asia | pass |
| [290_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559736/) (SAMN18559736) | Eastern Asia | pass |
| [291_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559737/) (SAMN18559737) | Eastern Asia | pass |
| [293_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559739/) (SAMN18559739) | Eastern Asia | pass |
| [294_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559740/) (SAMN18559740) | Eastern Asia | pass |
| [295_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559741/) (SAMN18559741) | Eastern Asia | pass |
| [296_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559742/) (SAMN18559742) | Eastern Asia | pass |
| [393_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559839/) (SAMN18559839) | Eastern Asia | pass |
| [395_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559841/) (SAMN18559841) | Eastern Asia | pass |
| [408_CC_TBW_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559854/) (SAMN18559854) | Eastern Asia | pass |
| [006_CB_ATP_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427327/) (SAMN14427327) | Southwest China (bakeri) | pass |
| [007_CB_ATP_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427328/) (SAMN14427328) | Southwest China (bakeri) | pass |
| [180_CB_DRD_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520261/) (SAMN18520261) | Southwest China (bakeri) | pass |
| [182_CB_GBC_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520263/) (SAMN18520263) | Southwest China (bakeri) | pass |
| [183_CB_OMR_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520264/) (SAMN18520264) | Southwest China (bakeri) | pass |
| [185_CB_OMR_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520266/) (SAMN18520266) | Southwest China (bakeri) | pass |
| [213_CB_GBC_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520294/) (SAMN18520294) | Southwest China (bakeri) | pass |
| [215_CB_GBC_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520296/) (SAMN18520296) | Southwest China (bakeri) | pass |
| [217_CB_ASC_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520298/) (SAMN18520298) | Southwest China (bakeri) | pass |
| [229_CB_GBC_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521665/) (SAMN18521665) | Southwest China (bakeri) | pass |
| [230_CB_ASC_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521666/) (SAMN18521666) | Southwest China (bakeri) | pass |
| [008_CC_RED_FIN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427329/) (SAMN14427329) | Western Eurasia | pass |
| [009_CC_RED_FIN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427330/) (SAMN14427330) | Western Eurasia | pass |
| [010_CC_RED_FIN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427331/) (SAMN14427331) | Western Eurasia | pass |
| [013_CC_GRW_HUN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427334/) (SAMN14427334) | Western Eurasia | pass |
| [014_CC_GRW_HUN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427335/) (SAMN14427335) | Western Eurasia | pass |
| [015_CC_GRW_HUN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427336/) (SAMN14427336) | Western Eurasia | pass |
| [016_CC_GRW_HUN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427337/) (SAMN14427337) | Western Eurasia | pass |
| [017_CC_GRW_HUN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427338/) (SAMN14427338) | Western Eurasia | pass |
| [018_CC_GRW_HUN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427339/) (SAMN14427339) | Western Eurasia | pass |
| [019_CC_GRW_HUN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427340/) (SAMN14427340) | Western Eurasia | pass |
| [020_CC_GRW_HUN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427341/) (SAMN14427341) | Western Eurasia | pass |
| [021_CC_RED_FIN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427342/) (SAMN14427342) | Western Eurasia | pass |
| [022_CC_RED_FIN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427343/) (SAMN14427343) | Western Eurasia | pass |
| [024_CC_RED_FIN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427345/) (SAMN14427345) | Western Eurasia | pass |
| [025_CC_RED_FIN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427346/) (SAMN14427346) | Western Eurasia | pass |
| [026_CC_RED_FIN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427347/) (SAMN14427347) | Western Eurasia | pass |
| [029_CC_BRA_FIN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427350/) (SAMN14427350) | Western Eurasia | pass |
| [030_CC_MPT_NOR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427351/) (SAMN14427351) | Western Eurasia | pass |
| [031_CC_MPT_SWE_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427352/) (SAMN14427352) | Western Eurasia | pass |
| [032_CC_MPT_NOR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427353/) (SAMN14427353) | Western Eurasia | pass |
| [033_CC_MPT_NOR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427354/) (SAMN14427354) | Western Eurasia | pass |
| [034_CC_MPT_NOR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427355/) (SAMN14427355) | Western Eurasia | pass |
| [035_CC_MPT_NOR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427356/) (SAMN14427356) | Western Eurasia | pass |
| [036_CC_MPT_NOR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427357/) (SAMN14427357) | Western Eurasia | pass |
| [037_CC_ERW_DNK_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427358/) (SAMN14427358) | Western Eurasia | pass |
| [038_CC_ERW_DNK_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427359/) (SAMN14427359) | Western Eurasia | pass |
| [039_CC_ERW_DNK_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427360/) (SAMN14427360) | Western Eurasia | pass |
| [042_CC_GRW_HUN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427363/) (SAMN14427363) | Western Eurasia | pass |
| [043_CC_RED_FIN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427364/) (SAMN14427364) | Western Eurasia | pass |
| [053_CC_RED_FIN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427372/) (SAMN14427372) | Western Eurasia | pass |
| [054_CC_RED_FIN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427373/) (SAMN14427373) | Western Eurasia | pass |
| [056_CC_COR_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589817/) (SAMN14589817) | Western Eurasia | pass |
| [057_CC_COR_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589818/) (SAMN14589818) | Western Eurasia | pass |
| [058_CC_COR_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589819/) (SAMN14589819) | Western Eurasia | pass |
| [059_CC_COR_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589820/) (SAMN14589820) | Western Eurasia | pass |
| [060_CC_GRW_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589821/) (SAMN14589821) | Western Eurasia | pass |
| [061_CC_GRW_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589822/) (SAMN14589822) | Western Eurasia | pass |
| [062_CC_GRW_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589823/) (SAMN14589823) | Western Eurasia | pass |
| [063_CC_GRW_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589824/) (SAMN14589824) | Western Eurasia | pass |
| [065_CC_GRW_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589826/) (SAMN14589826) | Western Eurasia | pass |
| [066_CC_GRW_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589827/) (SAMN14589827) | Western Eurasia | pass |
| [067_CC_GRW_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589828/) (SAMN14589828) | Western Eurasia | pass |
| [068_CC_GRW_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589829/) (SAMN14589829) | Western Eurasia | pass |
| [069_CC_GRW_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589830/) (SAMN14589830) | Western Eurasia | pass |
| [070_CC_GRW_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589831/) (SAMN14589831) | Western Eurasia | pass |
| [071_CC_GRW_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589832/) (SAMN14589832) | Western Eurasia | pass |
| [072_CC_MSH_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589833/) (SAMN14589833) | Western Eurasia | pass |
| [074_CC_MSH_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589835/) (SAMN14589835) | Western Eurasia | pass |
| [076_CC_MSH_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589837/) (SAMN14589837) | Western Eurasia | pass |
| [077_CC_MSH_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589838/) (SAMN14589838) | Western Eurasia | pass |
| [078_CC_MSH_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589839/) (SAMN14589839) | Western Eurasia | pass |
| [080_CC_MSH_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589841/) (SAMN14589841) | Western Eurasia | pass |
| [081_CC_ERW_CZE_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589842/) (SAMN14589842) | Western Eurasia | pass |
| [082_CC_ERW_CZE_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589843/) (SAMN14589843) | Western Eurasia | pass |
| [083_CC_ERW_DEU_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589844/) (SAMN14589844) | Western Eurasia | pass |
| [084_CC_BRA_FIN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589845/) (SAMN14589845) | Western Eurasia | pass |
| [085_CC_RED_FIN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589846/) (SAMN14589846) | Western Eurasia | pass |
| [086_CC_RED_FIN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589847/) (SAMN14589847) | Western Eurasia | pass |
| [087_CC_RED_FIN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589848/) (SAMN14589848) | Western Eurasia | pass |
| [089_CC_RED_FIN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589850/) (SAMN14589850) | Western Eurasia | pass |
| [094_CC_RED_FIN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589855/) (SAMN14589855) | Western Eurasia | pass |
| [095_CC_RED_FIN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589856/) (SAMN14589856) | Western Eurasia | pass |
| [096_CC_GRW_HUN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589857/) (SAMN14589857) | Western Eurasia | pass |
| [097_CC_GRW_HUN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589858/) (SAMN14589858) | Western Eurasia | pass |
| [098_CC_ERW_POL_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589859/) (SAMN14589859) | Western Eurasia | pass |
| [099_CC_ERW_POL_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589860/) (SAMN14589860) | Western Eurasia | pass |
| [100_CC_ERW_POL_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589861/) (SAMN14589861) | Western Eurasia | pass |
| [102_CC_ERW_SPA_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589863/) (SAMN14589863) | Western Eurasia | pass |
| [113_CC_BTO_ENG_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN15783691/) (SAMN15783691) | Western Eurasia | pass |
| [114_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN15783692/) (SAMN15783692) | Western Eurasia | pass |
| [116_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN15783694/) (SAMN15783694) | Western Eurasia | pass |
| [118_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN15783696/) (SAMN15783696) | Western Eurasia | pass |
| [119_CC_BTO_ENG_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN15783697/) (SAMN15783697) | Western Eurasia | pass |
| [120_CC_BTO_ENG_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN15783698/) (SAMN15783698) | Western Eurasia | pass |
| [121_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824929/) (SAMN16824929) | Western Eurasia | pass |
| [123_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824931/) (SAMN16824931) | Western Eurasia | pass |
| [124_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824932/) (SAMN16824932) | Western Eurasia | pass |
| [125_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824933/) (SAMN16824933) | Western Eurasia | pass |
| [126_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824934/) (SAMN16824934) | Western Eurasia | pass |
| [127_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824935/) (SAMN16824935) | Western Eurasia | pass |
| [130_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824938/) (SAMN16824938) | Western Eurasia | pass |
| [131_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824939/) (SAMN16824939) | Western Eurasia | pass |
| [132_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824940/) (SAMN16824940) | Western Eurasia | pass |
| [133_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824941/) (SAMN16824941) | Western Eurasia | pass |
| [134_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824942/) (SAMN16824942) | Western Eurasia | pass |
| [135_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824943/) (SAMN16824943) | Western Eurasia | pass |
| [136_CC_BTO_ENG_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824944/) (SAMN16824944) | Western Eurasia | pass |
| [138_CC_BTO_BLR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824946/) (SAMN16824946) | Western Eurasia | pass |
| [140_CC_BTO_BLR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824948/) (SAMN16824948) | Western Eurasia | pass |
| [141_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824926/) (SAMN16824926) | Western Eurasia | pass |
| [144_CC_GRW_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824907/) (SAMN16824907) | Western Eurasia | pass |
| [145_CC_GRW_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824908/) (SAMN16824908) | Western Eurasia | pass |
| [150_CC_GRW_CZE_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824913/) (SAMN16824913) | Western Eurasia | pass |
| [151_CC_GRW_CZE_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824914/) (SAMN16824914) | Western Eurasia | pass |
| [153_CC_ERW_CZE_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824916/) (SAMN16824916) | Western Eurasia | pass |
| [154_CC_GRW_CZE_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824917/) (SAMN16824917) | Western Eurasia | pass |
| [156_CC_GRW_CZE_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824919/) (SAMN16824919) | Western Eurasia | pass |
| [157_CC_GRW_CZE_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN16824920/) (SAMN16824920) | Western Eurasia | pass |
| [184_CC_IBS_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520265/) (SAMN18520265) | Western Eurasia | pass |
| [218_CC_IBS_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521654/) (SAMN18521654) | Western Eurasia | pass |
| [219_CC_IBS_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521655/) (SAMN18521655) | Western Eurasia | pass |
| [222_CC_IBS_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521658/) (SAMN18521658) | Western Eurasia | pass with notes |
| [225_CC_IBS_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521661/) (SAMN18521661) | Western Eurasia | pass |
| [227_CC_IBS_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18521663/) (SAMN18521663) | Western Eurasia | pass |
| [252_CC_SRT_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559698/) (SAMN18559698) | Western Eurasia | pass |
| [254_CC_SRT_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559700/) (SAMN18559700) | Western Eurasia | pass |
| [255_CC_SRT_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559701/) (SAMN18559701) | Western Eurasia | pass |
| [256_CC_SRT_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559702/) (SAMN18559702) | Western Eurasia | pass |
| [258_CC_SRT_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559704/) (SAMN18559704) | Western Eurasia | pass |
| [274_CC_UNK_BLR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559720/) (SAMN18559720) | Western Eurasia | pass |
| [275_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559721/) (SAMN18559721) | Western Eurasia | pass |
| [278_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559724/) (SAMN18559724) | Western Eurasia | pass |
| [279_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559725/) (SAMN18559725) | Western Eurasia | pass |
| [280_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559726/) (SAMN18559726) | Western Eurasia | pass |
| [281_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559727/) (SAMN18559727) | Western Eurasia | pass |
| [287_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559733/) (SAMN18559733) | Western Eurasia | pass |
| [297_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559743/) (SAMN18559743) | Western Eurasia | pass |
| [298_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559744/) (SAMN18559744) | Western Eurasia | pass |
| [299_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559745/) (SAMN18559745) | Western Eurasia | pass |
| [300_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559746/) (SAMN18559746) | Western Eurasia | pass |
| [301_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559747/) (SAMN18559747) | Western Eurasia | pass |
| [303_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559749/) (SAMN18559749) | Western Eurasia | pass |
| [304_CC_UNK_RUS_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559750/) (SAMN18559750) | Western Eurasia | pass |
| [392_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559838/) (SAMN18559838) | Western Eurasia | pass |
| [396_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559842/) (SAMN18559842) | Western Eurasia | pass |
| [397_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559843/) (SAMN18559843) | Western Eurasia | pass |
| [398_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559844/) (SAMN18559844) | Western Eurasia | pass |
| [399_CC_UNK_RUS_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN18559845/) (SAMN18559845) | Western Eurasia | pass |
| [409_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327845/) (SAMN35327845) | Western Eurasia | pass |
| [410_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327838/) (SAMN35327838) | Western Eurasia | pass |
| [411_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327839/) (SAMN35327839) | Western Eurasia | pass with notes |
| [412_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327840/) (SAMN35327840) | Western Eurasia | pass |
| [413_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327841/) (SAMN35327841) | Western Eurasia | pass |
| [414_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327842/) (SAMN35327842) | Western Eurasia | pass |
| [415_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327843/) (SAMN35327843) | Western Eurasia | pass |
| [416_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327844/) (SAMN35327844) | Western Eurasia | pass |
| [417_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327825/) (SAMN35327825) | Western Eurasia | pass |
| [418_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327826/) (SAMN35327826) | Western Eurasia | pass |
| [419_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327827/) (SAMN35327827) | Western Eurasia | pass |
| [420_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327828/) (SAMN35327828) | Western Eurasia | pass |
| [421_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327829/) (SAMN35327829) | Western Eurasia | pass |
| [422_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327830/) (SAMN35327830) | Western Eurasia | pass |
| [423_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327831/) (SAMN35327831) | Western Eurasia | pass |
| [424_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327832/) (SAMN35327832) | Western Eurasia | pass |
| [425_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327846/) (SAMN35327846) | Western Eurasia | pass |
| [426_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327833/) (SAMN35327833) | Western Eurasia | pass |
| [427_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327834/) (SAMN35327834) | Western Eurasia | pass |
| [428_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327835/) (SAMN35327835) | Western Eurasia | pass |
| [429_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327836/) (SAMN35327836) | Western Eurasia | pass |
| [430_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327837/) (SAMN35327837) | Western Eurasia | pass |
| [431_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327847/) (SAMN35327847) | Western Eurasia | pass with notes |
| [432_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327848/) (SAMN35327848) | Western Eurasia | pass with notes |
| [434_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327850/) (SAMN35327850) | Western Eurasia | pass with notes |
| [436_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327852/) (SAMN35327852) | Western Eurasia | pass with notes |
| [437_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327853/) (SAMN35327853) | Western Eurasia | pass with notes |
| [438_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327854/) (SAMN35327854) | Western Eurasia | pass with notes |
| [439_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327855/) (SAMN35327855) | Western Eurasia | pass with notes |
| [440_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327856/) (SAMN35327856) | Western Eurasia | pass with notes |
| [441_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327857/) (SAMN35327857) | Western Eurasia | pass with notes |
| [442_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327858/) (SAMN35327858) | Western Eurasia | pass with notes |
| [443_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327859/) (SAMN35327859) | Western Eurasia | pass with notes |
| [444_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327860/) (SAMN35327860) | Western Eurasia | pass with notes |
| [445_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327861/) (SAMN35327861) | Western Eurasia | pass with notes |
| [446_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327862/) (SAMN35327862) | Western Eurasia | pass with notes |
| [433_CC_rufous](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327849/) (SAMN35327849) | — | pass with notes |
| [435_CC_grey](https://www.ncbi.nlm.nih.gov/biosample/SAMN35327851/) (SAMN35327851) | — | pass with notes |

</details>

## Open questions

2 questions are still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC18](decisions.md#dec18) | Should first-degree relatives (likely offspring) of the genome individual be kept out of the default cohort like its parents? | interim: no; POLICY 38 names only the genome individual and its parents, so they stay eligible and ordinary sibling pruning keeps one (SAMN16824919) | 2 |
| [DEC22](decisions.md#dec22) | May a same-genome pair whose records disagree on nest coordinates (13 km) keep one representative with provenance reduced to the shared detail, or are the records irreconcilable (drop both)? | interim: keep SAMN18520290 with country-only provenance (DEC17) | 2 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 284 pass · 19 pass with notes · 3 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **230 of 248** samples in the default cohort.

**115_CC_BTO_ENG_M** (SAMN15783693) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance shift with excess heterozygosity, possible low-level mixed DNA). Check read allele fractions at heterozygous sites in the BAM against clean BTO feather samples; flag: anomalous pattern in QC review (low mapping rate)

**222_CC_IBS_CHN_F** (SAMN18521658) · pass with notes · in the default cohort  
DNA quality note: shallow library (5.6x, 41% duplicates) with a damage-type transition excess among allele-imbalanced heterozygotes and a heterozygote deficit consistent with dropout, kinship ordinary at depth-appropriate filters; flag: anomalous pattern in QC review (low mapping rate)

**242_CC_ORW_CHN_F** (SAMN18521678) · pass with notes · outside the cohort  
DNA quality note: mild allele-balance shift without corroborating Z heterozygosity or other-allele reads at homozygous calls

**272_CC_TBW_RUS_F** (SAMN18559718) · pass with concern · outside the cohort  
flag: DNA quality concern (Z heterozygosity in a female with an allele-balance shift, possible low-level mixed DNA). Check Z-linked read allele fractions in the BAM against other female embryos

**292_CC_UNK_RUS_M** (SAMN18559738) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance shift with other-allele reads at homozygous calls, possible low-level contamination). Check read allele fractions in the BAM against Sakhalin muscle samples

**411_CC_rufous** (SAMN35327839) · pass with notes · in the default cohort  
DNA quality note: mild allele-balance shift without corroborating Z heterozygosity or other-allele reads at homozygous calls

**431_CC_rufous** (SAMN35327847) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 19-April-1896); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**432_CC_grey** (SAMN35327848) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 1927-05-03); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**433_CC_rufous** (SAMN35327849) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 1930-05-30); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**434_CC_rufous** (SAMN35327850) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 1958-05-03); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**435_CC_grey** (SAMN35327851) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 19-April-1896); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**436_CC_rufous** (SAMN35327852) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 19-April-1896); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**437_CC_grey** (SAMN35327853) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 1918-04-21); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**438_CC_grey** (SAMN35327854) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 1901-05-01); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**439_CC_rufous** (SAMN35327855) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 1901-05-01); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**440_CC_rufous** (SAMN35327856) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 1901-05-02); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**441_CC_rufous** (SAMN35327857) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 1901-05-03); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**442_CC_grey** (SAMN35327858) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 1903-03-01); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**443_CC_rufous** (SAMN35327859) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 1916-05-08); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**444_CC_grey** (SAMN35327860) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 1910-05-10); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**445_CC_rufous** (SAMN35327861) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 1895 - 190); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

**446_CC_rufous** (SAMN35327862) · pass with notes · in the default cohort  
historical museum specimen (toepad, collected 2012-05-21); flag: anomalous pattern in QC review (high missingness); DNA quality note: toepad DNA shows a damage-type excess of transitions among allele-imbalanced heterozygotes, while transversion-only heterozygosity and kinship change little

## Sampling locations

![Where the birds come from: Western Eurasia (Europe to Xinjiang), Eastern Asia and the Guizhou bakeri; points are nests or capture sites, museum skins mark old collecting sites (one in Togo, on the wintering range).](figures/map.png)

Where the birds come from: Western Eurasia (Europe to Xinjiang), Eastern Asia and the Guizhou bakeri; points are nests or capture sites, museum skins mark old collecting sites (one in Togo, on the wintering range).

10 of 323 samples have no coordinates and are not shown (Western Eurasia 6, Eastern Asia 4). Marker size shows the number of samples at a site.

## Population structure

![PC1 splits western from eastern birds, with Ural-Yenisei and Xinjiang birds in between; PC2 sets apart the Guizhou bakeri and the Xinjiang birds, which PC3 separates. Hollow points are close relatives set aside from the fit.](figures/pca.png)

PC1 splits western from eastern birds, with Ural-Yenisei and Xinjiang birds in between; PC2 sets apart the Guizhou bakeri and the Xinjiang birds, which PC3 separates. Hollow points are close relatives set aside from the fit.

248 fitted, 55 projected, 20 not in the PCA. 44,351 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Nestlings from the same female form many first-degree pairs (KING 0.20-0.30); one of each is left out, and four same-genome pairs near 0.5 are collapsed to one bird each.](figures/relatedness.png)

Nestlings from the same female form many first-degree pairs (KING 0.20-0.30); one of each is left out, and four same-genome pairs near 0.5 are collapsed to one bird each.

51360 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 2 measured samples are assigned to no population; their pairs are shown separately.

[51360 of 51360 possible pairs (TSV)](kinship.tsv) among 321 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Depth and missingness

![Depth against missingness: no sample fails the numeric criteria; failures are mixed or distorted genotypes found here (mostly BTO feathers), two oriental cuckoos and duplicate copies. Low mapping alone is not a failure.](figures/qc.png)

Depth against missingness: no sample fails the numeric criteria; failures are mixed or distorted genotypes found here (mostly BTO feathers), two oriental cuckoos and duplicate copies. Low mapping alone is not a failure.

323 of 323 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F against genotype depth: eastern birds sit higher than western ones (structure, not quality); the far-negative points are mixed samples that fail QC.](figures/heterozygosity.png)

Filtered F against genotype depth: eastern birds sit higher than western ones (structure, not quality); the far-negative points are mixed samples that fail QC.

321 of 323 samples have filtered estimates. Pipeline F is available for 321 of them.

## Populations

### Western Eurasia

193 samples. The Science study finds five autosomal clusters in canorus "each aligning with broad geographic areas across Eurasia" (maximum FST 0.085) with strong isolation by distance [P1:Results]; this population joins its clusters ACC4 (continental Europe to central Siberia and Xinjiang) and ACC5 (Britain, Scandinavia, Denmark, Spain), which do not separate on the report PCA (PC1 -0.07 to -0.03 for both) [P2:Metadata_Host.txt AncestryA5]. 126 birds are assigned directly by the authors; 55 more fall in the same report-PCA cluster (PC1 below -0.03, the major axis, 4.8% of variance), 7 QC failures by the GenomeArk PCA, and 5 intermediate birds by the authors' ACC4 assignment of birds from the same sites (Krasnoyarsk Krai, Xinjiang). Residual structure: birds from the Urals to the Yenisei and Xinjiang are intermediate on PC1 (contact with the eastern group), and PC3 separates the Finnish and Hungarian nestling series (family-rich local sampling).

### Eastern Asia

105 samples. The authors' clusters ACC2 (northeast China, Russian Far East, Shanghai coast) and ACC3 (Siberia east of the Yenisei, Mongolia, Kamchatka, Chukotka) [P2:Metadata_Host.txt AncestryA5], joined here because they overlap on the report PCA (PC2 ranges -0.13 to 0.05 and 0.01 to 0.13) and are geographically continuous; separated from Western Eurasia on PC1 (0.055 to 0.11 against below -0.03) and by the deep east-west split the Science study describes [P1:Results]. 63 direct assignments, 37 by report-PCA cluster, 3 QC failures by GenomeArk PCA, 2 duplicate copies by their kept genome. Residual structure along PC2 (ACC2 against ACC3) could matter for fine-scale analyses.

### Southwest China (bakeri)

21 samples. The authors' cluster ACC1, all recorded as subspecies bakeri, nestlings from southwest China (Guizhou, 26.2 N 105.4 E, and 28.1 N 107.0 E where location is given) [P2:Metadata_Host.txt AncestryA5] [P1:Results]; separated from Eastern Asia on report PC2 (-0.27 to -0.14 against above -0.13). 10 direct assignments, 10 by report-PCA position (all Guizhou nestlings), 1 duplicate copy. The bakeri birds sampled near Shanghai cluster with Eastern Asia (ACC2), so this group is genetic, not the subspecies label. A Qinghai museum toepad (SAMN35327849) sits at the edge of this cluster on PC2 but is left unassigned: one damaged sample 1,500 km from the cluster. A small, family-rich sample (several sibling groups).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
