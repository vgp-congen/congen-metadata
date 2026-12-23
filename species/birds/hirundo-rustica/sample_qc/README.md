# *Hirundo rustica* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**136 of 149** samples in the default cohort across 9 populations. **144 of 149** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **149** |  |
| Individual WGS of this species | **149** |  |
| Pass QC | **144** | −5 failed QC |
| Wild or possibly wild | **144** |  |
| Eligible for selection | **139** | −5 withheld (see below) |
| Default cohort | **136** | −3 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **135** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| rustica | 21 | 19 | 19 | 16 | 16 |
| tytleri | 11 | 11 | 11 | 10 | 10 |
| gutturalis | 12 | 12 | 12 | 12 | 12 |
| erythrogaster | 11 | 11 | 11 | 10 | 9 |
| savignii | 7 | 7 | 7 | 7 | 7 |
| transitiva | 1 | 1 | 1 | 1 | 1 |
| rustica x tytleri hybrid zone | 41 | 41 | 41 | 39 | 39 |
| rustica x gutturalis hybrid zone | 44 | 41 | 41 | 40 | 40 |
| tytleri x gutturalis hybrid zone | 1 | 1 | 1 | 1 | 1 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [WGS sample UWBM87932; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946520/) (SAMN43946520) | erythrogaster | **Relatedness** | Close relative of WGS sample UWBM90117; replicate 1 (high confidence). WGS sample UWBM90117; replicate 1 was kept (and 1 more kept relatives) | [DEC12](decisions.md#dec12) |
| [WGS sample VN96113; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946390/) (SAMN43946390) | rustica | **DNA quality** | flag: DNA quality concern (allele-balance distortion, other-allele reads at homozygous calls and excess heterozygosity on the hemizygous Z, consistent with mixed DNA). Check a read-level contamination estimate from the BAM (e.g. VerifyBamID2 against population allele frequencies) before use |  |
| [WGS sample VN96116; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946391/) (SAMN43946391) | rustica | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygous calls and frequency-dependent other-allele reads at homozygous calls (mixed DNA) | [DEC10](decisions.md#dec10) |
| [WGS sample VN96118; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946393/) (SAMN43946393) | rustica | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygous calls, including on the hemizygous Z chromosome (mixed DNA) | [DEC10](decisions.md#dec10) |
| [WGS sample VN96126; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946395/) (SAMN43946395) | rustica | **DNA quality** | flag: DNA quality concern (mild allele-balance distortion with excess heterozygous calls and other-allele reads at homozygous calls). Check a read-level contamination estimate from the BAM (e.g. VerifyBamID2 against population allele frequencies) before use |  |
| [bHirRus1_Muscle](https://www.ncbi.nlm.nih.gov/biosample/SAMN14675488/) (SAMN14675488) | rustica | **Reference animal** | genome individual (mapped assembly animal) | [DEC2](decisions.md#dec2), [DEC3](decisions.md#dec3) |
| [2093_WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946469/) (SAMN43946469) | rustica x gutturalis hybrid zone | **QC failure** | QC fail: depth below 5× (2.9×) | [DEC15](decisions.md#dec15) |
| [2099_WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946467/) (SAMN43946467) | rustica x gutturalis hybrid zone | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.64); depth below 5× (1.1×) | [DEC15](decisions.md#dec15) |
| [2105_WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946490/) (SAMN43946490) | rustica x gutturalis hybrid zone | **QC failure** | QC fail: depth below 5× (4.5×) |  |
| [WGS sample 2069; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946478/) (SAMN43946478) | rustica x gutturalis hybrid zone | **Relatedness** | Close relative of WGS sample 1652; replicate 1 (high confidence). WGS sample 1652; replicate 1 was kept | [DEC12](decisions.md#dec12) |
| [WGS sample VN96034; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946412/) (SAMN43946412) | rustica x tytleri hybrid zone | **Relatedness** | Close relative of WGS sample VN96026; replicate 1 (high confidence). WGS sample VN96026; replicate 1 was kept | [DEC12](decisions.md#dec12) |
| [WGS sample VN96151; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946445/) (SAMN43946445) | rustica x tytleri hybrid zone | **DNA quality** | flag: DNA quality concern (allele-balance distortion with excess heterozygous calls and other-allele reads at homozygous calls). Check a read-level contamination estimate from the BAM (e.g. VerifyBamID2 against population allele frequencies) before use |  |
| [WGS sample NB041; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946409/) (SAMN43946409) | tytleri | **DNA quality** | flag: DNA quality concern (allele-balance distortion, other-allele reads at homozygous calls and excess heterozygosity on the hemizygous Z, consistent with mixed DNA). Check a read-level contamination estimate from the BAM (e.g. VerifyBamID2 against population allele frequencies) before use |  |

<details>
<summary>Samples in the default cohort (136)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [B10K-DU-001-67](https://www.ncbi.nlm.nih.gov/biosample/SAMN12253817/) (SAMN12253817) | erythrogaster | pass |
| [WGS sample 2171-28179; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946524/) (SAMN43946524) | erythrogaster | pass with notes |
| [WGS sample 2171-28186; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946523/) (SAMN43946523) | erythrogaster | pass |
| [WGS sample 2171-28193; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946521/) (SAMN43946521) | erythrogaster | pass |
| [WGS sample 3121-88807; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946527/) (SAMN43946527) | erythrogaster | pass |
| [WGS sample JJW3990; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946506/) (SAMN43946506) | erythrogaster | pass |
| [WGS sample UAMX2344; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946505/) (SAMN43946505) | erythrogaster | pass |
| [WGS sample UAMX3948; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946507/) (SAMN43946507) | erythrogaster | pass |
| [WGS sample UWBM90117; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946517/) (SAMN43946517) | erythrogaster | pass |
| [WGS sample UWBM90119; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946519/) (SAMN43946519) | erythrogaster | pass |
| [WGS sample 1086; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946367/) (SAMN43946367) | gutturalis | pass |
| [WGS sample 1089; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946377/) (SAMN43946377) | gutturalis | pass |
| [WGS sample 1093; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946372/) (SAMN43946372) | gutturalis | pass |
| [WGS sample 1094; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946370/) (SAMN43946370) | gutturalis | pass |
| [WGS sample 1097; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946368/) (SAMN43946368) | gutturalis | pass |
| [WGS sample 1098; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946375/) (SAMN43946375) | gutturalis | pass |
| [WGS sample 1099; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946371/) (SAMN43946371) | gutturalis | pass |
| [WGS sample 1100; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946376/) (SAMN43946376) | gutturalis | pass |
| [WGS sample 1102; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946369/) (SAMN43946369) | gutturalis | pass |
| [WGS sample 1103; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946373/) (SAMN43946373) | gutturalis | pass |
| [WGS sample 1104; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946378/) (SAMN43946378) | gutturalis | pass |
| [WGS sample 1105; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946374/) (SAMN43946374) | gutturalis | pass |
| [WGS sample VN96101; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946379/) (SAMN43946379) | rustica | pass |
| [WGS sample VN96102; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946387/) (SAMN43946387) | rustica | pass |
| [WGS sample VN96103; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946382/) (SAMN43946382) | rustica | pass |
| [WGS sample VN96104; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946383/) (SAMN43946383) | rustica | pass |
| [WGS sample VN96105; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946384/) (SAMN43946384) | rustica | pass |
| [WGS sample VN96106; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946385/) (SAMN43946385) | rustica | pass |
| [WGS sample VN96107; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946380/) (SAMN43946380) | rustica | pass |
| [WGS sample VN96108; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946381/) (SAMN43946381) | rustica | pass |
| [WGS sample VN96110; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946389/) (SAMN43946389) | rustica | pass |
| [WGS sample VN96117; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946392/) (SAMN43946392) | rustica | pass |
| [WGS sample VN96122; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946398/) (SAMN43946398) | rustica | pass |
| [WGS sample VN96123; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946397/) (SAMN43946397) | rustica | pass |
| [WGS sample VN96124; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946396/) (SAMN43946396) | rustica | pass |
| [WGS sample VN96128; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946394/) (SAMN43946394) | rustica | pass |
| [WGS sample VN96298; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946388/) (SAMN43946388) | rustica | pass |
| [WGS sample VN96300; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946386/) (SAMN43946386) | rustica | pass |
| [2023_WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946472/) (SAMN43946472) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 1652; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946480/) (SAMN43946480) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 1705; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946493/) (SAMN43946493) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 1743; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946454/) (SAMN43946454) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 1748; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946452/) (SAMN43946452) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 1755; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946453/) (SAMN43946453) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 1756; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946456/) (SAMN43946456) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 1762; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946455/) (SAMN43946455) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2014; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946473/) (SAMN43946473) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2017; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946457/) (SAMN43946457) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2019; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946460/) (SAMN43946460) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2020; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946476/) (SAMN43946476) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2027; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946471/) (SAMN43946471) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2029; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946461/) (SAMN43946461) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2030; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946458/) (SAMN43946458) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2031; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946459/) (SAMN43946459) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2033; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946462/) (SAMN43946462) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2054; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946489/) (SAMN43946489) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2058; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946492/) (SAMN43946492) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2063; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946494/) (SAMN43946494) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2066; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946481/) (SAMN43946481) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2070; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946483/) (SAMN43946483) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2072; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946484/) (SAMN43946484) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2077; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946477/) (SAMN43946477) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2079; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946475/) (SAMN43946475) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2081; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946463/) (SAMN43946463) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2082; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946464/) (SAMN43946464) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2086; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946465/) (SAMN43946465) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2087; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946466/) (SAMN43946466) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2091; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946468/) (SAMN43946468) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2094; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946470/) (SAMN43946470) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2101; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946497/) (SAMN43946497) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2102; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946501/) (SAMN43946501) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2107; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946495/) (SAMN43946495) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2111; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946502/) (SAMN43946502) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2114; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946488/) (SAMN43946488) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2116; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946496/) (SAMN43946496) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2121; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946486/) (SAMN43946486) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2122; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946487/) (SAMN43946487) | rustica x gutturalis hybrid zone | pass |
| [WGS sample 2123; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946479/) (SAMN43946479) | rustica x gutturalis hybrid zone | pass |
| [265_WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN18196739/) (SAMN18196739) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96011; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946418/) (SAMN43946418) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96022; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946431/) (SAMN43946431) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96023; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946410/) (SAMN43946410) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96026; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946413/) (SAMN43946413) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96035; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946420/) (SAMN43946420) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96037; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946415/) (SAMN43946415) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96043; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946417/) (SAMN43946417) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96053; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946451/) (SAMN43946451) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96054; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946428/) (SAMN43946428) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96055; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946439/) (SAMN43946439) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96056; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946427/) (SAMN43946427) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96076; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946426/) (SAMN43946426) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96078; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946422/) (SAMN43946422) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96091; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946414/) (SAMN43946414) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96095; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946411/) (SAMN43946411) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96136; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946433/) (SAMN43946433) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96137; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946438/) (SAMN43946438) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96138; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946436/) (SAMN43946436) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96140; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946437/) (SAMN43946437) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96141; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946448/) (SAMN43946448) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96144; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946423/) (SAMN43946423) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96145; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946424/) (SAMN43946424) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96152; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946446/) (SAMN43946446) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96153; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946430/) (SAMN43946430) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96154; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946441/) (SAMN43946441) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96156; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946432/) (SAMN43946432) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96157; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946447/) (SAMN43946447) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96158; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946429/) (SAMN43946429) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96159; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946434/) (SAMN43946434) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96161; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946443/) (SAMN43946443) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96163; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946449/) (SAMN43946449) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96166; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946440/) (SAMN43946440) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96171; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946450/) (SAMN43946450) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96182; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946444/) (SAMN43946444) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96190; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946435/) (SAMN43946435) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96194; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946416/) (SAMN43946416) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96198; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946425/) (SAMN43946425) | rustica x tytleri hybrid zone | pass |
| [WGS sample VN96200; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946421/) (SAMN43946421) | rustica x tytleri hybrid zone | pass |
| [WGS sample 1602; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946528/) (SAMN43946528) | savignii | pass |
| [WGS sample 1603; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946529/) (SAMN43946529) | savignii | pass |
| [WGS sample 1605; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946530/) (SAMN43946530) | savignii | pass |
| [WGS sample 1608; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946531/) (SAMN43946531) | savignii | pass |
| [WGS sample 1609; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946532/) (SAMN43946532) | savignii | pass |
| [WGS sample 1610; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946533/) (SAMN43946533) | savignii | pass |
| [WGS sample 1611; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946534/) (SAMN43946534) | savignii | pass |
| [WGS sample X242047; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946541/) (SAMN43946541) | transitiva | pass |
| [WGS sample NB019; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946406/) (SAMN43946406) | tytleri | pass |
| [WGS sample NB022; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946400/) (SAMN43946400) | tytleri | pass |
| [WGS sample NB027; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946402/) (SAMN43946402) | tytleri | pass |
| [WGS sample NB028; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946403/) (SAMN43946403) | tytleri | pass |
| [WGS sample NB029; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946408/) (SAMN43946408) | tytleri | pass |
| [WGS sample NB030; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946399/) (SAMN43946399) | tytleri | pass |
| [WGS sample NB031; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946401/) (SAMN43946401) | tytleri | pass |
| [WGS sample NB033; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946405/) (SAMN43946405) | tytleri | pass |
| [WGS sample NB038; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946407/) (SAMN43946407) | tytleri | pass |
| [WGS sample NB040; replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN43946404/) (SAMN43946404) | tytleri | pass |
| [1341_WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN18196781/) (SAMN18196781) | tytleri x gutturalis hybrid zone | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 139 pass · 1 pass with notes · 4 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **135 of 136** samples in the default cohort.

