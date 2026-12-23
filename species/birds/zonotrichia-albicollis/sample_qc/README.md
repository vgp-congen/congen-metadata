# *Zonotrichia albicollis* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**76 of 146** samples in the default cohort across 1 population. **77 of 146** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **146** |  |
| Individual WGS of this species | **145** | −1 pools, non-WGS or other species |
| Pass QC | **77** | −68 failed QC |
| Wild or possibly wild | **77** |  |
| Eligible for selection | **76** | −1 withheld (see below) |
| Default cohort | **76** |  |
| Strict subset (also `dna_quality = pass`) | **71** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Eastern North America (single population) | 145 | 77 | 77 | 76 | 71 |
| *Unassigned* | 1 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>70 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [1108](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814193/) (SAMN26814193) | Eastern North America (single population) | **DNA quality** | flag: DNA quality concern (reads of the other allele at homozygous calls rise with its population frequency and heterozygote allele-balance tails are well outside the range of comparable samples, consistent with low-level mixed DNA). Check a read-level contamination estimate on the BAM against batch peers | [DEC6](decisions.md#dec6) |
| [13-02-WSF](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814211/) (SAMN26814211) | Eastern North America (single population) | **QC failure** | duplicate of SAMN15417027 | [DEC3](decisions.md#dec3) |
| [13-03-TSF](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814212/) (SAMN26814212) | Eastern North America (single population) | **QC failure** | duplicate of SAMN15417032 | [DEC3](decisions.md#dec3) |
| [13-03-WSF](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814213/) (SAMN26814213) | Eastern North America (single population) | **QC failure** | duplicate of SAMN15417028 | [DEC3](decisions.md#dec3) |
| [13-05-TSF](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814216/) (SAMN26814216) | Eastern North America (single population) | **QC failure** | duplicate of SAMN15417033 | [DEC3](decisions.md#dec3) |
| [13-06-TSF](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814218/) (SAMN26814218) | Eastern North America (single population) | **QC failure** | duplicate of SAMN15417034 | [DEC3](decisions.md#dec3) |
| [13-08-WSF](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814221/) (SAMN26814221) | Eastern North America (single population) | **QC failure** | duplicate of SAMN15417029 | [DEC3](decisions.md#dec3) |
| [23614](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814234/) (SAMN26814234) | Eastern North America (single population) | **QC failure** | duplicate of SAMN15417026 | [DEC3](decisions.md#dec3) |
| [244706](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204078/) (SAMN42204078) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.6×) |  |
| [244721](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204079/) (SAMN42204079) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.2×) |  |
| [244770](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204285/) (SAMN42204285) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.2×) |  |
| [244772](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231342/) (SAMN42231342) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.0×) |  |
| [244774](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231343/) (SAMN42231343) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (1.5×) |  |
| [244783](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204080/) (SAMN42204080) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.3×) |  |
| [244805](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204081/) (SAMN42204081) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (2.8×) |  |
| [245214](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204091/) (SAMN42204091) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.6×) |  |
| [245215](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204092/) (SAMN42204092) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (4.2×) |  |
| [245216](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204093/) (SAMN42204093) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (4.1×) |  |
| [245225](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204094/) (SAMN42204094) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.3×) |  |
| [245230](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204286/) (SAMN42204286) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (4.0×) |  |
| [245231](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204095/) (SAMN42204095) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.8×) |  |
| [245232](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204287/) (SAMN42204287) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (4.0×) |  |
| [245250](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204288/) (SAMN42204288) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (4.0×) |  |
| [245344](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204096/) (SAMN42204096) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.7×) |  |
| [245349](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204097/) (SAMN42204097) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.3×) |  |
| [247364](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204084/) (SAMN42204084) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (2.1×) |  |
| [247365](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204085/) (SAMN42204085) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (2.6×) |  |
| [247366](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204083/) (SAMN42204083) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (2.5×) |  |
| [247367](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204086/) (SAMN42204086) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (2.8×) |  |
| [247368](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204090/) (SAMN42204090) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (2.2×) |  |
| [247369](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204082/) (SAMN42204082) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (2.6×) |  |
| [247370](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204089/) (SAMN42204089) | Eastern North America (single population) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.64); depth below 5× (1.3×) |  |
| [247372](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204088/) (SAMN42204088) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (2.4×) |  |
| [247373](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204087/) (SAMN42204087) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (2.6×) |  |
| [248159](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231345/) (SAMN42231345) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (2.3×) |  |
| [248160](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231348/) (SAMN42231348) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.7×) |  |
| [248161](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231349/) (SAMN42231349) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (1.6×) |  |
| [248164](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231344/) (SAMN42231344) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (2.5×) |  |
| [248165](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231347/) (SAMN42231347) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.2×) |  |
| [3619](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231513/) (SAMN42231513) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.4×) |  |
| [3624](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231516/) (SAMN42231516) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (4.1×) |  |
| [3972](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231506/) (SAMN42231506) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.4×) |  |
| [4240](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231512/) (SAMN42231512) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.4×) |  |
| [4246](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231508/) (SAMN42231508) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.3×) |  |
| [4257](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231507/) (SAMN42231507) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.6×) |  |
| [4272](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231514/) (SAMN42231514) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.8×) |  |
| [4274](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231509/) (SAMN42231509) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.5×) |  |
| [4400](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231511/) (SAMN42231511) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (4.0×) |  |
| [52707](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204074/) (SAMN42204074) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.9×) |  |
| [74920](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204066/) (SAMN42204066) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.5×) |  |
| [74921](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204280/) (SAMN42204280) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.4×) |  |
| [74923](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204068/) (SAMN42204068) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.1×) |  |
| [74924](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204279/) (SAMN42204279) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (4.2×) |  |
| [74926](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204069/) (SAMN42204069) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.5×) |  |
| [74927](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204070/) (SAMN42204070) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.6×) |  |
| [74937](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204281/) (SAMN42204281) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.9×) |  |
| [74938](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204067/) (SAMN42204067) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.5×) |  |
| [75132](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204071/) (SAMN42204071) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.6×) |  |
| [75149](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204072/) (SAMN42204072) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.6×) |  |
| [75168](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204073/) (SAMN42204073) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.5×) |  |
| [75196](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204282/) (SAMN42204282) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.7×) |  |
| [Bird_1128](https://www.ncbi.nlm.nih.gov/biosample/SAMN05726874/) (SAMN05726874) | Eastern North America (single population) | **QC failure** | duplicate of SAMN26857749 | [DEC4](decisions.md#dec4) |
| [DOT-16693](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204278/) (SAMN42204278) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (2.6×) |  |
| [DOT-17506](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204277/) (SAMN42204277) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (1.9×) |  |
| [zo-10988](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204075/) (SAMN42204075) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.1×) |  |
| [zo-11092](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204076/) (SAMN42204076) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.7×) |  |
| [zo-11208](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204077/) (SAMN42204077) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.1×) |  |
| [zo-15356](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204283/) (SAMN42204283) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.4×) |  |
| [zo-15357](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204284/) (SAMN42204284) | Eastern North America (single population) | **QC failure** | QC fail: depth below 5× (3.9×) |  |
| [Tan Morph](https://www.ncbi.nlm.nih.gov/biosample/SAMN03604158/) (SAMN03604158) | — | **QC failure** | pool-seq | [DEC5](decisions.md#dec5) |

</details>

<details>
<summary>Samples in the default cohort (76)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [09-233](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814179/) (SAMN26814179) | Eastern North America (single population) | pass |
| [09-250](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814180/) (SAMN26814180) | Eastern North America (single population) | pass |
| [09-280](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814181/) (SAMN26814181) | Eastern North America (single population) | pass |
| [10-125](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814182/) (SAMN26814182) | Eastern North America (single population) | pass |
| [10-139](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814183/) (SAMN26814183) | Eastern North America (single population) | pass |
| [10-270](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814184/) (SAMN26814184) | Eastern North America (single population) | pass |
| [10-320](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814185/) (SAMN26814185) | Eastern North America (single population) | pass |
| [10-323](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814186/) (SAMN26814186) | Eastern North America (single population) | pass |
| [10-324](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814187/) (SAMN26814187) | Eastern North America (single population) | pass |
| [10-345](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814188/) (SAMN26814188) | Eastern North America (single population) | pass |
| [1021](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814189/) (SAMN26814189) | Eastern North America (single population) | pass |
| [1077](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814190/) (SAMN26814190) | Eastern North America (single population) | pass |
| [1079](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814191/) (SAMN26814191) | Eastern North America (single population) | pass |
| [1094](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814192/) (SAMN26814192) | Eastern North America (single population) | pass |
| [1117](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814194/) (SAMN26814194) | Eastern North America (single population) | pass |
| [1123](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814195/) (SAMN26814195) | Eastern North America (single population) | pass |
| [1131](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814196/) (SAMN26814196) | Eastern North America (single population) | pass |
| [1138](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814197/) (SAMN26814197) | Eastern North America (single population) | pass |
| [1143](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814198/) (SAMN26814198) | Eastern North America (single population) | pass |
| [1147](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814199/) (SAMN26814199) | Eastern North America (single population) | pass |
| [1150](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814200/) (SAMN26814200) | Eastern North America (single population) | pass |
| [1219](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814201/) (SAMN26814201) | Eastern North America (single population) | pass |
| [1228](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814202/) (SAMN26814202) | Eastern North America (single population) | pass |
| [1234](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814203/) (SAMN26814203) | Eastern North America (single population) | pass |
| [1238](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814204/) (SAMN26814204) | Eastern North America (single population) | pass |
| [1246](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814205/) (SAMN26814205) | Eastern North America (single population) | pass |
| [1265](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814206/) (SAMN26814206) | Eastern North America (single population) | pass |
| [1266](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814207/) (SAMN26814207) | Eastern North America (single population) | pass |
| [1275](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814208/) (SAMN26814208) | Eastern North America (single population) | pass |
| [13-01-TSF](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814209/) (SAMN26814209) | Eastern North America (single population) | pass |
| [13-02-TSF](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814210/) (SAMN26814210) | Eastern North America (single population) | pass |
| [13-04-TSF](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814214/) (SAMN26814214) | Eastern North America (single population) | pass |
| [13-04-WSF](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814215/) (SAMN26814215) | Eastern North America (single population) | pass |
| [13-05-WSF](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814217/) (SAMN26814217) | Eastern North America (single population) | pass |
| [13-06-WSF](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814219/) (SAMN26814219) | Eastern North America (single population) | pass |
| [13-07-WSF](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814220/) (SAMN26814220) | Eastern North America (single population) | pass |
| [1301](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814222/) (SAMN26814222) | Eastern North America (single population) | pass |
| [1302](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814223/) (SAMN26814223) | Eastern North America (single population) | pass |
| [1303](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814224/) (SAMN26814224) | Eastern North America (single population) | pass |
| [1304](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814225/) (SAMN26814225) | Eastern North America (single population) | pass |
| [23540](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814226/) (SAMN26814226) | Eastern North America (single population) | pass |
| [23596](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814227/) (SAMN26814227) | Eastern North America (single population) | pass |
| [23599](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814228/) (SAMN26814228) | Eastern North America (single population) | pass |
| [23600](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814229/) (SAMN26814229) | Eastern North America (single population) | pass |
| [23601](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814230/) (SAMN26814230) | Eastern North America (single population) | pass |
| [23602](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814231/) (SAMN26814231) | Eastern North America (single population) | pass |
| [23604](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814232/) (SAMN26814232) | Eastern North America (single population) | pass |
| [23611](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814233/) (SAMN26814233) | Eastern North America (single population) | pass |
| [23614-WSF](https://www.ncbi.nlm.nih.gov/biosample/SAMN15417026/) (SAMN15417026) | Eastern North America (single population) | pass |
| [23617](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814235/) (SAMN26814235) | Eastern North America (single population) | pass |
| [23625](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814236/) (SAMN26814236) | Eastern North America (single population) | pass |
| [23702](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814237/) (SAMN26814237) | Eastern North America (single population) | pass |
| [23707](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814238/) (SAMN26814238) | Eastern North America (single population) | pass |
| [23710](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814239/) (SAMN26814239) | Eastern North America (single population) | pass |
| [23712](https://www.ncbi.nlm.nih.gov/biosample/SAMN26814240/) (SAMN26814240) | Eastern North America (single population) | pass |
| [244776](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231341/) (SAMN42231341) | Eastern North America (single population) | pass with notes |
| [245355](https://www.ncbi.nlm.nih.gov/biosample/SAMN42204289/) (SAMN42204289) | Eastern North America (single population) | pass |
| [248166](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231346/) (SAMN42231346) | Eastern North America (single population) | pass with notes |
| [3617](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231515/) (SAMN42231515) | Eastern North America (single population) | pass with notes |
| [4245](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231517/) (SAMN42231517) | Eastern North America (single population) | pass with notes |
| [4248](https://www.ncbi.nlm.nih.gov/biosample/SAMN42231510/) (SAMN42231510) | Eastern North America (single population) | pass with notes |
| [N1-C10-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN15417023/) (SAMN15417023) | Eastern North America (single population) | pass |
| [N1-C10-08](https://www.ncbi.nlm.nih.gov/biosample/SAMN15417024/) (SAMN15417024) | Eastern North America (single population) | pass |
| [N1-C10-10](https://www.ncbi.nlm.nih.gov/biosample/SAMN15417030/) (SAMN15417030) | Eastern North America (single population) | pass |
| [N1-C10-19](https://www.ncbi.nlm.nih.gov/biosample/SAMN15417031/) (SAMN15417031) | Eastern North America (single population) | pass |
| [N3-C10-19](https://www.ncbi.nlm.nih.gov/biosample/SAMN15417025/) (SAMN15417025) | Eastern North America (single population) | pass |
| [TSF-13-03](https://www.ncbi.nlm.nih.gov/biosample/SAMN15417032/) (SAMN15417032) | Eastern North America (single population) | pass |
| [TSF-13-05](https://www.ncbi.nlm.nih.gov/biosample/SAMN15417033/) (SAMN15417033) | Eastern North America (single population) | pass |
| [TSF-13-06](https://www.ncbi.nlm.nih.gov/biosample/SAMN15417034/) (SAMN15417034) | Eastern North America (single population) | pass |
| [WSF-13-02](https://www.ncbi.nlm.nih.gov/biosample/SAMN15417027/) (SAMN15417027) | Eastern North America (single population) | pass |
| [WSF-13-03](https://www.ncbi.nlm.nih.gov/biosample/SAMN15417028/) (SAMN15417028) | Eastern North America (single population) | pass |
| [WSF-13-08](https://www.ncbi.nlm.nih.gov/biosample/SAMN15417029/) (SAMN15417029) | Eastern North America (single population) | pass |
| [WTSP_10_083](https://www.ncbi.nlm.nih.gov/biosample/SAMN03609997/) (SAMN03609997) | Eastern North America (single population) | pass |
| [WTSP_10_092](https://www.ncbi.nlm.nih.gov/biosample/SAMN03609998/) (SAMN03609998) | Eastern North America (single population) | pass |
| [WTSP_10_093](https://www.ncbi.nlm.nih.gov/biosample/SAMN03609999/) (SAMN03609999) | Eastern North America (single population) | pass |
| [superwhite_1128](https://www.ncbi.nlm.nih.gov/biosample/SAMN26857749/) (SAMN26857749) | Eastern North America (single population) | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 71 pass · 5 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **71 of 76** samples in the default cohort.

**1108** (SAMN26814193) · pass with concern · outside the cohort  
flag: DNA quality concern (reads of the other allele at homozygous calls rise with its population frequency and heterozygote allele-balance tails are well outside the range of comparable samples, consistent with low-level mixed DNA). Check a read-level contamination estimate on the BAM against batch peers

**244776** (SAMN42231341) · pass with notes · in the default cohort  
DNA quality note: low-coverage library (5-7x), so far fewer genotypes pass the depth filters than for the deep samples and some heterozygotes are lost

**248166** (SAMN42231346) · pass with notes · in the default cohort  
DNA quality note: low-coverage library (5-7x), so far fewer genotypes pass the depth filters than for the deep samples and some heterozygotes are lost

**3617** (SAMN42231515) · pass with notes · in the default cohort  
DNA quality note: low-coverage library (5-7x), so far fewer genotypes pass the depth filters than for the deep samples and some heterozygotes are lost

**4245** (SAMN42231517) · pass with notes · in the default cohort  
DNA quality note: low-coverage library (5-7x), so far fewer genotypes pass the depth filters than for the deep samples and some heterozygotes are lost

**4248** (SAMN42231510) · pass with notes · in the default cohort  
DNA quality note: low-coverage library (5-7x), so far fewer genotypes pass the depth filters than for the deep samples and some heterozygotes are lost

## Sampling locations

![Sampling places: breeding birds near Argyle, Maine; migrants caught in Atlanta or killed by building strikes in Chicago (breeding origin unknown); breeding-season museum and blood samples from Alberta to Quebec, the only samples with coordinates, most of which fail QC for depth below 5x.](figures/map.png)

Sampling places: breeding birds near Argyle, Maine; migrants caught in Atlanta or killed by building strikes in Chicago (breeding origin unknown); breeding-season museum and blood samples from Alberta to Quebec, the only samples with coordinates, most of which fail QC for depth below 5x.

80 of 146 samples have no coordinates and are not shown (Maine breeding birds (P1) 28, Atlanta fall migrants (P1) 25, Chicago building strikes (P1) 10, Maine breeding adults (P2) 7, Maine nestlings (P2) 5, Chicago building strikes (P3 individuals) 3 and 2 more groups). Marker size shows the number of samples at a site.

## Depth and missingness

![Depth against missingness: the 60 failures are the low-coverage PRJNA1130443 libraries below 5x; six libraries from that project at 5-23x pass, and all other studies are deep (8-66x).](figures/qc.png)

Depth against missingness: the 60 failures are the low-coverage PRJNA1130443 libraries below 5x; six libraries from that project at 5-23x pass, and all other studies are deep (8-66x).

146 of 146 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F against median genotype depth: deep birds cluster tightly near zero; low-coverage libraries scatter to high F from heterozygote dropout, so their heterozygosity is not comparable; pipeline F (right) is shifted negative in birds heterozygous for the ZAL2 and ZAL3 inversions, which the filtered panel leaves out.](figures/heterozygosity.png)

Filtered F against median genotype depth: deep birds cluster tightly near zero; low-coverage libraries scatter to high F from heterozygote dropout, so their heterozygosity is not comparable; pipeline F (right) is shifted negative in birds heterozygous for the ZAL2 and ZAL3 inversions, which the filtered panel leaves out.

132 of 146 samples have filtered estimates. Pipeline F is available for 132 of them.

## Population structure

![Report PCA of 76 QC-passing birds on autosomes without the inversion chromosomes 2 and 3: no structure among Maine, Atlanta and Chicago birds; each axis explains about 1.6% and is pulled by a single 5-7x museum or blood library (low-coverage genotype error, not ancestry).](figures/pca.png)

Report PCA of 76 QC-passing birds on autosomes without the inversion chromosomes 2 and 3: no structure among Maine, Atlanta and Chicago birds; each axis explains about 1.6% and is pulled by a single 5-7x museum or blood library (low-coverage genotype error, not ancestry).

76 fitted, 0 projected, 70 not in the PCA. 19,399 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Filtered KING against IBS0: the only close pairs are eight same-genome pairs (seven reads deposited twice and Bird 1128 sequenced twice), each kept once; no relatives are left out of the default subset.](figures/relatedness.png)

Filtered KING against IBS0: the only close pairs are eight same-genome pairs (seven reads deposited twice and Bird 1128 sequenced twice), each kept once; no relatives are left out of the default subset.

8641 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 57 within-population pairs with KING below -0.5 are drawn at -0.5.

[8641 of 10440 possible pairs (TSV)](kinship.tsv) among 145 samples were measured. 1799 pairs have no usable measurement; a missing pair is not evidence that two samples are unrelated. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### Eastern North America (single population)

145 samples. One broad population: in the report PCA of 76 QC-passing birds on the primary panel (inversion chromosomes 2 and 3 excluded) the four leading axes each explain only about 1.6% of variance, Maine breeding birds, Atlanta and Chicago migrants and the P3 Chicago birds overlap, and the axes are pulled by single low-coverage museum libraries rather than by any group (calls.md 'Populations'); P8 sampled the species continuously across the boreal breeding range from Alberta to Quebec and reports weaker spatial structure in migratory than in resident boreal species, with the species' PCA axes explaining 3.34% and 1.55% [P8:Results] [P7:Fig. S22]. Limitations: the Atlanta and Chicago birds are migrants of unknown breeding origin; most boreal museum birds fail QC on depth and were not placed genetically here, so their membership follows P8's sampling design; the ZAL2/ZAL2m and ZAL3 inversion polymorphisms segregate within this population and must be handled separately in analyses. The 24-bird pool is not assigned.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
