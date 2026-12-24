# *Anser cygnoides* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Provenance (JSON)](provenance.json)

**7 of 302** samples in the default cohort across 2 populations. **222 of 302** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **302** |  |
| Individual WGS of this species | **229** | −73 pools, non-WGS or other species |
| Pass QC | **222** | −7 failed QC |
| Wild or possibly wild | **9** | −213 captive, bred line or unknown |
| Eligible for selection | **9** |  |
| Default cohort | **7** | −2 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **7** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Swan goose (undomesticated) | 10 | 10 | 9 | 7 | 7 |
| Chinese domestic geese | 211 | 210 | 0 | 0 | 0 |
| *Unassigned* | 81 | 2 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>295 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [ASM202101V1](https://www.ncbi.nlm.nih.gov/biosample/SAMN19666339/) (SAMN19666339) | Chinese domestic geese | **Sample type** | type bred line |  |
| [BGI_Goose](https://www.ncbi.nlm.nih.gov/biosample/SAMN01830643/) (SAMN01830643) | Chinese domestic geese | **DNA quality** | flag: DNA quality concern (allele-balance distortion of unknown cause). Check genotypes and allele balance separately in the 2013 and 2015 library sets | [DEC13](decisions.md#dec13) |
| [CB02](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538651/) (SAMN16538651) | Chinese domestic geese | **Sample type** | type bred line |  |
| [CB03](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538652/) (SAMN16538652) | Chinese domestic geese | **Sample type** | type bred line |  |
| [CB04](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538653/) (SAMN16538653) | Chinese domestic geese | **Sample type** | type bred line |  |
| [CB05](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538654/) (SAMN16538654) | Chinese domestic geese | **Sample type** | type bred line |  |
| [CB06](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538655/) (SAMN16538655) | Chinese domestic geese | **Sample type** | type bred line |  |
| [CL2](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175422/) (SAMN36175422) | Chinese domestic geese | **Sample type** | type bred line |  |
| [DA1](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175433/) (SAMN36175433) | Chinese domestic geese | **Sample type** | type bred line |  |
| [DZ1](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073406/) (SAMN16073406) | Chinese domestic geese | **Sample type** | type bred line |  |
| [DZ2](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073407/) (SAMN16073407) | Chinese domestic geese | **Sample type** | type bred line |  |
| [DZ3](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073408/) (SAMN16073408) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC01](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813906/) (SAMN16813906) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC02](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813907/) (SAMN16813907) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC03](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813908/) (SAMN16813908) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC04](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813909/) (SAMN16813909) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC05](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813910/) (SAMN16813910) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC06](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813911/) (SAMN16813911) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC07](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813912/) (SAMN16813912) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC09](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813913/) (SAMN16813913) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC1](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073391/) (SAMN16073391) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC2](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073392/) (SAMN16073392) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC3](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073393/) (SAMN16073393) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC31](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813935/) (SAMN16813935) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC35](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813939/) (SAMN16813939) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC36](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813940/) (SAMN16813940) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC38](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813942/) (SAMN16813942) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC39](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813943/) (SAMN16813943) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC40](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813944/) (SAMN16813944) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC42](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813946/) (SAMN16813946) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC43](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813947/) (SAMN16813947) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC46](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813950/) (SAMN16813950) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC48](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813952/) (SAMN16813952) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC49](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813953/) (SAMN16813953) | Chinese domestic geese | **Sample type** | type bred line |  |
| [FC8](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813956/) (SAMN16813956) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GE2](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175417/) (SAMN36175417) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF06](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813962/) (SAMN16813962) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF09](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813965/) (SAMN16813965) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF13](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813969/) (SAMN16813969) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF15](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813971/) (SAMN16813971) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF18](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813974/) (SAMN16813974) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF19](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813975/) (SAMN16813975) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF20](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813976/) (SAMN16813976) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF21](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813977/) (SAMN16813977) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF27](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813983/) (SAMN16813983) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF38](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813994/) (SAMN16813994) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF39](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813995/) (SAMN16813995) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF40](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813996/) (SAMN16813996) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF41](https://www.ncbi.nlm.nih.gov/biosample/SAMN16813997/) (SAMN16813997) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF46](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814002/) (SAMN16814002) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF47](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814003/) (SAMN16814003) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF48](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814004/) (SAMN16814004) | Chinese domestic geese | **Sample type** | type bred line |  |
| [GF49](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814005/) (SAMN16814005) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_GE_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533447/) (SAMN26533447) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_GE_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533448/) (SAMN26533448) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_GE_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533449/) (SAMN26533449) | Chinese domestic geese | **QC failure** | QC fail: widespread allele-balance distortion and other-allele reads at homozygous sites (mixed DNA strongly suspected) | [DEC18](decisions.md#dec18) |
| [G_GE_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533450/) (SAMN26533450) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_GE_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533451/) (SAMN26533451) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_HY_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533461/) (SAMN26533461) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_HY_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533462/) (SAMN26533462) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_HY_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533463/) (SAMN26533463) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_HY_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533464/) (SAMN26533464) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_HY_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533465/) (SAMN26533465) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_HY_6](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533466/) (SAMN26533466) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_WX_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533452/) (SAMN26533452) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_WX_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533453/) (SAMN26533453) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_WX_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533454/) (SAMN26533454) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_WZ_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533441/) (SAMN26533441) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_WZ_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533442/) (SAMN26533442) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_WZ_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533443/) (SAMN26533443) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_WZ_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533444/) (SAMN26533444) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_WZ_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533445/) (SAMN26533445) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_WZ_6](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533446/) (SAMN26533446) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_ZD_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533455/) (SAMN26533455) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_ZD_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533456/) (SAMN26533456) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_ZD_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533457/) (SAMN26533457) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_ZD_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533458/) (SAMN26533458) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_ZD_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533459/) (SAMN26533459) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_ZD_6](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533460/) (SAMN26533460) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_ZE_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533467/) (SAMN26533467) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_ZE_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533468/) (SAMN26533468) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_ZE_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533469/) (SAMN26533469) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_ZE_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533470/) (SAMN26533470) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_ZE_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533471/) (SAMN26533471) | Chinese domestic geese | **Sample type** | type bred line |  |
| [G_ZE_6](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533472/) (SAMN26533472) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY01](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175382/) (SAMN36175382) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY02](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175383/) (SAMN36175383) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY03](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175384/) (SAMN36175384) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY04](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175385/) (SAMN36175385) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY05](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175386/) (SAMN36175386) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY06](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175387/) (SAMN36175387) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY07](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175388/) (SAMN36175388) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY08](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175389/) (SAMN36175389) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY09](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175390/) (SAMN36175390) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY10](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175391/) (SAMN36175391) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY11](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175392/) (SAMN36175392) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY12](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175393/) (SAMN36175393) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY13](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175394/) (SAMN36175394) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY14](https://www.ncbi.nlm.nih.gov/biosample/SAMN36176104/) (SAMN36176104) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY15](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175395/) (SAMN36175395) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY16](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175396/) (SAMN36175396) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY17](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175397/) (SAMN36175397) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY18](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175398/) (SAMN36175398) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY19](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175399/) (SAMN36175399) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY20](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175689/) (SAMN36175689) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY21](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175400/) (SAMN36175400) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY22](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175401/) (SAMN36175401) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY23](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175402/) (SAMN36175402) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY24](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175403/) (SAMN36175403) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY25](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175404/) (SAMN36175404) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY26](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175405/) (SAMN36175405) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY27](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175406/) (SAMN36175406) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY28](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175407/) (SAMN36175407) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY29](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175408/) (SAMN36175408) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY30](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175409/) (SAMN36175409) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY_B1](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175366/) (SAMN36175366) | Chinese domestic geese | **Sample type** | type bred line | [DEC10](decisions.md#dec10) |
| [HY_B2](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175367/) (SAMN36175367) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY_B3](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175368/) (SAMN36175368) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY_B4](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175369/) (SAMN36175369) | Chinese domestic geese | **Sample type** | type bred line | [DEC10](decisions.md#dec10) |
| [HY_B5](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175370/) (SAMN36175370) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY_B6](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175371/) (SAMN36175371) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY_B7](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175372/) (SAMN36175372) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY_B8](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175373/) (SAMN36175373) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY_Y1](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175374/) (SAMN36175374) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY_Y2](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175375/) (SAMN36175375) | Chinese domestic geese | **Sample type** | type bred line | [DEC10](decisions.md#dec10) |
| [HY_Y3](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175376/) (SAMN36175376) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY_Y4](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175377/) (SAMN36175377) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY_Y5](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175378/) (SAMN36175378) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY_Y6](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175379/) (SAMN36175379) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY_Y7](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175380/) (SAMN36175380) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HY_Y8](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175381/) (SAMN36175381) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HZ1](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744273/) (SAMN18744273) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HZ10](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744282/) (SAMN18744282) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HZ2](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744274/) (SAMN18744274) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HZ3](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744275/) (SAMN18744275) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HZ4](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744276/) (SAMN18744276) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HZ5](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744277/) (SAMN18744277) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HZ6](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744278/) (SAMN18744278) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HZ7](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744279/) (SAMN18744279) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HZ8](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744280/) (SAMN18744280) | Chinese domestic geese | **Sample type** | type bred line |  |
| [HZ9](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744281/) (SAMN18744281) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LH04](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814070/) (SAMN16814070) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LH05](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814071/) (SAMN16814071) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LH09](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814075/) (SAMN16814075) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LH1](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073394/) (SAMN16073394) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LH2](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073395/) (SAMN16073395) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LH3](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073396/) (SAMN16073396) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX05](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814082/) (SAMN16814082) | Chinese domestic geese | **Sample type** | type bred line | [DEC11](decisions.md#dec11) |
| [LX09](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814086/) (SAMN16814086) | Chinese domestic geese | **Sample type** | type bred line | [DEC11](decisions.md#dec11) |
| [LX1](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073397/) (SAMN16073397) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX13](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814090/) (SAMN16814090) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX14](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814091/) (SAMN16814091) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX16](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814092/) (SAMN16814092) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX17](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814093/) (SAMN16814093) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX2](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073398/) (SAMN16073398) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX21](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814097/) (SAMN16814097) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX22](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814098/) (SAMN16814098) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX28](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814104/) (SAMN16814104) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX29](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814105/) (SAMN16814105) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX3](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073399/) (SAMN16073399) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX36](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814112/) (SAMN16814112) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX37](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814113/) (SAMN16814113) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX45](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814120/) (SAMN16814120) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX46](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814121/) (SAMN16814121) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX47](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814122/) (SAMN16814122) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX48](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814123/) (SAMN16814123) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX49](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814124/) (SAMN16814124) | Chinese domestic geese | **Sample type** | type bred line |  |
| [LX50](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814125/) (SAMN16814125) | Chinese domestic geese | **Sample type** | type bred line |  |
| [MG1](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744263/) (SAMN18744263) | Chinese domestic geese | **Sample type** | type bred line |  |
| [MG2](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744264/) (SAMN18744264) | Chinese domestic geese | **Sample type** | type bred line |  |
| [MG2](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175414/) (SAMN36175414) | Chinese domestic geese | **Sample type** | type bred line |  |
| [MG3](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744265/) (SAMN18744265) | Chinese domestic geese | **Sample type** | type bred line |  |
| [MG3](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175415/) (SAMN36175415) | Chinese domestic geese | **Sample type** | type bred line |  |
| [MG4](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744266/) (SAMN18744266) | Chinese domestic geese | **Sample type** | type bred line |  |
| [MG5](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744267/) (SAMN18744267) | Chinese domestic geese | **Sample type** | type bred line |  |
| [MG6](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744268/) (SAMN18744268) | Chinese domestic geese | **Sample type** | type bred line |  |
| [MG7](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744269/) (SAMN18744269) | Chinese domestic geese | **Sample type** | type bred line |  |
| [MG8](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744270/) (SAMN18744270) | Chinese domestic geese | **Sample type** | type bred line |  |
| [MG9](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744271/) (SAMN18744271) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ST01](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538656/) (SAMN16538656) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ST01](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175430/) (SAMN36175430) | Chinese domestic geese | **Sample type** | type bred line | [DEC10](decisions.md#dec10) |
| [ST02](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538657/) (SAMN16538657) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ST03](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538658/) (SAMN16538658) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ST04](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538659/) (SAMN16538659) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ST05](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538660/) (SAMN16538660) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ST06](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538661/) (SAMN16538661) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ST1](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744256/) (SAMN18744256) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ST2](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744257/) (SAMN18744257) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ST3](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744258/) (SAMN18744258) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ST4](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744259/) (SAMN18744259) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ST5](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744260/) (SAMN18744260) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ST6](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744261/) (SAMN18744261) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ST7](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744262/) (SAMN18744262) | Chinese domestic geese | **Sample type** | type bred line |  |
| [TH1](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073400/) (SAMN16073400) | Chinese domestic geese | **Sample type** | type bred line |  |
| [TH2](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073401/) (SAMN16073401) | Chinese domestic geese | **Sample type** | type bred line |  |
| [TH3](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073402/) (SAMN16073402) | Chinese domestic geese | **Sample type** | type bred line |  |
| [WZ1](https://www.ncbi.nlm.nih.gov/biosample/SAMN36175410/) (SAMN36175410) | Chinese domestic geese | **Sample type** | type bred line |  |
| [YK1](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073403/) (SAMN16073403) | Chinese domestic geese | **Sample type** | type bred line |  |
| [YK2](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073404/) (SAMN16073404) | Chinese domestic geese | **Sample type** | type bred line |  |
| [YK3](https://www.ncbi.nlm.nih.gov/biosample/SAMN16073405/) (SAMN16073405) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ZJ05](https://www.ncbi.nlm.nih.gov/biosample/SAMN41053238/) (SAMN41053238) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ZJ07](https://www.ncbi.nlm.nih.gov/biosample/SAMN41053267/) (SAMN41053267) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ZJ08](https://www.ncbi.nlm.nih.gov/biosample/SAMN41053465/) (SAMN41053465) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ZJ09](https://www.ncbi.nlm.nih.gov/biosample/SAMN41053476/) (SAMN41053476) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ZJ10](https://www.ncbi.nlm.nih.gov/biosample/SAMN41053482/) (SAMN41053482) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ZJ12](https://www.ncbi.nlm.nih.gov/biosample/SAMN41053484/) (SAMN41053484) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ZJ13](https://www.ncbi.nlm.nih.gov/biosample/SAMN41053486/) (SAMN41053486) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ZJ14](https://www.ncbi.nlm.nih.gov/biosample/SAMN41053579/) (SAMN41053579) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ZJ15](https://www.ncbi.nlm.nih.gov/biosample/SAMN41053598/) (SAMN41053598) | Chinese domestic geese | **Sample type** | type bred line |  |
| [ZJ16](https://www.ncbi.nlm.nih.gov/biosample/SAMN41053599/) (SAMN41053599) | Chinese domestic geese | **Sample type** | type bred line |  |
| [lion-head goose](https://www.ncbi.nlm.nih.gov/biosample/SAMN15770947/) (SAMN15770947) | Chinese domestic geese | **Sample type** | type bred line |  |
| [Anser cygnoides](https://www.ncbi.nlm.nih.gov/biosample/SAMN12257601/) (SAMN12257601) | Swan goose (undomesticated) | **Sample type** | type captive (possible) | [DEC6](decisions.md#dec6) |
| [SG1](https://www.ncbi.nlm.nih.gov/biosample/SAMN21928433/) (SAMN21928433) | Swan goose (undomesticated) | **Relatedness** | Close relative of SG2 (high confidence). SG2 was kept | [DEC5](decisions.md#dec5), [DEC14](decisions.md#dec14) |
| [SG3](https://www.ncbi.nlm.nih.gov/biosample/SAMN21928435/) (SAMN21928435) | Swan goose (undomesticated) | **Relatedness** | Close relative of SG2 (high confidence). SG2 was kept | [DEC5](decisions.md#dec5), [DEC14](decisions.md#dec14) |
| [95-108taihugoose](https://www.ncbi.nlm.nih.gov/biosample/SAMN04562602/) (SAMN04562602) | — | **QC failure** | pool-seq |  |
| [A_13_6](https://www.ncbi.nlm.nih.gov/biosample/SAMN28159902/) (SAMN28159902) | — | **QC failure** | non-WGS: RNA-seq, ATAC/chromatin |  |
| [A_13_8](https://www.ncbi.nlm.nih.gov/biosample/SAMN28159903/) (SAMN28159903) | — | **QC failure** | non-WGS: RNA-seq, ATAC/chromatin |  |
| [A_17_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN28159904/) (SAMN28159904) | — | **QC failure** | non-WGS: RNA-seq, ATAC/chromatin |  |
| [A_17_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN28159905/) (SAMN28159905) | — | **QC failure** | non-WGS: RNA-seq, ATAC/chromatin |  |
| [A_17_7](https://www.ncbi.nlm.nih.gov/biosample/SAMN28159906/) (SAMN28159906) | — | **QC failure** | non-WGS: RNA-seq, ATAC/chromatin |  |
| [A_20_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN28159907/) (SAMN28159907) | — | **QC failure** | non-WGS: RNA-seq, ATAC/chromatin |  |
| [A_20_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN28159908/) (SAMN28159908) | — | **QC failure** | non-WGS: RNA-seq, ATAC/chromatin |  |
| [A_20_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN28159909/) (SAMN28159909) | — | **QC failure** | non-WGS: RNA-seq, ATAC/chromatin |  |
| [A_9_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN28159899/) (SAMN28159899) | — | **QC failure** | non-WGS: RNA-seq, ATAC/chromatin |  |
| [A_9_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN28159900/) (SAMN28159900) | — | **QC failure** | non-WGS: RNA-seq, ATAC/chromatin |  |
| [A_9_6](https://www.ncbi.nlm.nih.gov/biosample/SAMN28159901/) (SAMN28159901) | — | **QC failure** | non-WGS: RNA-seq, ATAC/chromatin |  |
| [CB01](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538650/) (SAMN16538650) | — | **Sample type** | type bred line | [DEC17](decisions.md#dec17) |
| [Goose assembly](https://www.ncbi.nlm.nih.gov/biosample/SAMN13281505/) (SAMN13281505) | — | **Sample type** | type bred line | [DEC17](decisions.md#dec17) |
| [HLTG_B0181](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896863/) (SAMN12896863) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B0244](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896850/) (SAMN12896850) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B0362](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896860/) (SAMN12896860) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B2913](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896862/) (SAMN12896862) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B3150](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896852/) (SAMN12896852) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B3206](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896849/) (SAMN12896849) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B3260](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896845/) (SAMN12896845) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B3269](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896853/) (SAMN12896853) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B3484](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896855/) (SAMN12896855) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B4639](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896865/) (SAMN12896865) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B4739](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896857/) (SAMN12896857) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B5000](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896856/) (SAMN12896856) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B5008](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896858/) (SAMN12896858) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B5014](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896859/) (SAMN12896859) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B5015](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896861/) (SAMN12896861) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B5016](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896844/) (SAMN12896844) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B5039](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896848/) (SAMN12896848) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B5042](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896847/) (SAMN12896847) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B5051](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896851/) (SAMN12896851) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B5074](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896864/) (SAMN12896864) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B5092new](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896846/) (SAMN12896846) | — | **QC failure** | other species: Anser anser |  |
| [HLTG_B5110new](https://www.ncbi.nlm.nih.gov/biosample/SAMN12896854/) (SAMN12896854) | — | **QC failure** | other species: Anser anser |  |
| [HY1](https://www.ncbi.nlm.nih.gov/biosample/SAMN26740350/) (SAMN26740350) | — | **QC failure** | duplicate of SAMN36175366 | [DEC10](decisions.md#dec10) |
| [HY2](https://www.ncbi.nlm.nih.gov/biosample/SAMN26740351/) (SAMN26740351) | — | **QC failure** | duplicate of SAMN36175369 | [DEC10](decisions.md#dec10) |
| [HY3](https://www.ncbi.nlm.nih.gov/biosample/SAMN26740352/) (SAMN26740352) | — | **QC failure** | duplicate of SAMN36175375 | [DEC10](decisions.md#dec10) |
| [LD-H-LVR-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN12886253/) (SAMN12886253) | — | **QC failure** | other species: Anser anser |  |
| [LD-H-LVR-10](https://www.ncbi.nlm.nih.gov/biosample/SAMN12886255/) (SAMN12886255) | — | **QC failure** | other species: Anser anser |  |
| [LD-H-LVR-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN12886252/) (SAMN12886252) | — | **QC failure** | other species: Anser anser |  |
| [LD-H-LVR-4](https://www.ncbi.nlm.nih.gov/biosample/SAMN12886257/) (SAMN12886257) | — | **QC failure** | other species: Anser anser |  |
| [LD-H-LVR-5](https://www.ncbi.nlm.nih.gov/biosample/SAMN12886256/) (SAMN12886256) | — | **QC failure** | other species: Anser anser |  |
| [LD-H-LVR-6-LD-H-TG-13](https://www.ncbi.nlm.nih.gov/biosample/SAMN12886258/) (SAMN12886258) | — | **QC failure** | other species: Anser anser |  |
| [LD-H-LVR-8-LD-H-TG-14](https://www.ncbi.nlm.nih.gov/biosample/SAMN12886251/) (SAMN12886251) | — | **QC failure** | other species: Anser anser |  |
| [LD-H-LVR-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN12886254/) (SAMN12886254) | — | **QC failure** | other species: Anser anser |  |
| [LD01](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538662/) (SAMN16538662) | — | **QC failure** | other species: Anser anser |  |
| [LD02](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538663/) (SAMN16538663) | — | **QC failure** | other species: Anser anser |  |
| [LD03](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538664/) (SAMN16538664) | — | **QC failure** | other species: Anser anser |  |
| [LD04](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538665/) (SAMN16538665) | — | **QC failure** | other species: Anser anser |  |
| [LD05](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538666/) (SAMN16538666) | — | **QC failure** | other species: Anser anser |  |
| [LD06](https://www.ncbi.nlm.nih.gov/biosample/SAMN16538667/) (SAMN16538667) | — | **QC failure** | other species: Anser anser |  |
| [LX06](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814083/) (SAMN16814083) | — | **QC failure** | duplicate of SAMN16814086 | [DEC11](decisions.md#dec11) |
| [LX10](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814087/) (SAMN16814087) | — | **QC failure** | duplicate of SAMN16814082 | [DEC11](decisions.md#dec11) |
| [Male biological replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN30246266/) (SAMN30246266) | — | **QC failure** | non-WGS: RNA-seq |  |
| [Male biological replicate 2](https://www.ncbi.nlm.nih.gov/biosample/SAMN30246267/) (SAMN30246267) | — | **QC failure** | non-WGS: RNA-seq |  |
| [Male biological replicate 3](https://www.ncbi.nlm.nih.gov/biosample/SAMN30246268/) (SAMN30246268) | — | **QC failure** | non-WGS: RNA-seq |  |
| [ST1](https://www.ncbi.nlm.nih.gov/biosample/SAMN26740341/) (SAMN26740341) | — | **QC failure** | duplicate of SAMN36175430 | [DEC10](decisions.md#dec10) |
| [WB1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43452793/) (SAMN43452793) | — | **QC failure** | pool-seq |  |
| [WB2](https://www.ncbi.nlm.nih.gov/biosample/SAMN43452794/) (SAMN43452794) | — | **QC failure** | pool-seq |  |
| [WB3](https://www.ncbi.nlm.nih.gov/biosample/SAMN43452795/) (SAMN43452795) | — | **QC failure** | pool-seq |  |
| [WB4](https://www.ncbi.nlm.nih.gov/biosample/SAMN43452796/) (SAMN43452796) | — | **QC failure** | pool-seq |  |
| [WB5](https://www.ncbi.nlm.nih.gov/biosample/SAMN43452797/) (SAMN43452797) | — | **QC failure** | pool-seq |  |
| [WW1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43452798/) (SAMN43452798) | — | **QC failure** | pool-seq |  |
| [WW2](https://www.ncbi.nlm.nih.gov/biosample/SAMN43452799/) (SAMN43452799) | — | **QC failure** | pool-seq |  |
| [WW3](https://www.ncbi.nlm.nih.gov/biosample/SAMN43452800/) (SAMN43452800) | — | **QC failure** | pool-seq |  |
| [WW4](https://www.ncbi.nlm.nih.gov/biosample/SAMN43452801/) (SAMN43452801) | — | **QC failure** | pool-seq |  |
| [WW5](https://www.ncbi.nlm.nih.gov/biosample/SAMN43452802/) (SAMN43452802) | — | **QC failure** | pool-seq |  |
| [chongqing](https://www.ncbi.nlm.nih.gov/biosample/SAMN28097507/) (SAMN28097507) | — | **QC failure** | non-WGS: RNA-seq, methylation |  |
| [chongqing](https://www.ncbi.nlm.nih.gov/biosample/SAMN28097508/) (SAMN28097508) | — | **QC failure** | non-WGS: RNA-seq, methylation |  |
| [chongqing](https://www.ncbi.nlm.nih.gov/biosample/SAMN28097509/) (SAMN28097509) | — | **QC failure** | non-WGS: RNA-seq, methylation |  |
| [chongqing](https://www.ncbi.nlm.nih.gov/biosample/SAMN28097510/) (SAMN28097510) | — | **QC failure** | non-WGS: RNA-seq, methylation; QC fail: missingness above 0.50 (f_miss 0.51) |  |
| [chongqing](https://www.ncbi.nlm.nih.gov/biosample/SAMN28097511/) (SAMN28097511) | — | **QC failure** | non-WGS: RNA-seq, methylation |  |
| [chongqing](https://www.ncbi.nlm.nih.gov/biosample/SAMN28097512/) (SAMN28097512) | — | **QC failure** | non-WGS: RNA-seq, methylation |  |
| [chongqing](https://www.ncbi.nlm.nih.gov/biosample/SAMN28097513/) (SAMN28097513) | — | **QC failure** | non-WGS: RNA-seq, methylation; QC fail: missingness above 0.50 (f_miss 0.51) |  |
| [chongqing](https://www.ncbi.nlm.nih.gov/biosample/SAMN28097514/) (SAMN28097514) | — | **QC failure** | non-WGS: RNA-seq, methylation; QC fail: missingness above 0.50 (f_miss 0.51) |  |
| [chongqing](https://www.ncbi.nlm.nih.gov/biosample/SAMN28097515/) (SAMN28097515) | — | **QC failure** | non-WGS: RNA-seq, methylation; QC fail: missingness above 0.50 (f_miss 0.51) |  |
| [chongqing](https://www.ncbi.nlm.nih.gov/biosample/SAMN28097516/) (SAMN28097516) | — | **QC failure** | non-WGS: RNA-seq, methylation; QC fail: missingness above 0.50 (f_miss 0.51) |  |
| [chongqing](https://www.ncbi.nlm.nih.gov/biosample/SAMN28097517/) (SAMN28097517) | — | **QC failure** | non-WGS: RNA-seq, methylation; QC fail: missingness above 0.50 (f_miss 0.52) |  |
| [chongqing](https://www.ncbi.nlm.nih.gov/biosample/SAMN28097518/) (SAMN28097518) | — | **QC failure** | non-WGS: RNA-seq, methylation; QC fail: missingness above 0.50 (f_miss 0.51) |  |

</details>

<details>
<summary>Samples in the default cohort (7)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [G_SW_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533436/) (SAMN26533436) | Swan goose (undomesticated) | pass |
| [G_SW_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533437/) (SAMN26533437) | Swan goose (undomesticated) | pass |
| [G_SW_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533438/) (SAMN26533438) | Swan goose (undomesticated) | pass |
| [G_SW_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533439/) (SAMN26533439) | Swan goose (undomesticated) | pass |
| [G_SW_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN26533440/) (SAMN26533440) | Swan goose (undomesticated) | pass |
| [SG2](https://www.ncbi.nlm.nih.gov/biosample/SAMN21928434/) (SAMN21928434) | Swan goose (undomesticated) | pass |
| [SG4](https://www.ncbi.nlm.nih.gov/biosample/SAMN21928436/) (SAMN21928436) | Swan goose (undomesticated) | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 219 pass · 2 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **7 of 7** samples in the default cohort.

**BGI_Goose** (SAMN01830643) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance distortion of unknown cause). Check genotypes and allele balance separately in the 2013 and 2015 library sets

**LH04** (SAMN16814070) · pass with notes · outside the cohort  
DNA quality note: low heterozygosity in long homozygous stretches, consistent with inbreeding, with ordinary allele balance

**LH05** (SAMN16814071) · pass with notes · outside the cohort  
DNA quality note: low heterozygosity in long homozygous stretches, consistent with inbreeding, with ordinary allele balance

## Population structure

![Domestic breeds spread along a north-south axis (PC1) and breed clusters (PC2); the ten undomesticated swan geese (highlighted) separate on PC4. Landes geese are excluded as another species; the two greylag hybrids are projected.](figures/pca.png)

Domestic breeds spread along a north-south axis (PC1) and breed clusters (PC2); the ten undomesticated swan geese (highlighted) separate on PC4. Landes geese are excluded as another species; the two greylag hybrids are projected.

213 fitted, 8 projected, 81 not in the PCA. 17,449 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Most leads are background; one family among the Wen 2023 swan geese (a parent and two offspring) costs two of the nine wild candidates.](figures/relatedness.png)

Most leads are background; one family among the Wen 2023 swan geese (a parent and two offspring) costs two of the nine wild candidates.

26106 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 8 measured samples are assigned to no population; their pairs are shown separately. 420 within-population pairs with KING below -0.5 are drawn at -0.5.

[26106 of 26106 possible pairs (TSV)](kinship.tsv) among 229 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Depth and missingness

![All candidate swan geese pass depth and missingness; failures are other-species Landes, non-WGS embryos and tissues, pools and duplicates.](figures/qc.png)

All candidate swan geese pass depth and missingness; failures are other-species Landes, non-WGS embryos and tissues, pools and duplicates.

302 of 302 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![The undomesticated swan geese carry more heterozygosity than the domestic breeds at any depth; two inbred Lianhua white geese and the hybrid Sichuan White goose stand out among domestic animals.](figures/heterozygosity.png)

The undomesticated swan geese carry more heterozygosity than the domestic breeds at any depth; two inbred Lianhua white geese and the hybrid Sichuan White goose stand out among domestic animals.

229 of 302 samples have filtered estimates.

## Swan 36

![Swan 36](figures/swan-36.png)

## Swan cohort

![Swan cohort](figures/swan-cohort.png)

## Swan dna

![Swan dna](figures/swan-dna.png)

## Swan hybrids

![Swan hybrids](figures/swan-hybrids.png)

## Populations

### Swan goose (undomesticated)

10 samples. Genetic cluster: the ten undomesticated swan geese (five recorded "Wild swan goose", four swan geese of P2, one zoo-held swan goose of P10) are mutually unrelated apart from one family (filtered KING about 0 to each other, about -0.27 to domestic geese), separate from every domestic breed on report PC4 and pipeline PC2, and carry more heterozygosity than the domestic breeds. Origins (wild or captive) are unrecorded, so this is a lineage grouping; sampling places are unknown. P2 treats its swan geese as a wild population.

### Chinese domestic geese

211 samples. Domestic breeds derived from the swan goose ([P2:Results] "most Chinese domestic goose breeds originated from the swan goose"; [P1:Introduction] "Chinese geese (except for the Yili goose breed) descended from the swan goose"). One broad group for the bred animals, with strong internal breed structure: a north-south gradient on report PC1 (Zi and Huoyan geese against the Guangdong breeds) and separate Lion-head and Magang/Wuzong clusters on PC2 ([P3:Results] Huoyan and southern breeds separate at K = 2). Analyses of variation should treat breeds as strata. Duplicate copies, the two greylag hybrids, pools and non-WGS samples are unassigned; the Landes geese are another species.

[Sample composition, ancestry and sex chromosomes in the swan goose](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
