# *Sylvia atricapilla* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**252 of 262** samples in the default cohort across 8 populations. **257 of 262** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **262** |  |
| Individual WGS of this species | **262** |  |
| Pass QC | **257** | −5 failed QC |
| Wild or possibly wild | **257** |  |
| Eligible for selection | **257** |  |
| Default cohort | **252** | −5 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **159** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| continental migrants | 173 | 169 | 169 | 165 | 79 |
| continental residents | 23 | 22 | 22 | 21 | 21 |
| Azores | 13 | 13 | 13 | 13 | 9 |
| Cape Verde | 11 | 11 | 11 | 11 | 11 |
| Canary Islands (La Palma) | 10 | 10 | 10 | 10 | 10 |
| Madeira | 13 | 13 | 13 | 13 | 10 |
| Mallorca | 10 | 10 | 10 | 10 | 10 |
| Crete | 9 | 9 | 9 | 9 | 9 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [AAF1645](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268082/) (SAMEA114268082) | continental migrants | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygosity (likely mixed DNA) |  |
| [G05](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383948/) (SAMEA114383948) | continental migrants | **Relatedness** | Close relative of G06 (high confidence). G06 was kept |  |
| [OUT-0013](https://www.ncbi.nlm.nih.gov/biosample/SAMN12253985/) (SAMN12253985) | continental migrants | **QC failure** | duplicate of SAMN14488516 | [DEC4](decisions.md#dec4), [DEC6](decisions.md#dec6) |
| [T012706](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268110/) (SAMEA114268110) | continental migrants | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygosity (likely mixed DNA) |  |
| [T012708](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268111/) (SAMEA114268111) | continental migrants | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygosity (likely mixed DNA) |  |
| [UCM003](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488548/) (SAMN14488548) | continental migrants | **Relatedness** | Close relative of UCM004 (high confidence). UCM004 was kept |  |
| [UCM007](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488545/) (SAMN14488545) | continental migrants | **Relatedness** | Close relative of UCM009 (high confidence). UCM009 was kept |  |
| [UCM123](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488495/) (SAMN14488495) | continental migrants | **Relatedness** | Close relative of UCM114 (high confidence). UCM114 was kept |  |
| [UCM067](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488468/) (SAMN14488468) | continental residents | **Relatedness** | Close relative of UCM084 (moderate confidence). UCM084 was kept |  |
| [UCM081](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488473/) (SAMN14488473) | continental residents | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygosity |  |

<details>
<summary>Samples in the default cohort (252)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [A257302](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383923/) (SAMEA114383923) | Azores | pass |
| [A257306](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383924/) (SAMEA114383924) | Azores | pass with notes |
| [A257311](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383925/) (SAMEA114383925) | Azores | pass |
| [A257358](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383926/) (SAMEA114383926) | Azores | pass with notes |
| [A257374](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383927/) (SAMEA114383927) | Azores | pass |
| [A270577](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488451/) (SAMN14488451) | Azores | pass |
| [A270584](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488452/) (SAMN14488452) | Azores | pass |
| [A270589](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488453/) (SAMN14488453) | Azores | pass |
| [A270590](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383928/) (SAMEA114383928) | Azores | pass with notes |
| [A270591](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488454/) (SAMN14488454) | Azores | pass |
| [A270592](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383929/) (SAMEA114383929) | Azores | pass with notes |
| [A270595](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383930/) (SAMEA114383930) | Azores | pass |
| [A270598](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488455/) (SAMN14488455) | Azores | pass |
| [1N23588](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488456/) (SAMN14488456) | Canary Islands (La Palma) | pass |
| [1N23590](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488457/) (SAMN14488457) | Canary Islands (La Palma) | pass |
| [2L53404](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383916/) (SAMEA114383916) | Canary Islands (La Palma) | pass |
| [2L55168](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383917/) (SAMEA114383917) | Canary Islands (La Palma) | pass |
| [2L55169](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383918/) (SAMEA114383918) | Canary Islands (La Palma) | pass |
| [2N96596](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488460/) (SAMN14488460) | Canary Islands (La Palma) | pass |
| [2N96600](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383919/) (SAMEA114383919) | Canary Islands (La Palma) | pass |
| [N968342](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488458/) (SAMN14488458) | Canary Islands (La Palma) | pass |
| [N968350](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383951/) (SAMEA114383951) | Canary Islands (La Palma) | pass |
| [N968352](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488459/) (SAMN14488459) | Canary Islands (La Palma) | pass |
| [A000185](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383920/) (SAMEA114383920) | Cape Verde | pass |
| [AR52004](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383938/) (SAMEA114383938) | Cape Verde | pass |
| [CAVE13](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488463/) (SAMN14488463) | Cape Verde | pass |
| [CAVE22](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488464/) (SAMN14488464) | Cape Verde | pass |
| [CAVE27](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488465/) (SAMN14488465) | Cape Verde | pass |
| [CAVE7](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488461/) (SAMN14488461) | Cape Verde | pass |
| [CAVE8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383939/) (SAMEA114383939) | Cape Verde | pass |
| [CAVE9](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488462/) (SAMN14488462) | Cape Verde | pass |
| [FA92862](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383941/) (SAMEA114383941) | Cape Verde | pass |
| [FA92863](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383942/) (SAMEA114383942) | Cape Verde | pass |
| [FA92867](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383943/) (SAMEA114383943) | Cape Verde | pass |
| [A251010](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383921/) (SAMEA114383921) | Crete | pass |
| [A251015](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383922/) (SAMEA114383922) | Crete | pass |
| [A275966](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383931/) (SAMEA114383931) | Crete | pass |
| [A275970](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383932/) (SAMEA114383932) | Crete | pass |
| [A275971](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383933/) (SAMEA114383933) | Crete | pass |
| [A275982](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383934/) (SAMEA114383934) | Crete | pass |
| [A275983](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383935/) (SAMEA114383935) | Crete | pass |
| [A275991](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383936/) (SAMEA114383936) | Crete | pass |
| [A275994](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383937/) (SAMEA114383937) | Crete | pass |
| [MADE73](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383950/) (SAMEA114383950) | Madeira | pass with notes |
| [SC445](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383958/) (SAMEA114383958) | Madeira | pass with notes |
| [SC446](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383959/) (SAMEA114383959) | Madeira | pass with notes |
| [UCM169](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383965/) (SAMEA114383965) | Madeira | pass |
| [UCM170](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383966/) (SAMEA114383966) | Madeira | pass |
| [UCM171](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383967/) (SAMEA114383967) | Madeira | pass |
| [UCM172](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383968/) (SAMEA114383968) | Madeira | pass |
| [UCM174](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383969/) (SAMEA114383969) | Madeira | pass |
| [UCM175](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383970/) (SAMEA114383970) | Madeira | pass |
| [UCM179](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383971/) (SAMEA114383971) | Madeira | pass |
| [UCM183](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383972/) (SAMEA114383972) | Madeira | pass |
| [UCM189](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383973/) (SAMEA114383973) | Madeira | pass |
| [UCM191](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383974/) (SAMEA114383974) | Madeira | pass |
| [UCM348](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383975/) (SAMEA114383975) | Mallorca | pass |
| [UCM350](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383976/) (SAMEA114383976) | Mallorca | pass |
| [UCM351](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383977/) (SAMEA114383977) | Mallorca | pass |
| [UCM353](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383978/) (SAMEA114383978) | Mallorca | pass |
| [UCM354](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383979/) (SAMEA114383979) | Mallorca | pass |
| [UCM356](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383980/) (SAMEA114383980) | Mallorca | pass |
| [UCM359](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383981/) (SAMEA114383981) | Mallorca | pass |
| [UCM360](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383982/) (SAMEA114383982) | Mallorca | pass |
| [UCM363](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383983/) (SAMEA114383983) | Mallorca | pass |
| [UCM366](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383984/) (SAMEA114383984) | Mallorca | pass |
| [1EL38952_S2_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN14083235/) (SAMN14083235) | continental migrants | pass |
| [1EV02922_S4_L002](https://www.ncbi.nlm.nih.gov/biosample/SAMN14083236/) (SAMN14083236) | continental migrants | pass |
| [20116265](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488559/) (SAMN14488559) | continental migrants | pass with notes |
| [20116312](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488560/) (SAMN14488560) | continental migrants | pass with notes |
| [20166912](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488556/) (SAMN14488556) | continental migrants | pass with notes |
| [20166913](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488557/) (SAMN14488557) | continental migrants | pass with notes |
| [20166915](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488558/) (SAMN14488558) | continental migrants | pass with notes |
| [8201](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488538/) (SAMN14488538) | continental migrants | pass |
| [9029](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488500/) (SAMN14488500) | continental migrants | pass |
| [9030](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488502/) (SAMN14488502) | continental migrants | pass |
| [9033](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488501/) (SAMN14488501) | continental migrants | pass |
| [9034](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488499/) (SAMN14488499) | continental migrants | pass |
| [9042](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488513/) (SAMN14488513) | continental migrants | pass |
| [9073](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488519/) (SAMN14488519) | continental migrants | pass |
| [9078](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488511/) (SAMN14488511) | continental migrants | pass |
| [9106](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488515/) (SAMN14488515) | continental migrants | pass |
| [9123](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488523/) (SAMN14488523) | continental migrants | pass |
| [9130](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488516/) (SAMN14488516) | continental migrants | pass |
| [9138](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488518/) (SAMN14488518) | continental migrants | pass |
| [9167](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488520/) (SAMN14488520) | continental migrants | pass |
| [9175](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488503/) (SAMN14488503) | continental migrants | pass |
| [9176](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488517/) (SAMN14488517) | continental migrants | pass |
| [9179](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488522/) (SAMN14488522) | continental migrants | pass |
| [9194](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488514/) (SAMN14488514) | continental migrants | pass |
| [9201](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488510/) (SAMN14488510) | continental migrants | pass |
| [9239](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488512/) (SAMN14488512) | continental migrants | pass |
| [9244](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488521/) (SAMN14488521) | continental migrants | pass |
| [9350](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488542/) (SAMN14488542) | continental migrants | pass |
| [9357](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488539/) (SAMN14488539) | continental migrants | pass |
| [9380](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488541/) (SAMN14488541) | continental migrants | pass |
| [9384](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488540/) (SAMN14488540) | continental migrants | pass |
| [AAF1613](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268081/) (SAMEA114268081) | continental migrants | pass with notes |
| [AAF1694](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268083/) (SAMEA114268083) | continental migrants | pass with notes |
| [AAF1880](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268084/) (SAMEA114268084) | continental migrants | pass with notes |
| [AAF1881](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268085/) (SAMEA114268085) | continental migrants | pass with notes |
| [AHE7635](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268086/) (SAMEA114268086) | continental migrants | pass with notes |
| [AL01758](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268087/) (SAMEA114268087) | continental migrants | pass with notes |
| [APC6349](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268088/) (SAMEA114268088) | continental migrants | pass with notes |
| [APC6476](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268089/) (SAMEA114268089) | continental migrants | pass with notes |
| [APC6732](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268090/) (SAMEA114268090) | continental migrants | pass with notes |
| [BB26934](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268091/) (SAMEA114268091) | continental migrants | pass with notes |
| [BC29195](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268092/) (SAMEA114268092) | continental migrants | pass with notes |
| [BD05464](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268093/) (SAMEA114268093) | continental migrants | pass with notes |
| [BE81584](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268094/) (SAMEA114268094) | continental migrants | pass with notes |
| [BE81716](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268095/) (SAMEA114268095) | continental migrants | pass with notes |
| [BE81799](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268096/) (SAMEA114268096) | continental migrants | pass with notes |
| [BF05895](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268097/) (SAMEA114268097) | continental migrants | pass with notes |
| [BF05979](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268098/) (SAMEA114268098) | continental migrants | pass with notes |
| [BG04063](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268100/) (SAMEA114268100) | continental migrants | pass with notes |
| [BG04957](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268101/) (SAMEA114268101) | continental migrants | pass with notes |
| [BG21138](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268099/) (SAMEA114268099) | continental migrants | pass with notes |
| [BH41441](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268102/) (SAMEA114268102) | continental migrants | pass with notes |
| [BH41477](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268103/) (SAMEA114268103) | continental migrants | pass with notes |
| [BH60258](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268104/) (SAMEA114268104) | continental migrants | pass with notes |
| [BRN05](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488508/) (SAMN14488508) | continental migrants | pass |
| [BRN10](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488507/) (SAMN14488507) | continental migrants | pass |
| [DU07](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383940/) (SAMEA114383940) | continental migrants | pass |
| [DU08](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488504/) (SAMN14488504) | continental migrants | pass |
| [EN01](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488505/) (SAMN14488505) | continental migrants | pass |
| [EN08](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488506/) (SAMN14488506) | continental migrants | pass |
| [G01](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383944/) (SAMEA114383944) | continental migrants | pass |
| [G02](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383945/) (SAMEA114383945) | continental migrants | pass |
| [G03](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383946/) (SAMEA114383946) | continental migrants | pass |
| [G04](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383947/) (SAMEA114383947) | continental migrants | pass |
| [G06](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383949/) (SAMEA114383949) | continental migrants | pass |
| [K505982](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268105/) (SAMEA114268105) | continental migrants | pass with notes |
| [K505991](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268106/) (SAMEA114268106) | continental migrants | pass with notes |
| [N268497](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268107/) (SAMEA114268107) | continental migrants | pass with notes |
| [O065107](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383952/) (SAMEA114383952) | continental migrants | pass |
| [O065108](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383953/) (SAMEA114383953) | continental migrants | pass |
| [O065109](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383954/) (SAMEA114383954) | continental migrants | pass |
| [O065117](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383955/) (SAMEA114383955) | continental migrants | pass |
| [O065118](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383956/) (SAMEA114383956) | continental migrants | pass |
| [O065119](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383957/) (SAMEA114383957) | continental migrants | pass |
| [S523031](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268108/) (SAMEA114268108) | continental migrants | pass with notes |
| [S609641](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268109/) (SAMEA114268109) | continental migrants | pass with notes |
| [Sylvia_atricapilla_DM212](https://www.ncbi.nlm.nih.gov/biosample/SAMN14333314/) (SAMN14333314) | continental migrants | pass with notes |
| [T012721](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268112/) (SAMEA114268112) | continental migrants | pass with notes |
| [T012724](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268113/) (SAMEA114268113) | continental migrants | pass with notes |
| [T012725](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268114/) (SAMEA114268114) | continental migrants | pass with notes |
| [T012731](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268115/) (SAMEA114268115) | continental migrants | pass with notes |
| [T012732](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268116/) (SAMEA114268116) | continental migrants | pass with notes |
| [T012741](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268117/) (SAMEA114268117) | continental migrants | pass with notes |
| [T012781](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268118/) (SAMEA114268118) | continental migrants | pass with notes |
| [T012787](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268119/) (SAMEA114268119) | continental migrants | pass with notes |
| [T012792](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268120/) (SAMEA114268120) | continental migrants | pass with notes |
| [T012799](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268121/) (SAMEA114268121) | continental migrants | pass with notes |
| [T012801](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268122/) (SAMEA114268122) | continental migrants | pass with notes |
| [T012811](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268123/) (SAMEA114268123) | continental migrants | pass with notes |
| [T012816](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268124/) (SAMEA114268124) | continental migrants | pass with notes |
| [T012825](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268125/) (SAMEA114268125) | continental migrants | pass with notes |
| [T012827](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268080/) (SAMEA114268080) | continental migrants | pass with notes |
| [T012832](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268126/) (SAMEA114268126) | continental migrants | pass with notes |
| [T012838](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268127/) (SAMEA114268127) | continental migrants | pass with notes |
| [T012847](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268128/) (SAMEA114268128) | continental migrants | pass with notes |
| [T012851](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268129/) (SAMEA114268129) | continental migrants | pass with notes |
| [T012880](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268130/) (SAMEA114268130) | continental migrants | pass with notes |
| [T012889](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268131/) (SAMEA114268131) | continental migrants | pass with notes |
| [T012928](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268132/) (SAMEA114268132) | continental migrants | pass with notes |
| [T012947](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268133/) (SAMEA114268133) | continental migrants | pass with notes |
| [T012956](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268134/) (SAMEA114268134) | continental migrants | pass with notes |
| [T013446](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268136/) (SAMEA114268136) | continental migrants | pass with notes |
| [T013453](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268137/) (SAMEA114268137) | continental migrants | pass with notes |
| [T013459](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268138/) (SAMEA114268138) | continental migrants | pass with notes |
| [T013471](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268139/) (SAMEA114268139) | continental migrants | pass with notes |
| [T013474](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268140/) (SAMEA114268140) | continental migrants | pass with notes |
| [T013477](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268141/) (SAMEA114268141) | continental migrants | pass with notes |
| [T013482](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268135/) (SAMEA114268135) | continental migrants | pass with notes |
| [T013489](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268142/) (SAMEA114268142) | continental migrants | pass with notes |
| [T013494](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268143/) (SAMEA114268143) | continental migrants | pass with notes |
| [T013497](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268144/) (SAMEA114268144) | continental migrants | pass with notes |
| [T013595](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268145/) (SAMEA114268145) | continental migrants | pass with notes |
| [T013655](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268146/) (SAMEA114268146) | continental migrants | pass with notes |
| [T013662](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268147/) (SAMEA114268147) | continental migrants | pass with notes |
| [T016108](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268148/) (SAMEA114268148) | continental migrants | pass with notes |
| [T016112](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268149/) (SAMEA114268149) | continental migrants | pass with notes |
| [T016115](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268150/) (SAMEA114268150) | continental migrants | pass with notes |
| [T016121](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268151/) (SAMEA114268151) | continental migrants | pass with notes |
| [T016150](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268152/) (SAMEA114268152) | continental migrants | pass with notes |
| [T016153](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268153/) (SAMEA114268153) | continental migrants | pass with notes |
| [TO12753](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488551/) (SAMN14488551) | continental migrants | pass |
| [TO12755](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488550/) (SAMN14488550) | continental migrants | pass |
| [TO12756](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488552/) (SAMN14488552) | continental migrants | pass |
| [UCM001](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488543/) (SAMN14488543) | continental migrants | pass |
| [UCM002](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383960/) (SAMEA114383960) | continental migrants | pass with notes |
| [UCM004](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383961/) (SAMEA114383961) | continental migrants | pass with notes |
| [UCM005](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488544/) (SAMN14488544) | continental migrants | pass |
| [UCM006](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383962/) (SAMEA114383962) | continental migrants | pass with notes |
| [UCM008](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488546/) (SAMN14488546) | continental migrants | pass with notes |
| [UCM009](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488549/) (SAMN14488549) | continental migrants | pass |
| [UCM010](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488547/) (SAMN14488547) | continental migrants | pass |
| [UCM012](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488524/) (SAMN14488524) | continental migrants | pass |
| [UCM014](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488525/) (SAMN14488525) | continental migrants | pass |
| [UCM016](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488526/) (SAMN14488526) | continental migrants | pass |
| [UCM017](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488527/) (SAMN14488527) | continental migrants | pass |
| [UCM018](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488528/) (SAMN14488528) | continental migrants | pass |
| [UCM046](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488555/) (SAMN14488555) | continental migrants | pass |
| [UCM048](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488553/) (SAMN14488553) | continental migrants | pass |
| [UCM049](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488554/) (SAMN14488554) | continental migrants | pass |
| [UCM050](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383963/) (SAMEA114383963) | continental migrants | pass |
| [UCM051](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488529/) (SAMN14488529) | continental migrants | pass |
| [UCM052](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488537/) (SAMN14488537) | continental migrants | pass |
| [UCM053](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488530/) (SAMN14488530) | continental migrants | pass |
| [UCM056](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488531/) (SAMN14488531) | continental migrants | pass |
| [UCM057](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488532/) (SAMN14488532) | continental migrants | pass |
| [UCM059](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488533/) (SAMN14488533) | continental migrants | pass |
| [UCM060](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488534/) (SAMN14488534) | continental migrants | pass |
| [UCM061](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488535/) (SAMN14488535) | continental migrants | pass |
| [UCM063](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488536/) (SAMN14488536) | continental migrants | pass |
| [UCM094](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488489/) (SAMN14488489) | continental migrants | pass |
| [UCM097](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488492/) (SAMN14488492) | continental migrants | pass |
| [UCM099](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488493/) (SAMN14488493) | continental migrants | pass |
| [UCM114](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488498/) (SAMN14488498) | continental migrants | pass |
| [UCM117](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488494/) (SAMN14488494) | continental migrants | pass |
| [UCM137](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488496/) (SAMN14488496) | continental migrants | pass |
| [UCM139](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488497/) (SAMN14488497) | continental migrants | pass |
| [UCM140](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114383964/) (SAMEA114383964) | continental migrants | pass |
| [UCM95](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488490/) (SAMN14488490) | continental migrants | pass |
| [UCM96](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488491/) (SAMN14488491) | continental migrants | pass |
| [V771167](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268154/) (SAMEA114268154) | continental migrants | pass with notes |
| [V771313](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268155/) (SAMEA114268155) | continental migrants | pass with notes |
| [V856194](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268156/) (SAMEA114268156) | continental migrants | pass with notes |
| [Z526962](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268157/) (SAMEA114268157) | continental migrants | pass with notes |
| [Z629862](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114268158/) (SAMEA114268158) | continental migrants | pass with notes |
| [bcUK](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488509/) (SAMN14488509) | continental migrants | pass |
| [1204](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488486/) (SAMN14488486) | continental residents | pass |
| [1206](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488487/) (SAMN14488487) | continental residents | pass |
| [1219](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488488/) (SAMN14488488) | continental residents | pass |
| [UCM064](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488466/) (SAMN14488466) | continental residents | pass |
| [UCM066](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488467/) (SAMN14488467) | continental residents | pass |
| [UCM071](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488469/) (SAMN14488469) | continental residents | pass |
| [UCM075](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488470/) (SAMN14488470) | continental residents | pass |
| [UCM076](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488471/) (SAMN14488471) | continental residents | pass |
| [UCM077](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488472/) (SAMN14488472) | continental residents | pass |
| [UCM083](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488474/) (SAMN14488474) | continental residents | pass |
| [UCM084](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488475/) (SAMN14488475) | continental residents | pass |
| [UCM143](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488476/) (SAMN14488476) | continental residents | pass |
| [UCM145](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488477/) (SAMN14488477) | continental residents | pass |
| [UCM148](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488478/) (SAMN14488478) | continental residents | pass |
| [UCM149](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488479/) (SAMN14488479) | continental residents | pass |
| [UCM150](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488480/) (SAMN14488480) | continental residents | pass |
| [UCM151](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488481/) (SAMN14488481) | continental residents | pass |
| [UCM153](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488482/) (SAMN14488482) | continental residents | pass |
| [UCM154](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488483/) (SAMN14488483) | continental residents | pass |
| [UCM155](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488484/) (SAMN14488484) | continental residents | pass |
| [UCM160](https://www.ncbi.nlm.nih.gov/biosample/SAMN14488485/) (SAMN14488485) | continental residents | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 164 pass · 93 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **159 of 252** samples in the default cohort.

<details>
<summary>Notes on 93 samples</summary>

**20116265** (SAMN14488559) · pass with notes · in the default cohort  
DNA quality note: heterozygote deficit after genotype filtering, with a modest allele-balance shift, at low and uneven coverage, as in the other long-distance migrants caught in Sweden, hard-called heterozygosity may be understated

**20116312** (SAMN14488560) · pass with notes · in the default cohort  
DNA quality note: heterozygote deficit after genotype filtering, with a modest allele-balance shift, at low and uneven coverage, as in the other long-distance migrants caught in Sweden, hard-called heterozygosity may be understated

**20166912** (SAMN14488556) · pass with notes · in the default cohort  
DNA quality note: heterozygote deficit after genotype filtering, with a modest allele-balance shift, at low and uneven coverage, as in the other long-distance migrants caught in Sweden, hard-called heterozygosity may be understated

**20166913** (SAMN14488557) · pass with notes · in the default cohort  
DNA quality note: heterozygote deficit after genotype filtering, with a modest allele-balance shift, at low and uneven coverage, as in the other long-distance migrants caught in Sweden, hard-called heterozygosity may be understated

**20166915** (SAMN14488558) · pass with notes · in the default cohort  
DNA quality note: heterozygote deficit after genotype filtering, with a modest allele-balance shift, at low and uneven coverage, as in the other long-distance migrants caught in Sweden, hard-called heterozygosity may be understated

**A257306** (SAMEA114383924) · pass with notes · in the default cohort  
DNA quality note: shallow coverage, many heterozygotes are lost from hard-called genotypes, so filtered heterozygosity is understated and pairwise KING is biased downward

**A257358** (SAMEA114383926) · pass with notes · in the default cohort  
DNA quality note: low heterozygosity concentrated on some chromosomes (others ordinary), the pattern of long runs of homozygosity (inbreeding) rather than of genotyping failure

**A270590** (SAMEA114383928) · pass with notes · in the default cohort  
DNA quality note: low heterozygosity concentrated on some chromosomes (others ordinary), the pattern of long runs of homozygosity (inbreeding) rather than of genotyping failure

**A270592** (SAMEA114383929) · pass with notes · in the default cohort  
DNA quality note: heterozygote deficit spread evenly across chromosomes, with overdispersed allele balance and raised missingness, so hard-called heterozygosity may be understated, though diffuse inbreeding is an alternative

**AAF1613** (SAMEA114268081) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**AAF1694** (SAMEA114268083) · pass with notes · in the default cohort  
10x; DNA quality note: 10x library with the batch-wide excess of heterozygous calls, plus a modest further excess of allele-imbalanced heterozygotes and slightly raised kinship with other 10x libraries (possible low-level mixed DNA), standard genotype filters remove most

**AAF1880** (SAMEA114268084) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**AAF1881** (SAMEA114268085) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**AHE7635** (SAMEA114268086) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**AL01758** (SAMEA114268087) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**APC6349** (SAMEA114268088) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**APC6476** (SAMEA114268089) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**APC6732** (SAMEA114268090) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**BB26934** (SAMEA114268091) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**BC29195** (SAMEA114268092) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**BD05464** (SAMEA114268093) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**BE81584** (SAMEA114268094) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**BE81716** (SAMEA114268095) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**BE81799** (SAMEA114268096) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**BF05895** (SAMEA114268097) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**BF05979** (SAMEA114268098) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**BG04063** (SAMEA114268100) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**BG04957** (SAMEA114268101) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**BG21138** (SAMEA114268099) · pass with notes · in the default cohort  
10x; DNA quality note: 10x library with the batch-wide excess of heterozygous calls, plus a modest further excess of allele-imbalanced heterozygotes and slightly raised kinship with other 10x libraries (possible low-level mixed DNA), standard genotype filters remove most

**BH41441** (SAMEA114268102) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**BH41477** (SAMEA114268103) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**BH60258** (SAMEA114268104) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**K505982** (SAMEA114268105) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**K505991** (SAMEA114268106) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**MADE73** (SAMEA114383950) · pass with notes · in the default cohort  
DNA quality note: heterozygote allele balance is overdispersed (fewer near 50:50 than expected), with ordinary heterozygosity

**N268497** (SAMEA114268107) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**S523031** (SAMEA114268108) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**S609641** (SAMEA114268109) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**SC445** (SAMEA114383958) · pass with notes · in the default cohort  
DNA quality note: shallow coverage, many heterozygotes are lost from hard-called genotypes, so filtered heterozygosity is understated and pairwise KING is biased downward

**SC446** (SAMEA114383959) · pass with notes · in the default cohort  
DNA quality note: shallow coverage, many heterozygotes are lost from hard-called genotypes, so filtered heterozygosity is understated and pairwise KING is biased downward

**Sylvia_atricapilla_DM212** (SAMN14333314) · pass with notes · in the default cohort  
DNA quality note: shallow genome skim, only about a tenth of QC sites keep a filtered genotype, so it carries little information for kinship and heterozygosity

**T012721** (SAMEA114268112) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012724** (SAMEA114268113) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012725** (SAMEA114268114) · pass with notes · in the default cohort  
10x; DNA quality note: 10x library with the batch-wide excess of heterozygous calls, plus a modest further excess of allele-imbalanced heterozygotes and slightly raised kinship with other 10x libraries (possible low-level mixed DNA), standard genotype filters remove most

**T012731** (SAMEA114268115) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012732** (SAMEA114268116) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012741** (SAMEA114268117) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012781** (SAMEA114268118) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012787** (SAMEA114268119) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012792** (SAMEA114268120) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012799** (SAMEA114268121) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012801** (SAMEA114268122) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012811** (SAMEA114268123) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012816** (SAMEA114268124) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012825** (SAMEA114268125) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012827** (SAMEA114268080) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012832** (SAMEA114268126) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012838** (SAMEA114268127) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012847** (SAMEA114268128) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012851** (SAMEA114268129) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012880** (SAMEA114268130) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012889** (SAMEA114268131) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012928** (SAMEA114268132) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012947** (SAMEA114268133) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T012956** (SAMEA114268134) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T013446** (SAMEA114268136) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T013453** (SAMEA114268137) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T013459** (SAMEA114268138) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T013471** (SAMEA114268139) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T013474** (SAMEA114268140) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T013477** (SAMEA114268141) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T013482** (SAMEA114268135) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T013489** (SAMEA114268142) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T013494** (SAMEA114268143) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T013497** (SAMEA114268144) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T013595** (SAMEA114268145) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T013655** (SAMEA114268146) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T013662** (SAMEA114268147) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T016108** (SAMEA114268148) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T016112** (SAMEA114268149) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T016115** (SAMEA114268150) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T016121** (SAMEA114268151) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T016150** (SAMEA114268152) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**T016153** (SAMEA114268153) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**UCM002** (SAMEA114383960) · pass with notes · in the default cohort  
DNA quality note: uneven coverage (median genotype depth about half the mean), so a large share of QC sites lose their genotype under depth filters, filtered genotypes look ordinary

**UCM004** (SAMEA114383961) · pass with notes · in the default cohort  
DNA quality note: uneven coverage (median genotype depth about half the mean), so a large share of QC sites lose their genotype under depth filters, filtered genotypes look ordinary

**UCM006** (SAMEA114383962) · pass with notes · in the default cohort  
DNA quality note: uneven coverage (median genotype depth about half the mean), so a large share of QC sites lose their genotype under depth filters, filtered genotypes look ordinary

**UCM008** (SAMN14488546) · pass with notes · in the default cohort  
DNA quality note: uneven coverage (median genotype depth about half the mean), so a large share of QC sites lose their genotype under depth filters, filtered genotypes look ordinary

**V771167** (SAMEA114268154) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**V771313** (SAMEA114268155) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**V856194** (SAMEA114268156) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**Z526962** (SAMEA114268157) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

**Z629862** (SAMEA114268158) · pass with notes · in the default cohort  
10x; DNA quality note: 10x linked-read library, like the other 10x libraries it has about 20% more heterozygous calls and higher missingness than standard libraries from the same continental populations, a protocol effect, so compare heterozygosity and kinship within protocol

</details>

## Sampling locations

![Sampling and capture localities; continental migrants include wintering (UK, Ireland) and passage (Sweden) birds placed where caught](figures/map.png)

Sampling and capture localities; continental migrants include wintering (UK, Ireland) and passage (Sweden) birds placed where caught

96 of 262 samples have no coordinates and are not shown (continental migrants 44, Madeira 13, Mallorca 10, Crete 9, Azores 8, Cape Verde 7 and 1 more groups). Marker size shows the number of samples at a site.

## Population structure

![Island populations separate on PC1 (Azores, Cape Verde), PC2 (Mallorca) and PC3-PC4 (Crete); continental residents split from migrants on PC3; hollow points are close relatives set aside](figures/pca.png)

Island populations separate on PC1 (Azores, Cape Verde), PC2 (Mallorca) and PC3-PC4 (Crete); continental residents split from migrants on PC3; hollow points are close relatives set aside

252 fitted, 5 projected, 5 not in the PCA. 39,985 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Five likely first-degree pairs and one duplicate are separated; second-degree and weaker ties are recorded but cost no samples](figures/relatedness.png)

Five likely first-degree pairs and one duplicate are separated; second-degree and weaker ties are recorded but cost no samples

34191 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[34191 of 34191 possible pairs (TSV)](kinship.tsv) among 262 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![The 10x libraries show a batch-wide heterozygote excess (negative F); four outliers with far more negative F failed for allele-balance distortion, and shallow or inbred island birds sit at high F](figures/heterozygosity.png)

The 10x libraries show a batch-wide heterozygote excess (negative F); four outliers with far more negative F failed for allele-balance distortion, and shallow or inbred island birds sit at high F

262 of 262 samples have filtered estimates. Pipeline F is available for 262 of them.

## Depth and missingness

![Every sample passes the depth and missingness criteria; the 10x libraries have higher missingness at high depth, a protocol effect](figures/qc.png)

Every sample passes the depth and missingness criteria; the 10x libraries have higher missingness at high depth, a protocol effect

262 of 262 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### continental migrants

173 samples. Migratory blackcaps breeding (or caught on migration or on wintering grounds) across continental Europe and the Caucasus. P1 found that "Migrants were not clearly distinguished on either PC" and that ADMIXTURE K=3 separates island birds, continental residents and migrants, with "No further structure" [P1:Results]; P4 treats them as cont_medlong and cont_short [P4:Supplementary table 1]. In the report PCA (pca/) they form one cloud with internal gradients: Georgian birds and the 10x libraries sit toward one end on PC3-PC4 (the 10x shift is partly a protocol effect), and the short-distance SW migrants of Alava and Guadarrama lie toward the continental residents on PC3. These gradients are treated as structure within one group (POLICY 42). Includes the Lund, Danish and B10K birds, which fall inside this cloud and come from the migrants' breeding range. Wintering and passage birds are assigned by their genetics and the papers' phenotypes, not by sampling place.

### continental residents

23 samples. Resident (non-migratory) birds of southern Spain ("Gibraltar" and Cazalla de la Sierra) and Morocco (Asni). P1: PC2 separates "resident continental birds from migrants", ADMIXTURE K=3 splits continental residents from migrants, FST 0.042-0.05 to migrants [P1:Results]. In the report PCA they separate from migrants on PC3-PC4 (PC3 about 0.14-0.18 against about 0 for migrants), Morocco with the Spanish birds.

### Azores

13 samples. Resident island population (Terceira and Sao Miguel). P1: PC1 "separated resident island birds from continental populations", FST to migrants 0.06-0.11 [P1:Results]; P4 population Azores_resident [P4:Supplementary table 1]. In the report PCA the Azores birds form their own cluster at the low end of PC1 (about -0.21), apart from Cape Verde (about -0.16).

### Cape Verde

11 samples. Resident island population (Santiago, Fogo, Santo Antao, Sao Nicolau, Brava). P1 and P4 (Cape Verde_resident) treat it as a population [P1:Results] [P4:Supplementary table 1]; in the report PCA it forms a tight cluster on PC1 (about -0.15 to -0.18), next to but distinct from the Azores.

### Canary Islands (La Palma)

10 samples. Resident island population of La Palma. P1 resident island group and P4 Canary_resident [P1:Table S4] [P4:Supplementary table 1]. In the report PCA it sits between continental birds and the Azores/Cape Verde on PC1 (about -0.05) and overlaps Madeira on PCs 1-4; kept separate because both papers treat the archipelagos as distinct resident populations and the PCs shown are too few to test it (limitation).

### Madeira

13 samples. Resident island population of Madeira; P4 Madeira_resident [P4:Supplementary table 1]. In the report PCA it overlaps the Canary birds on PCs 1-4 (PC1 about -0.04); kept separate as a published grouping of a distinct archipelago (POLICY 42), with the overlap noted as a limitation.

### Mallorca

10 samples. Resident Balearic population; P4 Mallorca_resident [P4:Supplementary table 1]. Strongly differentiated in the report PCA: PC2 is almost entirely Mallorca against everyone else (about -0.30 against 0 to 0.05).

### Crete

9 samples. Birds sampled on Crete in mid-September; P4 Crete_resident [P4:Supplementary table 1]. They form a distinct cluster on PC3-PC4 of the report PCA (PC4 about 0.18-0.37), which argues against a random sample of autumn passage migrants and supports a resident island population.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
