# *Labrus bergylta* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**124 of 131** samples in the default cohort across 5 populations. **127 of 131** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **131** |  |
| Individual WGS of this species | **130** | −1 pools, non-WGS or other species |
| Pass QC | **127** | −3 failed QC |
| Wild or possibly wild | **127** |  |
| Eligible for selection | **124** | −3 withheld (see below) |
| Default cohort | **124** |  |
| Strict subset (also `dna_quality = pass`) | **121** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Smøla (northwestern Norway) | 21 | 21 | 21 | 21 | 21 |
| Skagerrak (Flødevigen and Denmark) | 28 | 27 | 27 | 27 | 26 |
| Spain plain morph | 29 | 28 | 28 | 28 | 27 |
| Spain spotty morph | 26 | 25 | 25 | 23 | 23 |
| Brittany (Concarneau) | 26 | 26 | 26 | 25 | 24 |
| *Unassigned* | 1 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [012-CONC-P32](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926547/) (SAMN45926547) | Brittany (Concarneau) | **DNA quality** | flag: DNA quality concern (broad allele-balance shift with excess heterozygotes). Check read-level allele fractions at cohort-homozygous sites against same-site peers |  |
| [119-FLO-P-BG56](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926654/) (SAMN45926654) | Skagerrak (Flødevigen and Denmark) | **QC failure** | duplicate of SAMN45926653 | [DEC13](decisions.md#dec13) |
| [065-BRK-P6](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926600/) (SAMN45926600) | Spain plain morph | **QC failure** | duplicate of SAMN45926601 | [DEC12](decisions.md#dec12) |
| [047-VGO-S21](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926582/) (SAMN45926582) | Spain spotty morph | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygosity | [DEC10](decisions.md#dec10) |
| [048-VGO-S30](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926583/) (SAMN45926583) | Spain spotty morph | **DNA quality** | flag: DNA quality concern (broad allele-balance shift with excess heterozygotes). Check read-level allele fractions at cohort-homozygous sites against same-site peers |  |
| [058-VGO-S18](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926593/) (SAMN45926593) | Spain spotty morph | **DNA quality** | flag: DNA quality concern (broad allele-balance shift with excess heterozygotes). Check read-level allele fractions at cohort-homozygous sites against same-site peers |  |
| [Wrasse_pool](https://www.ncbi.nlm.nih.gov/biosample/SAMEA2707596/) (SAMEA2707596) | — | **QC failure** | pool-seq; non-WGS: RAD/GBS; QC fail: missingness above 0.50 (f_miss 0.61) | [DEC6](decisions.md#dec6), [DEC9](decisions.md#dec9) |

<details>
<summary>Samples in the default cohort (124)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [001-CONC-P3](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926536/) (SAMN45926536) | Brittany (Concarneau) | pass |
| [003-CONC-P7](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926538/) (SAMN45926538) | Brittany (Concarneau) | pass |
| [004-CONC-P8](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926539/) (SAMN45926539) | Brittany (Concarneau) | pass |
| [005-CONC-P9](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926540/) (SAMN45926540) | Brittany (Concarneau) | pass |
| [006-CONC-P10](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926541/) (SAMN45926541) | Brittany (Concarneau) | pass |
| [007-CONC-P11](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926542/) (SAMN45926542) | Brittany (Concarneau) | pass |
| [008-CONC-P12](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926543/) (SAMN45926543) | Brittany (Concarneau) | pass |
| [010-CONC-P14](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926545/) (SAMN45926545) | Brittany (Concarneau) | pass |
| [014-CONC-P36](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926549/) (SAMN45926549) | Brittany (Concarneau) | pass |
| [015-CONC-P37](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926550/) (SAMN45926550) | Brittany (Concarneau) | pass |
| [016-CONC-S2](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926551/) (SAMN45926551) | Brittany (Concarneau) | pass |
| [017-CONC-S5](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926552/) (SAMN45926552) | Brittany (Concarneau) | pass |
| [018-CONC-S19](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926553/) (SAMN45926553) | Brittany (Concarneau) | pass |
| [019-CONC-S20](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926554/) (SAMN45926554) | Brittany (Concarneau) | pass |
| [020-CONC-S22](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926555/) (SAMN45926555) | Brittany (Concarneau) | pass |
| [021-CONC-S23](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926556/) (SAMN45926556) | Brittany (Concarneau) | pass |
| [022-CONC-S24](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926557/) (SAMN45926557) | Brittany (Concarneau) | pass |
| [023-CONC-S25](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926558/) (SAMN45926558) | Brittany (Concarneau) | pass |
| [024-CONC-S27](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926559/) (SAMN45926559) | Brittany (Concarneau) | pass |
| [025-CONC-S28](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926560/) (SAMN45926560) | Brittany (Concarneau) | pass with notes |
| [026-CONC-S29](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926561/) (SAMN45926561) | Brittany (Concarneau) | pass |
| [027-CONC-S31](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926562/) (SAMN45926562) | Brittany (Concarneau) | pass |
| [028-CONC-S39](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926563/) (SAMN45926563) | Brittany (Concarneau) | pass |
| [029-CONC-S41](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926564/) (SAMN45926564) | Brittany (Concarneau) | pass |
| [030-CONC-S42](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926565/) (SAMN45926565) | Brittany (Concarneau) | pass |
| [091-FLO-S-BG9](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926626/) (SAMN45926626) | Skagerrak (Flødevigen and Denmark) | pass |
| [092-FLO-P-BG11](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926627/) (SAMN45926627) | Skagerrak (Flødevigen and Denmark) | pass |
| [093-FLO-P-BG20](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926628/) (SAMN45926628) | Skagerrak (Flødevigen and Denmark) | pass |
| [094-FLO-P-BG22](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926629/) (SAMN45926629) | Skagerrak (Flødevigen and Denmark) | pass |
| [095-FLO-P-BG32](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926630/) (SAMN45926630) | Skagerrak (Flødevigen and Denmark) | pass |
| [096-FLO-P-BG33](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926631/) (SAMN45926631) | Skagerrak (Flødevigen and Denmark) | pass |
| [098-FLO-S-BG86](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926633/) (SAMN45926633) | Skagerrak (Flødevigen and Denmark) | pass |
| [099-FLO-S-BG118](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926634/) (SAMN45926634) | Skagerrak (Flødevigen and Denmark) | pass |
| [100-FLO-S-BG120](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926635/) (SAMN45926635) | Skagerrak (Flødevigen and Denmark) | pass |
| [101-FLO-S-BG122](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926636/) (SAMN45926636) | Skagerrak (Flødevigen and Denmark) | pass |
| [102-FLO-P-BG124](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926637/) (SAMN45926637) | Skagerrak (Flødevigen and Denmark) | pass |
| [103-FLO-S-BG129](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926638/) (SAMN45926638) | Skagerrak (Flødevigen and Denmark) | pass |
| [104-FLO-P-BG1](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926639/) (SAMN45926639) | Skagerrak (Flødevigen and Denmark) | pass |
| [105-FLO-S-BG11](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926640/) (SAMN45926640) | Skagerrak (Flødevigen and Denmark) | pass |
| [106-FLO-S-BG12](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926641/) (SAMN45926641) | Skagerrak (Flødevigen and Denmark) | pass |
| [107-FLO-S-BG13](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926642/) (SAMN45926642) | Skagerrak (Flødevigen and Denmark) | pass |
| [109-FLO-P-BG23](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926644/) (SAMN45926644) | Skagerrak (Flødevigen and Denmark) | pass |
| [110-FLO-P-BG33](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926645/) (SAMN45926645) | Skagerrak (Flødevigen and Denmark) | pass |
| [111-FLO-P-BG38](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926646/) (SAMN45926646) | Skagerrak (Flødevigen and Denmark) | pass |
| [112-FLO-P-BG39](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926647/) (SAMN45926647) | Skagerrak (Flødevigen and Denmark) | pass |
| [113-FLO-S-BG42](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926648/) (SAMN45926648) | Skagerrak (Flødevigen and Denmark) | pass |
| [114-FLO-P-BG47](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926649/) (SAMN45926649) | Skagerrak (Flødevigen and Denmark) | pass |
| [116-FLO-P-BG49](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926651/) (SAMN45926651) | Skagerrak (Flødevigen and Denmark) | pass |
| [117-FLO-S-BG51](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926652/) (SAMN45926652) | Skagerrak (Flødevigen and Denmark) | pass |
| [118-FLO-S-BG52](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926653/) (SAMN45926653) | Skagerrak (Flødevigen and Denmark) | pass |
| [120-FLO-S-BG58](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926655/) (SAMN45926655) | Skagerrak (Flødevigen and Denmark) | pass |
| [Labrus_bergylta_DM350](https://www.ncbi.nlm.nih.gov/biosample/SAMN14333373/) (SAMN14333373) | Skagerrak (Flødevigen and Denmark) | pass with notes |
| [121-SMO-S-BG10](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926656/) (SAMN45926656) | Smøla (northwestern Norway) | pass |
| [122-SMO-S-BG13](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926657/) (SAMN45926657) | Smøla (northwestern Norway) | pass |
| [124-SMO-S-BG15](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926659/) (SAMN45926659) | Smøla (northwestern Norway) | pass |
| [125-SMO-S-BG19](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926660/) (SAMN45926660) | Smøla (northwestern Norway) | pass |
| [128-SMO-S-BG23](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926663/) (SAMN45926663) | Smøla (northwestern Norway) | pass |
| [129-SMO-S-BG28](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926664/) (SAMN45926664) | Smøla (northwestern Norway) | pass |
| [133-SMO-P-BG35](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926668/) (SAMN45926668) | Smøla (northwestern Norway) | pass |
| [135-SMO-S-BG54](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926670/) (SAMN45926670) | Smøla (northwestern Norway) | pass |
| [137-SMO-S-BG97](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926672/) (SAMN45926672) | Smøla (northwestern Norway) | pass |
| [138-SMO-S-BG33](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926673/) (SAMN45926673) | Smøla (northwestern Norway) | pass |
| [139-SMO-S-BG38](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926674/) (SAMN45926674) | Smøla (northwestern Norway) | pass |
| [141-SMO-P-BG64](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926676/) (SAMN45926676) | Smøla (northwestern Norway) | pass |
| [142-SMO-P-BG65](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926677/) (SAMN45926677) | Smøla (northwestern Norway) | pass |
| [143-SMO-P-BG66](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926678/) (SAMN45926678) | Smøla (northwestern Norway) | pass |
| [144-SMO-P-BG68](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926679/) (SAMN45926679) | Smøla (northwestern Norway) | pass |
| [145-SMO-P-BG69](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926680/) (SAMN45926680) | Smøla (northwestern Norway) | pass |
| [146-SMO-P-BG70](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926681/) (SAMN45926681) | Smøla (northwestern Norway) | pass |
| [149-SMO-P-BG76](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926684/) (SAMN45926684) | Smøla (northwestern Norway) | pass |
| [150-SMO-P-BG77](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926685/) (SAMN45926685) | Smøla (northwestern Norway) | pass |
| [151-SMO-P-BG82](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926686/) (SAMN45926686) | Smøla (northwestern Norway) | pass |
| [152-SMO-P-BG85](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926687/) (SAMN45926687) | Smøla (northwestern Norway) | pass |
| [031-VGO-P1](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926566/) (SAMN45926566) | Spain plain morph | pass |
| [032-VGO-P6](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926567/) (SAMN45926567) | Spain plain morph | pass |
| [033-VGO-P7](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926568/) (SAMN45926568) | Spain plain morph | pass |
| [034-VGO-P8](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926569/) (SAMN45926569) | Spain plain morph | pass |
| [035-VGO-P9](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926570/) (SAMN45926570) | Spain plain morph | pass |
| [036-VGO-P10](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926571/) (SAMN45926571) | Spain plain morph | pass |
| [037-VGO-P14](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926572/) (SAMN45926572) | Spain plain morph | pass |
| [038-VGO-P15](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926573/) (SAMN45926573) | Spain plain morph | pass |
| [039-VGO-P16](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926574/) (SAMN45926574) | Spain plain morph | pass |
| [040-VGO-P23](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926575/) (SAMN45926575) | Spain plain morph | pass with notes |
| [041-VGO-P24](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926576/) (SAMN45926576) | Spain plain morph | pass |
| [042-VGO-P27](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926577/) (SAMN45926577) | Spain plain morph | pass |
| [043-VGO-P31](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926578/) (SAMN45926578) | Spain plain morph | pass |
| [044-VGO-P32](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926579/) (SAMN45926579) | Spain plain morph | pass |
| [045-VGO-P33](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926580/) (SAMN45926580) | Spain plain morph | pass |
| [061-BRK-P1](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926596/) (SAMN45926596) | Spain plain morph | pass |
| [062-BRK-P3](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926597/) (SAMN45926597) | Spain plain morph | pass |
| [063-BRK-P4](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926598/) (SAMN45926598) | Spain plain morph | pass |
| [064-BRK-P5](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926599/) (SAMN45926599) | Spain plain morph | pass |
| [066-BRK-P7](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926601/) (SAMN45926601) | Spain plain morph | pass |
| [067-BRK-P9](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926602/) (SAMN45926602) | Spain plain morph | pass |
| [068-BRK-P11](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926603/) (SAMN45926603) | Spain plain morph | pass |
| [069-BRK-P13](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926604/) (SAMN45926604) | Spain plain morph | pass |
| [071-BRK-P15](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926606/) (SAMN45926606) | Spain plain morph | pass |
| [072-BRK-P16](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926607/) (SAMN45926607) | Spain plain morph | pass |
| [073-BRK-P17](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926608/) (SAMN45926608) | Spain plain morph | pass |
| [074-BRK-P18](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926609/) (SAMN45926609) | Spain plain morph | pass |
| [075-BRK-P19](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926610/) (SAMN45926610) | Spain plain morph | pass |
| [046-VGO-S1](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926581/) (SAMN45926581) | Spain spotty morph | pass |
| [049-VGO-S4](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926584/) (SAMN45926584) | Spain spotty morph | pass |
| [050-VGO-S5](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926585/) (SAMN45926585) | Spain spotty morph | pass |
| [051-VGO-S26](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926586/) (SAMN45926586) | Spain spotty morph | pass |
| [052-VGO-S7](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926587/) (SAMN45926587) | Spain spotty morph | pass |
| [053-VGO-S8](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926588/) (SAMN45926588) | Spain spotty morph | pass |
| [054-VGO-S13](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926589/) (SAMN45926589) | Spain spotty morph | pass |
| [055-VGO-S14](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926590/) (SAMN45926590) | Spain spotty morph | pass |
| [056-VGO-S32](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926591/) (SAMN45926591) | Spain spotty morph | pass |
| [057-VGO-S17](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926592/) (SAMN45926592) | Spain spotty morph | pass |
| [059-VGO-S27](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926594/) (SAMN45926594) | Spain spotty morph | pass |
| [076-BRK-S1](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926611/) (SAMN45926611) | Spain spotty morph | pass |
| [080-BRK-S7](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926615/) (SAMN45926615) | Spain spotty morph | pass |
| [081-BRK-S8](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926616/) (SAMN45926616) | Spain spotty morph | pass |
| [082-BRK-S9](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926617/) (SAMN45926617) | Spain spotty morph | pass |
| [083-BRK-S10](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926618/) (SAMN45926618) | Spain spotty morph | pass |
| [084-BRK-S12](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926619/) (SAMN45926619) | Spain spotty morph | pass |
| [085-BRK-S13](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926620/) (SAMN45926620) | Spain spotty morph | pass |
| [086-BRK-S14](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926621/) (SAMN45926621) | Spain spotty morph | pass |
| [087-BRK-S16](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926622/) (SAMN45926622) | Spain spotty morph | pass |
| [088-BRK-S17](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926623/) (SAMN45926623) | Spain spotty morph | pass |
| [089-BRK-S18](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926624/) (SAMN45926624) | Spain spotty morph | pass |
| [090-BRK-S19](https://www.ncbi.nlm.nih.gov/biosample/SAMN45926625/) (SAMN45926625) | Spain spotty morph | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 121 pass · 3 pass with notes · 3 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **121 of 124** samples in the default cohort.

**012-CONC-P32** (SAMN45926547) · pass with concern · outside the cohort  
flag: DNA quality concern (broad allele-balance shift with excess heterozygotes). Check read-level allele fractions at cohort-homozygous sites against same-site peers

**025-CONC-S28** (SAMN45926560) · pass with notes · in the default cohort  
DNA quality note: slightly raised heterozygote ratio and lowered IBS0 against regional peers, with ordinary heterozygote allele balance

**040-VGO-P23** (SAMN45926575) · pass with notes · in the default cohort  
DNA quality note: slightly raised heterozygote ratio and lowered IBS0 against regional peers, with ordinary heterozygote allele balance

**048-VGO-S30** (SAMN45926583) · pass with concern · outside the cohort  
flag: DNA quality concern (broad allele-balance shift with excess heterozygotes). Check read-level allele fractions at cohort-homozygous sites against same-site peers

**058-VGO-S18** (SAMN45926593) · pass with concern · outside the cohort  
flag: DNA quality concern (broad allele-balance shift with excess heterozygotes). Check read-level allele fractions at cohort-homozygous sites against same-site peers

**Labrus_bergylta_DM350** (SAMN14333373) · pass with notes · in the default cohort  
DNA quality note: heterozygote allele balance wider than binomial (ab_mid deficit 0.16, species median 0.07) without allele-balance shift or other-allele reads at homozygotes, the only sample of its library type and region

## Population structure

![PC1 separates Scandinavian from southern fish; PC2 separates the Spanish colour morphs, with French fish between; PC3 separates Smøla from Flødevigen and the Danish fish. Hollow markers are projected.](figures/pca.png)

PC1 separates Scandinavian from southern fish; PC2 separates the Spanish colour morphs, with French fish between; PC3 separates Smøla from Flødevigen and the Danish fish. Hollow markers are projected.

124 fitted, 0 projected, 7 not in the PCA. 34,027 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Two pairs share one genome (KING near 0.5, no opposite homozygotes); one copy of each is dropped. No other pair approaches first-degree kinship.](figures/relatedness.png)

Two pairs share one genome (KING near 0.5, no opposite homozygotes); one copy of each is dropped. No other pair approaches first-degree kinship.

8385 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[8385 of 8385 possible pairs (TSV)](kinship.tsv) among 130 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Scandinavian fish are more homozygous than southern fish, as the source paper reports; the failed Vigo fish stands out with excess heterozygosity at ordinary depth.](figures/heterozygosity.png)

Scandinavian fish are more homozygous than southern fish, as the source paper reports; the failed Vigo fish stands out with excess heterozygosity at ordinary depth.

130 of 131 samples have filtered estimates. Pipeline F is available for 130 of them.

## Depth and missingness

![Depth and missingness are ordinary for all individual libraries; only the RAD pool fails the missingness criterion.](figures/qc.png)

Depth and missingness are ordinary for all individual libraries; only the RAD pool fails the missingness criterion.

131 of 131 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### Smøla (northwestern Norway)

21 samples. Northern group of P1, which is split from the south at K = 2 [P1:Distribution of Variation] and separated from Flødevigen by site rather than morph; P1 treats the Norwegian sites as its genetic groups [P1:Table 1] and, with Seljestad et al., describes mid/northwestern and southeastern Norway as likely isolated groups from separate recolonisation branches [P1:Discussion] [P5]. Genome-wide FST to Flødevigen about 0.03, morphs within the site about 0.02 [P1:Table 2]. In our report PCA (pca/pca.tsv) Smøla separates from Flødevigen on PC3 and from the south on PC1. Members by site code SMO. Morph is not a genetic group here.

### Skagerrak (Flødevigen and Denmark)

28 samples. Southeastern Norwegian group of P1 and Seljestad et al. (Flødevigen; isolated from northwestern Norway by a long sandy-beach barrier) [P1:Discussion] [P5]; site, not morph, is the genetic unit in Norway [P1:Table 1]. Members by site code FLO, including both copies of one same-genome pair (pairs.tsv). The single Danish museum fish from Køge Bugt (SAMN14333373) is added by genetics, not by place: it sits with Flødevigen on PC3 of the report PCA and its median filtered KING with Flødevigen fish (-0.023) is close to that within Flødevigen (-0.014) and higher than with Smøla (-0.054) (kinship/pairs_stats.tsv). One specimen only; its assignment is an extrapolation.

### Spain plain morph

29 samples. Plain fish from Vigo and Barakaldo. P1 finds the colour morphs, not the sites, to be the genetic groups in Spain (between-morph FST about 3 times that between sites; morph is the second LEA split and PC2) [P1:Genome-Wide Differentiation; Distribution of Variation; Table 1], with large morph-specific islands of divergence and likely assortative mating [P1:Abstract; Discussion] [P4]. In our report PCA the plain fish of both Spanish sites share one side of PC2. Members by recorded morph (ecotype Plain, P in the library name). Divergence is concentrated in low-recombining islands; pruned genome-wide FST to Spanish spotty fish is only about 0.005 to 0.008.

### Spain spotty morph

26 samples. Spotty fish from Vigo and Barakaldo, the sympatric counterpart of the Spain plain morph group (same evidence) [P1:Genome-Wide Differentiation; Table 1] [P4]. In our report PCA they share the opposite side of PC2. Members by recorded morph (ecotype Spotty, S in the library name), including 047-VGO-S21, which fails QC; membership is independent of QC.

### Brittany (Concarneau)

26 samples. French fish of both morphs. P1 separates France from Spain at the third LEA grouping and finds the French morphs only weakly divergent, with about a third of plain fish resembling spotty fish (admixture) [P1:Distribution of Variation]; FST between the French morphs about 0.02 against about 0.045 in Spain [P1:Table 2]. In our report PCA French fish separate from Spanish fish on PC4 and span the morph axis. Members by site code CONC; kept as one group because the morphs are admixed here.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