**WGS sample 2171-28179; replicate 1** (SAMN43946524) · pass with notes · in the default cohort  
DNA quality note: KING is shifted down against every partner (median -0.069, erythrogaster group -0.034) with a slight heterozygote deficit and ordinary allele balance

**WGS sample NB041; replicate 1** (SAMN43946409) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance distortion, other-allele reads at homozygous calls and excess heterozygosity on the hemizygous Z, consistent with mixed DNA). Check a read-level contamination estimate from the BAM (e.g. VerifyBamID2 against population allele frequencies) before use

**WGS sample VN96113; replicate 1** (SAMN43946390) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance distortion, other-allele reads at homozygous calls and excess heterozygosity on the hemizygous Z, consistent with mixed DNA). Check a read-level contamination estimate from the BAM (e.g. VerifyBamID2 against population allele frequencies) before use

**WGS sample VN96126; replicate 1** (SAMN43946395) · pass with concern · outside the cohort  
flag: DNA quality concern (mild allele-balance distortion with excess heterozygous calls and other-allele reads at homozygous calls). Check a read-level contamination estimate from the BAM (e.g. VerifyBamID2 against population allele frequencies) before use

**WGS sample VN96151; replicate 1** (SAMN43946445) · pass with concern · outside the cohort  
hybrid zone (H. r. rustica × H. r. tytleri); flag: DNA quality concern (allele-balance distortion with excess heterozygous calls and other-allele reads at homozygous calls). Check a read-level contamination estimate from the BAM (e.g. VerifyBamID2 against population allele frequencies) before use

