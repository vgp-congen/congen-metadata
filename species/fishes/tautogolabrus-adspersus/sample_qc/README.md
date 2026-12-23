# *Tautogolabrus adspersus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**126 of 150** samples in the default cohort across 2 populations. **128 of 150** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **150** |  |
| Individual WGS of this species | **150** |  |
| Pass QC | **128** | −22 failed QC |
| Wild or possibly wild | **128** |  |
| Eligible for selection | **126** | −2 withheld (see below) |
| Default cohort | **126** |  |
| Strict subset (also `dna_quality = pass`) | **124** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Atlantic Canada | 133 | 128 | 128 | 126 | 124 |
| New Jersey (Tuckerton) | 17 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [ALD2019-28](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437261/) (SAMN35437261) | Atlantic Canada | **QC failure** | QC fail: depth below 5× (2.8×) |  |
| [ARN2019_14](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437291/) (SAMN35437291) | Atlantic Canada | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygosity |  |
| [ARN2019_18](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437295/) (SAMN35437295) | Atlantic Canada | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygosity |  |
| [BTN2019_43](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437401/) (SAMN35437401) | Atlantic Canada | **QC failure** | QC fail: depth below 5× (5.0×) |  |
| [RKHM2019_14](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437851/) (SAMN35437851) | Atlantic Canada | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygosity |  |
| [RKHM2019_21](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437859/) (SAMN35437859) | Atlantic Canada | **DNA quality** | flag: DNA quality concern (unbalanced heterozygotes and raised sharing with every partner). Check read-level other-allele fractions at homozygous sites against same-site controls |  |
| [WHI2019_24](https://www.ncbi.nlm.nih.gov/biosample/SAMN35438037/) (SAMN35438037) | Atlantic Canada | **DNA quality** | flag: DNA quality concern (unbalanced heterozygotes and raised sharing with every partner). Check read-level other-allele fractions at homozygous sites against same-site controls |  |
| [NS.1725.004.UDP0101_i7---UDP0101_i5.TUK2012-1-512-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437671/) (SAMN35437671) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.92); depth below 5× (1.5×) |  |
| [NS.1725.004.UDP0106_i7---UDP0106_i5.TUK2012-2-412-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437676/) (SAMN35437676) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.92); depth below 5× (1.4×) |  |
| [NS.1725.004.UDP0107_i7---UDP0107_i5.TUK2012-2-58-82](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437677/) (SAMN35437677) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.92); depth below 5× (1.5×) |  |
| [NS.1725.004.UDP0110_i7---UDP0110_i5.TUK2012-2-812-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437680/) (SAMN35437680) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.92); depth below 5× (1.6×) |  |
| [NS.1725.004.UDP0112_i7---UDP0112_i5.TUK2012-2-1011-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437682/) (SAMN35437682) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.92); depth below 5× (1.5×) |  |
| [NS.1725.004.UDP0113_i7---UDP0113_i5.TUK2012-2-1128-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437683/) (SAMN35437683) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.92); depth below 5× (1.3×) |  |
| [NS.1725.004.UDP0119_i7---UDP0119_i5.TUK2012-2-1710-3](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437689/) (SAMN35437689) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.92); depth below 5× (1.2×) |  |
| [NS.1725.004.UDP0120_i7---UDP0120_i5.TUK2012-2-1811-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437690/) (SAMN35437690) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.91); depth below 5× (1.7×) |  |
| [NS.1725.004.UDP0123_i7---UDP0123_i5.TUK2012-2-218-34](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437693/) (SAMN35437693) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.92); depth below 5× (1.4×) |  |
| [NS.1725.004.UDP0127_i7---UDP0127_i5.TUK2012-2-2511-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437697/) (SAMN35437697) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.93); depth below 5× (1.0×) |  |
| [NS.1725.004.UDP0137_i7---UDP0137_i5.TUK2012-2-3518-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437707/) (SAMN35437707) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.92); depth below 5× (1.5×) |  |
| [NS.1725.004.UDP0138_i7---UDP0138_i5.TUK2012-2-3611-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437708/) (SAMN35437708) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.91); depth below 5× (2.0×) |  |
| [NS.1725.004.UDP0141_i7---UDP0141_i5.TUK2012-2-395-89](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437711/) (SAMN35437711) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.91); depth below 5× (1.7×) |  |
| [NS.1725.004.UDP0142_i7---UDP0142_i5.TUK2012-2-4017-0](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437712/) (SAMN35437712) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.92); depth below 5× (1.6×) |  |
| [NS.1725.004.UDP0144_i7---UDP0144_i5.TUK2012-2-4212-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437714/) (SAMN35437714) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.91); depth below 5× (1.7×) |  |
| [NS.1725.004.UDP0146_i7---UDP0146_i5.TTUK2012-3-216-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437716/) (SAMN35437716) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.92); depth below 5× (1.2×) | [DEC4](decisions.md#dec4) |
| [NS.1725.004.UDP0148_i7---UDP0148_i5.TUK2012-3-414-3](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437718/) (SAMN35437718) | New Jersey (Tuckerton) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.91); depth below 5× (1.8×) |  |

