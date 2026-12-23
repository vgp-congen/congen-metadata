# *Oenanthe melanoleuca* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**127 of 139** samples in the default cohort across 2 populations. **138 of 139** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **139** |  |
| Individual WGS of this species | **139** |  |
| Pass QC | **138** | −1 failed QC |
| Wild or possibly wild | **138** |  |
| Eligible for selection | **128** | −10 withheld (see below) |
| Default cohort | **127** | −1 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **124** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Western O. melanoleuca | 39 | 39 | 39 | 38 | 38 |
| Caucasus-Iran hybrid zone | 90 | 90 | 90 | 89 | 86 |
| *Unassigned* | 10 | 9 | 9 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [GEO-CHA-2018-016](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026473/) (SAMN42026473) | Caucasus-Iran hybrid zone | **Relatedness** | Close relative of GEO-CHA-2018-021 (high confidence). GEO-CHA-2018-021 was kept | [DEC11](decisions.md#dec11) |
| [GR-GAL-2019-014-REF](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026508/) (SAMN42026508) | Western O. melanoleuca | **Reference animal** | genome individual (mapped assembly animal) | [DEC4](decisions.md#dec4) |
| [BA-TRE-2019-010](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026430/) (SAMN42026430) | — | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [BU-KAL-2019-011](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026436/) (SAMN42026436) | — | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [GEO-DGJ-2017-006](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026478/) (SAMN42026478) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.85); depth below 5× (0.3×) |  |
| [GR-ATT-2019-009](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026503/) (SAMN42026503) | — | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [GR-DIS-2019-020](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026505/) (SAMN42026505) | — | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [IT-GRA-2019-003](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026606/) (SAMN42026606) | — | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [MN-MUR-2019-004](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026620/) (SAMN42026620) | — | **Ancestry** | flag: genetically divergent (another species or a highly structured population) | [DEC14](decisions.md#dec14) |
| [RO-CHE-2017-002](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026630/) (SAMN42026630) | — | **Ancestry** | flag: genetically divergent (another species or a highly structured population) | [DEC12](decisions.md#dec12) |
| [RO-CHE-2019-005](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026632/) (SAMN42026632) | — | **Ancestry** | flag: genetically divergent (another species or a highly structured population) | [DEC12](decisions.md#dec12), [DEC14](decisions.md#dec14) |
| [RO-CHE-2019-008](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026634/) (SAMN42026634) | — | **Ancestry** | flag: possible hybrid (about half its ancestry from the divergent Pontic-coast cluster, whose species status is unresolved) | [DEC9](decisions.md#dec9) |

<details>
<summary>Samples in the default cohort (127)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [GEO-CHA-2017-003](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026467/) (SAMN42026467) | Caucasus-Iran hybrid zone | pass |
| [GEO-CHA-2017-007](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026468/) (SAMN42026468) | Caucasus-Iran hybrid zone | pass |
| [GEO-CHA-2017-009](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026469/) (SAMN42026469) | Caucasus-Iran hybrid zone | pass |
| [GEO-CHA-2017-014](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026470/) (SAMN42026470) | Caucasus-Iran hybrid zone | pass |
| [GEO-CHA-2018-011](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026471/) (SAMN42026471) | Caucasus-Iran hybrid zone | pass |
| [GEO-CHA-2018-013](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026472/) (SAMN42026472) | Caucasus-Iran hybrid zone | pass |
| [GEO-CHA-2018-020](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026475/) (SAMN42026475) | Caucasus-Iran hybrid zone | pass |
| [GEO-CHA-2018-021](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026476/) (SAMN42026476) | Caucasus-Iran hybrid zone | pass |
| [GEO-DGJ-2017-005](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026477/) (SAMN42026477) | Caucasus-Iran hybrid zone | pass |
| [GEO-DGJ-2017-009](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026479/) (SAMN42026479) | Caucasus-Iran hybrid zone | pass |
| [GEO-DGJ-2018-023](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026480/) (SAMN42026480) | Caucasus-Iran hybrid zone | pass |
| [GEO-DGJ-2018-025](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026481/) (SAMN42026481) | Caucasus-Iran hybrid zone | pass |
| [GEO-DGJ-2018-032](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026483/) (SAMN42026483) | Caucasus-Iran hybrid zone | pass |
| [GEO-DGJ-2018-033](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026484/) (SAMN42026484) | Caucasus-Iran hybrid zone | pass |
| [GEO-DGJ-2018-036](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026485/) (SAMN42026485) | Caucasus-Iran hybrid zone | pass |
| [GEO-DGJ-2018-038](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026486/) (SAMN42026486) | Caucasus-Iran hybrid zone | pass |
| [GEO-VAR-2018-001](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026487/) (SAMN42026487) | Caucasus-Iran hybrid zone | pass |
| [GEO-VAR-2018-002](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026488/) (SAMN42026488) | Caucasus-Iran hybrid zone | pass |
| [GEO-VAR-2018-008](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026489/) (SAMN42026489) | Caucasus-Iran hybrid zone | pass |
| [GEO-VAR-2018-012](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026490/) (SAMN42026490) | Caucasus-Iran hybrid zone | pass |
| [GEO-VAR-2018-013](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026491/) (SAMN42026491) | Caucasus-Iran hybrid zone | pass |
| [GEO-VAR-2018-015](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026492/) (SAMN42026492) | Caucasus-Iran hybrid zone | pass |
| [GEO-VAR-2018-017](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026493/) (SAMN42026493) | Caucasus-Iran hybrid zone | pass |
| [GEO-VAR-2018-018](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026494/) (SAMN42026494) | Caucasus-Iran hybrid zone | pass |
| [GEO-VVI-2018-001](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026495/) (SAMN42026495) | Caucasus-Iran hybrid zone | pass |
| [GEO-VVI-2018-002](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026496/) (SAMN42026496) | Caucasus-Iran hybrid zone | pass |
| [GEO-VVI-2018-004](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026498/) (SAMN42026498) | Caucasus-Iran hybrid zone | pass |
| [GEO-VVI-2018-007](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026499/) (SAMN42026499) | Caucasus-Iran hybrid zone | pass |
| [GEO-VVI-2018-010](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026500/) (SAMN42026500) | Caucasus-Iran hybrid zone | pass |
| [IR-ARD-2018-001](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026517/) (SAMN42026517) | Caucasus-Iran hybrid zone | pass |
| [IR-ARD-2018-002](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026518/) (SAMN42026518) | Caucasus-Iran hybrid zone | pass with notes |
| [IR-ARD-2018-003](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026519/) (SAMN42026519) | Caucasus-Iran hybrid zone | pass |
| [IR-ARD-2018-005](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026520/) (SAMN42026520) | Caucasus-Iran hybrid zone | pass |
| [IR-ARD-2018-006](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026521/) (SAMN42026521) | Caucasus-Iran hybrid zone | pass with notes |
| [IR-BAL-2017-001](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026525/) (SAMN42026525) | Caucasus-Iran hybrid zone | pass |
| [IR-BAL-2017-002](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026526/) (SAMN42026526) | Caucasus-Iran hybrid zone | pass |
| [IR-BAL-2017-003](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026527/) (SAMN42026527) | Caucasus-Iran hybrid zone | pass with notes |
| [IR-BAL-2017-004](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026528/) (SAMN42026528) | Caucasus-Iran hybrid zone | pass |
| [IR-BAL-2017-005](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026529/) (SAMN42026529) | Caucasus-Iran hybrid zone | pass |
| [IR-BAL-2017-006](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026530/) (SAMN42026530) | Caucasus-Iran hybrid zone | pass |
| [IR-BAL-2017-008](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026531/) (SAMN42026531) | Caucasus-Iran hybrid zone | pass |
| [IR-BAL-2017-009](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026532/) (SAMN42026532) | Caucasus-Iran hybrid zone | pass |
| [IR-BAL-2017-010](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026533/) (SAMN42026533) | Caucasus-Iran hybrid zone | pass |
| [IR-BAL-2017-011](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026534/) (SAMN42026534) | Caucasus-Iran hybrid zone | pass |
| [IR-BAL-2017-013](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026535/) (SAMN42026535) | Caucasus-Iran hybrid zone | pass |
| [IR-BAL-2017-014](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026536/) (SAMN42026536) | Caucasus-Iran hybrid zone | pass |
| [IR-ESF-2017-002](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026540/) (SAMN42026540) | Caucasus-Iran hybrid zone | pass |
| [IR-FIR-2018-004](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026543/) (SAMN42026543) | Caucasus-Iran hybrid zone | pass |
| [IR-FIR-2018-005](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026544/) (SAMN42026544) | Caucasus-Iran hybrid zone | pass |
| [IR-FIR-2018-006](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026545/) (SAMN42026545) | Caucasus-Iran hybrid zone | pass |
| [IR-FIR-2018-010](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026548/) (SAMN42026548) | Caucasus-Iran hybrid zone | pass |
| [IR-FIR-2018-015](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026552/) (SAMN42026552) | Caucasus-Iran hybrid zone | pass |
| [IR-HAS-2018-002](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026553/) (SAMN42026553) | Caucasus-Iran hybrid zone | pass |
| [IR-HAS-2018-004](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026554/) (SAMN42026554) | Caucasus-Iran hybrid zone | pass |
| [IR-HAS-2018-005](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026555/) (SAMN42026555) | Caucasus-Iran hybrid zone | pass |
| [IR-HAS-2018-007](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026556/) (SAMN42026556) | Caucasus-Iran hybrid zone | pass |
| [IR-HAS-2018-009](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026557/) (SAMN42026557) | Caucasus-Iran hybrid zone | pass |
| [IR-KIL-2018-001](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026558/) (SAMN42026558) | Caucasus-Iran hybrid zone | pass |
| [IR-KIL-2018-003](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026559/) (SAMN42026559) | Caucasus-Iran hybrid zone | pass |
| [IR-KIL-2018-005](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026560/) (SAMN42026560) | Caucasus-Iran hybrid zone | pass |
| [IR-KIL-2018-006](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026561/) (SAMN42026561) | Caucasus-Iran hybrid zone | pass |
| [IR-KIL-2018-008](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026562/) (SAMN42026562) | Caucasus-Iran hybrid zone | pass |
| [IR-KIL-2018-009](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026563/) (SAMN42026563) | Caucasus-Iran hybrid zone | pass |
| [IR-KIL-2018-011](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026564/) (SAMN42026564) | Caucasus-Iran hybrid zone | pass |
| [IR-KIL-2018-012](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026565/) (SAMN42026565) | Caucasus-Iran hybrid zone | pass |
| [IR-KIL-2018-015](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026567/) (SAMN42026567) | Caucasus-Iran hybrid zone | pass |
| [IR-KIL-2018-017](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026568/) (SAMN42026568) | Caucasus-Iran hybrid zone | pass |
| [IR-KIL-2018-018](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026569/) (SAMN42026569) | Caucasus-Iran hybrid zone | pass |
| [IR-KIL-2018-019](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026570/) (SAMN42026570) | Caucasus-Iran hybrid zone | pass |
| [IR-KIL-2018-021](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026571/) (SAMN42026571) | Caucasus-Iran hybrid zone | pass |
| [IR-QAZ-2018-001](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026572/) (SAMN42026572) | Caucasus-Iran hybrid zone | pass |
| [IR-QAZ-2018-002](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026573/) (SAMN42026573) | Caucasus-Iran hybrid zone | pass |
| [IR-QAZ-2018-003](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026574/) (SAMN42026574) | Caucasus-Iran hybrid zone | pass |
| [IR-QAZ-2018-004](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026575/) (SAMN42026575) | Caucasus-Iran hybrid zone | pass |
| [IR-QAZ-2018-006](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026576/) (SAMN42026576) | Caucasus-Iran hybrid zone | pass |
| [IR-QAZ-2018-007](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026577/) (SAMN42026577) | Caucasus-Iran hybrid zone | pass |
| [IR-QAZ-2018-009](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026578/) (SAMN42026578) | Caucasus-Iran hybrid zone | pass |
| [IR-QAZ-2018-010](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026579/) (SAMN42026579) | Caucasus-Iran hybrid zone | pass |
| [IR-QAZ-2018-012](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026580/) (SAMN42026580) | Caucasus-Iran hybrid zone | pass |
| [IR-SHA-2017-002](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026586/) (SAMN42026586) | Caucasus-Iran hybrid zone | pass |
| [IR-SHA-2017-009](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026590/) (SAMN42026590) | Caucasus-Iran hybrid zone | pass |
| [IR-SHA-2017-011](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026592/) (SAMN42026592) | Caucasus-Iran hybrid zone | pass |
| [IR-SHA-2017-017](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026595/) (SAMN42026595) | Caucasus-Iran hybrid zone | pass |
| [IR-TAB-2018-002](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026597/) (SAMN42026597) | Caucasus-Iran hybrid zone | pass |
| [IR-TAB-2018-006](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026598/) (SAMN42026598) | Caucasus-Iran hybrid zone | pass |
| [IR-TAB-2018-007](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026599/) (SAMN42026599) | Caucasus-Iran hybrid zone | pass |
| [IR-TAB-2018-008](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026600/) (SAMN42026600) | Caucasus-Iran hybrid zone | pass |
| [IR-TAB-2018-009](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026601/) (SAMN42026601) | Caucasus-Iran hybrid zone | pass |
| [IR-TAB-2018-010](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026602/) (SAMN42026602) | Caucasus-Iran hybrid zone | pass |
| [BA-TRE-2019-001](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026425/) (SAMN42026425) | Western O. melanoleuca | pass |
| [BA-TRE-2019-002](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026426/) (SAMN42026426) | Western O. melanoleuca | pass |
| [BA-TRE-2019-007](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026427/) (SAMN42026427) | Western O. melanoleuca | pass |
| [BA-TRE-2019-008](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026428/) (SAMN42026428) | Western O. melanoleuca | pass |
| [BA-TRE-2019-009](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026429/) (SAMN42026429) | Western O. melanoleuca | pass |
| [BU-DEV-2019-022](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026431/) (SAMN42026431) | Western O. melanoleuca | pass |
| [BU-KAL-2019-015](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026438/) (SAMN42026438) | Western O. melanoleuca | pass |
| [BU-KRO-2019-024](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026440/) (SAMN42026440) | Western O. melanoleuca | pass |
| [BU-KRO-2019-025](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026441/) (SAMN42026441) | Western O. melanoleuca | pass |
| [BU-KRO-2019-026](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026442/) (SAMN42026442) | Western O. melanoleuca | pass |
| [BU-KRO-2019-027](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026443/) (SAMN42026443) | Western O. melanoleuca | pass |
| [BU-MAD-2019-028](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026444/) (SAMN42026444) | Western O. melanoleuca | pass |
| [BU-MAD-2019-029](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026445/) (SAMN42026445) | Western O. melanoleuca | pass |
| [GR-ATT-2019-007](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026502/) (SAMN42026502) | Western O. melanoleuca | pass |
| [GR-DIS-2019-017](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026504/) (SAMN42026504) | Western O. melanoleuca | pass |
| [GR-EVV-2019-001](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026506/) (SAMN42026506) | Western O. melanoleuca | pass |
| [GR-EVV-2019-005](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026507/) (SAMN42026507) | Western O. melanoleuca | pass |
| [GR-GAL-2019-015](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026509/) (SAMN42026509) | Western O. melanoleuca | pass |
| [GR-LES-2017-002](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026510/) (SAMN42026510) | Western O. melanoleuca | pass |
| [GR-LES-2017-004](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026511/) (SAMN42026511) | Western O. melanoleuca | pass |
| [GR-LES-2017-005](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026512/) (SAMN42026512) | Western O. melanoleuca | pass |
| [GR-LES-2017-006](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026513/) (SAMN42026513) | Western O. melanoleuca | pass |
| [GR-LES-2017-007](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026514/) (SAMN42026514) | Western O. melanoleuca | pass |
| [GR-LES-2017-008](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026515/) (SAMN42026515) | Western O. melanoleuca | pass |
| [GR-SAT-2019-023](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026516/) (SAMN42026516) | Western O. melanoleuca | pass |
| [IT-GRA-2019-001](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026604/) (SAMN42026604) | Western O. melanoleuca | pass |
| [IT-GRA-2019-002](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026605/) (SAMN42026605) | Western O. melanoleuca | pass |
| [IT-GRA-2019-006](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026607/) (SAMN42026607) | Western O. melanoleuca | pass |
| [IT-GRA-2019-007](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026608/) (SAMN42026608) | Western O. melanoleuca | pass |
| [IT-GRA-2019-009](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026609/) (SAMN42026609) | Western O. melanoleuca | pass |
| [IT-GRA-2019-010](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026610/) (SAMN42026610) | Western O. melanoleuca | pass |
| [IT-GRA-2019-012](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026611/) (SAMN42026611) | Western O. melanoleuca | pass |
| [MN-MUR-2019-010](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026621/) (SAMN42026621) | Western O. melanoleuca | pass |
| [MN-ULC-2019-011](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026622/) (SAMN42026622) | Western O. melanoleuca | pass |
| [MN-ULC-2019-014](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026623/) (SAMN42026623) | Western O. melanoleuca | pass |
| [MN-ULC-2019-015](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026624/) (SAMN42026624) | Western O. melanoleuca | pass |
| [MN-VIR-2019-002](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026625/) (SAMN42026625) | Western O. melanoleuca | pass |
| [RO-CHE-2019-009](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026635/) (SAMN42026635) | Western O. melanoleuca | pass |

</details>

## Open questions

2 questions are still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC6](decisions.md#dec6) | Should birds recorded as melanoleuca x pleschanka hybrids, or sampled in the old Caucasus-Iran hybrid zone, be withheld from the O. melanoleuca default cohort? | interim: no hybrid flag; retained if otherwise eligible, with the note "recorded as Oenanthe melanoleuca x Oenanthe pleschanka" on hybrid-labelled birds, a hybrid-zone note on Iranian birds and a separate Caucasus-Iran population so analysts can exclude them | 92 |
| [DEC8](decisions.md#dec8) | Do the records (western locality, O. melanoleuca) of SAMN42026606, SAMN42026430, SAMN42026620, SAMN42026503 and SAMN42026505 describe the DNA sequenced under them? | interim: unresolved; recorded localities and types kept with an attention note; the birds are withheld from the default cohort by the divergent flag (DEC7) and should not represent their sites | 5 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 135 pass · 3 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **124 of 127** samples in the default cohort.

**IR-ARD-2018-002** (SAMN42026518) · pass with notes · in the default cohort  
recorded as Oenanthe melanoleuca x Oenanthe pleschanka; northern Iran melanoleuca x pleschanka hybrid zone; DNA quality note: raw calls show a heterozygote excess (raw F -0.084, the lowest) in a library with 41.5% duplicates, standard filters remove most

**IR-ARD-2018-006** (SAMN42026521) · pass with notes · in the default cohort  
northern Iran melanoleuca x pleschanka hybrid zone; DNA quality note: raw calls show excess allele-imbalanced, transversion-enriched heterozygotes (pipeline F -0.145, the lowest), standard filters remove most

**IR-BAL-2017-003** (SAMN42026527) · pass with notes · in the default cohort  
northern Iran melanoleuca x pleschanka hybrid zone; DNA quality note: Z-chromosome depth and heterozygosity indicate a female although recorded as male, lowest mapping and proper-pair rates, consistent with unassembled W reads

## Sampling locations

![Sampling sites across the breeding range: western O. melanoleuca in the Balkans, Italy and Greece, and the Caucasus-Iran melanoleuca x pleschanka hybrid zone; unassigned birds (grey) include the eight genetically divergent birds and one possible hybrid.](figures/map.png)

Sampling sites across the breeding range: western O. melanoleuca in the Balkans, Italy and Greece, and the Caucasus-Iran melanoleuca x pleschanka hybrid zone; unassigned birds (grey) include the eight genetically divergent birds and one possible hybrid.

1 of 139 samples have no coordinates and are not shown (Caucasus-Iran hybrid zone 1). Marker size shows the number of samples at a site.

## Population structure

![PC1 runs from western O. melanoleuca to the pleschanka-rich east of the Iranian hybrid zone; hollow points are the projected divergent cluster, the possible hybrid and a set-aside first-degree relative.](figures/pca.png)

PC1 runs from western O. melanoleuca to the pleschanka-rich east of the Iranian hybrid zone; hollow points are the projected divergent cluster, the possible hybrid and a set-aside first-degree relative.

128 fitted, 10 projected, 1 not in the PCA. 8,503 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Two likely first-degree pairs stand far above the background; one deep Iranian pair is a weaker relative; all other leads sit in the background tail of a structured, admixed cohort.](figures/relatedness.png)

Two likely first-degree pairs stand far above the background; one deep Iranian pair is a weaker relative; all other leads sit in the background tail of a structured, admixed cohort.

9453 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 9 measured samples are assigned to no population; their pairs are shown separately.

[9453 of 9591 possible pairs (TSV)](kinship.tsv) among 139 samples were measured. 138 pairs have no usable measurement; a missing pair is not evidence that two samples are unrelated. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Filtered F rises steeply below about 13x median depth, and the unassigned birds (grey, mostly the divergent cluster) sit high at every depth: read heterozygosity against depth and ancestry before treating it as inbreeding or a DNA problem.](figures/heterozygosity.png)

Filtered F rises steeply below about 13x median depth, and the unassigned birds (grey, mostly the divergent cluster) sit high at every depth: read heterozygosity against depth and ancestry before treating it as inbreeding or a DNA problem.

138 of 139 samples have filtered estimates. Pipeline F is available for 138 of them.

## Populations

### Western O. melanoleuca

39 samples. Western O. melanoleuca: birds from the Balkans, Italy, Greece and Bulgaria, plus two Pontic-coast birds recorded as hybrids (SAMN42026438, SAMN42026635) that score as western at cluster-informative sites. One end of PC1 in the report PCA (fitted birds about +0.10 to +0.17); filtered KING among them median -0.026 against -0.06 with Iranian birds; they carry few eastern (pleschanka-associated) alleles (share 0.13-0.17 at sites separating the divergent cluster from western birds, investigations/pontic_ancestry.py). Residual structure: Italian (IT-GRA) and Montenegrin coastal (MN-ULC) birds separate on PC2, and Lesvos (GR-LES) birds lie slightly toward the east on PC1. Includes the genome individual SAMN42026508.

### Caucasus-Iran hybrid zone

90 samples. Caucasus-Iran O. melanoleuca x O. pleschanka hybrid zone: all Georgian and Iranian birds, whether recorded as O. melanoleuca or as hybrids (the two labels do not separate genetically, [DEC6](decisions.md#dec6)). [P2:Introduction] describes "a stable hybrid zone in northern Iran that is characterized by extensive admixture and gradual transitions in genetic ancestry". In the report PCA these birds form a continuous PC1 cline from north-western Iran and Georgia (about -0.02 to -0.05) to the easternmost Iranian sites (IR-SHA, IR-ESF, about -0.12), matching the described west-to-east increase in pleschanka ancestry; filtered KING within Iran median 0.019, Georgia-Iran 0.005, both against about -0.06 with western birds. Kept as one group because the cline is continuous; analysts wanting O. melanoleuca without pleschanka ancestry should exclude it (open [DEC6](decisions.md#dec6)). Residual structure: the eight GEO-VAR birds of south-western Georgia form a distinct subgroup on PC2-PC4.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
