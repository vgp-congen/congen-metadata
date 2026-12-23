# *Acanthopagrus latus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Provenance (JSON)](provenance.json)

**115 of 142** samples in the default cohort across 1 population. **137 of 142** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **142** |  |
| Individual WGS of this species | **142** |  |
| Pass QC | **137** | −5 failed QC |
| Wild or possibly wild | **119** | −18 captive, bred line or unknown |
| Eligible for selection | **115** | −4 withheld (see below) |
| Default cohort | **115** |  |
| Strict subset (also `dna_quality = pass`) | **112** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| South China coast | 123 | 118 | 118 | 115 | 112 |
| *Unassigned* | 19 | 19 | 1 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>27 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [A. latus-NGS-R1](https://www.ncbi.nlm.nih.gov/biosample/SAMN15589920/) (SAMN15589920) | South China coast | **Reference animal** | genome individual (mapped assembly animal) | [DEC4](decisions.md#dec4) |
| [Whole Genome Resequencing of Acanthopagrus latus](https://www.ncbi.nlm.nih.gov/biosample/SAMN42898518/) (SAMN42898518) | South China coast | **QC failure** | QC fail: mixed DNA: alleles of a divergent lineage at low read fraction and widespread excess heterozygotes | [DEC8](decisions.md#dec8) |
| [Whole Genome Resequencing of Acanthopagrus latus](https://www.ncbi.nlm.nih.gov/biosample/SAMN42898519/) (SAMN42898519) | South China coast | **QC failure** | QC fail: mixed DNA: alleles of a divergent lineage at low read fraction and widespread excess heterozygotes | [DEC8](decisions.md#dec8) |
| [Whole Genome Resequencing of Acanthopagrus latus](https://www.ncbi.nlm.nih.gov/biosample/SAMN42898521/) (SAMN42898521) | South China coast | **QC failure** | QC fail: mixed DNA: alleles of a divergent lineage at low read fraction and widespread excess heterozygotes | [DEC8](decisions.md#dec8) |
| [XM3](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268702/) (SAMN43268702) | South China coast | **QC failure** | duplicate of SAMN42898525 | [DEC24](decisions.md#dec24), [DEC25](decisions.md#dec25) |
| [ZH_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911174/) (SAMN53911174) | South China coast | **QC failure** | duplicate of SAMN53911190 | [DEC13](decisions.md#dec13) |
| [ZJ3](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268712/) (SAMN43268712) | South China coast | **DNA quality** | flag: DNA quality concern (excess heterozygotes with skewed allele balance, possible foreign DNA). Check a read-level contamination estimate against other P2 fish | [DEC9](decisions.md#dec9), [DEC14](decisions.md#dec14) |
| [ZJ4](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268713/) (SAMN43268713) | South China coast | **DNA quality** | flag: DNA quality concern (excess heterozygotes with skewed allele balance, possible foreign DNA). Check a read-level contamination estimate against other P2 fish | [DEC9](decisions.md#dec9), [DEC14](decisions.md#dec14) |
| [ZH_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911172/) (SAMN53911172) | — | **Reviewed exclusion** | haploid-like (filtered F 0.9576): reviewed by an agent, not admitted ([DEC11](decisions.md#dec11)) | [DEC11](decisions.md#dec11) |
| [ZJ_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911193/) (SAMN53911193) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911194/) (SAMN53911194) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911195/) (SAMN53911195) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911196/) (SAMN53911196) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911197/) (SAMN53911197) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_06](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911198/) (SAMN53911198) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_07](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911199/) (SAMN53911199) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_08](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911200/) (SAMN53911200) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_09](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911201/) (SAMN53911201) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911202/) (SAMN53911202) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_11](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911203/) (SAMN53911203) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_12](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911204/) (SAMN53911204) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_13](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911205/) (SAMN53911205) | — | **DNA quality** | flag: DNA quality concern (reads carrying A. latus alleles make about a third of raw heterozygous calls and survive depth and GQ filters, though allele-balance filtering removes the excess). Check a read-level contamination estimate against the other ZJ_ fish | [DEC23](decisions.md#dec23) |
| [ZJ_14](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911206/) (SAMN53911206) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_15](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911207/) (SAMN53911207) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_16](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911208/) (SAMN53911208) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_17](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911209/) (SAMN53911209) | — | **Sample type** | type bred line (possible) |  |
| [ZJ_18](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911210/) (SAMN53911210) | — | **Sample type** | type bred line (possible) |  |