## Sampling locations

![Where the birds were sampled: western Siberian rustica, the Russian and Gansu hybrid-zone transects, Zakaltoose tytleri, Xi'an gutturalis, and North American museum birds; Egyptian savignii and several US birds have no coordinates.](figures/map.png)

Where the birds were sampled: western Siberian rustica, the Russian and Gansu hybrid-zone transects, Zakaltoose tytleri, Xi'an gutturalis, and North American museum birds; Egyptian savignii and several US birds have no coordinates.

14 of 149 samples have no coordinates and are not shown (savignii 7, erythrogaster 6, transitiva 1). Marker size shows the number of samples at a site.

## Population structure

![PC1 runs from Xi'an gutturalis to western Siberian rustica with hybrid-zone birds between; PC2-PC3 set tytleri, erythrogaster and savignii apart from the Asian bulk. Axes explain little (2.2% and 1.3%): structure is weak. Hollow points are relatives left out of the fit.](figures/pca.png)

PC1 runs from Xi'an gutturalis to western Siberian rustica with hybrid-zone birds between; PC2-PC3 set tytleri, erythrogaster and savignii apart from the Asian bulk. Axes explain little (2.2% and 1.3%): structure is weak. Hollow points are relatives left out of the fit.

137 fitted, 3 projected, 9 not in the PCA. 21,453 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Four first-degree links (one full-sibling pair, a parent-offspring trio and one more parent-offspring pair) stand far above the background; one bird of each family is left out of the default set, and five weaker ties are only recorded.](figures/relatedness.png)

Four first-degree links (one full-sibling pair, a parent-offspring trio and one more parent-offspring pair) stand far above the background; one bird of each family is left out of the default set, and five weaker ties are only recorded.

10878 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[10878 of 11026 possible pairs (TSV)](kinship.tsv) among 149 samples were measured. 148 pairs have no usable measurement; a missing pair is not evidence that two samples are unrelated. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Six birds sit below the rest at ordinary depth (negative filtered F): the read-level sign of mixed DNA, two failed and four kept with a concern. The shallowest birds have the highest F from heterozygote dropout.](figures/heterozygosity.png)

