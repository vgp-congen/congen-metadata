# *Astyanax mexicanus* · Sample QC

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Provenance (JSON)](provenance.json)

**107 of 149** samples in the default cohort across 12 populations. **123 of 149** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **149** |  |
| Individual WGS of this species | **147** | −2 pools, non-WGS or other species |
| Pass QC | **123** | −24 failed QC |
| Wild or possibly wild | **110** | −13 captive, bred line or unknown |
| Eligible for selection | **108** | −2 withheld (see below) |
| Default cohort | **107** | −1 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **105** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Central El Abra caves | 36 | 27 | 27 | 27 | 25 |
| Japonés-Yerbaniz caves | 10 | 9 | 9 | 9 | 9 |
| Pachón cave | 14 | 12 | 10 | 9 | 9 |
| Chica cave | 16 | 14 | 14 | 14 | 14 |
| Escondido cave | 8 | 7 | 7 | 7 | 7 |
| Molino-Jineo caves | 14 | 11 | 10 | 9 | 9 |
| Vasquez cave | 3 | 2 | 2 | 2 | 2 |
| Lineage 1 surface | 13 | 13 | 11 | 11 | 11 |
| Rascón-Gallinas surface | 7 | 5 | 5 | 4 | 4 |
| Los Peroles surface | 7 | 7 | 7 | 7 | 7 |
| Subterráneo cave | 5 | 5 | 5 | 5 | 5 |
| Toro cave | 3 | 3 | 3 | 3 | 3 |
| *Unassigned* | 13 | 8 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>42 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [T5879_Tigre](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478792/) (SAMN12478792) | Central El Abra caves | **QC failure** | QC fail: genotype depth too low for reliable calls (median 2× at QC SNPs; mean depth 11.5×) |  |
| [T5882_Tigre](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478793/) (SAMN12478793) | Central El Abra caves | **QC failure** | QC fail: genotype depth too low for reliable calls (median 4× at QC SNPs; mean depth 12.1×) |  |
| [T5885_Tigre_S28](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339118/) (SAMN13339118) | Central El Abra caves | **QC failure** | QC fail: genotype depth too low for reliable calls (median 3× at QC SNPs; mean depth 15.0×) |  |
| [T5890_Tigre_S14](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339119/) (SAMN13339119) | Central El Abra caves | **QC failure** | QC fail: genotype depth too low for reliable calls (median 3× at QC SNPs; mean depth 11.9×) |  |
| [Tigre2](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911687/) (SAMN13911687) | Central El Abra caves | **QC failure** | QC fail: excess heterozygous calls with widespread allele-balance distortion |  |
| [Tigre_T5891_S1](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339120/) (SAMN13339120) | Central El Abra caves | **QC failure** | QC fail: genotype depth too low for reliable calls (median 3× at QC SNPs; mean depth 11.2×) |  |
| [Tigre_T5893_S2](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339121/) (SAMN13339121) | Central El Abra caves | **QC failure** | QC fail: genotype depth too low for reliable calls (median 3× at QC SNPs; mean depth 15.1×) | [DEC14](decisions.md#dec14) |
| [Tinaja2B](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911689/) (SAMN13911689) | Central El Abra caves | **QC failure** | QC fail: excess heterozygous calls with widespread allele-balance distortion |  |
| [Tinaja3](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911691/) (SAMN13911691) | Central El Abra caves | **QC failure** | QC fail: excess heterozygous calls with widespread allele-balance distortion |  |
| [Chica 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN32912814/) (SAMN32912814) | Chica cave | **QC failure** | duplicate of SAMN05589762 | [DEC9](decisions.md#dec9) |
| [Chica 4](https://www.ncbi.nlm.nih.gov/biosample/SAMN32912817/) (SAMN32912817) | Chica cave | **QC failure** | duplicate of SAMN05589766 | [DEC10](decisions.md#dec10) |
| [Escondido2](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911671/) (SAMN13911671) | Escondido cave | **QC failure** | QC fail: excess heterozygous calls with widespread allele-balance distortion | [DEC12](decisions.md#dec12) |
| [Japones3B](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911673/) (SAMN13911673) | Japonés-Yerbaniz caves | **QC failure** | QC fail: excess heterozygous calls with widespread allele-balance distortion |  |
| [900027](https://www.ncbi.nlm.nih.gov/biosample/SAMN08200084/) (SAMN08200084) | Lineage 1 surface | **Sample type** | type captive |  |
| [Surface_F0_female_S10](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339079/) (SAMN13339079) | Lineage 1 surface | **Sample type** | type captive |  |
| [Jineo_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594046/) (SAMN30594046) | Molino-Jineo caves | **Relatedness** | Close relative of Jineo_5 (moderate confidence). Jineo_5 was kept. Excluded by review | [DEC20](decisions.md#dec20) |
| [Molino1B](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911674/) (SAMN13911674) | Molino-Jineo caves | **QC failure** | QC fail: excess heterozygous calls with widespread allele-balance distortion |  |
| [Molino2B](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911675/) (SAMN13911675) | Molino-Jineo caves | **QC failure** | QC fail: excess heterozygous calls with widespread allele-balance distortion |  |
| [Molino4B](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911677/) (SAMN13911677) | Molino-Jineo caves | **QC failure** | QC fail: excess heterozygous calls with widespread allele-balance distortion |  |
| [Molino_F0_male_S8](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339077/) (SAMN13339077) | Molino-Jineo caves | **Sample type** | type captive |  |
| [146567](https://www.ncbi.nlm.nih.gov/biosample/SAMN01780250/) (SAMN01780250) | Pachón cave | **QC failure** | duplicate of SAMN01780245 | [DEC11](decisions.md#dec11) |
| [146603](https://www.ncbi.nlm.nih.gov/biosample/SAMN01780245/) (SAMN01780245) | Pachón cave | **Sample type** | type captive | [DEC11](decisions.md#dec11) |
| [Pachon2B](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911679/) (SAMN13911679) | Pachón cave | **QC failure** | QC fail: excess heterozygous calls with widespread allele-balance distortion |  |
| [Pachon_1Gross](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594053/) (SAMN30594053) | Pachón cave | **Relatedness** | Close relative of Pachon_2Gross (moderate confidence). Pachon_2Gross was kept (and 1 more kept relatives) |  |
| [Pachon_F0_male_S7](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339078/) (SAMN13339078) | Pachón cave | **Sample type** | type captive |  |
| [Rascon2](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911681/) (SAMN13911681) | Rascón-Gallinas surface | **QC failure** | QC fail: excess heterozygous calls with widespread allele-balance distortion |  |
| [Rascon3B](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911682/) (SAMN13911682) | Rascón-Gallinas surface | **QC failure** | QC fail: excess heterozygous calls with widespread allele-balance distortion |  |
| [Rascon_15](https://www.ncbi.nlm.nih.gov/biosample/SAMN03421325/) (SAMN03421325) | Rascón-Gallinas surface | **DNA quality** | flag: DNA quality concern (excess heterozygous calls with skewed allele balance). Check read-level allele balance and a contamination estimate against Rascon_04 and Rascon_13 | [DEC6](decisions.md#dec6) |
| [Vanquez3](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911694/) (SAMN13911694) | Vasquez cave | **QC failure** | QC fail: excess heterozygous calls with widespread allele-balance distortion |  |
| [0B_mex_LGI_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN14118023/) (SAMN14118023) | — | **Sample type** | type bred line (possible) |  |
| [1B_mex_LGI_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN14118360/) (SAMN14118360) | — | **Sample type** | type bred line (possible) |  |
| [2B_mex_LGI_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN14118361/) (SAMN14118361) | — | **Sample type** | type bred line (possible) |  |
| [Japlin1](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911672/) (SAMN13911672) | — | **QC failure** | QC fail: excess heterozygous calls with widespread allele-balance distortion |  |
| [Pachon_cave_FPool](https://www.ncbi.nlm.nih.gov/biosample/SAMN18310659/) (SAMN18310659) | — | **QC failure** | pool-seq |  |
| [Pachon_cave_MPool](https://www.ncbi.nlm.nih.gov/biosample/SAMN18310658/) (SAMN18310658) | — | **QC failure** | pool-seq |  |
| [SurfacexMolino_F1_female_S4](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339080/) (SAMN13339080) | — | **Sample type** | type captive |  |
| [SurfacexMolino_F1_male_S1](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339081/) (SAMN13339081) | — | **Sample type** | type captive |  |
| [SurfacexPachon_F1_male_S3](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339083/) (SAMN13339083) | — | **Sample type** | type captive |  |
| [SurfacexTinaja_F1_female_S5](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339084/) (SAMN13339084) | — | **Sample type** | type captive |  |
| [SurfacexTinaja_F1_male_S2](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339085/) (SAMN13339085) | — | **Sample type** | type captive |  |
| [Texas_Surface](https://www.ncbi.nlm.nih.gov/biosample/SAMN03734634/) (SAMN03734634) | — | **QC failure** | QC fail: widespread allele-balance distortion | [DEC5](decisions.md#dec5), [DEC16](decisions.md#dec16) |
| [Tinaja_E](https://www.ncbi.nlm.nih.gov/biosample/SAMN03421323/) (SAMN03421323) | — | **QC failure** | QC fail: mixed DNA | [DEC4](decisions.md#dec4), [DEC13](decisions.md#dec13) |

</details>

<details>
<summary>Samples in the default cohort (107)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [ARROYO3_S13](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339073/) (SAMN13339073) | Central El Abra caves | pass |
| [Arroyo_1Boro](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594026/) (SAMN30594026) | Central El Abra caves | pass with notes |
| [Arroyo_A2POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594027/) (SAMN30594027) | Central El Abra caves | pass |
| [Arroyo_B2POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594028/) (SAMN30594028) | Central El Abra caves | pass |
| [Jos1_S14](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339076/) (SAMN13339076) | Central El Abra caves | pass |
| [Palmaseca_T5518_S10](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339101/) (SAMN13339101) | Central El Abra caves | pass |
| [T3076_S26](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339086/) (SAMN13339086) | Central El Abra caves | pass |
| [T4550_S16](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339088/) (SAMN13339088) | Central El Abra caves | pass |
| [T4555_S18](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339089/) (SAMN13339089) | Central El Abra caves | pass |
| [T4587_S17](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339090/) (SAMN13339090) | Central El Abra caves | pass |
| [T4588_S15](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339091/) (SAMN13339091) | Central El Abra caves | pass |
| [T5515_Palma_Seca_S17](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339104/) (SAMN13339104) | Central El Abra caves | pass |
| [T5523_Palma_Seca_S11](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339092/) (SAMN13339092) | Central El Abra caves | pass |
| [T5775_Montecillos_S24](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339106/) (SAMN13339106) | Central El Abra caves | pass |
| [T5779_Montecillos_S12](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339109/) (SAMN13339109) | Central El Abra caves | pass |
| [T5780_Montecillos_S15](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339110/) (SAMN13339110) | Central El Abra caves | pass |
| [T5781_Montecillos_S18](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339111/) (SAMN13339111) | Central El Abra caves | pass |
| [T5782_Montecillos_S21](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339112/) (SAMN13339112) | Central El Abra caves | pass |
| [T5785_Montecillos_S22](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339113/) (SAMN13339113) | Central El Abra caves | pass |
| [Tinaja_11](https://www.ncbi.nlm.nih.gov/biosample/SAMN03421314/) (SAMN03421314) | Central El Abra caves | pass with notes |
| [Tinaja_1Boro](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594069/) (SAMN30594069) | Central El Abra caves | pass |
| [Tinaja_2Gross](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594071/) (SAMN30594071) | Central El Abra caves | pass |
| [Tinaja_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN03421322/) (SAMN03421322) | Central El Abra caves | pass |
| [Tinaja_C](https://www.ncbi.nlm.nih.gov/biosample/SAMN03421319/) (SAMN03421319) | Central El Abra caves | pass |
| [Yerbaniz_T5800_S7](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339122/) (SAMN13339122) | Central El Abra caves | pass |
| [Yerbaniz_T5804_S3](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339123/) (SAMN13339123) | Central El Abra caves | pass |
| [t5522_Palma_Seca_S30](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339105/) (SAMN13339105) | Central El Abra caves | pass |
| [Chica 2](https://www.ncbi.nlm.nih.gov/biosample/SAMN32912815/) (SAMN32912815) | Chica cave | pass |
| [Chica 3](https://www.ncbi.nlm.nih.gov/biosample/SAMN32912816/) (SAMN32912816) | Chica cave | pass |
| [Chica 5](https://www.ncbi.nlm.nih.gov/biosample/SAMN32912818/) (SAMN32912818) | Chica cave | pass |
| [Chica1_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN05589758/) (SAMN05589758) | Chica cave | pass |
| [Chica1_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN05589753/) (SAMN05589753) | Chica cave | pass |
| [Chica1_13](https://www.ncbi.nlm.nih.gov/biosample/SAMN05589756/) (SAMN05589756) | Chica cave | pass |
| [Chica1_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN05589760/) (SAMN05589760) | Chica cave | pass |
| [Chica1_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN05589762/) (SAMN05589762) | Chica cave | pass |
| [Chica1_6](https://www.ncbi.nlm.nih.gov/biosample/SAMN05589763/) (SAMN05589763) | Chica cave | pass |
| [Chica1_8](https://www.ncbi.nlm.nih.gov/biosample/SAMN05589765/) (SAMN05589765) | Chica cave | pass |
| [Chica1_9](https://www.ncbi.nlm.nih.gov/biosample/SAMN05589766/) (SAMN05589766) | Chica cave | pass |
| [Chica5_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN05589767/) (SAMN05589767) | Chica cave | pass |
| [Chica5_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN05589768/) (SAMN05589768) | Chica cave | pass |
| [Chica5_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN05589771/) (SAMN05589771) | Chica cave | pass |
| [Escon_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594034/) (SAMN30594034) | Escondido cave | pass |
| [Escon_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594035/) (SAMN30594035) | Escondido cave | pass |
| [Escon_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594036/) (SAMN30594036) | Escondido cave | pass |
| [Escon_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594037/) (SAMN30594037) | Escondido cave | pass |
| [Escon_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594038/) (SAMN30594038) | Escondido cave | pass |
| [Escon_6](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594039/) (SAMN30594039) | Escondido cave | pass |
| [Escon_8](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594041/) (SAMN30594041) | Escondido cave | pass |
| [T5769_S24](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339093/) (SAMN13339093) | Japonés-Yerbaniz caves | pass |
| [T5770_S25](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339094/) (SAMN13339094) | Japonés-Yerbaniz caves | pass |
| [T5802_Yerbaniz_S16](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339127/) (SAMN13339127) | Japonés-Yerbaniz caves | pass |
| [T5805_Yerbaniz_S25](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339128/) (SAMN13339128) | Japonés-Yerbaniz caves | pass |
| [T5881_Tigre_S20](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339115/) (SAMN13339115) | Japonés-Yerbaniz caves | pass |
| [T5883_Tigre_S23](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339116/) (SAMN13339116) | Japonés-Yerbaniz caves | pass |
| [Yerbaniz_T5806_S4](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339124/) (SAMN13339124) | Japonés-Yerbaniz caves | pass |
| [Yerbaniz_T5808_S5](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339125/) (SAMN13339125) | Japonés-Yerbaniz caves | pass |
| [Yerbaniz_T5809_S6](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339126/) (SAMN13339126) | Japonés-Yerbaniz caves | pass |
| [Arroyo_C4POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594029/) (SAMN30594029) | Lineage 1 surface | pass |
| [Arroyo_D4POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594030/) (SAMN30594030) | Lineage 1 surface | pass |
| [Arroyo_E4POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594031/) (SAMN30594031) | Lineage 1 surface | pass |
| [Choy_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN03024476/) (SAMN03024476) | Lineage 1 surface | pass |
| [Choy_13](https://www.ncbi.nlm.nih.gov/biosample/SAMN03024482/) (SAMN03024482) | Lineage 1 surface | pass |
| [Mante_T6153](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478772/) (SAMN12478772) | Lineage 1 surface | pass |
| [Mante_T6154](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478773/) (SAMN12478773) | Lineage 1 surface | pass |
| [Mante_T6155](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478774/) (SAMN12478774) | Lineage 1 surface | pass |
| [Mante_T6156](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478775/) (SAMN12478775) | Lineage 1 surface | pass |
| [Mante_T6158](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478777/) (SAMN12478777) | Lineage 1 surface | pass |
| [Mante_T6160](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478779/) (SAMN12478779) | Lineage 1 surface | pass |
| [Peroles_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478782/) (SAMN12478782) | Los Peroles surface | pass |
| [Peroles_10_T5644](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478790/) (SAMN12478790) | Los Peroles surface | pass |
| [Peroles_11_T5648](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478791/) (SAMN12478791) | Los Peroles surface | pass |
| [Peroles_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478783/) (SAMN12478783) | Los Peroles surface | pass |
| [Peroles_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478784/) (SAMN12478784) | Los Peroles surface | pass |
| [Peroles_6_T5643](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478786/) (SAMN12478786) | Los Peroles surface | pass |
| [Peroles_7_T5645](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478787/) (SAMN12478787) | Los Peroles surface | pass |
| [Jineo_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594045/) (SAMN30594045) | Molino-Jineo caves | pass |
| [Jineo_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594047/) (SAMN30594047) | Molino-Jineo caves | pass |
| [Jineo_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594048/) (SAMN30594048) | Molino-Jineo caves | pass |
| [Jineo_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594049/) (SAMN30594049) | Molino-Jineo caves | pass |
| [Molino_10b](https://www.ncbi.nlm.nih.gov/biosample/SAMN03024496/) (SAMN03024496) | Molino-Jineo caves | pass |
| [Molino_13b](https://www.ncbi.nlm.nih.gov/biosample/SAMN03024499/) (SAMN03024499) | Molino-Jineo caves | pass |
| [Molino_7a](https://www.ncbi.nlm.nih.gov/biosample/SAMN03024494/) (SAMN03024494) | Molino-Jineo caves | pass |
| [Molinos_2Boro](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594051/) (SAMN30594051) | Molino-Jineo caves | pass |
| [Molinos_D3POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594052/) (SAMN30594052) | Molino-Jineo caves | pass |
| [Pach_12](https://www.ncbi.nlm.nih.gov/biosample/SAMN03024489/) (SAMN03024489) | Pachón cave | pass |
| [Pach_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN03024484/) (SAMN03024484) | Pachón cave | pass |
| [Pachon_2Gross](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594054/) (SAMN30594054) | Pachón cave | pass |
| [Pachon_3Gross](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594055/) (SAMN30594055) | Pachón cave | pass |
| [Pachon_6Boro](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594056/) (SAMN30594056) | Pachón cave | pass |
| [Pachon_E2POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594057/) (SAMN30594057) | Pachón cave | pass |
| [Pachon_F2POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594058/) (SAMN30594058) | Pachón cave | pass |
| [Pachon_G2POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594059/) (SAMN30594059) | Pachón cave | pass |
| [Pachon_H2POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594060/) (SAMN30594060) | Pachón cave | pass |
| [Gallinas_B4POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594042/) (SAMN30594042) | Rascón-Gallinas surface | pass |
| [Gallinas_H3POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594044/) (SAMN30594044) | Rascón-Gallinas surface | pass |
| [Rascon_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN03024503/) (SAMN03024503) | Rascón-Gallinas surface | pass |
| [Rascon_13](https://www.ncbi.nlm.nih.gov/biosample/SAMN03421324/) (SAMN03421324) | Rascón-Gallinas surface | pass |
| [Subter_1POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594061/) (SAMN30594061) | Subterráneo cave | pass |
| [Subter_2POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594062/) (SAMN30594062) | Subterráneo cave | pass |
| [Subter_3POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594063/) (SAMN30594063) | Subterráneo cave | pass |
| [Subter_7POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594067/) (SAMN30594067) | Subterráneo cave | pass |
| [Subter_8POG](https://www.ncbi.nlm.nih.gov/biosample/SAMN30594068/) (SAMN30594068) | Subterráneo cave | pass |
| [TORO1_S19](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339096/) (SAMN13339096) | Toro cave | pass |
| [TORO2_S20](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339097/) (SAMN13339097) | Toro cave | pass |
| [TORO3_S21](https://www.ncbi.nlm.nih.gov/biosample/SAMN13339098/) (SAMN13339098) | Toro cave | pass |
| [Vasquez_V5](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478796/) (SAMN12478796) | Vasquez cave | pass |
| [Vasquez_V7](https://www.ncbi.nlm.nih.gov/biosample/SAMN12478798/) (SAMN12478798) | Vasquez cave | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 120 pass · 2 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **105 of 107** samples in the default cohort.

**Arroyo_1Boro** (SAMN30594026) · pass with notes · in the default cohort  
admixed population; DNA quality note: raw heterozygous calls show an excess with ALT fraction above 80% relative to cave-like Arroyo peers, filtered heterozygosity in line with peers

**Rascon_15** (SAMN03421325) · pass with concern · outside the cohort  
flag: DNA quality concern (excess heterozygous calls with skewed allele balance). Check read-level allele balance and a contamination estimate against Rascon_04 and Rascon_13

**Tinaja_11** (SAMN03421314) · pass with notes · in the default cohort  
DNA quality note: raw heterozygous calls show excess allele imbalance relative to population peers, filtered heterozygosity in line with peers

## Population structure

![Genetic structure of passing fish: cave and surface groups separate clearly; hollow points are projected fish (haploid-like until reviewed, relatives set aside).](figures/pca.png)

Genetic structure of passing fish: cave and surface groups separate clearly; hollow points are projected fish (haploid-like until reviewed, relatives set aside).

114 fitted, 8 projected, 27 not in the PCA. 28,245 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Filtered KING against IBS0: the Chica, Pachón and Escondido duplicates sit at top left; inbred Guatemala-region caves raise background KING for every pair.](figures/relatedness.png)

Filtered KING against IBS0: the Chica, Pachón and Escondido duplicates sit at top left; inbred Guatemala-region caves raise background KING for every pair.

10585 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 11 measured samples are assigned to no population; their pairs are shown separately. 43 within-population pairs with KING below -0.5 are drawn at -0.5.

[10585 of 10731 possible pairs (TSV)](kinship.tsv) among 147 samples were measured. 146 pairs have no usable measurement; a missing pair is not evidence that two samples are unrelated. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Heterozygosity deficit by depth: cave populations are strongly homozygous by nature; 10x libraries sit below their populations because of excess false heterozygotes.](figures/heterozygosity.png)

Heterozygosity deficit by depth: cave populations are strongly homozygous by nature; 10x libraries sit below their populations because of excess false heterozygotes.

146 of 149 samples have filtered estimates. Pipeline F is available for 146 of them.

## Depth and missingness

![Depth against missingness: no fish breaks the fixed criteria; the judgement failures (10x, low-genotype-depth Tigre, Texas, Tinaja_E) are not visible here.](figures/qc.png)

Depth against missingness: no fish breaks the fixed criteria; the judgement failures (10x, low-genotype-depth Tigre, Texas, Tinaja_E) are not visible here.

149 of 149 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Arroyo markers

![Arroyo markers](figures/arroyo-markers.png)

## Caves

![Caves](figures/caves.png)

## Depth

![Depth](figures/depth.png)

## Tenx

![Tenx](figures/tenx.png)

## Tinaja

![Tinaja](figures/tinaja.png)

## Within

![Within](figures/within.png)

## Populations

### Central El Abra caves

36 samples. Jos, Montecillos, Palma Seca, Sabinos, Tinaja, Tigre and the four cave-like Arroyo fish share broad ancestry [P3:Supplementary Note 1, P5:clade 2C and Table S1]. Tigre membership follows the run corrections ([DEC8](decisions.md#dec8)). Jos and Montecillos overlap. Arroyo and Tigre separate most clearly in the local PCA, with finer structure in Tinaja and Palma Seca. The inclusion of Arroyo increases correlation among SNPs on different chromosomes. For demographic analyses check sensitivity to individual caves ([DEC30](decisions.md#dec30)).

### Japonés-Yerbaniz caves

10 samples. "Japones and Yerbaniz cave populations grouped together, separate from the majority of the other El Abra cave populations", less than 2 km apart and possibly interconnected [P3:Supplementary Note 1]; a distinct pipeline PCA cluster (PC4) [D6]. Two Tigre-labelled BioSamples hold Yerbaniz fish ([DEC8](decisions.md#dec8))

### Pachón cave

14 samples. "Pachón was also categorized as a distinct genetic group from the other El Abra caves" [P3:Supplementary Note 1]; distinct on pipeline PC4 [D6]. Includes laboratory fish of Pachón origin; membership is genetic and independent of sample type

### Chica cave

16 samples. Chica and Toro share southern El Abra ancestry [P3:Supplementary Note 1, P5:clade 2D]. The 14 default Chica fish from two projects group together and separate from Toro in a local PCA, including on fully called sites. Between-cave divergence exceeds average within-cave diversity [P3:Supplementary Data 9]. See [DEC31](decisions.md#dec31).

### Escondido cave

8 samples. All seven default Escondido fish separate from Molino and Jineo on PC1 within the Sierra de Guatemala group, including when restricted to comparable BGI libraries. P3 reports mean divergence of about 0.00065 from each of those caves versus within-cave diversity of 0.00041–0.00046 [P3:Supplementary Data 9]. The three caves share broader Lineage 1 ancestry ([DEC28](decisions.md#dec28)).

### Molino-Jineo caves

14 samples. Molino and Jineo overlap in the Sierra de Guatemala PCA. P3 reports mean divergence of 0.000455, close to within-cave diversity of 0.00044 in Molino and 0.00046 in Jineo [P3:Supplementary Data 9]. Both separate from Escondido ([DEC28](decisions.md#dec28)). Includes the laboratory Molino F0 male by ancestry.

### Vasquez cave

3 samples. Vasquez is a Lineage 1 cave in P3 [P3:Supplementary Table 3] but forms its own pipeline PCA cluster (PC6), separate from the other Guatemala-region caves [D6]; Vanquez3 joins by genetics only (its recorded population name is unverified)

### Lineage 1 surface

13 samples. Río Choy and Mante share Lineage 1 surface ancestry with three Arroyo fish (C4POG, D4POG and E4POG) [P3:Supplementary Note 1, P5:clade 1B]. The three group together in a local PCA. Río Choy and Mante also show modest differentiation [P3:Supplementary Data 9]. Includes the laboratory Río Choy female and Río Sabinas × Río Valles cross by ancestry [D6].

### Rascón-Gallinas surface

7 samples. "Gallinas and Rascón (which are within the same drainage)" are Lineage 2 surface populations "historically isolated from other surface populations" [P3:Results]; one pipeline PCA cluster (PC5-6) [D6]

### Los Peroles surface

7 samples. Los Peroles is a historically isolated Lineage 2 surface population [P3:Results] and the most distinct cluster on pipeline PC2 [D6]

### Subterráneo cave

5 samples. "the Micos region Subterráneo cave population", of Lineage 2 origin with heavy Lineage 1 surface gene flow [P3:Introduction]; its own pipeline PCA cluster (PC5-6) [D6]

### Toro cave

3 samples. Each Toro fish has the other two as its closest neighbours by standardized genotype distance in the default cohort. The local PCA separates Toro from Chica and divergence exceeds mean within-cave diversity on all 25 chromosomes [D6]. TORO1 has greater affinity to central El Abra. Only three fish from one project, so sequencing effects may contribute ([DEC31](decisions.md#dec31)).

[Sample notes for *Astyanax mexicanus*](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