<details>
<summary>Samples in the default cohort (126)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [ALD2019-11](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437244/) (SAMN35437244) | Atlantic Canada | pass |
| [ALD2019-13](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437246/) (SAMN35437246) | Atlantic Canada | pass |
| [ALD2019-15](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437248/) (SAMN35437248) | Atlantic Canada | pass |
| [ALD2019-16](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437249/) (SAMN35437249) | Atlantic Canada | pass |
| [ALD2019-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437253/) (SAMN35437253) | Atlantic Canada | pass |
| [ALD2019-24](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437257/) (SAMN35437257) | Atlantic Canada | pass |
| [ALD2019-31](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437265/) (SAMN35437265) | Atlantic Canada | pass |
| [ALD2019-34](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437268/) (SAMN35437268) | Atlantic Canada | pass |
| [ALD2019-45](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437280/) (SAMN35437280) | Atlantic Canada | pass |
| [ALD2019-46](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437281/) (SAMN35437281) | Atlantic Canada | pass |
| [ALD2019-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437283/) (SAMN35437283) | Atlantic Canada | pass |
| [ARN2019_15](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437292/) (SAMN35437292) | Atlantic Canada | pass |
| [ARN2019_17](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437294/) (SAMN35437294) | Atlantic Canada | pass |
| [ARN2019_24](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437302/) (SAMN35437302) | Atlantic Canada | pass |
| [ARN2019_25](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437303/) (SAMN35437303) | Atlantic Canada | pass |
| [ARN2019_28](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437306/) (SAMN35437306) | Atlantic Canada | pass |
| [ARN2019_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437308/) (SAMN35437308) | Atlantic Canada | pass |
| [ARN2019_40](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437320/) (SAMN35437320) | Atlantic Canada | pass |
| [ARN2019_42](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437322/) (SAMN35437322) | Atlantic Canada | pass |
| [ARN2019_43](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437323/) (SAMN35437323) | Atlantic Canada | pass |
| [ARN2019_44](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437324/) (SAMN35437324) | Atlantic Canada | pass |
| [BHN2019_26](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437350/) (SAMN35437350) | Atlantic Canada | pass |
| [BHN2019_6](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437360/) (SAMN35437360) | Atlantic Canada | pass |
| [BTN2019_12](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437367/) (SAMN35437367) | Atlantic Canada | pass |
| [BTN2019_13](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437368/) (SAMN35437368) | Atlantic Canada | pass |
| [BTN2019_14](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437369/) (SAMN35437369) | Atlantic Canada | pass |
| [BTN2019_19](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437374/) (SAMN35437374) | Atlantic Canada | pass |
| [BTN2019_20](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437376/) (SAMN35437376) | Atlantic Canada | pass |
| [BTN2019_24](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437380/) (SAMN35437380) | Atlantic Canada | pass |
| [BTN2019_26](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437382/) (SAMN35437382) | Atlantic Canada | pass |
| [BTN2019_27](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437383/) (SAMN35437383) | Atlantic Canada | pass |
| [BTN2019_31](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437388/) (SAMN35437388) | Atlantic Canada | pass |
| [BTN2019_32](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437389/) (SAMN35437389) | Atlantic Canada | pass |
| [BTN2019_37](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437394/) (SAMN35437394) | Atlantic Canada | pass |
| [BTN2019_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437405/) (SAMN35437405) | Atlantic Canada | pass |
| [BVA2019-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437410/) (SAMN35437410) | Atlantic Canada | pass |
| [BVA2019-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437421/) (SAMN35437421) | Atlantic Canada | pass |
| [BVA2019-24](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437426/) (SAMN35437426) | Atlantic Canada | pass |
| [BVA2019-39](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437442/) (SAMN35437442) | Atlantic Canada | pass |
| [BVA2019-45](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437449/) (SAMN35437449) | Atlantic Canada | pass |
| [BVA2019-5](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437451/) (SAMN35437451) | Atlantic Canada | pass with notes |
| [BVA2019-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437452/) (SAMN35437452) | Atlantic Canada | pass |
| [BVA2019-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437453/) (SAMN35437453) | Atlantic Canada | pass |
| [BVA2019-8](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437454/) (SAMN35437454) | Atlantic Canada | pass |
| [CBS2019_39](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437486/) (SAMN35437486) | Atlantic Canada | pass |
| [CBS2019_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437487/) (SAMN35437487) | Atlantic Canada | pass |
| [CBS2019_42](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437490/) (SAMN35437490) | Atlantic Canada | pass |
| [CTR2019-28](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437562/) (SAMN35437562) | Atlantic Canada | pass |
| [CTR2019-31](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437566/) (SAMN35437566) | Atlantic Canada | pass |
| [CTR2019-33](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437568/) (SAMN35437568) | Atlantic Canada | pass |
| [CTR2019-35](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437570/) (SAMN35437570) | Atlantic Canada | pass |
| [CTR2019-4](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437575/) (SAMN35437575) | Atlantic Canada | pass |
| [CTR2019-40](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437576/) (SAMN35437576) | Atlantic Canada | pass |
| [CTR2019-43](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437579/) (SAMN35437579) | Atlantic Canada | pass |
| [CTR2019-8](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437586/) (SAMN35437586) | Atlantic Canada | pass |
| [CTR2019-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437587/) (SAMN35437587) | Atlantic Canada | pass |
| [GBA2019_17](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437595/) (SAMN35437595) | Atlantic Canada | pass |
| [GBA2019_18](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437596/) (SAMN35437596) | Atlantic Canada | pass |
| [GBA2019_26](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437605/) (SAMN35437605) | Atlantic Canada | pass |
| [GBA2019_30](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437610/) (SAMN35437610) | Atlantic Canada | pass |
| [GBA2019_32](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437612/) (SAMN35437612) | Atlantic Canada | pass |
| [GBA2019_35](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437615/) (SAMN35437615) | Atlantic Canada | pass |
| [GBA2019_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437619/) (SAMN35437619) | Atlantic Canada | pass |
| [GBA2019_9](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437623/) (SAMN35437623) | Atlantic Canada | pass |
| [LWP2019-13](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437628/) (SAMN35437628) | Atlantic Canada | pass |
| [LWP2019-18](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437633/) (SAMN35437633) | Atlantic Canada | pass |
| [LWP2019-26](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437639/) (SAMN35437639) | Atlantic Canada | pass |
| [LWP2019-29](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437642/) (SAMN35437642) | Atlantic Canada | pass |
| [LWP2019-35](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437649/) (SAMN35437649) | Atlantic Canada | pass |
| [LWP2019-36](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437650/) (SAMN35437650) | Atlantic Canada | pass |
| [LWP2019-39](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437653/) (SAMN35437653) | Atlantic Canada | pass |
| [LWP2019-44](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437659/) (SAMN35437659) | Atlantic Canada | pass |
| [LWP2019-46](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437661/) (SAMN35437661) | Atlantic Canada | pass |
| [LWP2019-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437664/) (SAMN35437664) | Atlantic Canada | pass |
| [PDC2019-11](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437724/) (SAMN35437724) | Atlantic Canada | pass |
| [PDC2019-14](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437727/) (SAMN35437727) | Atlantic Canada | pass |
| [PDC2019-38](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437754/) (SAMN35437754) | Atlantic Canada | pass |
| [PICU2019_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437772/) (SAMN35437772) | Atlantic Canada | pass |
| [PICU2019_15](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437777/) (SAMN35437777) | Atlantic Canada | pass |
| [PICU2019_7](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437785/) (SAMN35437785) | Atlantic Canada | pass |
| [PICU2019_9](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437787/) (SAMN35437787) | Atlantic Canada | pass |
| [PLC2019_30](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437810/) (SAMN35437810) | Atlantic Canada | pass |
| [PLC2019_31](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437811/) (SAMN35437811) | Atlantic Canada | pass |
| [PLC2019_34](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437814/) (SAMN35437814) | Atlantic Canada | pass |
| [PLC2019_37](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437817/) (SAMN35437817) | Atlantic Canada | pass |
| [PLC2019_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437828/) (SAMN35437828) | Atlantic Canada | pass |
| [PLC2019_6](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437829/) (SAMN35437829) | Atlantic Canada | pass |
| [RKHM2019_16](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437853/) (SAMN35437853) | Atlantic Canada | pass |
| [RKHM2019_17](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437854/) (SAMN35437854) | Atlantic Canada | pass |
| [RKHM2019_25](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437863/) (SAMN35437863) | Atlantic Canada | pass |
| [RKHM2019_7](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437868/) (SAMN35437868) | Atlantic Canada | pass |
| [RKHU2019_17](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437879/) (SAMN35437879) | Atlantic Canada | pass with notes |
| [RKHU2019_20](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437883/) (SAMN35437883) | Atlantic Canada | pass |
| [RODM2019_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437894/) (SAMN35437894) | Atlantic Canada | pass |
| [RODM2019_6](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437897/) (SAMN35437897) | Atlantic Canada | pass |
| [RODU2019_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437899/) (SAMN35437899) | Atlantic Canada | pass |
| [RODU2019_13](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437903/) (SAMN35437903) | Atlantic Canada | pass |
| [RODU2019_14](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437904/) (SAMN35437904) | Atlantic Canada | pass |
| [RODU2019_16](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437906/) (SAMN35437906) | Atlantic Canada | pass |
| [RODU2019_18](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437908/) (SAMN35437908) | Atlantic Canada | pass |
| [RODU2019_28](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437919/) (SAMN35437919) | Atlantic Canada | pass |
| [RODU2019_29](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437920/) (SAMN35437920) | Atlantic Canada | pass |
| [RODU2019_30](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437922/) (SAMN35437922) | Atlantic Canada | pass |
| [RODU2019_32](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437924/) (SAMN35437924) | Atlantic Canada | pass |
| [STE2019-10](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437933/) (SAMN35437933) | Atlantic Canada | pass |
| [STE2019-12](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437935/) (SAMN35437935) | Atlantic Canada | pass |
| [STE2019-24](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437948/) (SAMN35437948) | Atlantic Canada | pass |
| [STE2019-26](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437950/) (SAMN35437950) | Atlantic Canada | pass |
| [STE2019-28](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437952/) (SAMN35437952) | Atlantic Canada | pass |
| [STE2019-30](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437955/) (SAMN35437955) | Atlantic Canada | pass |
| [STE2019-31](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437956/) (SAMN35437956) | Atlantic Canada | pass |
| [STE2019-4](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437965/) (SAMN35437965) | Atlantic Canada | pass |
| [STE2019-45](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437971/) (SAMN35437971) | Atlantic Canada | pass |
| [VALF2019_17](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437985/) (SAMN35437985) | Atlantic Canada | pass |
| [VALF2019_9](https://www.ncbi.nlm.nih.gov/biosample/SAMN35437999/) (SAMN35437999) | Atlantic Canada | pass |
| [VALM2019_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN35438000/) (SAMN35438000) | Atlantic Canada | pass |
| [VALM2019_13](https://www.ncbi.nlm.nih.gov/biosample/SAMN35438003/) (SAMN35438003) | Atlantic Canada | pass |
| [VALM2019_8](https://www.ncbi.nlm.nih.gov/biosample/SAMN35438019/) (SAMN35438019) | Atlantic Canada | pass |
| [WHI2019_12](https://www.ncbi.nlm.nih.gov/biosample/SAMN35438024/) (SAMN35438024) | Atlantic Canada | pass |
| [WHI2019_13](https://www.ncbi.nlm.nih.gov/biosample/SAMN35438025/) (SAMN35438025) | Atlantic Canada | pass |
| [WHI2019_14](https://www.ncbi.nlm.nih.gov/biosample/SAMN35438026/) (SAMN35438026) | Atlantic Canada | pass |
| [WHI2019_20](https://www.ncbi.nlm.nih.gov/biosample/SAMN35438033/) (SAMN35438033) | Atlantic Canada | pass |
| [WHI2019_23](https://www.ncbi.nlm.nih.gov/biosample/SAMN35438036/) (SAMN35438036) | Atlantic Canada | pass |
| [WHI2019_27](https://www.ncbi.nlm.nih.gov/biosample/SAMN35438040/) (SAMN35438040) | Atlantic Canada | pass |
| [WHI2019_28](https://www.ncbi.nlm.nih.gov/biosample/SAMN35438041/) (SAMN35438041) | Atlantic Canada | pass |
| [WHI2019_9](https://www.ncbi.nlm.nih.gov/biosample/SAMN35438050/) (SAMN35438050) | Atlantic Canada | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 124 pass · 2 pass with notes · 2 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **124 of 126** samples in the default cohort.

**BVA2019-5** (SAMN35437451) · pass with notes · in the default cohort  
DNA quality note: allele-balance tails the highest among fish of similar depth, with heterozygosity, F and kinship ordinary

**RKHM2019_21** (SAMN35437859) · pass with concern · outside the cohort  
flag: DNA quality concern (unbalanced heterozygotes and raised sharing with every partner). Check read-level other-allele fractions at homozygous sites against same-site controls

**RKHU2019_17** (SAMN35437879) · pass with notes · in the default cohort  
DNA quality note: low-level other-allele reads at homozygous sites, with genotypes, heterozygosity and kinship ordinary

**WHI2019_24** (SAMN35438037) · pass with concern · outside the cohort  
flag: DNA quality concern (unbalanced heterozygotes and raised sharing with every partner). Check read-level other-allele fractions at homozygous sites against same-site controls

## Sampling locations

![Sampling sites of the source study: 19 Atlantic Canada sites fished in 2019 and Tuckerton, New Jersey, where larvae were caught in 2012; points are site coordinates from the study table.](figures/map.png)

Sampling sites of the source study: 19 Atlantic Canada sites fished in 2019 and Tuckerton, New Jersey, where larvae were caught in 2012; points are site coordinates from the study table.

Marker size shows the number of samples at a site.

## Population structure

![PC1 (1.3%) orders the Atlantic Canada fish from Nova Scotia and New Brunswick through western and northeastern to southeastern Newfoundland, the regional pattern the study reported; PC2 is driven by one fish (GBA2019_9). Tuckerton larvae and failed fish are not shown.](figures/pca.png)

PC1 (1.3%) orders the Atlantic Canada fish from Nova Scotia and New Brunswick through western and northeastern to southeastern Newfoundland, the regional pattern the study reported; PC2 is driven by one fish (GBA2019_9). Tuckerton larvae and failed fish are not shown.

126 fitted, 0 projected, 24 not in the PCA. 37,868 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Three fish with excess, allele-imbalanced heterozygosity (negative F at ordinary depth) fail by judgement and two with a smaller version pass with concern; every other fish sits in one band. Tuckerton larvae have almost no filtered calls.](figures/heterozygosity.png)

Three fish with excess, allele-imbalanced heterozygosity (negative F at ordinary depth) fail by judgement and two with a smaller version pass with concern; every other fish sits in one band. Tuckerton larvae have almost no filtered calls.

141 of 150 samples have filtered estimates.

## Depth and missingness

![All 17 Tuckerton larvae and two Atlantic Canada fish fall below 5x depth; the larvae also exceed 0.5 missingness and map only 31-40% of reads.](figures/qc.png)

All 17 Tuckerton larvae and two Atlantic Canada fish fall below 5x depth; the larvae also exceed 0.5 missingness and map only 31-40% of reads.

150 of 150 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### Atlantic Canada

133 samples. One connected population with internal structure. P2 found four regional k-means clusters (NSNB, NWNL, NENL, SENL) whose genome-wide differentiation is low (mean pairwise FST 3.2e-3; genome-wide PC1 and PC2 explain 0.64% and 0.23%), with differentiation concentrated in a few genomic regions (chromosome 10 most prominent) and individuals assigned away from their site's majority cluster at nine sites [P2:Results] [P2:Table S2]; cunner have a three-week pelagic egg and larval stage [P2:Discussion]. In the report PCA (126 fitted fish, 37868 sites) PC1 (1.3%) orders the regions NSNB, NWNL, NENL, SENL as a gradient, with NWNL and NENL overlapping and southeastern Newfoundland at the far end; PC2-PC4 (about 0.9% each) show no regional split. No evidence of independent demographic histories, so the four regional clusters are kept as internal structure (shown as collection groups), not separate populations (calls.md). Membership is by sampling site; P2 assigned individuals to clusters, which are not available per fish.

### New Jersey (Tuckerton)

17 samples. The Tuckerton, New Jersey larvae, analysed as a separate NJ population in P2, which separated them from all Atlantic Canada fish on PC1 of its 805-fish PCA (5.70%) and reported elevated genome-wide FST against every Canadian cluster [P2:Results]. Here their genotype calls are too sparse to test (about 9% of panel sites called, at 1-2x depth, with 31-40% of reads mapped), so the grouping rests on P2 alone; the low mapping rate is unexplained (calls.md).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
