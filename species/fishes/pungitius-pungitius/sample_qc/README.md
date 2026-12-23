# *Pungitius pungitius* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**141 of 150** samples in the default cohort across 8 populations. **149 of 150** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **150** |  |
| Individual WGS of this species | **150** |  |
| Pass QC | **149** | −1 failed QC |
| Wild or possibly wild | **145** | −4 captive, bred line or unknown |
| Eligible for selection | **144** | −1 withheld (see below) |
| Default cohort | **141** | −3 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **138** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Western European lineage (WL) | 25 | 25 | 25 | 24 | 24 |
| Baltic and Skagerrak admixture zone (WL x EL) | 46 | 46 | 42 | 42 | 41 |
| Eastern European lineage (EL) | 61 | 61 | 61 | 58 | 56 |
| Japan, Hokkaido | 5 | 5 | 5 | 5 | 5 |
| Lena River, Siberia | 3 | 3 | 3 | 3 | 3 |
| Alaska, Hawks Lane | 6 | 6 | 6 | 6 | 6 |
| Central Canada, Floatingstone Lake | 2 | 2 | 2 | 2 | 2 |
| Eastern Canada, Lac Témiscouata | 1 | 1 | 1 | 1 | 1 |
| *Unassigned* | 1 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Pungitius pungitius TVA16](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112785306/) (SAMEA112785306) | Baltic and Skagerrak admixture zone (WL x EL) | **Sample type** | type captive |  |
| [Pungitius pungitius TVA17](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112785307/) (SAMEA112785307) | Baltic and Skagerrak admixture zone (WL x EL) | **Sample type** | type captive |  |
| [Pungitius pungitius TVA18](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112785308/) (SAMEA112785308) | Baltic and Skagerrak admixture zone (WL x EL) | **Sample type** | type captive |  |
| [Pungitius pungitius TVA25](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112785315/) (SAMEA112785315) | Baltic and Skagerrak admixture zone (WL x EL) | **Sample type** | type captive |  |
| [sam_FIN-UKO-24](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411134/) (SAMEA110411134) | Eastern European lineage (EL) | **DNA quality** | flag: DNA quality concern (possible low-level DNA mixture: excess allele-imbalanced heterozygotes, frequency-dependent other-allele reads at homozygous sites and raised kinship with all lake-mates). Check read-level allele balance and other-allele reads at sites where the FIN-UKO lake-mates are fixed | [DEC10](decisions.md#dec10) |
| [sam_SWE-ABB-446](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411447/) (SAMEA110411447) | Eastern European lineage (EL) | **Relatedness** | Close relative of sam_SWE-ABB-451 (moderate confidence). sam_SWE-ABB-451 was kept | [DEC6](decisions.md#dec6) |
| [sam_SWE-BYN-10](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411488/) (SAMEA110411488) | Eastern European lineage (EL) | **Relatedness** | Close relative of sam_SWE-BYN-1 (moderate confidence). sam_SWE-BYN-1 was kept | [DEC5](decisions.md#dec5) |
| [sam_DEN-NOR-31](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410840/) (SAMEA110410840) | Western European lineage (WL) | **Relatedness** | Close relative of sam_DEN-NOR-6 (moderate confidence). sam_DEN-NOR-6 was kept | [DEC4](decisions.md#dec4) |
| [NOR-UGE-20](https://www.ncbi.nlm.nih.gov/biosample/SAMN16580081/) (SAMN16580081) | — | **QC failure** | duplicate of SAMEA110411303 | [DEC2](decisions.md#dec2) |

<details>
<summary>Samples in the default cohort (141)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [USA-HLA-14](https://www.ncbi.nlm.nih.gov/biosample/SAMN16580097/) (SAMN16580097) | Alaska, Hawks Lane | pass |
| [USA-HLA-17](https://www.ncbi.nlm.nih.gov/biosample/SAMN16580100/) (SAMN16580100) | Alaska, Hawks Lane | pass |
| [sam_USA-HLA-20](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411635/) (SAMEA110411635) | Alaska, Hawks Lane | pass |
| [sam_USA-HLA-3](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411637/) (SAMEA110411637) | Alaska, Hawks Lane | pass |
| [sam_USA-HLA-5](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411639/) (SAMEA110411639) | Alaska, Hawks Lane | pass |
| [sam_USA-HLA-6](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411640/) (SAMEA110411640) | Alaska, Hawks Lane | pass |
| [sam_10-f](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7159516/) (SAMEA7159516) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_16-F](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410910/) (SAMEA110410910) | Baltic and Skagerrak admixture zone (WL x EL) | pass with notes |
| [sam_2-F](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410914/) (SAMEA110410914) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_35-M-1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410923/) (SAMEA110410923) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_7-f](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7159511/) (SAMEA7159511) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_8-f](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7159512/) (SAMEA7159512) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_DEN-RES-16](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410853/) (SAMEA110410853) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_DEN-RES-6](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410866/) (SAMEA110410866) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_EST-PUR-10](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410868/) (SAMEA110410868) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_EST-PUR-17](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410875/) (SAMEA110410875) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_EST-PUR-20](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410878/) (SAMEA110410878) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_FIN-HAM-10](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410886/) (SAMEA110410886) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_FIN-HAM-39](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410898/) (SAMEA110410898) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_FIN-HAM-42](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410900/) (SAMEA110410900) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_FIN-HAM-8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410904/) (SAMEA110410904) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_FIN-KIV-1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410968/) (SAMEA110410968) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_FIN-KIV-14](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410973/) (SAMEA110410973) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_FIN-SEI-10](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411078/) (SAMEA110411078) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_FIN-SEI-23](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411090/) (SAMEA110411090) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_FIN-SEI-3](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411094/) (SAMEA110411094) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_GER-RUE-18](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411185/) (SAMEA110411185) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_GER-RUE-24](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411192/) (SAMEA110411192) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_GER-RUE-25](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411193/) (SAMEA110411193) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_GER-RUE-26](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411194/) (SAMEA110411194) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_GER-RUE-29](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411196/) (SAMEA110411196) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_GER-RUE-30](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411198/) (SAMEA110411198) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_LAT-JAU-10](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411232/) (SAMEA110411232) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_NOR-TYR-347](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110639765/) (SAMEA110639765) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_POL-GDY-10](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411314/) (SAMEA110411314) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_POL-GDY-4](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411328/) (SAMEA110411328) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_SWE-BOL-63](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411479/) (SAMEA110411479) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_SWE-BOL-64](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411480/) (SAMEA110411480) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_SWE-FIS-PP62](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411526/) (SAMEA110411526) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_SWE-FIS-PP66](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411527/) (SAMEA110411527) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_SWE-GOT-1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411530/) (SAMEA110411530) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_SWE-GOT-5](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411544/) (SAMEA110411544) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_SWE-GOT-7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411546/) (SAMEA110411546) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_SWE-LUN-17](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411588/) (SAMEA110411588) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_SWE-LUN-3](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411593/) (SAMEA110411593) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_SWE-LUN-40](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411598/) (SAMEA110411598) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_SWE-LUN-47](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411601/) (SAMEA110411601) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_SWE-LUN-49](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411602/) (SAMEA110411602) | Baltic and Skagerrak admixture zone (WL x EL) | pass |
| [sam_CAN-FLO-6](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410803/) (SAMEA110410803) | Central Canada, Floatingstone Lake | pass |
| [sam_CAN-FLO-8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410805/) (SAMEA110410805) | Central Canada, Floatingstone Lake | pass |
| [sam_CAN-TEM-9](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410821/) (SAMEA110410821) | Eastern Canada, Lac Témiscouata | pass |
| [FIN-KEV-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN16580054/) (SAMN16580054) | Eastern European lineage (EL) | pass |
| [FIN-KEV-4](https://www.ncbi.nlm.nih.gov/biosample/SAMN16580057/) (SAMN16580057) | Eastern European lineage (EL) | pass |
| [FIN-PYO-21](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7092080/) (SAMEA7092080) | Eastern European lineage (EL) | pass |
| [RUS-KRU-3](https://www.ncbi.nlm.nih.gov/biosample/SAMN16580050/) (SAMN16580050) | Eastern European lineage (EL) | pass |
| [sam_FIN-KAR-15](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410928/) (SAMEA110410928) | Eastern European lineage (EL) | pass |
| [sam_FIN-KAR-18](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410929/) (SAMEA110410929) | Eastern European lineage (EL) | pass |
| [sam_FIN-KAR-44](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410936/) (SAMEA110410936) | Eastern European lineage (EL) | pass |
| [sam_FIN-KAR-49](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410938/) (SAMEA110410938) | Eastern European lineage (EL) | pass |
| [sam_FIN-KEV-36](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410961/) (SAMEA110410961) | Eastern European lineage (EL) | pass with notes |
| [sam_FIN-KEV-5](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410965/) (SAMEA110410965) | Eastern European lineage (EL) | pass |
| [sam_FIN-KRK-51](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410987/) (SAMEA110410987) | Eastern European lineage (EL) | pass |
| [sam_FIN-KRK-55](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410989/) (SAMEA110410989) | Eastern European lineage (EL) | pass |
| [sam_FIN-KRK-58](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410991/) (SAMEA110410991) | Eastern European lineage (EL) | pass |
| [sam_FIN-KRK-63](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7129539/) (SAMEA7129539) | Eastern European lineage (EL) | pass |
| [sam_FIN-KRK-66](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7129540/) (SAMEA7129540) | Eastern European lineage (EL) | pass |
| [sam_FIN-PUL-12](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410998/) (SAMEA110410998) | Eastern European lineage (EL) | pass |
| [sam_FIN-PUL-4](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411007/) (SAMEA110411007) | Eastern European lineage (EL) | pass |
| [sam_FIN-PYO-1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411013/) (SAMEA110411013) | Eastern European lineage (EL) | pass |
| [sam_FIN-PYO-12](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7129519/) (SAMEA7129519) | Eastern European lineage (EL) | pass |
| [sam_FIN-PYO-25](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7129522/) (SAMEA7129522) | Eastern European lineage (EL) | pass |
| [sam_FIN-PYO-57](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411029/) (SAMEA110411029) | Eastern European lineage (EL) | pass |
| [sam_FIN-PYO-59](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411031/) (SAMEA110411031) | Eastern European lineage (EL) | pass |
| [sam_FIN-RYT-23](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411064/) (SAMEA110411064) | Eastern European lineage (EL) | pass |
| [sam_FIN-RYT-24](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411065/) (SAMEA110411065) | Eastern European lineage (EL) | pass |
| [sam_FIN-RYT-6](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411069/) (SAMEA110411069) | Eastern European lineage (EL) | pass |
| [sam_FIN-RYT-PP02](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411070/) (SAMEA110411070) | Eastern European lineage (EL) | pass |
| [sam_FIN-UKO-10](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411123/) (SAMEA110411123) | Eastern European lineage (EL) | pass |
| [sam_FIN-UKO-11](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411124/) (SAMEA110411124) | Eastern European lineage (EL) | pass |
| [sam_FIN-UKO-15](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411127/) (SAMEA110411127) | Eastern European lineage (EL) | pass |
| [sam_FIN-UKO-2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411130/) (SAMEA110411130) | Eastern European lineage (EL) | pass |
| [sam_FIN-UKO-25](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411135/) (SAMEA110411135) | Eastern European lineage (EL) | pass |
| [sam_FIN-UKO-3](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411137/) (SAMEA110411137) | Eastern European lineage (EL) | pass |
| [sam_FIN-UKO-31](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411138/) (SAMEA110411138) | Eastern European lineage (EL) | pass |
| [sam_RUS-BOL-27](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411344/) (SAMEA110411344) | Eastern European lineage (EL) | pass |
| [sam_RUS-KRU-12](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411356/) (SAMEA110411356) | Eastern European lineage (EL) | pass |
| [sam_RUS-KRU-13](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411357/) (SAMEA110411357) | Eastern European lineage (EL) | pass |
| [sam_RUS-KRU-18](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411360/) (SAMEA110411360) | Eastern European lineage (EL) | pass |
| [sam_RUS-KRU-25](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411363/) (SAMEA110411363) | Eastern European lineage (EL) | pass |
| [sam_RUS-LEV-B4](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411398/) (SAMEA110411398) | Eastern European lineage (EL) | pass |
| [sam_RUS-LEV-CG1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411401/) (SAMEA110411401) | Eastern European lineage (EL) | pass |
| [sam_RUS-LEV-CG8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411412/) (SAMEA110411412) | Eastern European lineage (EL) | pass |
| [sam_RUS-LEV-F4M](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411413/) (SAMEA110411413) | Eastern European lineage (EL) | pass |
| [sam_RUS-MAS-12](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411415/) (SAMEA110411415) | Eastern European lineage (EL) | pass |
| [sam_RUS-MAS-40](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411419/) (SAMEA110411419) | Eastern European lineage (EL) | pass |
| [sam_RUS-MAS-43](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411420/) (SAMEA110411420) | Eastern European lineage (EL) | pass |
| [sam_RUS-MAS-48](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411424/) (SAMEA110411424) | Eastern European lineage (EL) | pass |
| [sam_RUS-MAS-56](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411428/) (SAMEA110411428) | Eastern European lineage (EL) | pass |
| [sam_RUS-MAS-PP51](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411434/) (SAMEA110411434) | Eastern European lineage (EL) | pass |
| [sam_SWE-ABB-451](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411449/) (SAMEA110411449) | Eastern European lineage (EL) | pass |
| [sam_SWE-ABB-515](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411459/) (SAMEA110411459) | Eastern European lineage (EL) | pass with notes |
| [sam_SWE-ABB-549](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411464/) (SAMEA110411464) | Eastern European lineage (EL) | pass |
| [sam_SWE-BYN-1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411487/) (SAMEA110411487) | Eastern European lineage (EL) | pass |
| [sam_SWE-BYN-16](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411492/) (SAMEA110411492) | Eastern European lineage (EL) | pass |
| [sam_SWE-BYN-19](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411495/) (SAMEA110411495) | Eastern European lineage (EL) | pass |
| [sam_SWE-BYN-82](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411502/) (SAMEA110411502) | Eastern European lineage (EL) | pass |
| [sam_SWE-HAN-3](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411554/) (SAMEA110411554) | Eastern European lineage (EL) | pass |
| [sam_SWE-HAN-30](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411555/) (SAMEA110411555) | Eastern European lineage (EL) | pass |
| [sam_SWE-KIR-6](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411581/) (SAMEA110411581) | Eastern European lineage (EL) | pass |
| [GD11DE03pun](https://www.ncbi.nlm.nih.gov/biosample/SAMD00197000/) (SAMD00197000) | Japan, Hokkaido | pass |
| [sam_JAP-BIW-22](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411214/) (SAMEA110411214) | Japan, Hokkaido | pass |
| [sam_JAP-BIW-26](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411218/) (SAMEA110411218) | Japan, Hokkaido | pass |
| [sam_JAP-BIW-28](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411220/) (SAMEA110411220) | Japan, Hokkaido | pass |
| [sam_JAP-BIW-37](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411229/) (SAMEA110411229) | Japan, Hokkaido | pass |
| [sam_RUS-LEN-11](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411374/) (SAMEA110411374) | Lena River, Siberia | pass |
| [sam_RUS-LEN-12](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411375/) (SAMEA110411375) | Lena River, Siberia | pass |
| [sam_RUS-LEN-15](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411378/) (SAMEA110411378) | Lena River, Siberia | pass |
| [NOR-UGE-11](https://www.ncbi.nlm.nih.gov/biosample/SAMN16580074/) (SAMN16580074) | Western European lineage (WL) | pass |
| [NOR-UGE-13](https://www.ncbi.nlm.nih.gov/biosample/SAMN16580076/) (SAMN16580076) | Western European lineage (WL) | pass |
| [NOR-UGE-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN16580089/) (SAMN16580089) | Western European lineage (WL) | pass |
| [NOR-UGE-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN16580090/) (SAMN16580090) | Western European lineage (WL) | pass |
| [NOR-UGE-9](https://www.ncbi.nlm.nih.gov/biosample/SAMN16580092/) (SAMN16580092) | Western European lineage (WL) | pass |
| [PP-FRA-MAR-03](https://www.ncbi.nlm.nih.gov/biosample/SAMN32288783/) (SAMN32288783) | Western European lineage (WL) | pass |
| [sam_BEL-MAL-M31](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410792/) (SAMEA110410792) | Western European lineage (WL) | pass |
| [sam_BEL-MAL-M33](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410794/) (SAMEA110410794) | Western European lineage (WL) | pass |
| [sam_DEN-NOR-12](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410823/) (SAMEA110410823) | Western European lineage (WL) | pass |
| [sam_DEN-NOR-6](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110410844/) (SAMEA110410844) | Western European lineage (WL) | pass |
| [sam_NOR-ENG-1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411252/) (SAMEA110411252) | Western European lineage (WL) | pass |
| [sam_NOR-ENG-21](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411264/) (SAMEA110411264) | Western European lineage (WL) | pass |
| [sam_NOR-KVN-337](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411281/) (SAMEA110411281) | Western European lineage (WL) | pass |
| [sam_NOR-KVN-339](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411283/) (SAMEA110411283) | Western European lineage (WL) | pass |
| [sam_NOR-UGE-1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411294/) (SAMEA110411294) | Western European lineage (WL) | pass |
| [sam_NOR-UGE-15](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411300/) (SAMEA110411300) | Western European lineage (WL) | pass |
| [sam_NOR-UGE-18](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411301/) (SAMEA110411301) | Western European lineage (WL) | pass |
| [sam_NOR-UGE-20](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411303/) (SAMEA110411303) | Western European lineage (WL) | pass |
| [sam_NOR-UGE-23](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411305/) (SAMEA110411305) | Western European lineage (WL) | pass |
| [sam_NOR-UGE-26](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411307/) (SAMEA110411307) | Western European lineage (WL) | pass |
| [sam_NOR-UGE-27](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411308/) (SAMEA110411308) | Western European lineage (WL) | pass |
| [sam_SCO-HAR-10](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411436/) (SAMEA110411436) | Western European lineage (WL) | pass |
| [sam_SCO-HAR-3](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411439/) (SAMEA110411439) | Western European lineage (WL) | pass |
| [sam_SCO-HAR-5](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110411441/) (SAMEA110411441) | Western European lineage (WL) | pass |

</details>

## Open questions

1 question is still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC14](decisions.md#dec14) | Should the deeply divergent non-European lineages, especially the Canadian lakes, carry flag: genetically divergent and leave the default cohort? | interim: No flag. The sources identify all of them as P. pungitius lineages (P1 ancestral populations, P5 North America, Alaska and Far East lineages); their distance from the European fish is documented phylogeographic structure. Populations.tsv keeps each lineage separate. The independent reviewer leaned to the divergent flag for CAN-FLO (IBS0 0.24-0.32 to every other population) and called CAN-TEM borderline. | 17 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 145 pass · 3 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **138 of 141** samples in the default cohort.

**sam_16-F** (SAMEA110410910) · pass with notes · in the default cohort  
DNA quality note: other-allele reads at homozygous sites rise with cohort allele frequency, consistent with a trace of foreign DNA, heterozygote allele balance and kinship ordinary

**sam_FIN-KEV-36** (SAMEA110410961) · pass with notes · in the default cohort  
DNA quality note: raw calls show excess heterozygotes with a high ALT fraction and frequency-dependent other-allele reads at homozygous sites against the FIN-KEV lake-mates, standard filters remove most (filtered heterozygosity and kinship ordinary)

**sam_FIN-UKO-24** (SAMEA110411134) · pass with concern · outside the cohort  
flag: DNA quality concern (possible low-level DNA mixture: excess allele-imbalanced heterozygotes, frequency-dependent other-allele reads at homozygous sites and raised kinship with all lake-mates). Check read-level allele balance and other-allele reads at sites where the FIN-UKO lake-mates are fixed

**sam_SWE-ABB-515** (SAMEA110411459) · pass with notes · in the default cohort  
DNA quality note: excess heterozygotes with a high ALT fraction and a raised allele-balance shift against the SWE-ABB lake-mates, homozygote reads and kinship ordinary

## Sampling locations

![Collection sites by proposed population: three European groups around the Baltic and North Sea and four non-European lineages in Japan, Siberia, Alaska and Canada; the Shiomi River fish has no usable coordinates.](figures/map.png)

Collection sites by proposed population: three European groups around the Baltic and North Sea and four non-European lineages in Japan, Siberia, Alaska and Canada; the Shiomi River fish has no usable coordinates.

1 of 150 samples have no coordinates and are not shown (Japan, Hokkaido 1). Marker size shows the number of samples at a site.

## Population structure

![PC1 runs from the western European lineage through the Baltic admixture zone to the eastern lineage; PC2 sets the non-European lineages apart, so the default cohort spans deeply divergent groups and should be split by population.](figures/pca.png)

PC1 runs from the western European lineage through the Baltic admixture zone to the eastern lineage; PC2 sets the non-European lineages apart, so the default cohort spans deeply divergent groups and should be split by population.

142 fitted, 6 projected, 2 not in the PCA. 22,036 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Three likely first-degree pairs (North Sea, two Swedish ponds) each cost one fish; the documented Tvarminne pedigree and the NOR-UGE-20 duplicate lie above them, and KING in near-monomorphic lakes is inflated and unreliable.](figures/relatedness.png)

Three likely first-degree pairs (North Sea, two Swedish ponds) each cost one fish; the documented Tvarminne pedigree and the NOR-UGE-20 duplicate lie above them, and KING in near-monomorphic lakes is inflated and unreliable.

11175 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 1 measured samples are assigned to no population; their pairs are shown separately. 1950 within-population pairs with KING below -0.5 are drawn at -0.5.

[11175 of 11175 possible pairs (TSV)](kinship.tsv) among 150 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Pond and lake isolates and the Canadian lakes are nearly homozygous at ordinary depth (filtered F up to 0.97), a population-wide pattern rather than shallow sequencing; the ten fish at or above 0.90 were reviewed and kept.](figures/heterozygosity.png)

Pond and lake isolates and the Canadian lakes are nearly homozygous at ordinary depth (filtered F up to 0.97), a population-wide pattern rather than shallow sequencing; the ten fish at or above 0.90 were reviewed and kept.

150 of 150 samples have filtered estimates. Pipeline F is available for 150 of them.

## Populations

### Western European lineage (WL)

25 samples. P1 assigns BEL-MAL, DEN-NOR, NOR-ENG, NOR-KVN, NOR-UGE and SCO-HAR to the western lineage [P1:Table S1] and P5 recognises a Western Europe lineage [P5:Materials and Methods]; in the report PCA these fish form the negative end of PC1 (-0.18 to -0.10), with NOR-UGE also apart on PC3 as a drifted lake isolate. PP-FRA-MAR-03 (France, P8) joins by genetics: its nearest fish by filtered KING and IBS0 are the Belgian WL fish and it sits among them on PC1-PC4. Internal structure is strong (isolated lakes), so treat lakes as subpopulations. The NOR-UGE-20 duplicate copy SAMN16580081 is the same fish as SAMEA110411303 and is listed once.

### Baltic and Skagerrak admixture zone (WL x EL)

46 samples. P1 finds the two lineages admixed across "the whole Baltic Sea and Skagerrak/Kattegat north of the Danish straits", [P1:Discussion] with "a smooth gradient of foreign ancestry" [P1:Abstract], and P5 treats these fish as its Baltic and North Seas lineage "formed through admixture between the Western European [...] and Eastern European [...] lineages" [P5:Materials and Methods]. In the report PCA they span PC1 -0.10 to +0.015 between the WL and EL clusters, a continuous gradient kept as one group. Includes the Helsinki linkage-map parents, the central Danish freshwater DEN-RES (admixed nuclear DNA per P1), Tyrifjord (rare-allele sharing with the Baltic per P1) and the laboratory-bred Tvärminne pedigree (founders from this zone). Ancestry proportions vary along the gradient.

### Eastern European lineage (EL)

61 samples. P1: "the nuclear tree grouped Fennoscandian and White Sea populations to EL" [P1:Results], and P5 recognises an Eastern Europe lineage [P5:Materials and Methods]. These Finnish, Swedish and Russian pond and lake isolates and the White Sea marine fish form one PCA cluster (PC1 0.06-0.09) separated from the Baltic zone. Many ponds are small, highly drifted isolates (filtered F up to 0.97 in FIN-PYO), so each pond is a strongly differentiated subpopulation within the lineage.

### Japan, Hokkaido

5 samples. JAP-BIW is one of P1's ancestral non-European populations [P1:Table S1] and P1 Table S1 reports the Far East (FE) lineage label of Guo et al. 2019 for it; P8 calls the Shiomi River fish the "Brackish water type of P. pungitius" [P8:Table S1]. Genetically the Shiomi River fish is indistinguishable from the Biwase Bay fish (same PCA position, filtered KING about -0.01 with each), and both sit at the top of PC2, far from all European and other non-European groups.

### Lena River, Siberia

3 samples. An ancestral non-European population of P1, which models it as deriving 61% of its ancestry from a JAP-BIW-related lineage and 39% from later waves [P1:Supporting Information, qpGraph]; P1 Table S1 reports Guo et al. 2019's Far East (FE) label for it [P1:Table S1]. In the PCA it is separate from both Japan and Alaska (PC2 0.155).

### Alaska, Hawks Lane

6 samples. P1 ancestral population (Alaska) deriving 54% of its ancestry from a JAP-BIW-related lineage [P1:Supporting Information, qpGraph]; P5 lists these Hawks Lane fish under the Eastern Pacific region [P5:Supplementary Table 2] and recognises an Alaska lineage [P5:Materials and Methods]. A distinct, low-diversity lake population, apart from all others on PC4 (-0.16).

### Central Canada, Floatingstone Lake

2 samples. P1 places the Canadian lakes at the root of the species tree [P1:Supporting Information, qpGraph] and reports the North America (NA) label of Guo et al. 2019 for both lakes [P1:Table S1]. The two Floatingstone Lake fish are nearly monomorphic and differ strongly from every other group, including Lac Témiscouata (IBS0 0.24), so they are kept as their own population.

### Eastern Canada, Lac Témiscouata

1 samples. P1 ancestral population, used by P1 as the outgroup population for f3 statistics [P1:Supporting Information]. Single fish, genetically separate from Floatingstone Lake and all other groups (IBS0 0.15-0.24).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
