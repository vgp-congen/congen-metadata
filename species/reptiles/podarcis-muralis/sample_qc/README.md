# *Podarcis muralis* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**299 of 312** samples in the default cohort across 7 populations. **304 of 312** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **312** |  |
| Individual WGS of this species | **312** |  |
| Pass QC | **304** | −8 failed QC |
| Wild or possibly wild | **304** |  |
| Eligible for selection | **304** |  |
| Default cohort | **299** | −5 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **297** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Central Italian lineage (Rome to Tuscany) | 99 | 99 | 99 | 99 | 98 |
| Southern Alps lineage (Liguria and Piedmont) | 49 | 49 | 49 | 49 | 49 |
| Ohio introduced population | 22 | 22 | 22 | 21 | 21 |
| Lake Garda (native source of the Ohio population) | 6 | 6 | 6 | 6 | 6 |
| Swiss western-lineage cluster | 54 | 54 | 54 | 51 | 51 |
| Swiss Italian-lineage cluster | 16 | 16 | 16 | 16 | 16 |
| Swiss Alpine cluster | 18 | 18 | 18 | 18 | 18 |
| *Unassigned* | 48 | 40 | 40 | 39 | 38 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Pm8406](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742218/) (SAMN49742218) | Ohio introduced population | **Relatedness** | Close relative of Pm8407 (high confidence). Pm8407 was kept |  |
| [326198c6-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594757/) (SAMEA113594757) | Swiss western-lineage cluster | **Relatedness** | Close relative of 326473c0-0928-11ee-be22-fa163eac3af7 (moderate confidence). 326473c0-0928-11ee-be22-fa163eac3af7 was kept |  |
| [326d8910-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594760/) (SAMEA113594760) | Swiss western-lineage cluster | **Relatedness** | Close relative of 326473c0-0928-11ee-be22-fa163eac3af7 (moderate confidence). 326473c0-0928-11ee-be22-fa163eac3af7 was kept |  |
| [329458ce-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594774/) (SAMEA113594774) | Swiss western-lineage cluster | **Relatedness** | Possible relative of 3277382a-0928-11ee-be22-fa163eac3af7 (low confidence). 3277382a-0928-11ee-be22-fa163eac3af7 was kept |  |
| [3297af88-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594773/) (SAMEA113594773) | — | **Relatedness** | Close relative of 32a492fc-0928-11ee-be22-fa163eac3af7 (high confidence). 32a492fc-0928-11ee-be22-fa163eac3af7 was kept |  |
| [AS18](https://www.ncbi.nlm.nih.gov/biosample/SAMN18354892/) (SAMN18354892) | — | **QC failure** | duplicate of SAMN37118866 | [DEC10](decisions.md#dec10) |
| [LE](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866726/) (SAMN36866726) | — | **QC failure** | duplicate of SAMN37118886 |  |
| [M151](https://www.ncbi.nlm.nih.gov/biosample/SAMN18354891/) (SAMN18354891) | — | **QC failure** | duplicate of SAMN36866724 |  |
| [NL](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866727/) (SAMN36866727) | — | **QC failure** | duplicate of SAMN37118889 |  |
| [NL24](https://www.ncbi.nlm.nih.gov/biosample/SAMN18354894/) (SAMN18354894) | — | **QC failure** | duplicate of SAMN37118889 |  |
| [PEN](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866730/) (SAMN36866730) | — | **QC failure** | duplicate of SAMN18354893 |  |
| [RO](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866732/) (SAMN36866732) | — | **QC failure** | duplicate of SAMN37118866 | [DEC5](decisions.md#dec5), [DEC10](decisions.md#dec10) |
| [TU](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866736/) (SAMN36866736) | — | **QC failure** | duplicate of SAMN37118920 |  |

<details>
<summary>Samples in the default cohort (299)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [AS18](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118866/) (SAMN37118866) | Central Italian lineage (Rome to Tuscany) | pass |
| [AS24](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118867/) (SAMN37118867) | Central Italian lineage (Rome to Tuscany) | pass |
| [BE05](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118906/) (SAMN37118906) | Central Italian lineage (Rome to Tuscany) | pass |
| [BE13](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118907/) (SAMN37118907) | Central Italian lineage (Rome to Tuscany) | pass |
| [BE19](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118908/) (SAMN37118908) | Central Italian lineage (Rome to Tuscany) | pass |
| [BE20](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118909/) (SAMN37118909) | Central Italian lineage (Rome to Tuscany) | pass |
| [BL03](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118910/) (SAMN37118910) | Central Italian lineage (Rome to Tuscany) | pass |
| [BL07](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118911/) (SAMN37118911) | Central Italian lineage (Rome to Tuscany) | pass |
| [BL12](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118912/) (SAMN37118912) | Central Italian lineage (Rome to Tuscany) | pass |
| [BL15](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118913/) (SAMN37118913) | Central Italian lineage (Rome to Tuscany) | pass |
| [BL22](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118914/) (SAMN37118914) | Central Italian lineage (Rome to Tuscany) | pass |
| [BL23](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118915/) (SAMN37118915) | Central Italian lineage (Rome to Tuscany) | pass |
| [CN50](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118916/) (SAMN37118916) | Central Italian lineage (Rome to Tuscany) | pass |
| [CN55](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118917/) (SAMN37118917) | Central Italian lineage (Rome to Tuscany) | pass |
| [CN58](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118918/) (SAMN37118918) | Central Italian lineage (Rome to Tuscany) | pass |
| [CN68](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118919/) (SAMN37118919) | Central Italian lineage (Rome to Tuscany) | pass |
| [DS16](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118868/) (SAMN37118868) | Central Italian lineage (Rome to Tuscany) | pass |
| [DS20](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118869/) (SAMN37118869) | Central Italian lineage (Rome to Tuscany) | pass |
| [DS26](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118870/) (SAMN37118870) | Central Italian lineage (Rome to Tuscany) | pass |
| [DS28](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118871/) (SAMN37118871) | Central Italian lineage (Rome to Tuscany) | pass |
| [FG01](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118872/) (SAMN37118872) | Central Italian lineage (Rome to Tuscany) | pass |
| [FG08](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118873/) (SAMN37118873) | Central Italian lineage (Rome to Tuscany) | pass |
| [FG16](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118874/) (SAMN37118874) | Central Italian lineage (Rome to Tuscany) | pass |
| [FG27_WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118875/) (SAMN37118875) | Central Italian lineage (Rome to Tuscany) | pass |
| [FU06](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118876/) (SAMN37118876) | Central Italian lineage (Rome to Tuscany) | pass |
| [FU19](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118877/) (SAMN37118877) | Central Italian lineage (Rome to Tuscany) | pass |
| [LC19](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118879/) (SAMN37118879) | Central Italian lineage (Rome to Tuscany) | pass |
| [LC20](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118880/) (SAMN37118880) | Central Italian lineage (Rome to Tuscany) | pass |
| [LC21](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118881/) (SAMN37118881) | Central Italian lineage (Rome to Tuscany) | pass |
| [LC23](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118882/) (SAMN37118882) | Central Italian lineage (Rome to Tuscany) | pass |
| [PE54](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118920/) (SAMN37118920) | Central Italian lineage (Rome to Tuscany) | pass |
| [PE60](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118921/) (SAMN37118921) | Central Italian lineage (Rome to Tuscany) | pass with notes |
| [PE61](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118922/) (SAMN37118922) | Central Italian lineage (Rome to Tuscany) | pass |
| [PE63](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118923/) (SAMN37118923) | Central Italian lineage (Rome to Tuscany) | pass |
| [PE68](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118924/) (SAMN37118924) | Central Italian lineage (Rome to Tuscany) | pass |
| [PE69](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118925/) (SAMN37118925) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM01](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118806/) (SAMN37118806) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM02](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118807/) (SAMN37118807) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM04](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118808/) (SAMN37118808) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM05](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118809/) (SAMN37118809) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM07](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118810/) (SAMN37118810) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM08](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118811/) (SAMN37118811) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM12](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118812/) (SAMN37118812) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM13](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118813/) (SAMN37118813) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM14](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118814/) (SAMN37118814) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM19](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118815/) (SAMN37118815) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM21](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118816/) (SAMN37118816) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM23](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118817/) (SAMN37118817) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM24](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118818/) (SAMN37118818) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM25](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118819/) (SAMN37118819) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM29](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118820/) (SAMN37118820) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM30](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118821/) (SAMN37118821) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM31](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118822/) (SAMN37118822) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM35](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118823/) (SAMN37118823) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM36](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118824/) (SAMN37118824) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM38](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118825/) (SAMN37118825) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM40](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118826/) (SAMN37118826) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM41](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118827/) (SAMN37118827) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM42](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118828/) (SAMN37118828) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM44](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118829/) (SAMN37118829) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM45](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118830/) (SAMN37118830) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM46](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118831/) (SAMN37118831) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM48](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118832/) (SAMN37118832) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM51](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118833/) (SAMN37118833) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM55](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118834/) (SAMN37118834) | Central Italian lineage (Rome to Tuscany) | pass |
| [PGM56](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118835/) (SAMN37118835) | Central Italian lineage (Rome to Tuscany) | pass |
| [PP02](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118837/) (SAMN37118837) | Central Italian lineage (Rome to Tuscany) | pass |
| [PP03](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118838/) (SAMN37118838) | Central Italian lineage (Rome to Tuscany) | pass |
| [PP05](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118839/) (SAMN37118839) | Central Italian lineage (Rome to Tuscany) | pass |
| [PP07](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118840/) (SAMN37118840) | Central Italian lineage (Rome to Tuscany) | pass |
| [PP09](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118841/) (SAMN37118841) | Central Italian lineage (Rome to Tuscany) | pass |
| [PP10](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118842/) (SAMN37118842) | Central Italian lineage (Rome to Tuscany) | pass |
| [PP12](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118843/) (SAMN37118843) | Central Italian lineage (Rome to Tuscany) | pass |
| [PP14](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118844/) (SAMN37118844) | Central Italian lineage (Rome to Tuscany) | pass |
| [PP15](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118845/) (SAMN37118845) | Central Italian lineage (Rome to Tuscany) | pass |
| [PP16](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118846/) (SAMN37118846) | Central Italian lineage (Rome to Tuscany) | pass |
| [PP17](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118847/) (SAMN37118847) | Central Italian lineage (Rome to Tuscany) | pass |
| [PP21](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118848/) (SAMN37118848) | Central Italian lineage (Rome to Tuscany) | pass |
| [RO10](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118883/) (SAMN37118883) | Central Italian lineage (Rome to Tuscany) | pass |
| [RO14](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118884/) (SAMN37118884) | Central Italian lineage (Rome to Tuscany) | pass |
| [RO15](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118885/) (SAMN37118885) | Central Italian lineage (Rome to Tuscany) | pass |
| [SMA-M2-Green](https://www.ncbi.nlm.nih.gov/biosample/SAMN16078633/) (SAMN16078633) | Central Italian lineage (Rome to Tuscany) | pass |
| [SX28](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118849/) (SAMN37118849) | Central Italian lineage (Rome to Tuscany) | pass |
| [SX31](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118850/) (SAMN37118850) | Central Italian lineage (Rome to Tuscany) | pass |
| [SX32](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118851/) (SAMN37118851) | Central Italian lineage (Rome to Tuscany) | pass |
| [SX34](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118852/) (SAMN37118852) | Central Italian lineage (Rome to Tuscany) | pass |
| [SX37](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118853/) (SAMN37118853) | Central Italian lineage (Rome to Tuscany) | pass |
| [SX38](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118854/) (SAMN37118854) | Central Italian lineage (Rome to Tuscany) | pass |
| [SX39](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118855/) (SAMN37118855) | Central Italian lineage (Rome to Tuscany) | pass |
| [SX40](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118856/) (SAMN37118856) | Central Italian lineage (Rome to Tuscany) | pass |
| [SX41](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118857/) (SAMN37118857) | Central Italian lineage (Rome to Tuscany) | pass |
| [SX42](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118858/) (SAMN37118858) | Central Italian lineage (Rome to Tuscany) | pass |
| [SX43](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118859/) (SAMN37118859) | Central Italian lineage (Rome to Tuscany) | pass |
| [SX44](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118860/) (SAMN37118860) | Central Italian lineage (Rome to Tuscany) | pass |
| [VO01](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118861/) (SAMN37118861) | Central Italian lineage (Rome to Tuscany) | pass |
| [VO05](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118862/) (SAMN37118862) | Central Italian lineage (Rome to Tuscany) | pass |
| [VO06](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118863/) (SAMN37118863) | Central Italian lineage (Rome to Tuscany) | pass |
| [VO07](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118864/) (SAMN37118864) | Central Italian lineage (Rome to Tuscany) | pass |
| [VO08](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118865/) (SAMN37118865) | Central Italian lineage (Rome to Tuscany) | pass |
| [Pm0004](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742228/) (SAMN49742228) | Lake Garda (native source of the Ohio population) | pass |
| [Pm0006](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742229/) (SAMN49742229) | Lake Garda (native source of the Ohio population) | pass |
| [Pm005_Apr1](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742234/) (SAMN49742234) | Lake Garda (native source of the Ohio population) | pass |
| [Pm8410](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742227/) (SAMN49742227) | Lake Garda (native source of the Ohio population) | pass |
| [Pm8411](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742230/) (SAMN49742230) | Lake Garda (native source of the Ohio population) | pass |
| [PmIta3](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742235/) (SAMN49742235) | Lake Garda (native source of the Ohio population) | pass |
| [Pm0001](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742212/) (SAMN49742212) | Ohio introduced population | pass |
| [Pm0211](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742225/) (SAMN49742225) | Ohio introduced population | pass |
| [Pm204_Apr1](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742223/) (SAMN49742223) | Ohio introduced population | pass |
| [Pm210](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742226/) (SAMN49742226) | Ohio introduced population | pass |
| [Pm6047](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742202/) (SAMN49742202) | Ohio introduced population | pass |
| [Pm6048](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742203/) (SAMN49742203) | Ohio introduced population | pass |
| [Pm6050_Tor07](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742205/) (SAMN49742205) | Ohio introduced population | pass |
| [Pm6051_Tor07](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742206/) (SAMN49742206) | Ohio introduced population | pass |
| [Pm6593](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742207/) (SAMN49742207) | Ohio introduced population | pass |
| [Pm6594](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742208/) (SAMN49742208) | Ohio introduced population | pass |
| [Pm6595](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742209/) (SAMN49742209) | Ohio introduced population | pass |
| [Pm6952](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742210/) (SAMN49742210) | Ohio introduced population | pass |
| [Pm6982](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742211/) (SAMN49742211) | Ohio introduced population | pass |
| [Pm8401](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742213/) (SAMN49742213) | Ohio introduced population | pass |
| [Pm8402](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742214/) (SAMN49742214) | Ohio introduced population | pass |
| [Pm8403](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742215/) (SAMN49742215) | Ohio introduced population | pass |
| [Pm8404](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742216/) (SAMN49742216) | Ohio introduced population | pass |
| [Pm8405](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742217/) (SAMN49742217) | Ohio introduced population | pass |
| [Pm8407](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742219/) (SAMN49742219) | Ohio introduced population | pass |
| [Pm8408](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742220/) (SAMN49742220) | Ohio introduced population | pass |
| [Pm8409](https://www.ncbi.nlm.nih.gov/biosample/SAMN49742221/) (SAMN49742221) | Ohio introduced population | pass |
| [LE42](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118886/) (SAMN37118886) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE51](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118887/) (SAMN37118887) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE56](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118888/) (SAMN37118888) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE61](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118777/) (SAMN37118777) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE65](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118778/) (SAMN37118778) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE66](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118779/) (SAMN37118779) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE68](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118780/) (SAMN37118780) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE69](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118781/) (SAMN37118781) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE70](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118782/) (SAMN37118782) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE71](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118783/) (SAMN37118783) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE72](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118784/) (SAMN37118784) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE73](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118785/) (SAMN37118785) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE74](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118786/) (SAMN37118786) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE75](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118787/) (SAMN37118787) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE76](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118788/) (SAMN37118788) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE77](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118789/) (SAMN37118789) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE78](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118790/) (SAMN37118790) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE79](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118791/) (SAMN37118791) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE82](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118792/) (SAMN37118792) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE83](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118793/) (SAMN37118793) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE85](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118794/) (SAMN37118794) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE86](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118795/) (SAMN37118795) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE87](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118796/) (SAMN37118796) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE88](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118797/) (SAMN37118797) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE89](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118798/) (SAMN37118798) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE91](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118799/) (SAMN37118799) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE92](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118800/) (SAMN37118800) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE93](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118801/) (SAMN37118801) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE94](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118802/) (SAMN37118802) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE95](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118803/) (SAMN37118803) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE96](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118804/) (SAMN37118804) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [LE97](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118805/) (SAMN37118805) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [NL24](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118889/) (SAMN37118889) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [NL36](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118890/) (SAMN37118890) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [NL37](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118891/) (SAMN37118891) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [SD08](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118892/) (SAMN37118892) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [SD12](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118893/) (SAMN37118893) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [SD14](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118894/) (SAMN37118894) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [SD22](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118895/) (SAMN37118895) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [SL19](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118896/) (SAMN37118896) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [SL20](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118897/) (SAMN37118897) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [SL24](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118898/) (SAMN37118898) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [SO08](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118899/) (SAMN37118899) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [SO18](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118900/) (SAMN37118900) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [SO24](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118901/) (SAMN37118901) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [ST33](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118902/) (SAMN37118902) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [ST34](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118903/) (SAMN37118903) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [ST37](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118904/) (SAMN37118904) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [ST38](https://www.ncbi.nlm.nih.gov/biosample/SAMN37118905/) (SAMN37118905) | Southern Alps lineage (Liguria and Piedmont) | pass |
| [31dd0eda-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594704/) (SAMEA113594704) | Swiss Alpine cluster | pass |
| [31e2246a-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594706/) (SAMEA113594706) | Swiss Alpine cluster | pass |
| [31e48a7a-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594708/) (SAMEA113594708) | Swiss Alpine cluster | pass |
| [31e728ac-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594707/) (SAMEA113594707) | Swiss Alpine cluster | pass |
| [31e9b7b6-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594709/) (SAMEA113594709) | Swiss Alpine cluster | pass |
| [31ec6312-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594710/) (SAMEA113594710) | Swiss Alpine cluster | pass |
| [31eef190-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594711/) (SAMEA113594711) | Swiss Alpine cluster | pass |
| [31f181f8-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594712/) (SAMEA113594712) | Swiss Alpine cluster | pass |
| [31f3e25e-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594713/) (SAMEA113594713) | Swiss Alpine cluster | pass |
| [31f648d2-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594714/) (SAMEA113594714) | Swiss Alpine cluster | pass |
| [31f8dd7c-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594716/) (SAMEA113594716) | Swiss Alpine cluster | pass |
| [31fb66f0-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594715/) (SAMEA113594715) | Swiss Alpine cluster | pass |
| [31fe458c-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594718/) (SAMEA113594718) | Swiss Alpine cluster | pass |
| [3200dc0c-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594717/) (SAMEA113594717) | Swiss Alpine cluster | pass |
| [3203b166-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594719/) (SAMEA113594719) | Swiss Alpine cluster | pass |
| [32065740-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594722/) (SAMEA113594722) | Swiss Alpine cluster | pass |
| [320b62c6-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594721/) (SAMEA113594721) | Swiss Alpine cluster | pass |
| [320dccaa-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594724/) (SAMEA113594724) | Swiss Alpine cluster | pass |
| [31a989f2-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594687/) (SAMEA113594687) | Swiss Italian-lineage cluster | pass |
| [31ac1ffa-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594688/) (SAMEA113594688) | Swiss Italian-lineage cluster | pass |
| [32b78af6-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594784/) (SAMEA113594784) | Swiss Italian-lineage cluster | pass |
| [32bae5a2-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594785/) (SAMEA113594785) | Swiss Italian-lineage cluster | pass |
| [32bde1f8-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594786/) (SAMEA113594786) | Swiss Italian-lineage cluster | pass |
| [32c0e0ec-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594787/) (SAMEA113594787) | Swiss Italian-lineage cluster | pass |
| [32c4403e-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594788/) (SAMEA113594788) | Swiss Italian-lineage cluster | pass |
| [32c75332-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594790/) (SAMEA113594790) | Swiss Italian-lineage cluster | pass |
| [32ca4a56-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594789/) (SAMEA113594789) | Swiss Italian-lineage cluster | pass |
| [32cd988c-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594791/) (SAMEA113594791) | Swiss Italian-lineage cluster | pass |
| [32d0a090-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594792/) (SAMEA113594792) | Swiss Italian-lineage cluster | pass |
| [32d3df44-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594793/) (SAMEA113594793) | Swiss Italian-lineage cluster | pass |
| [32d6855a-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594794/) (SAMEA113594794) | Swiss Italian-lineage cluster | pass |
| [32d93fb6-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594797/) (SAMEA113594797) | Swiss Italian-lineage cluster | pass |
| [32dc1baa-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594796/) (SAMEA113594796) | Swiss Italian-lineage cluster | pass |
| [32dee312-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594795/) (SAMEA113594795) | Swiss Italian-lineage cluster | pass |
| [31da56f4-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594702/) (SAMEA113594702) | Swiss western-lineage cluster | pass |
| [31dfa3fc-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594705/) (SAMEA113594705) | Swiss western-lineage cluster | pass |
| [321059ca-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594725/) (SAMEA113594725) | Swiss western-lineage cluster | pass |
| [3212b6ca-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594723/) (SAMEA113594723) | Swiss western-lineage cluster | pass |
| [32151ba4-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594726/) (SAMEA113594726) | Swiss western-lineage cluster | pass |
| [32178042-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594727/) (SAMEA113594727) | Swiss western-lineage cluster | pass |
| [3219f368-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594728/) (SAMEA113594728) | Swiss western-lineage cluster | pass |
| [321c6cec-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594729/) (SAMEA113594729) | Swiss western-lineage cluster | pass |
| [321f0be6-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594730/) (SAMEA113594730) | Swiss western-lineage cluster | pass |
| [32218a9c-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594731/) (SAMEA113594731) | Swiss western-lineage cluster | pass |
| [3223ebd4-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594732/) (SAMEA113594732) | Swiss western-lineage cluster | pass |
| [3226b300-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594733/) (SAMEA113594733) | Swiss western-lineage cluster | pass |
| [32292dc4-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594734/) (SAMEA113594734) | Swiss western-lineage cluster | pass |
| [322b8de4-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594735/) (SAMEA113594735) | Swiss western-lineage cluster | pass |
| [322e098e-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594736/) (SAMEA113594736) | Swiss western-lineage cluster | pass |
| [32307dc2-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594737/) (SAMEA113594737) | Swiss western-lineage cluster | pass |
| [3232ed64-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594739/) (SAMEA113594739) | Swiss western-lineage cluster | pass |
| [32356dc8-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594738/) (SAMEA113594738) | Swiss western-lineage cluster | pass |
| [32385628-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594740/) (SAMEA113594740) | Swiss western-lineage cluster | pass |
| [323ada2e-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594741/) (SAMEA113594741) | Swiss western-lineage cluster | pass |
| [323d5c40-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594742/) (SAMEA113594742) | Swiss western-lineage cluster | pass |
| [324239a4-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594744/) (SAMEA113594744) | Swiss western-lineage cluster | pass |
| [3244a57c-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594745/) (SAMEA113594745) | Swiss western-lineage cluster | pass |
| [324710b4-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594746/) (SAMEA113594746) | Swiss western-lineage cluster | pass |
| [32497bce-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594747/) (SAMEA113594747) | Swiss western-lineage cluster | pass |
| [324be8aa-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594748/) (SAMEA113594748) | Swiss western-lineage cluster | pass |
| [324e56f8-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594749/) (SAMEA113594749) | Swiss western-lineage cluster | pass |
| [32509c88-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594751/) (SAMEA113594751) | Swiss western-lineage cluster | pass |
| [325356bc-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594750/) (SAMEA113594750) | Swiss western-lineage cluster | pass |
| [3255b7b8-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594752/) (SAMEA113594752) | Swiss western-lineage cluster | pass |
| [32581314-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594753/) (SAMEA113594753) | Swiss western-lineage cluster | pass |
| [325a52b4-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594754/) (SAMEA113594754) | Swiss western-lineage cluster | pass |
| [325cb4dc-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594755/) (SAMEA113594755) | Swiss western-lineage cluster | pass |
| [325f20e6-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594756/) (SAMEA113594756) | Swiss western-lineage cluster | pass |
| [326473c0-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594759/) (SAMEA113594759) | Swiss western-lineage cluster | pass |
| [3267b490-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594758/) (SAMEA113594758) | Swiss western-lineage cluster | pass |
| [326ad5d0-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594761/) (SAMEA113594761) | Swiss western-lineage cluster | pass |
| [3270ff50-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594762/) (SAMEA113594762) | Swiss western-lineage cluster | pass |
| [3273f6ba-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594763/) (SAMEA113594763) | Swiss western-lineage cluster | pass |
| [3277382a-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594764/) (SAMEA113594764) | Swiss western-lineage cluster | pass |
| [327aa500-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594765/) (SAMEA113594765) | Swiss western-lineage cluster | pass |
| [327d97a6-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594768/) (SAMEA113594768) | Swiss western-lineage cluster | pass |
| [32809ed8-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594766/) (SAMEA113594766) | Swiss western-lineage cluster | pass |
| [328400dc-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594767/) (SAMEA113594767) | Swiss western-lineage cluster | pass |
| [3287681c-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594769/) (SAMEA113594769) | Swiss western-lineage cluster | pass |
| [328ab3a0-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594770/) (SAMEA113594770) | Swiss western-lineage cluster | pass |
| [328e2cb0-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594772/) (SAMEA113594772) | Swiss western-lineage cluster | pass |
| [3291598a-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594771/) (SAMEA113594771) | Swiss western-lineage cluster | pass |
| [32a7f97e-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594780/) (SAMEA113594780) | Swiss western-lineage cluster | pass |
| [32aac960-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594779/) (SAMEA113594779) | Swiss western-lineage cluster | pass |
| [32b4609c-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594783/) (SAMEA113594783) | Swiss western-lineage cluster | pass |
| [319bed92-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594682/) (SAMEA113594682) | — | pass |
| [319f18a0-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594683/) (SAMEA113594683) | — | pass |
| [31a1a4b2-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594684/) (SAMEA113594684) | — | pass |
| [31a43966-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594685/) (SAMEA113594685) | — | pass |
| [31a6fb4c-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594686/) (SAMEA113594686) | — | pass |
| [31b77a26-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594689/) (SAMEA113594689) | — | pass |
| [31bc68d8-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594691/) (SAMEA113594691) | — | pass |
| [31bece5c-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594692/) (SAMEA113594692) | — | pass |
| [31c16c84-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594693/) (SAMEA113594693) | — | pass |
| [31c3bcaa-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594694/) (SAMEA113594694) | — | pass |
| [31c61b44-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594695/) (SAMEA113594695) | — | pass |
| [31c8d1f4-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594696/) (SAMEA113594696) | — | pass |
| [31cb4240-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594697/) (SAMEA113594697) | — | pass |
| [31cda2ce-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594698/) (SAMEA113594698) | — | pass |
| [31d0311a-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594699/) (SAMEA113594699) | — | pass |
| [31d2d096-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594700/) (SAMEA113594700) | — | pass |
| [31d55aaa-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594701/) (SAMEA113594701) | — | pass |
| [31d7bcc8-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594703/) (SAMEA113594703) | — | pass |
| [323fe0a0-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594743/) (SAMEA113594743) | — | pass |
| [329afc7e-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594775/) (SAMEA113594775) | — | pass |
| [329dc22e-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594776/) (SAMEA113594776) | — | pass |
| [32a104a2-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594777/) (SAMEA113594777) | — | pass |
| [32a492fc-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594778/) (SAMEA113594778) | — | pass |
| [32ae2560-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594781/) (SAMEA113594781) | — | pass |
| [32b19c18-0928-11ee-be22-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA113594782/) (SAMEA113594782) | — | pass |
| [AQF](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866721/) (SAMN36866721) | — | pass |
| [DB13473](https://www.ncbi.nlm.nih.gov/biosample/SAMN18354893/) (SAMN18354893) | — | pass |
| [ELT12115](https://www.ncbi.nlm.nih.gov/biosample/SAMN53186228/) (SAMN53186228) | — | pass |
| [Elba_east](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866722/) (SAMN36866722) | — | pass |
| [Elba_west](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866723/) (SAMN36866723) | — | pass |
| [GRC](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866724/) (SAMN36866724) | — | pass |
| [KOP](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866725/) (SAMN36866725) | — | pass |
| [NM](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866728/) (SAMN36866728) | — | pass |
| [PDT](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866729/) (SAMN36866729) | — | pass |
| [Podarcis_muralis_HiSeq_](https://www.ncbi.nlm.nih.gov/biosample/SAMN10786390/) (SAMN10786390) | — | pass |
| [RCM](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866731/) (SAMN36866731) | — | pass |
| [SLOVK](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866733/) (SAMN36866733) | — | pass |
| [SR](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866734/) (SAMN36866734) | — | pass |
| [TK](https://www.ncbi.nlm.nih.gov/biosample/SAMN36866735/) (SAMN36866735) | — | pass with notes |

</details>

## Open questions

1 question is still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC10](decisions.md#dec10) | Are the AS18 records reconcilable, or does the RO-labelled copy make them conflict (SPEC 7.4 conflict would drop every copy of the genome)? | interim: compatible. The RO record is P3's resubmission, under its site code, of AS18's 2021 run (same library name and yield); only the site P3 assigned differs, and three accounts agree on Assergi. Keep SAMN37118866. The independent reviewer read the place as a conflict but would not drop both; whether one mislabelled third copy taints the set is left to a human. | 3 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 302 pass · 2 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **297 of 299** samples in the default cohort.

**PE60** (SAMN37118921) · pass with notes · in the default cohort  
DNA quality note: more allele-imbalanced heterozygotes and slightly more other-allele reads at homozygous calls than other Tuscany samples, the upper end of a milder pattern shared by the Peccoli samples, and standard allele-balance filters remove most

**TK** (SAMN36866735) · pass with notes · in the default cohort  
DNA quality note: few heterozygous calls on this panel (filtered F 0.95), with allele balance and transition share at the cohort extremes, following the gradient of the most divergent lineages, and these measures rest on about 100 deep heterozygotes

## Population structure

![PC1 (18%) runs from the central Italian and Alpine animals to the western lineage (French P3 animals, the Pyrenean and Spanish genomes and the Swiss western cluster); PC2 (15%) separates the central Italian lineage (Rome, Tuscany, Swiss Italian-lineage cluster) from the Southern Alps lineage, Lake Garda and Ohio; PC3 (3%) separates the Ohio introduced population from the Swiss Alpine cluster. Unassigned Swiss animals fall between clusters. Six relatives are projected.](figures/pca.png)

PC1 (18%) runs from the central Italian and Alpine animals to the western lineage (French P3 animals, the Pyrenean and Spanish genomes and the Swiss western cluster); PC2 (15%) separates the central Italian lineage (Rome, Tuscany, Swiss Italian-lineage cluster) from the Southern Alps lineage, Lake Garda and Ohio; PC3 (3%) separates the Ohio introduced population from the Swiss Alpine cluster. Unassigned Swiss animals fall between clusters. Six relatives are projected.

299 fitted, 5 projected, 8 not in the PCA. 44,812 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Sampling locations

![Mapped origins are Italian study sites (population coordinates from the study, not capture points), the Ohio and Garda sites, the Pyrenean genome individual and the single P3 lineage animals; the 114 Swiss animals have only a country and are listed without points.](figures/map.png)

Mapped origins are Italian study sites (population coordinates from the study, not capture points), the Ohio and Garda sites, the Pyrenean genome individual and the single P3 lineage animals; the 114 Swiss animals have only a country and are listed without points.

115 of 312 samples have no coordinates and are not shown (Swiss western-lineage cluster 54, unassigned 27, Swiss Alpine cluster 18, Swiss Italian-lineage cluster 16). Marker size shows the number of samples at a site.

## Heterozygosity

![Filtered F rises from about 0.25 in the Italian lineages to 0.9 in the Swiss western demes and the eastern TK animal: the panel is ascertained mostly in Italian and Swiss animals, so divergent lineages show few heterozygous sites; read F within populations, not across them.](figures/heterozygosity.png)

Filtered F rises from about 0.25 in the Italian lineages to 0.9 in the Swiss western demes and the eastern TK animal: the panel is ascertained mostly in Italian and Swiss animals, so divergent lineages show few heterozygous sites; read F within populations, not across them.

312 of 312 samples have filtered estimates. Pipeline F is available for 312 of them.

## Kinship

![Six separated pairs (a Swiss parent-offspring pair, the three links of a Swiss full-sibling trio, a Swiss pair leaning first-degree, and a Cincinnati pair) cost five animals; second-degree ties are recorded only. Between-lineage pairs fall far below zero, so most pairs are off scale.](figures/relatedness.png)

Six separated pairs (a Swiss parent-offspring pair, the three links of a Swiss full-sibling trio, a Swiss pair leaning first-degree, and a Cincinnati pair) cost five animals; second-degree ties are recorded only. Between-lineage pairs fall far below zero, so most pairs are off scale.

48516 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 48 measured samples are assigned to no population; their pairs are shown separately. 820 within-population pairs with KING below -0.5 are drawn at -0.5.

[48516 of 48516 possible pairs (TSV)](kinship.tsv) among 312 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### Central Italian lineage (Rome to Tuscany)

99 samples. P1 sampled the central Italian (IT) lineage "which runs from Rome in the south to Tuscany in the north" [P1:Results]; its authors assign all these populations to lineage IT [D1:PopsLocs.csv] (the genome male SMA too). Rome-area and Tuscan animals overlap on report PC1-PC2; P1 reports a difference "between Rome and Tuscany" within the lineage (internal structure, not split here). Two pairs of second-degree relatives at Poggio Moiano and Rome.

### Southern Alps lineage (Liguria and Piedmont)

49 samples. P1 assigns these Ligurian and Piedmont populations (LE, NL, SD, SL, SO, ST) to the southern Alps (SA) lineage [D1:WGS_149ind_assignment.csv]; P1: the IT and SA lineages "form a hybrid zone in the northwest of Italy" [P1:Results]. San Terenzo (ST) is labelled Hybrid in the population table [D1:PopsLocs.csv] and Levanto carries introgressed nigriventris phenotypes; both sit with the SA animals on report PC2. Separated from the IT lineage on PC2.

### Ohio introduced population

22 samples. Introduced to Cincinnati from the Lago di Garda region around 1951 from about ten founders; Columbus is a recent offshoot ("a newly established population in Columbus") [P4:Introduction, Methods]. P4 finds the Ohio samples a subset of native variation with elevated inbreeding [P4:Results]; on the report PCA they form their own cluster (PC3 about -0.16 to -0.18), apart from the Garda sample.

### Lake Garda (native source of the Ohio population)

6 samples. P4's native sample "South of L. Guarda, Porta Brescia, Italy", the presumed source of the Ohio introduction [P4:Table 1]; a tight cluster on the report PCA near the SA lineage but not assigned to it, since no source places Garda in that lineage.

### Swiss western-lineage cluster

54 samples. Genetic cluster only: no locality is recorded for these Swiss animals ([BP(PRJEB63068)], records give the country). They group at the western end of report PC1 with the French P3 animals (NM, PDT) and form a continuous gradient of increasing homozygosity on this panel (filtered F 0.29-0.89), treated as one group with internal structure; several small highly homozygous demes and one family (757-763) are inside it.

### Swiss Italian-lineage cluster

16 samples. Genetic cluster only (no locality recorded): animals collected 2023-03-13 and 2023-04-25 that sit beside the central Italian lineage on report PC1-PC2 but slightly apart on PC3-PC4. Not merged with the Italian populations: their origin in Switzerland is unknown (possibly an introduced Italian-lineage population).

### Swiss Alpine cluster

18 samples. Genetic cluster only (no locality recorded): the 18 animals collected 2023-04-28 form one tight cluster at the positive end of report PC3, distinct from all Italian and western groups; no relatives among them ([DEC1](decisions.md#dec1)). The South Tyrol outgroup ELT12115 lies nearby but is left unassigned.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