Six birds sit below the rest at ordinary depth (negative filtered F): the read-level sign of mixed DNA, two failed and four kept with a concern. The shallowest birds have the highest F from heterozygote dropout.

148 of 149 samples have filtered estimates. Pipeline F is available for 148 of them.

## Populations

### rustica

21 samples. Subspecies H. r. rustica: the western Siberian parental population of the hybrid-zone study [D1] and the Italian reference bird of "the European barn swallow (Hirundo rustica rustica)" [P5]. On the report PCA they form one cluster at the positive end of PC1 (the reference bird inside it). Subspecies are distinct genomic clusters with low FST (P3 Results). Krasnoyarsk birds include two with mixed DNA; membership is independent of QC.

### tytleri

11 samples. Subspecies H. r. tytleri from Zakaltoose (Russia) [D1] [P3:Table S1]; a separate cluster on PC2-PC3 of the report PCA. One site only, so within-subspecies structure is untested.

### gutturalis

12 samples. Subspecies H. r. gutturalis from Xi'an (China) [D1] [P3:Table S1]; the negative end of PC1. One site only.

### erythrogaster

11 samples. Subspecies H. r. erythrogaster from North America: Washington, Alaska and other United States birds [P3:Table S1] [D3] and the Florida B10K specimen [P6:Supplementary Table 1]; together on PC2-PC3 of the report PCA. Includes one parent-offspring trio (pairs.tsv). One bird (SAMN43946524) is shifted on PC4 with a row-wide KING shift (DNA quality note).

