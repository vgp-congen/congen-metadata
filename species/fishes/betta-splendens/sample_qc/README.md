# *Betta splendens* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**19 of 150** samples in the default cohort across 5 populations. **137 of 150** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **150** |  |
| Individual WGS of this species | **149** | −1 pools, non-WGS or other species |
| Pass QC | **137** | −12 failed QC |
| Wild or possibly wild | **28** | −109 captive, bred line or unknown |
| Eligible for selection | **21** | −7 withheld (see below) |
| Default cohort | **19** | −2 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **18** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Kanchanaburi wild | 16 | 16 | 16 | 16 | 16 |
| Chiang Mai and Phetchaburi wild | 4 | 4 | 4 | 2 | 1 |
| Bang Phlat wild | 2 | 2 | 2 | 1 | 1 |
| Bangkok farm wild-type stock | 10 | 10 | 0 | 0 | 0 |
| domesticated ornamental betta | 109 | 96 | 0 | 0 | 0 |
| *Unassigned* | 9 | 9 | 6 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>131 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [7633d270-7ba3-11e8-bf2a-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4843593/) (SAMEA4843593) | Bang Phlat wild | **Reference animal** | genome individual (mapped assembly animal) | [DEC5](decisions.md#dec5), [DEC19](decisions.md#dec19) |
| [BSP1](https://www.ncbi.nlm.nih.gov/biosample/SAMN26203209/) (SAMN26203209) | Bangkok farm wild-type stock | **Sample type** | type bred line |  |
| [BSP10](https://www.ncbi.nlm.nih.gov/biosample/SAMN26203210/) (SAMN26203210) | Bangkok farm wild-type stock | **Sample type** | type bred line |  |
| [BSP2](https://www.ncbi.nlm.nih.gov/biosample/SAMN26203212/) (SAMN26203212) | Bangkok farm wild-type stock | **Sample type** | type bred line |  |
| [BSP3](https://www.ncbi.nlm.nih.gov/biosample/SAMN26203213/) (SAMN26203213) | Bangkok farm wild-type stock | **Sample type** | type bred line |  |
| [BSP4](https://www.ncbi.nlm.nih.gov/biosample/SAMN26203214/) (SAMN26203214) | Bangkok farm wild-type stock | **Sample type** | type bred line |  |
| [BSP5](https://www.ncbi.nlm.nih.gov/biosample/SAMN26203215/) (SAMN26203215) | Bangkok farm wild-type stock | **Sample type** | type bred line |  |
| [BSP6](https://www.ncbi.nlm.nih.gov/biosample/SAMN26203216/) (SAMN26203216) | Bangkok farm wild-type stock | **Sample type** | type bred line |  |
| [BSP7](https://www.ncbi.nlm.nih.gov/biosample/SAMN26203217/) (SAMN26203217) | Bangkok farm wild-type stock | **Sample type** | type bred line |  |
| [BSP8](https://www.ncbi.nlm.nih.gov/biosample/SAMN26203218/) (SAMN26203218) | Bangkok farm wild-type stock | **DNA quality** | flag: DNA quality concern (allele-balance distortion in both tails with frequency-dependent other-allele reads at homozygous sites, a pattern of mixed DNA). Check read-level allele fractions for a second genome before use | [DEC14](decisions.md#dec14) |
| [BSP9](https://www.ncbi.nlm.nih.gov/biosample/SAMN26203219/) (SAMN26203219) | Bangkok farm wild-type stock | **Sample type** | type bred line |  |
| [44fe12fa-b9b0-11e9-aebd-68b599768938](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5858262/) (SAMEA5858262) | Chiang Mai and Phetchaburi wild | **Relatedness** | Close relative of 45338980-b9b0-11e9-aebd-68b599768938 (high confidence). 45338980-b9b0-11e9-aebd-68b599768938 was kept | [DEC17](decisions.md#dec17) |
| [4518c50a-b9b0-11e9-aebd-68b599768938](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5858263/) (SAMEA5858263) | Chiang Mai and Phetchaburi wild | **Relatedness** | Close relative of 45338980-b9b0-11e9-aebd-68b599768938 (high confidence). 45338980-b9b0-11e9-aebd-68b599768938 was kept | [DEC17](decisions.md#dec17) |
| [12-BS300](https://www.ncbi.nlm.nih.gov/biosample/SAMN17222414/) (SAMN17222414) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [17-BS593](https://www.ncbi.nlm.nih.gov/biosample/SAMN17222457/) (SAMN17222457) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [2-BS290](https://www.ncbi.nlm.nih.gov/biosample/SAMN17222554/) (SAMN17222554) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [20-BS308](https://www.ncbi.nlm.nih.gov/biosample/SAMN17222481/) (SAMN17222481) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [21-BS597](https://www.ncbi.nlm.nih.gov/biosample/SAMN17222491/) (SAMN17222491) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [25-BS313](https://www.ncbi.nlm.nih.gov/biosample/SAMN17222517/) (SAMN17222517) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [4-BS100](https://www.ncbi.nlm.nih.gov/biosample/SAMN17222726/) (SAMN17222726) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [49-BS241](https://www.ncbi.nlm.nih.gov/biosample/SAMN17222720/) (SAMN17222720) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [63-BS543](https://www.ncbi.nlm.nih.gov/biosample/SAMN17222843/) (SAMN17222843) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [66-BS162](https://www.ncbi.nlm.nih.gov/biosample/SAMN17222855/) (SAMN17222855) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [69-BS261](https://www.ncbi.nlm.nih.gov/biosample/SAMN17222870/) (SAMN17222870) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS690](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223062/) (SAMN17223062) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS691](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223063/) (SAMN17223063) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS692](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223064/) (SAMN17223064) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS694](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223066/) (SAMN17223066) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS695](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223067/) (SAMN17223067) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS696](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223068/) (SAMN17223068) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS697](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223069/) (SAMN17223069) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS703](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223075/) (SAMN17223075) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS708](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223080/) (SAMN17223080) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS713](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223085/) (SAMN17223085) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS714](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223086/) (SAMN17223086) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS716](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223088/) (SAMN17223088) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS725](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223097/) (SAMN17223097) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS726](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223098/) (SAMN17223098) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS727](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223099/) (SAMN17223099) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS728](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223100/) (SAMN17223100) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS729](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223101/) (SAMN17223101) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS730](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223102/) (SAMN17223102) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS731](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223103/) (SAMN17223103) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS732](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223104/) (SAMN17223104) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS734](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223106/) (SAMN17223106) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS735](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223107/) (SAMN17223107) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS736](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223108/) (SAMN17223108) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS737](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223109/) (SAMN17223109) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS741](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223113/) (SAMN17223113) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS742](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223114/) (SAMN17223114) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS743](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223115/) (SAMN17223115) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS744](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223116/) (SAMN17223116) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS745](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223117/) (SAMN17223117) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS746](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223118/) (SAMN17223118) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS748](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223120/) (SAMN17223120) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS749](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223121/) (SAMN17223121) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BS751](https://www.ncbi.nlm.nih.gov/biosample/SAMN17223123/) (SAMN17223123) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Betta splendens Fighter](https://www.ncbi.nlm.nih.gov/biosample/SAMN08972862/) (SAMN08972862) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Betta splendens GIANT](https://www.ncbi.nlm.nih.gov/biosample/SAMN07955939/) (SAMN07955939) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Betta splendens HalfMoon](https://www.ncbi.nlm.nih.gov/biosample/SAMN07955940/) (SAMN07955940) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Betta splendens Halfmoon plakat](https://www.ncbi.nlm.nih.gov/biosample/SAMN08972859/) (SAMN08972859) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [BettaSRF1.0](https://www.ncbi.nlm.nih.gov/biosample/SAMN14784700/) (SAMN14784700) | domesticated ornamental betta | **Sample type** | type bred line | [DEC22](decisions.md#dec22) |
| [BettaSRF1.0(2)](https://www.ncbi.nlm.nih.gov/biosample/SAMN14986802/) (SAMN14986802) | domesticated ornamental betta | **QC failure** | non-WGS: Hi-C/Chicago | [DEC16](decisions.md#dec16), [DEC22](decisions.md#dec22) |
| [Giant betta sample 03](https://www.ncbi.nlm.nih.gov/biosample/SAMD00407020/) (SAMD00407020) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Giant betta sample 04](https://www.ncbi.nlm.nih.gov/biosample/SAMD00407021/) (SAMD00407021) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Giant betta sample 06](https://www.ncbi.nlm.nih.gov/biosample/SAMD00407022/) (SAMD00407022) | domesticated ornamental betta | **QC failure** | QC fail: excess allele-imbalanced T&gt;A heterozygotes that persist after standard filters |  |
| [Giant betta sample 08](https://www.ncbi.nlm.nih.gov/biosample/SAMD00407024/) (SAMD00407024) | domesticated ornamental betta | **QC failure** | QC fail: excess allele-imbalanced T&gt;A heterozygotes that persist after standard filters |  |
| [Giant betta sample 09](https://www.ncbi.nlm.nih.gov/biosample/SAMD00407025/) (SAMD00407025) | domesticated ornamental betta | **QC failure** | QC fail: excess allele-imbalanced T&gt;A heterozygotes that persist after standard filters |  |
| [Giant betta sample 10](https://www.ncbi.nlm.nih.gov/biosample/SAMD00407026/) (SAMD00407026) | domesticated ornamental betta | **QC failure** | QC fail: excess allele-imbalanced T&gt;A heterozygotes that persist after standard filters |  |
| [Giant betta sample 11](https://www.ncbi.nlm.nih.gov/biosample/SAMD00407027/) (SAMD00407027) | domesticated ornamental betta | **QC failure** | QC fail: excess allele-imbalanced T&gt;A heterozygotes that persist after standard filters |  |
| [Orn0](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002932/) (SAMN23002932) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn10](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002942/) (SAMN23002942) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn11](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002943/) (SAMN23002943) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn12](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002944/) (SAMN23002944) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn13](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002945/) (SAMN23002945) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn14](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002946/) (SAMN23002946) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn16](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002948/) (SAMN23002948) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn19](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002951/) (SAMN23002951) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn2](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002934/) (SAMN23002934) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn20](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002952/) (SAMN23002952) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn21](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002953/) (SAMN23002953) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn22](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002954/) (SAMN23002954) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn23](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002955/) (SAMN23002955) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn24](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002956/) (SAMN23002956) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn25](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002957/) (SAMN23002957) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn27](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002959/) (SAMN23002959) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn29](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002961/) (SAMN23002961) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn3](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002935/) (SAMN23002935) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn30](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002962/) (SAMN23002962) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn32](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002964/) (SAMN23002964) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn33](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002965/) (SAMN23002965) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn35](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002967/) (SAMN23002967) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn37](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002969/) (SAMN23002969) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn38](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002970/) (SAMN23002970) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn39](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002971/) (SAMN23002971) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn4](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002936/) (SAMN23002936) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn6](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002938/) (SAMN23002938) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn7](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002939/) (SAMN23002939) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn8](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002940/) (SAMN23002940) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [Orn9](https://www.ncbi.nlm.nih.gov/biosample/SAMN23002941/) (SAMN23002941) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [XX_female_reseq](https://www.ncbi.nlm.nih.gov/biosample/SAMD00135365/) (SAMD00135365) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [YY_male_reseq](https://www.ncbi.nlm.nih.gov/biosample/SAMD00135366/) (SAMD00135366) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [betta_finspot](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177035/) (SAMD00177035) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [betta_reseq_01](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177036/) (SAMD00177036) | domesticated ornamental betta | **QC failure** | QC fail: excess allele-imbalanced T&gt;A heterozygotes that persist after standard filters |  |
| [betta_reseq_02](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177037/) (SAMD00177037) | domesticated ornamental betta | **QC failure** | QC fail: excess allele-imbalanced T&gt;A heterozygotes that persist after standard filters |  |
| [betta_reseq_08](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177043/) (SAMD00177043) | domesticated ornamental betta | **QC failure** | QC fail: excess allele-imbalanced T&gt;A heterozygotes that persist after standard filters |  |
| [betta_reseq_10](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177045/) (SAMD00177045) | domesticated ornamental betta | **QC failure** | QC fail: excess allele-imbalanced T&gt;A heterozygotes that persist after standard filters |  |
| [betta_reseq_11](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177046/) (SAMD00177046) | domesticated ornamental betta | **QC failure** | QC fail: excess allele-imbalanced T&gt;A heterozygotes that persist after standard filters |  |
| [betta_reseq_12](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177047/) (SAMD00177047) | domesticated ornamental betta | **QC failure** | QC fail: excess allele-imbalanced T&gt;A heterozygotes that persist after standard filters |  |
| [betta_reseq_14](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177049/) (SAMD00177049) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [betta_reseq_17](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177052/) (SAMD00177052) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [betta_reseq_21](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177056/) (SAMD00177056) | domesticated ornamental betta | **QC failure** | QC fail: excess allele-imbalanced T&gt;A heterozygotes that persist after standard filters |  |
| [betta_reseq_22](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177057/) (SAMD00177057) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [betta_reseq_23](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177058/) (SAMD00177058) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [betta_reseq_25](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177060/) (SAMD00177060) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [betta_reseq_26](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177061/) (SAMD00177061) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [betta_reseq_28](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177063/) (SAMD00177063) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [betta_reseq_29](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177064/) (SAMD00177064) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [betta_reseq_30](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177065/) (SAMD00177065) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [betta_reseq_35](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177069/) (SAMD00177069) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [female_denovo](https://www.ncbi.nlm.nih.gov/biosample/SAMD00135363/) (SAMD00135363) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [male_denovo](https://www.ncbi.nlm.nih.gov/biosample/SAMD00135364/) (SAMD00135364) | domesticated ornamental betta | **Sample type** | type bred line |  |
| [44c7b2e6-b9b0-11e9-aebd-68b599768938](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5858260/) (SAMEA5858260) | — | **Sample type** | type captive | [DEC18](decisions.md#dec18) |
| [betta_reseq_03](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177038/) (SAMD00177038) | — | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [betta_reseq_04](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177039/) (SAMD00177039) | — | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [betta_reseq_07](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177042/) (SAMD00177042) | — | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [betta_reseq_13](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177048/) (SAMD00177048) | — | **Sample type** | type unknown | [DEC21](decisions.md#dec21) |
| [betta_reseq_27](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177062/) (SAMD00177062) | — | **Haploid-like** | haploid-like (filtered F 0.9560): withheld until reviewed | [DEC28](decisions.md#dec28) |
| [betta_reseq_31](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177066/) (SAMD00177066) | — | **Ancestry** | flag: possible hybrid (F1-like cross between B. splendens and the divergent lineage of SAMD00177039 and SAMD00177042, whose species status is unresolved) | [DEC11](decisions.md#dec11) |
| [betta_reseq_33](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177068/) (SAMD00177068) | — | **Sample type** | type unknown | [DEC21](decisions.md#dec21) |
| [betta_reseq_36](https://www.ncbi.nlm.nih.gov/biosample/SAMD00177070/) (SAMD00177070) | — | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |

</details>

<details>
<summary>Samples in the default cohort (19)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [44e2aa60-b9b0-11e9-aebd-68b599768938](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5858261/) (SAMEA5858261) | Bang Phlat wild | pass |
| [45338980-b9b0-11e9-aebd-68b599768938](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5858264/) (SAMEA5858264) | Chiang Mai and Phetchaburi wild | pass |
| [fBetSpl1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104381745/) (SAMEA104381745) | Chiang Mai and Phetchaburi wild | pass with notes |
| [82bf7246-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526510/) (SAMEA6526510) | Kanchanaburi wild | pass |
| [82d172ac-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526511/) (SAMEA6526511) | Kanchanaburi wild | pass |
| [82dae12a-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526513/) (SAMEA6526513) | Kanchanaburi wild | pass |
| [82e3acec-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526514/) (SAMEA6526514) | Kanchanaburi wild | pass |
| [82ed1156-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526515/) (SAMEA6526515) | Kanchanaburi wild | pass |
| [82f61c24-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526517/) (SAMEA6526517) | Kanchanaburi wild | pass |
| [83079bb6-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526516/) (SAMEA6526516) | Kanchanaburi wild | pass |
| [83103582-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526520/) (SAMEA6526520) | Kanchanaburi wild | pass |
| [8318ca94-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526519/) (SAMEA6526519) | Kanchanaburi wild | pass |
| [832a0aac-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526522/) (SAMEA6526522) | Kanchanaburi wild | pass |
| [8332a194-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526523/) (SAMEA6526523) | Kanchanaburi wild | pass |
| [833b3836-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526524/) (SAMEA6526524) | Kanchanaburi wild | pass |
| [8343fc32-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526526/) (SAMEA6526526) | Kanchanaburi wild | pass |
| [8355ea5a-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526527/) (SAMEA6526527) | Kanchanaburi wild | pass |
| [83675196-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526529/) (SAMEA6526529) | Kanchanaburi wild | pass |
| [83707078-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526530/) (SAMEA6526530) | Kanchanaburi wild | pass |

</details>

## Open questions

1 question is still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC20](decisions.md#dec20) | Should the offspring of the genome individual stay out of the default cohort like its parents (POLICY 38)? | interim: include. POLICY 38 names the genome individual and its parents only; SAMEA5858261 carries one reference haplotype (filtered hom-ALT rate 0.0093, about a third of its peers), which is the oddity POLICY 38 avoids. A human should decide whether the ruling extends to offspring (proposals.md). | 1 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 129 pass · 7 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **18 of 19** samples in the default cohort.

**BSP8** (SAMN26203218) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance distortion in both tails with frequency-dependent other-allele reads at homozygous sites, a pattern of mixed DNA). Check read-level allele fractions for a second genome before use

**Giant betta sample 03** (SAMD00407020) · pass with notes · outside the cohort  
DNA quality note: raw calls carry an excess of allele-imbalanced T&gt;A heterozygotes, a library or sequencing artefact of this Yue-lab NextSeq batch, which standard filters largely remove

**Giant betta sample 04** (SAMD00407021) · pass with notes · outside the cohort  
DNA quality note: raw calls carry an excess of allele-imbalanced T&gt;A heterozygotes, a library or sequencing artefact of this Yue-lab NextSeq batch, which standard filters largely remove

**betta_reseq_03** (SAMD00177038) · pass with notes · outside the cohort  
flag: PCA outlier; flag: genetically divergent (another species or a highly structured population); DNA quality note: raw calls carry an excess of allele-imbalanced T&gt;A heterozygotes, a library or sequencing artefact of this Yue-lab NextSeq batch, which standard filters largely remove

**betta_reseq_04** (SAMD00177039) · pass with notes · outside the cohort  
flag: PCA outlier; flag: genetically divergent (another species or a highly structured population); DNA quality note: raw calls carry an excess of allele-imbalanced T&gt;A heterozygotes, a library or sequencing artefact of this Yue-lab NextSeq batch, which standard filters largely remove

**betta_reseq_07** (SAMD00177042) · pass with notes · outside the cohort  
flag: PCA outlier; flag: genetically divergent (another species or a highly structured population); DNA quality note: raw calls carry an excess of allele-imbalanced T&gt;A heterozygotes, a library or sequencing artefact of this Yue-lab NextSeq batch, which standard filters largely remove

**betta_reseq_27** (SAMD00177062) · pass with notes · outside the cohort  
flag: anomalous pattern in QC review (missingness high for depth); flag: genetically divergent (another species or a highly structured population); DNA quality note: about 40% of panel genotypes are uncalled, several times the other divergent fish, mostly zero-confidence reference calls at ordinary depth on every chromosome and commoner at sites that differ between lineages, while called genotypes show no foreign reads or mixed homozygotes and its near-complete homozygosity appears genuine, so divergence and sharing estimates involving it are approximate

**fBetSpl1** (SAMEA104381745) · pass with notes · in the default cohort  
10x; admixed: possible weak ornamental betta ancestry (P1); DNA quality note: 10x linked-read library with genotype missingness 0.24 and about 1.4 times the filtered heterozygosity of comparable wild fish, while allele balance and its parent-offspring kinship look ordinary

## Population structure

![PC1 separates the Kanchanaburi wild fish (16 of the 19 selected) from domesticated ornamental betta; Chiang Mai, Phetchaburi and Bang Phlat wild fish and the Bangkok farm stock lie between, and the projected Wild betta fish of divergent lineages sit high on PC2.](figures/pca.png)

PC1 separates the Kanchanaburi wild fish (16 of the 19 selected) from domesticated ornamental betta; Chiang Mai, Phetchaburi and Bang Phlat wild fish and the Bangkok farm stock lie between, and the projected Wild betta fish of divergent lineages sit high on PC2.

107 fitted, 29 projected, 14 not in the PCA. 9,206 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![First-degree families (the Chiang Mai trio, a Phetchaburi parent and offspring, the genome individual and its offspring, ornamental and farm sibships) stand out from background; Kanchanaburi wild fish have no close relatives, and no pair is one genome.](figures/relatedness.png)

First-degree families (the Chiang Mai trio, a Phetchaburi parent and offspring, the genome individual and its offspring, ornamental and farm sibships) stand out from background; Kanchanaburi wild fish have no close relatives, and no pair is one genome.

11026 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 9 measured samples are assigned to no population; their pairs are shown separately. 1797 within-population pairs with KING below -0.5 are drawn at -0.5.

[11026 of 11026 possible pairs (TSV)](kinship.tsv) among 149 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![The F1 hybrid (filtered F -2) and the 10x fish fBetSpl1 are the most heterozygous; pipeline F (right) is strongly negative for the Yue-lab T&gt;A-artefact samples, which standard filtering partly hides, so read their filtered F with the DNA quality notes.](figures/heterozygosity.png)

The F1 hybrid (filtered F -2) and the 10x fish fBetSpl1 are the most heterozygous; pipeline F (right) is strongly negative for the Yue-lab T&gt;A-artefact samples, which standard filtering partly hides, so read their filtered F with the DNA quality notes.

149 of 150 samples have filtered estimates. Pipeline F is available for 149 of them.

## Depth and missingness

![Every sample passes the depth and missingness thresholds; SAMD00177062, a divergent Wild betta fish, has the highest missingness for its depth, now a DNA quality note rather than a failure, and rings mark reviewer flags, mostly heterozygosity proposals on the Yue-lab batch.](figures/qc.png)

Every sample passes the depth and missingness thresholds; SAMD00177062, a divergent Wild betta fish, has the highest missingness for its depth, now a DNA quality note rather than a failure, and rings mark reviewer flags, mostly heterozygosity proposals on the Yue-lab batch.

150 of 150 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### Kanchanaburi wild

16 samples. P1 treats the Kanchanaburi fish as one wild B. splendens population, sister to Chiang Mai and Phetchaburi, with its own demographic history (Fig. 1B, 1F) [P1:Fig. 1]. In our report PCA they form the tight cluster at the positive end of PC1 (13.1%), apart from every other group; within-group kinship is background (KING at most 0.07). P1 found ornamental introgression in one Kanchanaburi fish that is not on this sheet (SplKan8) [P1:Note S5].

### Chiang Mai and Phetchaburi wild

4 samples. P1 finds the Chiang Mai and Phetchaburi populations "clearly closest" of the wild B. splendens it sampled [P1:Note S3], each with its own demography [P1:Fig. 1F]; merged here because we hold one Phetchaburi and three related Chiang Mai fish. In our PCA they sit together between Kanchanaburi and the ornamentals (PC1 0.09-0.115) and KING between the two places is about 0.10. The three Chiang Mai fish are one family.

### Bang Phlat wild

2 samples. P1 treats Bang Phlat (Bangkok) as a separate wild population, an outgroup to the other wild populations and carrying ornamental introgression [P1:Note S5]. Two fish only, a parent and its offspring, one of them the genome individual; kept separate from Chiang Mai and Phetchaburi because P1 places it outside that pair.

### Bangkok farm wild-type stock

10 samples. P2 describes these "wild" fish as farm stock "raised in fish farms for many generations" and crossed with domesticated betta [P2:Text S2], and its analyses place wild-type B. splendens between domesticated breeds and wild populations [P2:Text S3]. In our PCA they lie between the ornamentals and the wild fish on PC1 (0.03-0.10) and apart on PC3; they contain several sibling pairs.

### domesticated ornamental betta

109 samples. Ornamental betta of every source (US, Guangzhou, Singapore and Hong Kong) descend from one domestication (P1, P2); breeds are weakly differentiated and often interbred ("these are not breeds in the traditional sense of inbred lines, since these morphotypes are often interbred" [P2:Text S2]; P3 PCA shows no clear differentiation among traits except elephant ear [P3:Fig. 1D]). In our PCA they form one broad cluster at the negative end of PC1 with spread on PC2-PC4 by source. Residual structure (breeds, inbred lines, many sibling groups and variable introgression from other Betta species) should be modelled in analyses.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
