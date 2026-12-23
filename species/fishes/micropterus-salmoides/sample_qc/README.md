# *Micropterus salmoides* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance](provenance.json)

**No default cohort.** None of the 150 samples is a wild or possibly wild sample that passes QC. **124 of 150** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample QC](../sample_qc.tsv) · [Cohort membership](../unrelated.tsv) · [Populations](../populations.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **150** |  |
| Individual WGS of this species | **149** | −1 pools, non-WGS or other species |
| Pass QC | **124** | −25 failed QC |
| Wild or possibly wild | **0** | −124 captive, bred line or unknown |
| Eligible for selection | **0** |  |
| Default cohort | **0** |  |
| Strict subset (also `dna_quality = pass`) | **0** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Taiwan-route lineage (TWL, TL, LM, LM-D) | 69 | 62 | 0 | 0 | 0 |
| Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | 64 | 46 | 0 | 0 | 0 |
| Recent US-introduced stocks (WL, AL, PL) | 16 | 16 | 0 | 0 | 0 |
| *Unassigned* | 1 | 0 | 0 | 0 | 0 |

For the default cohort, select rows with `in_set = yes` in [unrelated.tsv](../unrelated.tsv). Join tables on `sample_id`.

<details>
<summary>150 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [F1](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286786/) (SAMN37286786) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [F10](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286795/) (SAMN37286795) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [F11](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286796/) (SAMN37286796) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [F15](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286800/) (SAMN37286800) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [F18](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286803/) (SAMN37286803) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [F20](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286805/) (SAMN37286805) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [F21](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286806/) (SAMN37286806) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [F22](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286807/) (SAMN37286807) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [F24](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286809/) (SAMN37286809) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [F25](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286810/) (SAMN37286810) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8), [DEC11](decisions.md#dec11) |
| [F26](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286811/) (SAMN37286811) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [F3](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286788/) (SAMN37286788) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **DNA quality** | flag: DNA quality concern (allele-balance distortion and excess other-allele reads at homozygous sites relative to its population). Check reads at its heterozygous and homozygous sites for a second haplotype source with a read-level mixture test against population peers | [DEC8](decisions.md#dec8), [DEC10](decisions.md#dec10) |
| [F5](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286790/) (SAMN37286790) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [JDF_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572937/) (SAMN29572937) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286786 | [DEC8](decisions.md#dec8) |
| [JDF_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572946/) (SAMN29572946) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [JDF_13](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572949/) (SAMN29572949) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286727 | [DEC8](decisions.md#dec8) |
| [JDF_18](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572954/) (SAMN29572954) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286788 | [DEC8](decisions.md#dec8), [DEC10](decisions.md#dec10) |
| [JDF_19](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572955/) (SAMN29572955) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [JDF_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572938/) (SAMN29572938) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [JDF_21](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572957/) (SAMN29572957) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286733 | [DEC8](decisions.md#dec8), [DEC11](decisions.md#dec11) |
| [JDF_23](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572959/) (SAMN29572959) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [JDF_24](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572960/) (SAMN29572960) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286735 | [DEC8](decisions.md#dec8) |
| [JDF_25](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572961/) (SAMN29572961) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [JDF_29](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572965/) (SAMN29572965) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [JDF_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572939/) (SAMN29572939) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC12](decisions.md#dec12) |
| [JDF_6](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572942/) (SAMN29572942) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286740 | [DEC8](decisions.md#dec8) |
| [JDF_9](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572945/) (SAMN29572945) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [M10](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286733/) (SAMN37286733) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8), [DEC11](decisions.md#dec11) |
| [M12](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286735/) (SAMN37286735) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [M17](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286740/) (SAMN37286740) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [M18](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286741/) (SAMN37286741) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [M22](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286745/) (SAMN37286745) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | QC fail: widespread allele-balance distortion consistent with DNA from a second fish | [DEC9](decisions.md#dec9), [DEC15](decisions.md#dec15) |
| [M24](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286747/) (SAMN37286747) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC15](decisions.md#dec15) |
| [M27](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286750/) (SAMN37286750) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [M3](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286726/) (SAMN37286726) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [M33](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286756/) (SAMN37286756) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [M34](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286757/) (SAMN37286757) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [M4](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286727/) (SAMN37286727) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [NB1](https://www.ncbi.nlm.nih.gov/biosample/SAMN29761943/) (SAMN29761943) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [NB5](https://www.ncbi.nlm.nih.gov/biosample/SAMN29761947/) (SAMN29761947) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [NB6](https://www.ncbi.nlm.nih.gov/biosample/SAMN29761948/) (SAMN29761948) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [YL_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572967/) (SAMN29572967) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **DNA quality** | flag: DNA quality concern (allele-balance distortion and excess other-allele reads at homozygous sites relative to its population). Check reads at its heterozygous and homozygous sites for a second haplotype source with a read-level mixture test against population peers | [DEC10](decisions.md#dec10) |
| [YL_11](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572977/) (SAMN29572977) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [YL_15](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572981/) (SAMN29572981) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [YL_16](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572982/) (SAMN29572982) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286803 | [DEC8](decisions.md#dec8) |
| [YL_18](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572984/) (SAMN29572984) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286805 | [DEC8](decisions.md#dec8) |
| [YL_19](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572985/) (SAMN29572985) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [YL_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572968/) (SAMN29572968) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286796 | [DEC8](decisions.md#dec8) |
| [YL_20](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572986/) (SAMN29572986) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286750 | [DEC8](decisions.md#dec8) |
| [YL_21](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572987/) (SAMN29572987) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [YL_22](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572988/) (SAMN29572988) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286806 | [DEC8](decisions.md#dec8) |
| [YL_23](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572989/) (SAMN29572989) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286807 | [DEC8](decisions.md#dec8) |
| [YL_25](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572991/) (SAMN29572991) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [YL_26](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572992/) (SAMN29572992) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [YL_28](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572994/) (SAMN29572994) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286810 | [DEC8](decisions.md#dec8), [DEC11](decisions.md#dec11) |
| [YL_29](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572995/) (SAMN29572995) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286811 | [DEC8](decisions.md#dec8) |
| [YL_6](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572972/) (SAMN29572972) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286756 | [DEC8](decisions.md#dec8) |
| [YL_8](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572974/) (SAMN29572974) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286757 | [DEC8](decisions.md#dec8) |
| [YL_9](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572975/) (SAMN29572975) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **QC failure** | duplicate of SAMN37286800 | [DEC8](decisions.md#dec8) |
| [ZL1f4-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN40411468/) (SAMN40411468) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [ZL1f4-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN40411469/) (SAMN40411469) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [ZL1f4-5](https://www.ncbi.nlm.nih.gov/biosample/SAMN40411472/) (SAMN40411472) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [ZL1f4-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN40411473/) (SAMN40411473) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [ZL1f4-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN40411476/) (SAMN40411476) | Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4) | **Sample type** | type bred line |  |
| [AL-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN40411484/) (SAMN40411484) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [AL-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN40411486/) (SAMN40411486) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [PL-10](https://www.ncbi.nlm.nih.gov/biosample/SAMN40411497/) (SAMN40411497) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [PL-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN40411493/) (SAMN40411493) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [PL-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN40411494/) (SAMN40411494) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [PL-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN40411496/) (SAMN40411496) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [WL_12](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573068/) (SAMN29573068) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [WL_14](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573070/) (SAMN29573070) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [WL_15](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573071/) (SAMN29573071) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [WL_18](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573074/) (SAMN29573074) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [WL_20](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573076/) (SAMN29573076) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [WL_23](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573079/) (SAMN29573079) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [WL_24](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573080/) (SAMN29573080) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [WL_29](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573085/) (SAMN29573085) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line | [DEC12](decisions.md#dec12) |
| [WL_4](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573060/) (SAMN29573060) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [WL_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573061/) (SAMN29573061) | Recent US-introduced stocks (WL, AL, PL) | **Sample type** | type bred line |  |
| [F29](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286814/) (SAMN37286814) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [F31](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286816/) (SAMN37286816) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [F33](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286818/) (SAMN37286818) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [F34](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286819/) (SAMN37286819) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **DNA quality** | flag: DNA quality concern (allele-balance distortion and excess other-allele reads at homozygous sites relative to its population). Check reads at its heterozygous and homozygous sites for a second haplotype source with a read-level mixture test against population peers | [DEC10](decisions.md#dec10) |
| [F36](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286821/) (SAMN37286821) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [F37](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286822/) (SAMN37286822) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line | [DEC8](decisions.md#dec8), [DEC11](decisions.md#dec11) |
| [F38](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286823/) (SAMN37286823) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **DNA quality** | flag: DNA quality concern (allele-balance distortion and excess other-allele reads at homozygous sites relative to its population). Check reads at its heterozygous and homozygous sites for a second haplotype source with a read-level mixture test against population peers | [DEC10](decisions.md#dec10) |
| [F39](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286824/) (SAMN37286824) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line | [DEC11](decisions.md#dec11) |
| [F40](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286825/) (SAMN37286825) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [F45](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286830/) (SAMN37286830) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [F49](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286834/) (SAMN37286834) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [F50](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286835/) (SAMN37286835) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [F56](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286841/) (SAMN37286841) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [LM-D11](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584293/) (SAMN39584293) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) | [DEC12](decisions.md#dec12) |
| [LM-D13](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584295/) (SAMN39584295) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM-D15](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584297/) (SAMN39584297) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM-D19](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584301/) (SAMN39584301) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM-D20](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584302/) (SAMN39584302) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM-D21](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584303/) (SAMN39584303) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM-D22](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584304/) (SAMN39584304) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM-D24](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584306/) (SAMN39584306) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM-D25](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584307/) (SAMN39584307) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM-D32](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584314/) (SAMN39584314) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM-D33](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584315/) (SAMN39584315) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM-D4](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584286/) (SAMN39584286) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM-D49](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584321/) (SAMN39584321) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM-D5](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584287/) (SAMN39584287) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM-D6](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584288/) (SAMN39584288) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) | [DEC12](decisions.md#dec12) |
| [LM-D7](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584289/) (SAMN39584289) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM-D8](https://www.ncbi.nlm.nih.gov/biosample/SAMN39584290/) (SAMN39584290) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM18](https://www.ncbi.nlm.nih.gov/biosample/SAMN20310102/) (SAMN20310102) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM292](https://www.ncbi.nlm.nih.gov/biosample/SAMN20310227/) (SAMN20310227) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [LM336](https://www.ncbi.nlm.nih.gov/biosample/SAMN20310276/) (SAMN20310276) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line (possible) |  |
| [M36](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286759/) (SAMN37286759) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line | [DEC11](decisions.md#dec11) |
| [M38](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286761/) (SAMN37286761) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [M39](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286762/) (SAMN37286762) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [M40](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286763/) (SAMN37286763) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [M41](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286764/) (SAMN37286764) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [M43](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286766/) (SAMN37286766) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [M44](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286767/) (SAMN37286767) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [M45](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286768/) (SAMN37286768) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [M46](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286769/) (SAMN37286769) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [M50](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286773/) (SAMN37286773) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [M52](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286775/) (SAMN37286775) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [M53](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286776/) (SAMN37286776) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line | [DEC11](decisions.md#dec11) |
| [M57](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286780/) (SAMN37286780) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [M62](https://www.ncbi.nlm.nih.gov/biosample/SAMN37286785/) (SAMN37286785) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [TL_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN29572997/) (SAMN29572997) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TL_11](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573007/) (SAMN29573007) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TL_19](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573015/) (SAMN29573015) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **QC failure** | duplicate of SAMN37286822 | [DEC8](decisions.md#dec8), [DEC11](decisions.md#dec11) |
| [TL_27](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573023/) (SAMN29573023) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TL_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573001/) (SAMN29573001) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **QC failure** | duplicate of SAMN37286763 | [DEC8](decisions.md#dec8) |
| [TL_7](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573003/) (SAMN29573003) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **QC failure** | duplicate of SAMN37286764 | [DEC8](decisions.md#dec8) |
| [TL_8](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573004/) (SAMN29573004) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TL_9](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573005/) (SAMN29573005) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **QC failure** | duplicate of SAMN37286766 | [DEC8](decisions.md#dec8) |
| [TWL_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573036/) (SAMN29573036) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **QC failure** | duplicate of SAMN37286768 | [DEC8](decisions.md#dec8) |
| [TWL_13](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573039/) (SAMN29573039) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TWL_14](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573040/) (SAMN29573040) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TWL_15](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573041/) (SAMN29573041) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TWL_16](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573042/) (SAMN29573042) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **QC failure** | duplicate of SAMN37286773 | [DEC8](decisions.md#dec8) |
| [TWL_19](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573045/) (SAMN29573045) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TWL_20](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573046/) (SAMN29573046) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TWL_22](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573048/) (SAMN29573048) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TWL_25](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573051/) (SAMN29573051) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TWL_27](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573053/) (SAMN29573053) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TWL_28](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573054/) (SAMN29573054) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TWL_29](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573055/) (SAMN29573055) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TWL_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573029/) (SAMN29573029) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **Sample type** | type bred line |  |
| [TWL_9](https://www.ncbi.nlm.nih.gov/biosample/SAMN29573035/) (SAMN29573035) | Taiwan-route lineage (TWL, TL, LM, LM-D) | **QC failure** | duplicate of SAMN37286785 | [DEC8](decisions.md#dec8) |
| [Female pool](https://www.ncbi.nlm.nih.gov/biosample/SAMN23555494/) (SAMN23555494) | — | **QC failure** | pool-seq | [DEC7](decisions.md#dec7) |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 110 pass · 10 pass with notes · 4 pass with concern.

**F25** (SAMN37286810) · pass with notes · outside the cohort  
DNA quality note: allele-balance tails and other-allele reads at homozygous sites moderately above its population, as in neighbouring libraries of the same sequencing batch

**F3** (SAMN37286788) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance distortion and excess other-allele reads at homozygous sites relative to its population). Check reads at its heterozygous and homozygous sites for a second haplotype source with a read-level mixture test against population peers

**F34** (SAMN37286819) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance distortion and excess other-allele reads at homozygous sites relative to its population). Check reads at its heterozygous and homozygous sites for a second haplotype source with a read-level mixture test against population peers

**F37** (SAMN37286822) · pass with notes · outside the cohort  
DNA quality note: allele-balance tails and other-allele reads at homozygous sites moderately above its population, as in neighbouring libraries of the same sequencing batch

**F38** (SAMN37286823) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance distortion and excess other-allele reads at homozygous sites relative to its population). Check reads at its heterozygous and homozygous sites for a second haplotype source with a read-level mixture test against population peers

**F39** (SAMN37286824) · pass with notes · outside the cohort  
DNA quality note: allele-balance tails and other-allele reads at homozygous sites moderately above its population, as in neighbouring libraries of the same sequencing batch

**JDF_3** (SAMN29572939) · pass with notes · outside the cohort  
DNA quality note: low heterozygosity for its population concentrated on some chromosomes (long homozygous tracts) at ordinary depth, consistent with inbreeding, not allele dropout

**LM-D11** (SAMN39584293) · pass with notes · outside the cohort  
DNA quality note: low heterozygosity for its population concentrated on some chromosomes (long homozygous tracts) at ordinary depth, consistent with inbreeding, not allele dropout

**LM-D6** (SAMN39584288) · pass with notes · outside the cohort  
DNA quality note: low heterozygosity for its population concentrated on some chromosomes (long homozygous tracts) at ordinary depth, consistent with inbreeding, not allele dropout

**M10** (SAMN37286733) · pass with notes · outside the cohort  
DNA quality note: allele-balance tails and other-allele reads at homozygous sites moderately above its population, as in neighbouring libraries of the same sequencing batch

**M36** (SAMN37286759) · pass with notes · outside the cohort  
DNA quality note: allele-balance tails and other-allele reads at homozygous sites moderately above its population, as in neighbouring libraries of the same sequencing batch

**M53** (SAMN37286776) · pass with notes · outside the cohort  
DNA quality note: allele-balance tails and other-allele reads at homozygous sites moderately above its population, as in neighbouring libraries of the same sequencing batch

**WL_29** (SAMN29573085) · pass with notes · outside the cohort  
DNA quality note: low heterozygosity for its population concentrated on some chromosomes (long homozygous tracts) at ordinary depth, consistent with inbreeding, not allele dropout

**YL_1** (SAMN29572967) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance distortion and excess other-allele reads at homozygous sites relative to its population). Check reads at its heterozygous and homozygous sites for a second haplotype source with a read-level mixture test against population peers

## Population structure

![Report PCA of the QC-passing fish (all bred lines): PC1 separates the Taiwan-route farmed lineage (TWL, TL and the Fujian fish) from the Guangdong-Zhejiang selected lines, and PC2 sets apart the recently imported US stocks (WL, AL, PL); hollow points are projected first-degree relatives.](figures/pca.png)

Report PCA of the QC-passing fish (all bred lines): PC1 separates the Taiwan-route farmed lineage (TWL, TL and the Fujian fish) from the Guangdong-Zhejiang selected lines, and PC2 sets apart the recently imported US stocks (WL, AL, PL); hollow points are projected first-degree relatives.

115 fitted, 5 projected, 30 not in the PCA. 30,879 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles](pca/pca_cohort.tsv) · [Scores](pca/pca.tsv) · [Axes](pca/pca_axes.tsv)

## Heterozygosity

![Filtered F against median genotype depth: the recent US imports are more heterozygous than the cohort frequencies predict (negative F), the farmed lines less; the four highest-F fish carry long homozygous tracts (inbreeding), not low depth.](figures/heterozygosity.png)

Filtered F against median genotype depth: the recent US imports are more heterozygous than the cohort frequencies predict (negative F), the farmed lines less; the four highest-F fish carry long homozygous tracts (inbreeding), not low depth.

149 of 150 samples have filtered estimates. Pipeline F is available for 149 of them.

## Kinship

![Filtered KING against IBS0: the 24 points at KING 0.5 are the same runs deposited twice (PRJNA856472 and PRJNA1012887); a WL full-sib family and two other first-degree pairs sit near 0.25; no wild fish exists, so nobody is left out of a default subset.](figures/relatedness.png)

Filtered KING against IBS0: the 24 points at KING 0.5 are the same runs deposited twice (PRJNA856472 and PRJNA1012887); a WL full-sib family and two other first-degree pairs sit near 0.25; no wild fish exists, so nobody is left out of a default subset.

11026 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[11026 of 11026 possible pairs](kinship.tsv) among 149 samples were measured. [Reviewed pairs](pairs.tsv) records the decisions.

## Populations

### Taiwan-route lineage (TWL, TL, LM, LM-D)

69 samples. P1 found the Taiwan (TWL) and common (TL) breeding populations 'clustered together with small genetic distances' [P1:Results]; in the report PCA they share the positive end of PC1 with the Taiwan-strain larvae (LM-D, record strain Taiwan) and the Dongjing farmed fish (LM), all within PC1 +0.00 to +0.11, apart from the JDF-YL and recent-introduction groups. Internal structure: TL spreads toward the JDF-YL group on PC1; LM and LM-D come from other farms and years (no documented link to P1's suppliers). Membership of PRJNA1012887 copies follows their identical P1 records.

### Guangdong-Zhejiang selected lineage (JDF, YL, NB, ZL1f4)

64 samples. P1: 'the JDF and YL populations (except for six individuals) and the TL and TWL populations were closely related' [P1:Discussion]; the Youlu No.3 variety (NB, P5) and the Zhejiang Black Bass No.1 line (ZL1f4, P4) fall in the same PCA cluster (PC1 -0.10 to -0.07, PC2 +0.06 to +0.11) as JDF and most YL fish. Several YL fish lie toward the Taiwan-route group (PC1 up to +0.02), as P1 noted. ZL1f4 founders came from a Zhejiang reservoir population (P4): its inclusion rests on the genetic clustering, not on a documented common origin. SAMN37286745 (M22) is assigned by its P1 record (YL) although it fails QC.

### Recent US-introduced stocks (WL, AL, PL)

16 samples. Stocks introduced from the USA recently: WL and AL both come from Anhui Zhanglin (P1, P4), whose founders P6 dates to 2016, and PL is another US import (P4). P1 reports WL as the most diverse and most differentiated population (Fst 0.20-0.24 against the farmed lines) [P1:Results]; P4 reports higher diversity in AL and PL than in ZL1f4. In the report PCA all three sit at negative PC1 and negative PC2, apart from the farmed lineages; PL lies between AL/WL and the others on PC2, so the group has internal structure (two separate imports).

## Evidence and history

[Current decisions](decisions.md) · [Decision log](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
