# *Salvelinus alpinus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**90 of 148** samples in the default cohort across 10 populations. **126 of 148** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **148** |  |
| Individual WGS of this species | **127** | −21 pools, non-WGS or other species |
| Pass QC | **126** | −1 failed QC |
| Wild or possibly wild | **90** | −36 captive, bred line or unknown |
| Eligible for selection | **90** |  |
| Default cohort | **90** |  |
| Strict subset (also `dna_quality = pass`) | **90** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Ånnsjön | 5 | 5 | 5 | 5 | 5 |
| Lilla Stensjön | 7 | 7 | 7 | 7 | 7 |
| Lilla Bävervattnet | 10 | 10 | 10 | 10 | 10 |
| Loch Dughaill benthic | 7 | 7 | 7 | 7 | 7 |
| Loch Dughaill pelagic | 4 | 4 | 4 | 4 | 4 |
| Canadian Arctic North | 28 | 27 | 27 | 27 | 27 |
| Canadian Arctic South | 30 | 30 | 30 | 30 | 30 |
| Swedish breeding programme (Arctic Superior) | 39 | 18 | 0 | 0 | 0 |
| Sigerfjord farm stock | 15 | 15 | 0 | 0 | 0 |
| Icy Waters Tree River strain | 2 | 2 | 0 | 0 | 0 |
| *Unassigned* | 1 | 1 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>58 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767038/) (SAMN47767038) | Canadian Arctic North | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion | [DEC20](decisions.md#dec20) |
| [J10A](https://www.ncbi.nlm.nih.gov/biosample/SAMN10792173/) (SAMN10792173) | Icy Waters Tree River strain | **Sample type** | type bred line |  |
| [J10B](https://www.ncbi.nlm.nih.gov/biosample/SAMN10792174/) (SAMN10792174) | Icy Waters Tree River strain | **Sample type** | type bred line |  |
| [N-f-22](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827606/) (SAMN29827606) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [N-f-38](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827607/) (SAMN29827607) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [N-f-41](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827608/) (SAMN29827608) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [N-f-42](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827609/) (SAMN29827609) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [N-f-48](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827610/) (SAMN29827610) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [N-f-56](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827612/) (SAMN29827612) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [N-f-67](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827614/) (SAMN29827614) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [N-f-75](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827615/) (SAMN29827615) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [N-f-79](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827616/) (SAMN29827616) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [N-m-105](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827618/) (SAMN29827618) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [N-m-118](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827619/) (SAMN29827619) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [N-m-125](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827621/) (SAMN29827621) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [N-m-126](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827622/) (SAMN29827622) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [N-m-22](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827623/) (SAMN29827623) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [N-m-54](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827626/) (SAMN29827626) | Sigerfjord farm stock | **Sample type** | type bred line |  |
| [13-f-174](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827581/) (SAMN29827581) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [13-f-221](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827582/) (SAMN29827582) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [13-f-234](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827583/) (SAMN29827583) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [13-f-240](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827585/) (SAMN29827585) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [13-f-242](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827586/) (SAMN29827586) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [13-m-94](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827591/) (SAMN29827591) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [17-f-2243](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827594/) (SAMN29827594) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [17-f-4038](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827596/) (SAMN29827596) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [17-m-1327](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827599/) (SAMN29827599) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [17-m-2234](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827601/) (SAMN29827601) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [17-m-2959](https://www.ncbi.nlm.nih.gov/biosample/SAMN29827602/) (SAMN29827602) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [AC-2017-s-374](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660378/) (SAMN25660378) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.59) |  |
| [AC-2017-s-390](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660363/) (SAMN25660363) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.59) |  |
| [AC-2017-s-391](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660364/) (SAMN25660364) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.59) |  |
| [AC-2017-s-395](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660366/) (SAMN25660366) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.59) |  |
| [AC-2017-s-396](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660367/) (SAMN25660367) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.59) |  |
| [AC-2017-s-397](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660368/) (SAMN25660368) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.58) |  |
| [AC-2017-s-403](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660372/) (SAMN25660372) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.59) |  |
| [AC-2017-s-405](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660373/) (SAMN25660373) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.58) |  |
| [AC-2017-s-416](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660383/) (SAMN25660383) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.60) |  |
| [AC-2017-s-417](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660384/) (SAMN25660384) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.59) |  |
| [ac-21-l-324](https://www.ncbi.nlm.nih.gov/biosample/SAMN33866676/) (SAMN33866676) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [ac-21-l-336](https://www.ncbi.nlm.nih.gov/biosample/SAMN33866677/) (SAMN33866677) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [ac-21-l-366](https://www.ncbi.nlm.nih.gov/biosample/SAMN33866679/) (SAMN33866679) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [ac-21-n-228](https://www.ncbi.nlm.nih.gov/biosample/SAMN33866680/) (SAMN33866680) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [ac-21-n-257](https://www.ncbi.nlm.nih.gov/biosample/SAMN33866685/) (SAMN33866685) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [ac-21-n-269](https://www.ncbi.nlm.nih.gov/biosample/SAMN33866686/) (SAMN33866686) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [ac-21-n-281](https://www.ncbi.nlm.nih.gov/biosample/SAMN33866687/) (SAMN33866687) | Swedish breeding programme (Arctic Superior) | **Sample type** | type bred line |  |
| [s-2020-293](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660337/) (SAMN25660337) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.57) |  |
| [s-2020-309](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660349/) (SAMN25660349) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.56) |  |
| [s-2020-320](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660341/) (SAMN25660341) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.58) |  |
| [s-2020-322](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660351/) (SAMN25660351) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.56) |  |
| [s-2020-326](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660342/) (SAMN25660342) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.57) |  |
| [s-2020-336](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660352/) (SAMN25660352) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.57) |  |
| [s-2020-337](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660343/) (SAMN25660343) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.59) |  |
| [s-2020-339](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660353/) (SAMN25660353) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.58) |  |
| [s-2020-348](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660354/) (SAMN25660354) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.58) |  |
| [s-2020-353](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660356/) (SAMN25660356) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.57) |  |
| [s-2020-368](https://www.ncbi.nlm.nih.gov/biosample/SAMN25660348/) (SAMN25660348) | Swedish breeding programme (Arctic Superior) | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.56) |  |
| [J18A](https://www.ncbi.nlm.nih.gov/biosample/SAMN10792177/) (SAMN10792177) | — | **Sample type** | type bred line |  |

</details>

<details>
<summary>Samples in the default cohort (90)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [lcWGS data for Salvelinus alpinus (depth = 2X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767725/) (SAMN47767725) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767024/) (SAMN47767024) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767025/) (SAMN47767025) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767027/) (SAMN47767027) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767028/) (SAMN47767028) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767029/) (SAMN47767029) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767030/) (SAMN47767030) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767031/) (SAMN47767031) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767032/) (SAMN47767032) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767033/) (SAMN47767033) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767034/) (SAMN47767034) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767036/) (SAMN47767036) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767042/) (SAMN47767042) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767043/) (SAMN47767043) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767096/) (SAMN47767096) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767097/) (SAMN47767097) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767098/) (SAMN47767098) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767100/) (SAMN47767100) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767102/) (SAMN47767102) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767105/) (SAMN47767105) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767106/) (SAMN47767106) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767107/) (SAMN47767107) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767108/) (SAMN47767108) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767109/) (SAMN47767109) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767110/) (SAMN47767110) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767113/) (SAMN47767113) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767114/) (SAMN47767114) | Canadian Arctic North | pass |
| [lcWGS data for Salvelinus alpinus (depth = 2X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767294/) (SAMN47767294) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 2X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767296/) (SAMN47767296) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 2X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767299/) (SAMN47767299) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767044/) (SAMN47767044) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767046/) (SAMN47767046) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767047/) (SAMN47767047) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767050/) (SAMN47767050) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767051/) (SAMN47767051) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767052/) (SAMN47767052) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767053/) (SAMN47767053) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767054/) (SAMN47767054) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767056/) (SAMN47767056) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767059/) (SAMN47767059) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767062/) (SAMN47767062) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767063/) (SAMN47767063) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767066/) (SAMN47767066) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767070/) (SAMN47767070) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767072/) (SAMN47767072) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767076/) (SAMN47767076) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767079/) (SAMN47767079) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767081/) (SAMN47767081) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767082/) (SAMN47767082) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767084/) (SAMN47767084) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767089/) (SAMN47767089) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767090/) (SAMN47767090) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767091/) (SAMN47767091) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767116/) (SAMN47767116) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767118/) (SAMN47767118) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767119/) (SAMN47767119) | Canadian Arctic South | pass |
| [lcWGS data for Salvelinus alpinus (depth = 6X)](https://www.ncbi.nlm.nih.gov/biosample/SAMN47767122/) (SAMN47767122) | Canadian Arctic South | pass |
| [P13257_101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579325/) (SAMEA113579325) | Lilla Bävervattnet | pass |
| [P13257_103](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579327/) (SAMEA113579327) | Lilla Bävervattnet | pass |
| [P13257_106](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579330/) (SAMEA113579330) | Lilla Bävervattnet | pass |
| [P13257_107](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579331/) (SAMEA113579331) | Lilla Bävervattnet | pass |
| [P13257_108](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579332/) (SAMEA113579332) | Lilla Bävervattnet | pass |
| [P13257_110](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579336/) (SAMEA113579336) | Lilla Bävervattnet | pass |
| [P13257_112](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579338/) (SAMEA113579338) | Lilla Bävervattnet | pass |
| [P13257_113](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579339/) (SAMEA113579339) | Lilla Bävervattnet | pass |
| [P9721_137](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579333/) (SAMEA113579333) | Lilla Bävervattnet | pass |
| [P9721_139](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579343/) (SAMEA113579343) | Lilla Bävervattnet | pass |
| [P13257_117](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579305/) (SAMEA113579305) | Lilla Stensjön | pass |
| [P13257_123](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579311/) (SAMEA113579311) | Lilla Stensjön | pass |
| [P13257_124](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579312/) (SAMEA113579312) | Lilla Stensjön | pass |
| [P13257_125](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579313/) (SAMEA113579313) | Lilla Stensjön | pass |
| [P13257_127](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579315/) (SAMEA113579315) | Lilla Stensjön | pass |
| [P13257_128](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579316/) (SAMEA113579316) | Lilla Stensjön | pass |
| [P13257_135](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579323/) (SAMEA113579323) | Lilla Stensjön | pass |
| [ELT06666](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135495/) (SAMN26135495) | Loch Dughaill benthic | pass |
| [ELT06673](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135496/) (SAMN26135496) | Loch Dughaill benthic | pass |
| [ELT06676](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135498/) (SAMN26135498) | Loch Dughaill benthic | pass |
| [ELT06680](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135500/) (SAMN26135500) | Loch Dughaill benthic | pass |
| [ELT06681](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135501/) (SAMN26135501) | Loch Dughaill benthic | pass |
| [ELT06683](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135503/) (SAMN26135503) | Loch Dughaill benthic | pass |
| [ELT06684](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135504/) (SAMN26135504) | Loch Dughaill benthic | pass |
| [ELT06707](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135509/) (SAMN26135509) | Loch Dughaill pelagic | pass |
| [ELT06745](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135511/) (SAMN26135511) | Loch Dughaill pelagic | pass |
| [ELT06747](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135513/) (SAMN26135513) | Loch Dughaill pelagic | pass |
| [ELT06749](https://www.ncbi.nlm.nih.gov/biosample/SAMN26135515/) (SAMN26135515) | Loch Dughaill pelagic | pass |
| [P13257_144](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579292/) (SAMEA113579292) | Ånnsjön | pass |
| [P13257_145](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579295/) (SAMEA113579295) | Ånnsjön | pass |
| [P13257_146](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579296/) (SAMEA113579296) | Ånnsjön | pass |
| [P13257_149](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579299/) (SAMEA113579299) | Ånnsjön | pass |
| [P9721_142](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113579304/) (SAMEA113579304) | Ånnsjön | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 126 pass.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **90 of 90** samples in the default cohort.

## Sampling locations

![Wild provenance: three landlocked lakes in Jämtland, Sweden (lake points from the records), and six Canadian Arctic river-mouth sites (study site points); Loch Dughaill and the farmed stocks have no coordinates and are listed beside the map.](figures/map.png)

Wild provenance: three landlocked lakes in Jämtland, Sweden (lake points from the records), and six Canadian Arctic river-mouth sites (study site points); Loch Dughaill and the farmed stocks have no coordinates and are listed beside the map.

68 of 148 samples have no coordinates and are not shown (Swedish breeding programme (Arctic Superior) 39, Sigerfjord farm stock 15, Loch Dughaill benthic 7, Loch Dughaill pelagic 4, Icy Waters Tree River strain 2, unassigned 1). Marker size shows the number of samples at a site.

## Population structure

![PC1 (40%) separates the Canadian Arctic-lineage fish from all European fish, with the admixed southern Canadian sites between the northern sites and Europe; PC2 separates the Swedish lakes from Loch Dughaill, PC3 the Swedish breeding programme, PC4 the Icy Waters strain and the Nunavik (TJL) fish.](figures/pca.png)

PC1 (40%) separates the Canadian Arctic-lineage fish from all European fish, with the admixed southern Canadian sites between the northern sites and Europe; PC2 separates the Swedish lakes from Loch Dughaill, PC3 the Swedish breeding programme, PC4 the Icy Waters strain and the Nunavik (TJL) fish.

126 fitted, 0 projected, 22 not in the PCA. 4,925 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![No first-degree relatives are supported among the wild fish; the highest wild pairs are within the tiny Swedish lakes, where pairs sampled 40 years apart reach the same KING, and are recorded as weaker or uncertain ties that cost no samples.](figures/relatedness.png)

No first-degree relatives are supported among the wild fish; the highest wild pairs are within the tiny Swedish lakes, where pairs sampled 40 years apart reach the same KING, and are recorded as weaker or uncertain ties that cost no samples.

8001 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 1 measured samples are assigned to no population; their pairs are shown separately.

[8001 of 8001 possible pairs (TSV)](kinship.tsv) among 127 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Filtered F follows population: highest in the tiny Swedish lakes, lowest in the admixed southern Canadian sites. The Icy Waters cross between two strains sits below zero, as a cross should; the Coppermine fish near zero (SAMN47767038) fails by judgement for excess unbalanced heterozygotes.](figures/heterozygosity.png)

Filtered F follows population: highest in the tiny Swedish lakes, lowest in the admixed southern Canadian sites. The Icy Waters cross between two strains sits below zero, as a cross should; the Coppermine fish near zero (SAMN47767038) fails by judgement for excess unbalanced heterozygotes.

127 of 148 samples have filtered estimates.

## Depth and missingness

![No fish falls below 5x depth; the 21 EM-seq methylome libraries exceed 0.5 missingness and fail as non-WGS.](figures/qc.png)

No fish falls below 5x depth; the 21 EM-seq methylome libraries exceed 0.5 missingness and fail as non-WGS.

148 of 148 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### Ånnsjön

5 samples. Landlocked charr of Lake Ånnsjön, one of three Jämtland lakes P1 treats as separate populations with "no migratory contact between them" [P1:Material and methods]; includes the 1976 and 2017 samples of the same population. Genetically distinct from the other two lakes (median filtered KING between lakes -0.5 to -1.1, within 0.08) and separated on PCA axis 2.

### Lilla Stensjön

7 samples. Landlocked charr of a 0.31 km2 lake in Hotagen reserve, analysed as its own population by P1 [P1:Material and methods]; 1977 and 2018 samples. Distinct from the other lakes (between-lake KING -1.1, within 0.19); all members share high background kinship typical of a very small isolated population.

### Lilla Bävervattnet

10 samples. Landlocked charr of a 0.13 km2 lake in Hotagen reserve, its own population in P1 [P1:Material and methods]; 1979 and 2017 samples. Distinct from the other lakes (between-lake KING -0.5 to -1.15, within 0.14). The four 2017 fish are more related among themselves than the lake background (calls.md).

### Loch Dughaill benthic

7 samples. Fish recorded as benthic ecotype in Loch Dughaill [R(SAMN26135495):ecotype="benthic"]. Sympatric benthic and pelagic morphs are genetically distinct here: each fish is closer to its own morph (median KING within benthic 0.05 to 0.16, to pelagic -0.07 to -0.34); P11 studies these morphs as diverged ecotypes [P11:Arctic charr sampling]. Kept apart from the pelagic morph because the split follows the recorded ecotype and holds for every fish.

### Loch Dughaill pelagic

4 samples. Fish recorded as pelagic ecotype in Loch Dughaill [R(SAMN26135509):ecotype="pelagic"]; genetically distinct from the sympatric benthic morph (median KING within pelagic 0.10 to 0.18, to benthic -0.14 to -0.21). Four fish only.

### Canadian Arctic North

28 samples. Anadromous charr from sites above the 67th parallel (Coppermine River, Satuut, Sam Ford Fjord). P3 defines "two main genetic groups ... the North (above the 67th parallel), including the North Baffin Island, Kitikmeot, and Inuvialuit Settlement Region CUs" from the same project [P3:Methodology]; at K = 2 the "northern sites displayed pure ancestry" [P3:Results]. Our data agree: these sites sit at the Arctic end of PC1 and each site is closer to the other northern sites (median KING -0.04 to -0.10) than to southern ones (-0.10 to -0.26). Site-level structure remains within the group. Includes the QC-failed SAMN47767038 by site.

### Canadian Arctic South

30 samples. Anadromous charr from sites below the 67th parallel (Isuituq, Kuugarjuk, Ipikituk and Saputaliuk rivers): P3's southern group ("the South (below the 67th parallel), including the South Baffin Island, Ungava Bay, and Hudson Bay CUs") [P3:Methodology], where P2 finds "mixed genome‐wide ancestry" of the Arctic and Atlantic lineages [P2:Results]. Our data agree: intermediate on PC1, and each site is closer to the other southern sites (median KING -0.06 to -0.09) than to northern ones (-0.16 to -0.23). Site-level structure remains (TJL is separated on PC4).

### Swedish breeding programme (Arctic Superior)

39 samples. Farmed charr of the closed Swedish national breeding programme founded from Lake Hornavan [P5:Materials and methods]; P5 finds it clearly separated from the Norwegian farm stock on PCA. The 18 genotyped fish form one cluster on PC3; the 21 EM-seq fish (not genotyped here) are assigned from the source as 8th-generation programme males [P6:Materials and methods].

### Sigerfjord farm stock

15 samples. Broodfish of the Sigerfjord commercial farm, Norway, of mixed Hammerfest, Svalbard and Icelandic founder origin [P5:Materials and methods]; P5 reports this stock separated from the Swedish programme fish by PCA and admixture. One cluster in our PCA.

### Icy Waters Tree River strain

2 samples. The two pure Tree River strain fish from Icy Waters [R(SAMN10792173):breeding_history="TRm x TRf"]; a commercial strain founded from Tree River, Nunavut [P9:Materials and methods]. Only two fish; the third Icy Waters fish (a Tree River x Nauyuk Lake cross) is left unassigned.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