### savignii

7 samples. Subspecies H. r. savignii, the resident Nile Valley subspecies, listed from Egypt where located [P3:Table S1]; set apart on PC2-PC3 near the erythrogaster cluster, which in a PCA dominated by Asian birds reflects separation from the Asian bulk rather than shared ancestry (P3 places savignii in the western clade).

### transitiva

1 samples. Subspecies H. r. transitiva from Israel [P3:Table S1]; a single bird, placed near rustica on the report PCA; kept as its own published subspecies group (P3 phylogeny, western clade) rather than merged on one sample.

### rustica x tytleri hybrid zone

41 samples. Birds of the Russian rustica x tytleri hybrid zone at 54-56 N, 97-100 E [D1] [P4:Table S12]; spread between the rustica and tytleri clusters on PC1-PC3, as expected for an admixed transect population. Includes a full-sibling pair and second-degree ties (pairs.tsv).

### rustica x gutturalis hybrid zone

44 samples. Birds of the Gansu (China) rustica x gutturalis hybrid zone at Lanzhou, Wuwei, Zhangye and Jiuquan [D1]; spread between the rustica and gutturalis ends of PC1, an admixed transect population. Includes one parent-offspring pair.

### tytleri x gutturalis hybrid zone

1 samples. One bird from Ugii Lake, Mongolia, in the tytleri x gutturalis hybrid zone [D1] [P4:Table S12]; a published hybrid-zone group, kept separate on one sample.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
