# *Astatotilapia calliptera* · Sample QC

Prepared by AI review agents on 2026-12-24 · **Reviewed by Tim on 2026-12-24** · [Provenance (JSON)](provenance.json)

**122 of 149** samples in the default cohort across 4 populations. **149 of 149** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **149** |  |
| Individual WGS of this species | **149** |  |
| Pass QC | **149** |  |
| Wild or possibly wild | **125** | −24 captive, bred line or unknown |
| Eligible for selection | **122** | −3 withheld (see below) |
| Default cohort | **122** |  |
| Strict subset (also `dna_quality = pass`) | **121** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Lake Masoko | 106 | 106 | 106 | 103 | 103 |
| Lake Kingiri | 5 | 5 | 5 | 5 | 5 |
| PRJEB48921 Tanzanian group | 3 | 3 | 3 | 3 | 2 |
| Lake Malawi catchment | 12 | 12 | 11 | 11 | 11 |
| *Unassigned* | 23 | 23 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>27 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [A__calliptera_Salima_female_offspring-sc-2016626](https://www.ncbi.nlm.nih.gov/biosample/SAMEA2661295/) (SAMEA2661295) | Lake Malawi catchment | **Sample type** | type captive | [DEC8](decisions.md#dec8) |
| [de8cad5c-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828436/) (SAMEA4828436) | Lake Masoko | **DNA quality** | flag: DNA quality concern (unexpected reads and strongly imbalanced heterozygotes matching SAMEA4828435). Check the BAM for cross-sample contamination and assess rare-allele sharing after genotype filtering |  |
| [df574fee-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828455/) (SAMEA4828455) | Lake Masoko | **DNA quality** | flag: DNA quality concern (excess other-allele reads at homozygotes rising with cohort allele frequency, with allele-balance tails). Check a read-level contamination estimate from the BAM against Lake Masoko allele frequencies, with clean low-F Masoko controls |  |
| [eb42103c-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828576/) (SAMEA4828576) | Lake Masoko | **DNA quality** | flag: DNA quality concern (excess other-allele reads at homozygotes rising with cohort allele frequency, with allele-balance tails). Check a read-level contamination estimate from the BAM against Lake Masoko allele frequencies, with clean low-F Masoko controls |  |
| [16179](https://www.ncbi.nlm.nih.gov/biosample/SAMEA11293697/) (SAMEA11293697) | — | **Sample type** | type captive |  |
| [16182](https://www.ncbi.nlm.nih.gov/biosample/SAMEA11293700/) (SAMEA11293700) | — | **Sample type** | type captive |  |
| [16189](https://www.ncbi.nlm.nih.gov/biosample/SAMEA11293707/) (SAMEA11293707) | — | **Sample type** | type captive |  |
| [16194](https://www.ncbi.nlm.nih.gov/biosample/SAMEA11293712/) (SAMEA11293712) | — | **Sample type** | type captive |  |
| [16195](https://www.ncbi.nlm.nih.gov/biosample/SAMEA11293713/) (SAMEA11293713) | — | **Sample type** | type captive |  |
| [16197](https://www.ncbi.nlm.nih.gov/biosample/SAMEA11293715/) (SAMEA11293715) | — | **Sample type** | type captive |  |
| [16202](https://www.ncbi.nlm.nih.gov/biosample/SAMEA11293720/) (SAMEA11293720) | — | **Sample type** | type captive |  |
| [16265](https://www.ncbi.nlm.nih.gov/biosample/SAMEA11293783/) (SAMEA11293783) | — | **Sample type** | type captive |  |
| [16266](https://www.ncbi.nlm.nih.gov/biosample/SAMEA11293784/) (SAMEA11293784) | — | **Sample type** | type captive |  |
| [16267](https://www.ncbi.nlm.nih.gov/biosample/SAMEA11293785/) (SAMEA11293785) | — | **Sample type** | type captive |  |
| [16270](https://www.ncbi.nlm.nih.gov/biosample/SAMEA11293788/) (SAMEA11293788) | — | **Sample type** | type captive |  |
| [58733](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114705081/) (SAMEA114705081) | — | **Sample type** | type captive |  |
| [58734](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114705082/) (SAMEA114705082) | — | **Sample type** | type captive |  |
| [58735](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114705083/) (SAMEA114705083) | — | **Sample type** | type captive |  |
| [58738](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114705086/) (SAMEA114705086) | — | **Sample type** | type captive |  |
| [58740](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114705088/) (SAMEA114705088) | — | **Sample type** | type captive |  |
| [58755](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114705103/) (SAMEA114705103) | — | **Sample type** | type captive |  |
| [58771](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114705120/) (SAMEA114705120) | — | **Sample type** | type captive |  |
| [58773](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114705122/) (SAMEA114705122) | — | **Sample type** | type captive |  |
| [58774](https://www.ncbi.nlm.nih.gov/biosample/SAMEA114705123/) (SAMEA114705123) | — | **Sample type** | type captive |  |
| [90300](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844141/) (SAMEA115844141) | — | **Sample type** | type captive |  |
| [90311](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844152/) (SAMEA115844152) | — | **Sample type** | type captive |  |
| [90312](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115844153/) (SAMEA115844153) | — | **Sample type** | type captive |  |

</details>

<details>
<summary>Samples in the default cohort (122)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [ERS23795878](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806257/) (SAMEA117806257) | Lake Kingiri | pass |
| [ERS23795879](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806258/) (SAMEA117806258) | Lake Kingiri | pass |
| [ERS23795880](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806259/) (SAMEA117806259) | Lake Kingiri | pass |
| [ERS23795892](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806271/) (SAMEA117806271) | Lake Kingiri | pass |
| [ERS23795895](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806274/) (SAMEA117806274) | Lake Kingiri | pass |
| [Astatotilapia_calliptera_Luwawa-sc-2016919](https://www.ncbi.nlm.nih.gov/biosample/SAMEA2661390/) (SAMEA2661390) | Lake Malawi catchment | pass |
| [Astatotilapia_calliptera_Near_Kyela-sc-2016918](https://www.ncbi.nlm.nih.gov/biosample/SAMEA2661389/) (SAMEA2661389) | Lake Malawi catchment | pass |
| [Astatotilapia_calliptera_Songwe_River-sc-2016912](https://www.ncbi.nlm.nih.gov/biosample/SAMEA2661383/) (SAMEA2661383) | Lake Malawi catchment | pass |
| [Astatotilapia_calliptera_South_Rukuru-sc-2016913](https://www.ncbi.nlm.nih.gov/biosample/SAMEA2661384/) (SAMEA2661384) | Lake Malawi catchment | pass |
| [Astatotilapia_calliptera__Itupi_-sc-2288191](https://www.ncbi.nlm.nih.gov/biosample/SAMEA3388877/) (SAMEA3388877) | Lake Malawi catchment | pass |
| [Astatotilapia_calliptera__Itupi_-sc-2288192](https://www.ncbi.nlm.nih.gov/biosample/SAMEA3388878/) (SAMEA3388878) | Lake Malawi catchment | pass |
| [Astatotilapia_calliptera__Mbaka_-sc-2013-01-28T12:01:19Z-1530726](https://www.ncbi.nlm.nih.gov/biosample/SAMEA1904326/) (SAMEA1904326) | Lake Malawi catchment | pass |
| [ERS23795664](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806043/) (SAMEA117806043) | Lake Malawi catchment | pass |
| [ERS23795665](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806044/) (SAMEA117806044) | Lake Malawi catchment | pass |
| [ERS23795667](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806046/) (SAMEA117806046) | Lake Malawi catchment | pass |
| [ERS23795668](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806047/) (SAMEA117806047) | Lake Malawi catchment | pass |
| [076df982-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828604/) (SAMEA4828604) | Lake Masoko | pass |
| [07e197d4-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828607/) (SAMEA4828607) | Lake Masoko | pass |
| [07eeb1d0-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5732572/) (SAMEA5732572) | Lake Masoko | pass |
| [07f52cea-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828608/) (SAMEA4828608) | Lake Masoko | pass |
| [083d2126-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5737577/) (SAMEA5737577) | Lake Masoko | pass |
| [0856c6da-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5732580/) (SAMEA5732580) | Lake Masoko | pass |
| [087bf590-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828615/) (SAMEA4828615) | Lake Masoko | pass |
| [0892edb8-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5732585/) (SAMEA5732585) | Lake Masoko | pass |
| [089f46a8-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5732587/) (SAMEA5732587) | Lake Masoko | pass |
| [08c795f4-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5732591/) (SAMEA5732591) | Lake Masoko | pass |
| [08cdc1ae-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828617/) (SAMEA4828617) | Lake Masoko | pass |
| [0902efd2-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5732596/) (SAMEA5732596) | Lake Masoko | pass |
| [090a3170-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5732597/) (SAMEA5732597) | Lake Masoko | pass |
| [091177f0-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828624/) (SAMEA4828624) | Lake Masoko | pass |
| [0918b290-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5732598/) (SAMEA5732598) | Lake Masoko | pass |
| [09392174-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828619/) (SAMEA4828619) | Lake Masoko | pass |
| [0956c97c-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5732603/) (SAMEA5732603) | Lake Masoko | pass |
| [0969f7a4-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5732604/) (SAMEA5732604) | Lake Masoko | pass |
| [099a4af8-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5732608/) (SAMEA5732608) | Lake Masoko | pass |
| [09b9449e-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828627/) (SAMEA4828627) | Lake Masoko | pass |
| [09cd6ac8-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828629/) (SAMEA4828629) | Lake Masoko | pass |
| [0a058174-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828634/) (SAMEA4828634) | Lake Masoko | pass |
| [0a158e98-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5732613/) (SAMEA5732613) | Lake Masoko | pass |
| [0a316672-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828638/) (SAMEA4828638) | Lake Masoko | pass |
| [0a5cabb6-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5732616/) (SAMEA5732616) | Lake Masoko | pass |
| [0a71bec0-89c8-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5732618/) (SAMEA5732618) | Lake Masoko | pass |
| [db86a7e8-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828364/) (SAMEA4828364) | Lake Masoko | pass |
| [dc6b48ee-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828371/) (SAMEA4828371) | Lake Masoko | pass |
| [dc7dff8e-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828372/) (SAMEA4828372) | Lake Masoko | pass |
| [dc98f71c-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828374/) (SAMEA4828374) | Lake Masoko | pass |
| [dcbada80-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828379/) (SAMEA4828379) | Lake Masoko | pass |
| [dce9fe96-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828385/) (SAMEA4828385) | Lake Masoko | pass |
| [dd0ae9f8-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828390/) (SAMEA4828390) | Lake Masoko | pass |
| [dd121aac-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828391/) (SAMEA4828391) | Lake Masoko | pass |
| [dd46acae-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828397/) (SAMEA4828397) | Lake Masoko | pass |
| [dd6bf784-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828402/) (SAMEA4828402) | Lake Masoko | pass |
| [dd93c2dc-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828430/) (SAMEA4828430) | Lake Masoko | pass |
| [dd9bb8b6-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828406/) (SAMEA4828406) | Lake Masoko | pass |
| [dda38488-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828407/) (SAMEA4828407) | Lake Masoko | pass |
| [ddac6c60-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828408/) (SAMEA4828408) | Lake Masoko | pass |
| [ddbcfa30-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828410/) (SAMEA4828410) | Lake Masoko | pass |
| [dde54062-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828414/) (SAMEA4828414) | Lake Masoko | pass |
| [dded4b5e-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828415/) (SAMEA4828415) | Lake Masoko | pass |
| [de042306-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828417/) (SAMEA4828417) | Lake Masoko | pass |
| [de13633e-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828419/) (SAMEA4828419) | Lake Masoko | pass |
| [de20ba84-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828421/) (SAMEA4828421) | Lake Masoko | pass |
| [de2aa4a4-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828422/) (SAMEA4828422) | Lake Masoko | pass |
| [de3143ae-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828423/) (SAMEA4828423) | Lake Masoko | pass |
| [de697fa8-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828432/) (SAMEA4828432) | Lake Masoko | pass |
| [de812644-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828435/) (SAMEA4828435) | Lake Masoko | pass |
| [de9c6026-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828438/) (SAMEA4828438) | Lake Masoko | pass |
| [dea456e6-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828439/) (SAMEA4828439) | Lake Masoko | pass |
| [dee92244-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828445/) (SAMEA4828445) | Lake Masoko | pass |
| [e1c7c290-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828462/) (SAMEA4828462) | Lake Masoko | pass |
| [e1e43ed4-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828463/) (SAMEA4828463) | Lake Masoko | pass |
| [e2291d6a-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828467/) (SAMEA4828467) | Lake Masoko | pass |
| [e2b2fd8c-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828473/) (SAMEA4828473) | Lake Masoko | pass |
| [e2d55dd2-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828474/) (SAMEA4828474) | Lake Masoko | pass |
| [e2f61978-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828475/) (SAMEA4828475) | Lake Masoko | pass |
| [e3e19b96-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828483/) (SAMEA4828483) | Lake Masoko | pass |
| [e3f519f0-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828484/) (SAMEA4828484) | Lake Masoko | pass |
| [e4085588-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828485/) (SAMEA4828485) | Lake Masoko | pass |
| [e42e5346-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828487/) (SAMEA4828487) | Lake Masoko | pass |
| [e49aeec0-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828492/) (SAMEA4828492) | Lake Masoko | pass |
| [e510f8d6-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828498/) (SAMEA4828498) | Lake Masoko | pass |
| [e537ba48-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828500/) (SAMEA4828500) | Lake Masoko | pass |
| [e54b4040-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828501/) (SAMEA4828501) | Lake Masoko | pass |
| [e56440a4-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828502/) (SAMEA4828502) | Lake Masoko | pass |
| [e5a3d958-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828505/) (SAMEA4828505) | Lake Masoko | pass |
| [e5ecbd62-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828511/) (SAMEA4828511) | Lake Masoko | pass |
| [e5f3834a-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828512/) (SAMEA4828512) | Lake Masoko | pass |
| [e5fa60de-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828513/) (SAMEA4828513) | Lake Masoko | pass |
| [e62d4a3a-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828520/) (SAMEA4828520) | Lake Masoko | pass |
| [e698a352-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828531/) (SAMEA4828531) | Lake Masoko | pass |
| [e6a2da5c-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828532/) (SAMEA4828532) | Lake Masoko | pass |
| [e6d25336-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828538/) (SAMEA4828538) | Lake Masoko | pass |
| [e6e01606-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828540/) (SAMEA4828540) | Lake Masoko | pass |
| [e6faf480-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828544/) (SAMEA4828544) | Lake Masoko | pass |
| [e7232b94-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828550/) (SAMEA4828550) | Lake Masoko | pass |
| [e7311e98-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828552/) (SAMEA4828552) | Lake Masoko | pass |
| [e998505c-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828556/) (SAMEA4828556) | Lake Masoko | pass |
| [e9c87778-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828559/) (SAMEA4828559) | Lake Masoko | pass |
| [e9d87a7e-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828560/) (SAMEA4828560) | Lake Masoko | pass |
| [e9fa8baa-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828562/) (SAMEA4828562) | Lake Masoko | pass |
| [ea1ea094-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828563/) (SAMEA4828563) | Lake Masoko | pass |
| [ea2d2538-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828564/) (SAMEA4828564) | Lake Masoko | pass |
| [ea7344d2-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828567/) (SAMEA4828567) | Lake Masoko | pass |
| [eab57c26-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828569/) (SAMEA4828569) | Lake Masoko | pass |
| [eaf0491e-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828572/) (SAMEA4828572) | Lake Masoko | pass |
| [eb05201e-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828573/) (SAMEA4828573) | Lake Masoko | pass |
| [eb15f524-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828574/) (SAMEA4828574) | Lake Masoko | pass |
| [eb9972be-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828579/) (SAMEA4828579) | Lake Masoko | pass |
| [ebaf8748-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828580/) (SAMEA4828580) | Lake Masoko | pass |
| [ec157788-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828585/) (SAMEA4828585) | Lake Masoko | pass |
| [ec2a557c-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828586/) (SAMEA4828586) | Lake Masoko | pass |
| [ec50336e-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828588/) (SAMEA4828588) | Lake Masoko | pass |
| [eca17972-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828592/) (SAMEA4828592) | Lake Masoko | pass |
| [eceab22c-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828596/) (SAMEA4828596) | Lake Masoko | pass |
| [ecfe5318-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828597/) (SAMEA4828597) | Lake Masoko | pass |
| [ed11af80-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828598/) (SAMEA4828598) | Lake Masoko | pass |
| [ed403e54-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828600/) (SAMEA4828600) | Lake Masoko | pass |
| [ed6aabe4-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828602/) (SAMEA4828602) | Lake Masoko | pass |
| [ed7d5276-89c6-11e8-a3e4-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4828603/) (SAMEA4828603) | Lake Masoko | pass |
| [e8f96d48-84e0-11ec-a703-fa163eea3084](https://www.ncbi.nlm.nih.gov/biosample/SAMEA12814437/) (SAMEA12814437) | PRJEB48921 Tanzanian group | pass |
| [e9454a38-84e0-11ec-a703-fa163eea3084](https://www.ncbi.nlm.nih.gov/biosample/SAMEA12814442/) (SAMEA12814442) | PRJEB48921 Tanzanian group | pass with notes |
| [e95470f8-84e0-11ec-a703-fa163eea3084](https://www.ncbi.nlm.nih.gov/biosample/SAMEA12814443/) (SAMEA12814443) | PRJEB48921 Tanzanian group | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 145 pass · 1 pass with notes · 3 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **121 of 122** samples in the default cohort.

**de8cad5c-89c6-11e8-a3e4-3c4a9275d6c8** (SAMEA4828436) · pass with concern · outside the cohort  
recorded ecomorph: Benthic; flag: DNA quality concern (unexpected reads and strongly imbalanced heterozygotes matching SAMEA4828435). Check the BAM for cross-sample contamination and assess rare-allele sharing after genotype filtering

**df574fee-89c6-11e8-a3e4-3c4a9275d6c8** (SAMEA4828455) · pass with concern · outside the cohort  
recorded ecomorph: Intermediate; flag: DNA quality concern (excess other-allele reads at homozygotes rising with cohort allele frequency, with allele-balance tails). Check a read-level contamination estimate from the BAM against Lake Masoko allele frequencies, with clean low-F Masoko controls

**e9454a38-84e0-11ec-a703-fa163eea3084** (SAMEA12814442) · pass with notes · in the default cohort  
DNA quality note: excess raw heterozygotes with ALT above 80% and other-allele reads at homozygotes, without excess filtered heterozygotes

**eb42103c-89c6-11e8-a3e4-3c4a9275d6c8** (SAMEA4828576) · pass with concern · outside the cohort  
recorded ecomorph: Littoral; flag: DNA quality concern (excess other-allele reads at homozygotes rising with cohort allele frequency, with allele-balance tails). Check a read-level contamination estimate from the BAM against Lake Masoko allele frequencies, with clean low-F Masoko controls

## Sampling locations

![Wild origins with coordinates: all 106 Lake Masoko fish share the lake's study-site point, as do the five Lake Kingiri fish; the five catchment river and dam fish have their own sampling points. Lake Malombe, Itupi and the three PRJEB48921 fish have places without coordinates; laboratory fish have no wild origin.](figures/map.png)

Wild origins with coordinates: all 106 Lake Masoko fish share the lake's study-site point, as do the five Lake Kingiri fish; the five catchment river and dam fish have their own sampling points. Lake Malombe, Itupi and the three PRJEB48921 fish have places without coordinates; laboratory fish have no wild origin.

33 of 149 samples have no coordinates and are not shown (unassigned 23, Lake Malawi catchment 7, PRJEB48921 Tanzanian group 3). Marker size shows the number of samples at a site.

## Population structure

![PC1 separates the 103 plotted Lake Masoko fish from the other wild groups (three Masoko DNA quality concerns omitted); PC2 orders the Lake Malawi catchment fish from Lake Malombe and Luwawa in the south to Mbaka and Itupi in the north; PC3 separates Lake Kingiri and the Tanzanian group of unknown locality (PRJEB48921). Grey points are laboratory fish (Masoko-like founders and juveniles, a southern-like family and F1 siblings); hollow points are relatives projected after fitting.](figures/pca.png)

PC1 separates the 103 plotted Lake Masoko fish from the other wild groups (three Masoko DNA quality concerns omitted); PC2 orders the Lake Malawi catchment fish from Lake Malombe and Luwawa in the south to Mbaka and Itupi in the north; PC3 separates Lake Kingiri and the Tanzanian group of unknown locality (PRJEB48921). Grey points are laboratory fish (Masoko-like founders and juveniles, a southern-like family and F1 siblings); hollow points are relatives projected after fitting.

139 fitted, 7 projected, 3 not in the PCA. 24,184 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Heterozygosity mostly tracks population: Lake Masoko, Kingiri and PRJEB48921 fish look homozygous (high F) because cohort allele frequencies are dominated by Masoko, while river and Lake Malombe fish look heterozygous. Read F within populations; the laboratory F1 siblings sit lowest, as expected from a cross between divergent stocks.](figures/heterozygosity.png)

Heterozygosity mostly tracks population: Lake Masoko, Kingiri and PRJEB48921 fish look homozygous (high F) because cohort allele frequencies are dominated by Masoko, while river and Lake Malombe fish look heterozygous. Read F within populations; the laboratory F1 siblings sit lowest, as expected from a cross between divergent stocks.

149 of 149 samples have filtered estimates. Pipeline F is available for 149 of them.

## Depth and missingness

![Every sample passes the depth and missingness rules (10.7-55.6x, F_MISS at most 0.19); the three deepest are laboratory cross founders. Rings mark the reviewers' accepted heterozygosity flags, all explained by population structure.](figures/qc.png)

Every sample passes the depth and missingness rules (10.7-55.6x, F_MISS at most 0.19); the three deepest are laboratory cross founders. Rings mark the reviewers' accepted heterozygosity flags, all explained by population structure.

149 of 149 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Kinship

![All close and uncertain pairs are among the laboratory fish; no wild fish is left out for relatedness, and wild pairs stay within their population background.](figures/relatedness.png)

All close and uncertain pairs are among the laboratory fish; no wild fish is left out for relatedness, and wild pairs stay within their population background.

11026 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 23 measured samples are assigned to no population; their pairs are shown separately. 9 within-population pairs with KING below -0.5 are drawn at -0.5.

[11026 of 11026 possible pairs (TSV)](kinship.tsv) among 149 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Balance

![Balance](figures/balance.png)

## Masoko

![Masoko](figures/masoko.png)

## Matches

![Matches](figures/matches.png)

## Populations

### Lake Masoko

106 samples. The fish of crater Lake Masoko studied as one natural population with two incipient ecomorphs, benthic and littoral, and admixed fish between them [P1:Results] [P2:Table S6]; the 103 plotted Masoko fish separate from other wild groups on PC1 (three DNA quality concerns omitted), with KING near background within the lake ([DEC1](decisions.md#dec1)). Internal ecomorph structure exists (recorded ecomorph in notes) and should be considered in analyses; it is not split here because P1 finds ongoing admixture between the ecomorphs.

### Lake Kingiri

5 samples. Fish of crater Lake Kingiri, a small isolated crater lake [P2:Table S2]; they form their own tight cluster on PCA axis 3 with positive KING among themselves and strongly negative KING with Lake Masoko fish. Five fish; P3 places Kingiri A. calliptera with the nearby Masoko and Mbaka fish by geography [P3:Results], but its own isolated lake and distinct cluster argue for a separate population.

### PRJEB48921 Tanzanian group

3 samples. Three fish of one unpublished Tanzanian project (crater lakes or Lake Rukwa [BP(PRJEB48921)]) that form one tight cluster on PCA axes 3 and 4, distinct from all other groups, with positive KING among themselves (0.03-0.05). Their site is unrecorded, so the population is defined genetically.

### Lake Malawi catchment

12 samples. River, dam and lake-shore fish of the Lake Malawi catchment, which P3 treats as one group of A. calliptera that "cluster by geography" [P3:Results]. In our PCA they form a continuous north-south gradient on axis 2, from Lake Malombe, Luwawa and the Salima laboratory stock to South Rukuru, Kyela, Songwe, Mbaka and Itupi, with the northern rivers (Mbaka, Itupi) also displaced on axis 3; no gap separates them clearly enough to split with one fish per site. The four Lake Malombe fish cluster tightly within it. Residual isolation by distance matters for analyses.

[Population structure and sample quality in *Astatotilapia calliptera*](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