</details>

<details>
<summary>Samples in the default cohort (115)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [BH1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268690/) (SAMN43268690) | South China coast | pass |
| [BH2](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268691/) (SAMN43268691) | South China coast | pass |
| [BH20](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268695/) (SAMN43268695) | South China coast | pass |
| [BH201905310002](https://www.ncbi.nlm.nih.gov/biosample/SAMN17188822/) (SAMN17188822) | South China coast | pass |
| [BH21](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268696/) (SAMN43268696) | South China coast | pass |
| [BH22](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268697/) (SAMN43268697) | South China coast | pass |
| [BH23](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268698/) (SAMN43268698) | South China coast | pass |
| [BH24](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268699/) (SAMN43268699) | South China coast | pass |
| [BH3](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268692/) (SAMN43268692) | South China coast | pass |
| [BH6](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268693/) (SAMN43268693) | South China coast | pass |
| [BH7](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268694/) (SAMN43268694) | South China coast | pass |
| [CZ_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911131/) (SAMN53911131) | South China coast | pass |
| [CZ_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911132/) (SAMN53911132) | South China coast | pass |
| [CZ_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911133/) (SAMN53911133) | South China coast | pass |
| [CZ_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911134/) (SAMN53911134) | South China coast | pass |
| [CZ_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911135/) (SAMN53911135) | South China coast | pass |
| [CZ_06](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911136/) (SAMN53911136) | South China coast | pass |
| [CZ_07](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911137/) (SAMN53911137) | South China coast | pass |
| [CZ_08](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911138/) (SAMN53911138) | South China coast | pass |
| [CZ_09](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911139/) (SAMN53911139) | South China coast | pass |
| [CZ_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911140/) (SAMN53911140) | South China coast | pass |
| [CZ_11](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911141/) (SAMN53911141) | South China coast | pass |
| [CZ_12](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911142/) (SAMN53911142) | South China coast | pass |
| [CZ_13](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911143/) (SAMN53911143) | South China coast | pass |
| [CZ_14](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911144/) (SAMN53911144) | South China coast | pass |
| [CZ_15](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911145/) (SAMN53911145) | South China coast | pass |
| [CZ_16](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911146/) (SAMN53911146) | South China coast | pass |
| [CZ_17](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911147/) (SAMN53911147) | South China coast | pass |
| [CZ_18](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911148/) (SAMN53911148) | South China coast | pass |
| [CZ_19](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911149/) (SAMN53911149) | South China coast | pass |
| [CZ_20](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911150/) (SAMN53911150) | South China coast | pass |
| [DS1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268670/) (SAMN43268670) | South China coast | pass |
| [DS2](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268671/) (SAMN43268671) | South China coast | pass |
| [DS20](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268678/) (SAMN43268678) | South China coast | pass |
| [DS24](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268679/) (SAMN43268679) | South China coast | pass |
| [DS3](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268672/) (SAMN43268672) | South China coast | pass |
| [DS4](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268673/) (SAMN43268673) | South China coast | pass |
| [DS5](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268674/) (SAMN43268674) | South China coast | pass |
| [DS6](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268675/) (SAMN43268675) | South China coast | pass |
| [DS7](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268676/) (SAMN43268676) | South China coast | pass |
| [DS8](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268677/) (SAMN43268677) | South China coast | pass with notes |
| [QZ1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268680/) (SAMN43268680) | South China coast | pass |
| [QZ10](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268689/) (SAMN43268689) | South China coast | pass |
| [QZ2](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268681/) (SAMN43268681) | South China coast | pass |
| [QZ3](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268682/) (SAMN43268682) | South China coast | pass |
| [QZ4](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268683/) (SAMN43268683) | South China coast | pass |
| [QZ5](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268684/) (SAMN43268684) | South China coast | pass |
| [QZ6](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268685/) (SAMN43268685) | South China coast | pass |
| [QZ7](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268686/) (SAMN43268686) | South China coast | pass |
| [QZ8](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268687/) (SAMN43268687) | South China coast | pass |
| [QZ9](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268688/) (SAMN43268688) | South China coast | pass |
| [QZ_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911151/) (SAMN53911151) | South China coast | pass |
| [QZ_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911152/) (SAMN53911152) | South China coast | pass |
| [QZ_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911153/) (SAMN53911153) | South China coast | pass |
| [QZ_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911154/) (SAMN53911154) | South China coast | pass |
| [QZ_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911155/) (SAMN53911155) | South China coast | pass |
| [QZ_06](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911156/) (SAMN53911156) | South China coast | pass |
| [QZ_07](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911157/) (SAMN53911157) | South China coast | pass |
| [QZ_08](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911158/) (SAMN53911158) | South China coast | pass |
| [QZ_09](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911159/) (SAMN53911159) | South China coast | pass |
| [QZ_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911160/) (SAMN53911160) | South China coast | pass |
| [QZ_11](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911161/) (SAMN53911161) | South China coast | pass |
| [QZ_12](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911162/) (SAMN53911162) | South China coast | pass |
| [QZ_13](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911163/) (SAMN53911163) | South China coast | pass |
| [QZ_14](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911164/) (SAMN53911164) | South China coast | pass |
| [QZ_15](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911165/) (SAMN53911165) | South China coast | pass |
| [QZ_16](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911166/) (SAMN53911166) | South China coast | pass |
| [QZ_17](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911167/) (SAMN53911167) | South China coast | pass |
| [QZ_18](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911168/) (SAMN53911168) | South China coast | pass |
| [QZ_19](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911169/) (SAMN53911169) | South China coast | pass |
| [QZ_20](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911170/) (SAMN53911170) | South China coast | pass |
| [QZ_21](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911171/) (SAMN53911171) | South China coast | pass |
| [WA10](https://www.ncbi.nlm.nih.gov/biosample/SAMN42898525/) (SAMN42898525) | South China coast | pass |
| [Whole Genome Resequencing of Acanthopagrus latus](https://www.ncbi.nlm.nih.gov/biosample/SAMN42898516/) (SAMN42898516) | South China coast | pass |
| [Whole Genome Resequencing of Acanthopagrus latus](https://www.ncbi.nlm.nih.gov/biosample/SAMN42898517/) (SAMN42898517) | South China coast | pass with notes |
| [Whole Genome Resequencing of Acanthopagrus latus](https://www.ncbi.nlm.nih.gov/biosample/SAMN42898520/) (SAMN42898520) | South China coast | pass |
| [Whole Genome Resequencing of Acanthopagrus latus](https://www.ncbi.nlm.nih.gov/biosample/SAMN42898522/) (SAMN42898522) | South China coast | pass |
| [Whole Genome Resequencing of Acanthopagrus latus](https://www.ncbi.nlm.nih.gov/biosample/SAMN42898523/) (SAMN42898523) | South China coast | pass |
| [Whole Genome Resequencing of Acanthopagrus latus](https://www.ncbi.nlm.nih.gov/biosample/SAMN42898524/) (SAMN42898524) | South China coast | pass with notes |
| [XM1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268700/) (SAMN43268700) | South China coast | pass |
| [XM10](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268709/) (SAMN43268709) | South China coast | pass |
| [XM2](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268701/) (SAMN43268701) | South China coast | pass |
| [XM4](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268703/) (SAMN43268703) | South China coast | pass |
| [XM5](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268704/) (SAMN43268704) | South China coast | pass |
| [XM6](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268705/) (SAMN43268705) | South China coast | pass |
| [XM7](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268706/) (SAMN43268706) | South China coast | pass |
| [XM8](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268707/) (SAMN43268707) | South China coast | pass |
| [XM9](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268708/) (SAMN43268708) | South China coast | pass |
| [ZH_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911173/) (SAMN53911173) | South China coast | pass |
| [ZH_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911175/) (SAMN53911175) | South China coast | pass |
| [ZH_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911176/) (SAMN53911176) | South China coast | pass |
| [ZH_06](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911177/) (SAMN53911177) | South China coast | pass |
| [ZH_07](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911178/) (SAMN53911178) | South China coast | pass |
| [ZH_08](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911179/) (SAMN53911179) | South China coast | pass |
| [ZH_09](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911180/) (SAMN53911180) | South China coast | pass |
| [ZH_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911181/) (SAMN53911181) | South China coast | pass |
| [ZH_11](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911182/) (SAMN53911182) | South China coast | pass |
| [ZH_12](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911183/) (SAMN53911183) | South China coast | pass |
| [ZH_13](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911184/) (SAMN53911184) | South China coast | pass |
| [ZH_14](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911185/) (SAMN53911185) | South China coast | pass |
| [ZH_15](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911186/) (SAMN53911186) | South China coast | pass |
| [ZH_16](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911187/) (SAMN53911187) | South China coast | pass |
| [ZH_17](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911188/) (SAMN53911188) | South China coast | pass |
| [ZH_18](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911189/) (SAMN53911189) | South China coast | pass |
| [ZH_19](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911190/) (SAMN53911190) | South China coast | pass |
| [ZH_20](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911191/) (SAMN53911191) | South China coast | pass |
| [ZH_21](https://www.ncbi.nlm.nih.gov/biosample/SAMN53911192/) (SAMN53911192) | South China coast | pass |
| [ZJ1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268710/) (SAMN43268710) | South China coast | pass |
| [ZJ10](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268719/) (SAMN43268719) | South China coast | pass |
| [ZJ2](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268711/) (SAMN43268711) | South China coast | pass |
| [ZJ5](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268714/) (SAMN43268714) | South China coast | pass |
| [ZJ6](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268715/) (SAMN43268715) | South China coast | pass |
| [ZJ7](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268716/) (SAMN43268716) | South China coast | pass |
| [ZJ8](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268717/) (SAMN43268717) | South China coast | pass |
| [ZJ9](https://www.ncbi.nlm.nih.gov/biosample/SAMN43268718/) (SAMN43268718) | South China coast | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 114 pass · 20 pass with notes · 3 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **112 of 115** samples in the default cohort.

**DS8** (SAMN43268677) · pass with notes · in the default cohort  
DNA quality note: allele-balance shift of 0.10 and the lowest mapping rate among A. latus samples (93.5%), with heterozygosity and allele-balance tails near peers

**Whole Genome Resequencing of Acanthopagrus latus** (SAMN42898517) · pass with notes · in the default cohort  
DNA quality note: low-level foreign DNA, a few hundred low-fraction heterozygotes at sites diagnostic of a divergent lineage, with heterozygosity and allele balance near peers

**Whole Genome Resequencing of Acanthopagrus latus** (SAMN42898524) · pass with notes · in the default cohort  
DNA quality note: low-level foreign DNA, a few hundred low-fraction heterozygotes at sites diagnostic of a divergent lineage, with heterozygosity and allele balance near peers

**ZJ3** (SAMN43268712) · pass with concern · outside the cohort  
flag: DNA quality concern (excess heterozygotes with skewed allele balance, possible foreign DNA). Check a read-level contamination estimate against other P2 fish

**ZJ4** (SAMN43268713) · pass with concern · outside the cohort  
flag: DNA quality concern (excess heterozygotes with skewed allele balance, possible foreign DNA). Check a read-level contamination estimate against other P2 fish

**ZJ_01** (SAMN53911193) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. Raw calls also show a small excess of heterozygotes carrying A. latus-allele reads, which standard filters remove

**ZJ_02** (SAMN53911194) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. This fish shows no individual departure

**ZJ_03** (SAMN53911195) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. This fish shows no individual departure

**ZJ_04** (SAMN53911196) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. This fish shows no individual departure

**ZJ_05** (SAMN53911197) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. Raw calls also show a small excess of heterozygotes carrying A. latus-allele reads, which standard filters remove

**ZJ_06** (SAMN53911198) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. This fish shows no individual departure

**ZJ_07** (SAMN53911199) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. This fish shows no individual departure

**ZJ_08** (SAMN53911200) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. This fish shows no individual departure

**ZJ_09** (SAMN53911201) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. This fish shows no individual departure

**ZJ_10** (SAMN53911202) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. This fish shows no individual departure

**ZJ_11** (SAMN53911203) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. Raw calls also show a small excess of heterozygotes carrying A. latus-allele reads, which standard filters remove

**ZJ_12** (SAMN53911204) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. This fish shows no individual departure

**ZJ_13** (SAMN53911205) · pass with concern · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; flag: DNA quality concern (reads carrying A. latus alleles make about a third of raw heterozygous calls and survive depth and GQ filters, though allele-balance filtering removes the excess). Check a read-level contamination estimate against the other ZJ_ fish

**ZJ_14** (SAMN53911206) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. This fish shows no individual departure

**ZJ_15** (SAMN53911207) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. This fish shows no individual departure

**ZJ_16** (SAMN53911208) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. This fish shows no individual departure

**ZJ_17** (SAMN53911209) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. This fish shows no individual departure

**ZJ_18** (SAMN53911210) · pass with notes · outside the cohort  
flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: about 20% of primary-panel sites lack a raw genotype call per fish, and 5% lack calls in all 18 ZJ_ fish. Shared missingness and allele imbalance at raw heterozygotes are consistent with mapping a divergent genome to the A. latus reference. This fish shows no individual departure

## Sampling locations

![Sampling sites with coordinates: P2/P3 coastal sites from Beibu Gulf to Quanzhou and the genome fish; P1 fish have a city only and the ZJ_ fish no provenance.](figures/map.png)

Sampling sites with coordinates: P2/P3 coastal sites from Beibu Gulf to Quanzhou and the genome fish; P1 fish have a city only and the ZJ_ fish no provenance.

82 of 142 samples have no coordinates and are not shown (Hu 2026 Quanzhou 21, Hu 2026 Zhuhai 21, Hu 2026 Chaozhou 20, Hu 2026 Zhanjiang (ZJ_) 18, Fujian coast (site unresolved) 2). Marker size shows the number of samples at a site.

## Depth and missingness

![Depth against missingness: the 18 ZJ_ fish stand apart with high missingness (divergent genome mapped to A. latus); the three WA fish failed for mixed DNA have ordinary depth and missingness.](figures/qc.png)

Depth against missingness: the 18 ZJ_ fish stand apart with high missingness (divergent genome mapped to A. latus); the three WA fish failed for mixed DNA have ordinary depth and missingness.

142 of 142 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Population structure

![Report PCA of passing A. latus: no geographic structure (each axis about 1.1% of variance); outlying points are relative pairs, not populations. The divergent ZH_01 and 17 ZJ_ fish (projected, not fitted) fall near the centre only because projection onto A. latus axes cannot show their divergence.](figures/pca.png)

Report PCA of passing A. latus: no geographic structure (each axis about 1.1% of variance); outlying points are relative pairs, not populations. The divergent ZH_01 and 17 ZJ_ fish (projected, not fitted) fall near the centre only because projection onto A. latus axes cannot show their divergence.

116 fitted, 18 projected, 8 not in the PCA. 10,944 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Filtered KING against IBS0: two same-genome pairs near 0.5, one possible first-degree pair (ZJ3/ZJ4, both withheld for DNA quality) and a few second-degree ties that cost no samples.](figures/relatedness.png)

Filtered KING against IBS0: two same-genome pairs near 0.5, one possible first-degree pair (ZJ3/ZJ4, both withheld for DNA quality) and a few second-degree ties that cost no samples.

10011 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 19 measured samples are assigned to no population; their pairs are shown separately.

[10011 of 10011 possible pairs (TSV)](kinship.tsv) among 142 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Zhanjiang kinship

![Zhanjiang kinship](figures/zhanjiang-kinship.png)

## Populations

### South China coast

123 samples. One broad population of A. latus from Beibu Gulf (Guangxi) to Quanzhou (Fujian). P2 found no differentiation among six sites from Beihai to Quanzhou (pairwise Fst all slightly negative, no clustering by site) [P2:Table 3]; in the report PCA of these samples the first four axes explain about 1.1% each and sites intermix, with small offsets between studies and axes driven by relative pairs. P8 reports "two distinct population structures, despite high gene flow between sites" (east and west of the South China coast) [P8:Abstract], which these data cannot resolve and P8 full text (site membership) was not obtained. The divergent ZJ_ group (PRJNA1380438) and ZH_01 (SAMN53911172) are left unassigned.

[Apparent relatedness in the divergent Zhanjiang group](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
