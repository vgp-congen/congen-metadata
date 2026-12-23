# *Haliaeetus albicilla* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**52 of 96** samples in the default cohort across 3 populations. **61 of 96** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **96** |  |
| Individual WGS of this species | **96** |  |
| Pass QC | **61** | −35 failed QC |
| Wild or possibly wild | **61** |  |
| Eligible for selection | **57** | −4 withheld (see below) |
| Default cohort | **52** | −5 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **46** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Northwest Europe (Norway and reintroduced British and Irish birds) | 93 | 58 | 58 | 49 | 43 |
| East Asia | 2 | 2 | 2 | 2 | 2 |
| Greenland | 1 | 1 | 1 | 1 | 1 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>44 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [95588](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070483/) (SAMEA117070483) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95589](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070484/) (SAMEA117070484) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95592](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070487/) (SAMEA117070487) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95593](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070488/) (SAMEA117070488) | Northwest Europe (Norway and reintroduced British and Irish birds) | **DNA quality** | flag: DNA quality concern (low-level mixed DNA: secondary allele-balance modes near 10-15% and 85-95% ALT and other-allele reads at homozygous calls). Check a read-based contamination estimate before use |  |
| [95594](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070489/) (SAMEA117070489) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95595](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070490/) (SAMEA117070490) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95596](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070491/) (SAMEA117070491) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95597](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070492/) (SAMEA117070492) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95599](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070494/) (SAMEA117070494) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95600](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070495/) (SAMEA117070495) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95603](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070498/) (SAMEA117070498) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95604](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070499/) (SAMEA117070499) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95606](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070501/) (SAMEA117070501) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95607](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070502/) (SAMEA117070502) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95608](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070503/) (SAMEA117070503) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95611](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070506/) (SAMEA117070506) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: depth below 5× (1.5×) |  |
| [95612](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070507/) (SAMEA117070507) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95617](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070512/) (SAMEA117070512) | Northwest Europe (Norway and reintroduced British and Irish birds) | **DNA quality** | flag: DNA quality concern (heterozygote excess and excess W-chromosome calls in a male at 7x). Check a read-based contamination estimate against cohort allele frequencies and read depth at female-specific W positions | [DEC9](decisions.md#dec9), [DEC22](decisions.md#dec22) |
| [95618](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070513/) (SAMEA117070513) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.84); depth below 5× (0.3×) |  |
| [95619](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070514/) (SAMEA117070514) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.96); depth below 5× (0.1×) |  |
| [95621](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070516/) (SAMEA117070516) | Northwest Europe (Norway and reintroduced British and Irish birds) | **Relatedness** | Close relative of 95644 (high confidence). 95644 was kept | [DEC15](decisions.md#dec15) |
| [95622](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070517/) (SAMEA117070517) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95624](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070519/) (SAMEA117070519) | Northwest Europe (Norway and reintroduced British and Irish birds) | **Relatedness** | Close relative of 95650 (moderate confidence). 95650 was kept | [DEC16](decisions.md#dec16) |
| [95627](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070522/) (SAMEA117070522) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95630](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070525/) (SAMEA117070525) | Northwest Europe (Norway and reintroduced British and Irish birds) | **DNA quality** | flag: DNA quality concern (low-level mixed DNA: secondary allele-balance modes near 10-15% and 85-95% ALT and other-allele reads at homozygous calls). Check a read-based contamination estimate before use |  |
| [95634](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070529/) (SAMEA117070529) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: depth below 5× (1.9×) |  |
| [95639](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070534/) (SAMEA117070534) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: depth below 5× (4.6×) |  |
| [95642](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070537/) (SAMEA117070537) | Northwest Europe (Norway and reintroduced British and Irish birds) | **Relatedness** | Close relative of 95591 (high confidence). 95591 was kept | [DEC9](decisions.md#dec9) |
| [95649](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070544/) (SAMEA117070544) | Northwest Europe (Norway and reintroduced British and Irish birds) | **Relatedness** | Possible relative of 95677 (moderate confidence). 95677 was kept | [DEC17](decisions.md#dec17) |
| [95651](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070546/) (SAMEA117070546) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95654](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070549/) (SAMEA117070549) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95661](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070556/) (SAMEA117070556) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95662](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070557/) (SAMEA117070557) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95663](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070558/) (SAMEA117070558) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95664](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070559/) (SAMEA117070559) | Northwest Europe (Norway and reintroduced British and Irish birds) | **Relatedness** | Close relative of 95656 (high confidence). 95656 was kept | [DEC14](decisions.md#dec14) |
| [95665](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070560/) (SAMEA117070560) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95666](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070561/) (SAMEA117070561) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95670](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070565/) (SAMEA117070565) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95671](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070566/) (SAMEA117070566) | Northwest Europe (Norway and reintroduced British and Irish birds) | **DNA quality** | flag: DNA quality concern (low-level mixed DNA: secondary allele-balance modes near 10-15% and 85-95% ALT and other-allele reads at homozygous calls). Check a read-based contamination estimate before use |  |
| [95675](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070570/) (SAMEA117070570) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95678](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070573/) (SAMEA117070573) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95679](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070574/) (SAMEA117070574) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) |  |
| [95680](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070575/) (SAMEA117070575) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: mixed DNA (genome-wide allele-balance distortion) | [DEC12](decisions.md#dec12) |
| [95682](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070577/) (SAMEA117070577) | Northwest Europe (Norway and reintroduced British and Irish birds) | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.65); depth below 5× (1.1×) |  |

</details>

<details>
<summary>Samples in the default cohort (52)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Draft genome sequence of White-tailed eagle](https://www.ncbi.nlm.nih.gov/biosample/SAMD00156790/) (SAMD00156790) | East Asia | pass |
| [Haliaeetus albicilla](https://www.ncbi.nlm.nih.gov/biosample/SAMN08398476/) (SAMN08398476) | East Asia | pass |
| [BGI_N329](https://www.ncbi.nlm.nih.gov/biosample/SAMN02333670/) (SAMN02333670) | Greenland | pass |
| [95590](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070485/) (SAMEA117070485) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95591](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070486/) (SAMEA117070486) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95598](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070493/) (SAMEA117070493) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95601](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070496/) (SAMEA117070496) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95602](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070497/) (SAMEA117070497) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95605](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070500/) (SAMEA117070500) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass with notes |
| [95609](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070504/) (SAMEA117070504) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95610](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070505/) (SAMEA117070505) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95613](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070508/) (SAMEA117070508) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95614](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070509/) (SAMEA117070509) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95615](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070510/) (SAMEA117070510) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95616](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070511/) (SAMEA117070511) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass with notes |
| [95620](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070515/) (SAMEA117070515) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95623](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070518/) (SAMEA117070518) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95625](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070520/) (SAMEA117070520) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass with notes |
| [95626](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070521/) (SAMEA117070521) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95628](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070523/) (SAMEA117070523) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95632](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070527/) (SAMEA117070527) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95633](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070528/) (SAMEA117070528) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95635](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070530/) (SAMEA117070530) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95636](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070531/) (SAMEA117070531) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95637](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070532/) (SAMEA117070532) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95638](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070533/) (SAMEA117070533) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95640](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070535/) (SAMEA117070535) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95641](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070536/) (SAMEA117070536) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95643](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070538/) (SAMEA117070538) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95644](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070539/) (SAMEA117070539) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95645](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070540/) (SAMEA117070540) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95646](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070541/) (SAMEA117070541) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95647](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070542/) (SAMEA117070542) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95648](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070543/) (SAMEA117070543) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95650](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070545/) (SAMEA117070545) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95652](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070547/) (SAMEA117070547) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95653](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070548/) (SAMEA117070548) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95656](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070551/) (SAMEA117070551) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95657](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070552/) (SAMEA117070552) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95658](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070553/) (SAMEA117070553) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass with notes |
| [95659](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070554/) (SAMEA117070554) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95660](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070555/) (SAMEA117070555) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass with notes |
| [95667](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070562/) (SAMEA117070562) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95668](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070563/) (SAMEA117070563) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95669](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070564/) (SAMEA117070564) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95672](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070567/) (SAMEA117070567) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95673](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070568/) (SAMEA117070568) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass with notes |
| [95674](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070569/) (SAMEA117070569) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95676](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070571/) (SAMEA117070571) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95677](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070572/) (SAMEA117070572) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95681](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070576/) (SAMEA117070576) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |
| [95683](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117070578/) (SAMEA117070578) | Northwest Europe (Norway and reintroduced British and Irish birds) | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 50 pass · 7 pass with notes · 4 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **46 of 52** samples in the default cohort.

**95593** (SAMEA117070488) · pass with concern · outside the cohort  
flag: DNA quality concern (low-level mixed DNA: secondary allele-balance modes near 10-15% and 85-95% ALT and other-allele reads at homozygous calls). Check a read-based contamination estimate before use; translocated as a nestling from Scotland to the Isle of Wight (reintroduction); reintroduced population (Scotland)

**95605** (SAMEA117070500) · pass with notes · in the default cohort  
DNA quality note: trace secondary allele-balance modes and other-allele reads at homozygous calls suggest a trace of DNA from another eagle, with ordinary heterozygosity; translocated as a nestling from Scotland to the Isle of Wight (reintroduction); reintroduced population (Scotland)

**95616** (SAMEA117070511) · pass with notes · in the default cohort  
DNA quality note: trace secondary allele-balance modes and other-allele reads at homozygous calls suggest a trace of DNA from another eagle, with ordinary heterozygosity; Irish reintroduction programme bird (Norwegian donor chick or Irish-hatched chick)

**95617** (SAMEA117070512) · pass with concern · outside the cohort  
flag: DNA quality concern (heterozygote excess and excess W-chromosome calls in a male at 7x). Check a read-based contamination estimate against cohort allele frequencies and read depth at female-specific W positions; flag: anomalous pattern in QC review (low mapping rate); Irish reintroduction programme bird (Norwegian donor chick or Irish-hatched chick)

**95625** (SAMEA117070520) · pass with notes · in the default cohort  
DNA quality note: trace secondary allele-balance modes and other-allele reads at homozygous calls suggest a trace of DNA from another eagle, with ordinary heterozygosity

**95630** (SAMEA117070525) · pass with concern · outside the cohort  
flag: DNA quality concern (low-level mixed DNA: secondary allele-balance modes near 10-15% and 85-95% ALT and other-allele reads at homozygous calls). Check a read-based contamination estimate before use

**95642** (SAMEA117070537) · pass with notes · outside the cohort  
DNA quality note: a trace secondary allele-balance mode near 85-95% ALT suggests a trace of DNA from another eagle, with ordinary heterozygosity; flag: anomalous pattern in QC review (low mapping rate)

**95658** (SAMEA117070553) · pass with notes · in the default cohort  
DNA quality note: trace secondary allele-balance modes and other-allele reads at homozygous calls suggest a trace of DNA from another eagle, with ordinary heterozygosity; translocated as a nestling from western Norway to East Scotland (reintroduction)

**95660** (SAMEA117070555) · pass with notes · in the default cohort  
DNA quality note: trace secondary allele-balance modes and other-allele reads at homozygous calls suggest a trace of DNA from another eagle, with ordinary heterozygosity; translocated as a nestling from western Norway to East Scotland (reintroduction)

**95671** (SAMEA117070566) · pass with concern · outside the cohort  
flag: DNA quality concern (low-level mixed DNA: secondary allele-balance modes near 10-15% and 85-95% ALT and other-allele reads at homozygous calls). Check a read-based contamination estimate before use; translocated as a nestling from western Norway to East Scotland (reintroduction)

**95673** (SAMEA117070568) · pass with notes · in the default cohort  
DNA quality note: trace secondary allele-balance modes and other-allele reads at homozygous calls suggest a trace of DNA from another eagle, with ordinary heterozygosity; reintroduced population (Scotland)

## Heterozygosity

![Mixed-DNA failures (crosses) sit far below everyone else in heterozygosity deficit at ordinary depth, in every collection; the Greenland bird is the most homozygous because its population is isolated, not because of DNA quality.](figures/heterozygosity.png)

Mixed-DNA failures (crosses) sit far below everyone else in heterozygosity deficit at ordinary depth, in every collection; the Greenland bird is the most homozygous because its population is isolated, not because of DNA quality.

91 of 96 samples have filtered estimates. Pipeline F is available for 91 of them.

## Depth and missingness

![The fixed criteria fail only six low-depth samples (three also above 0.50 missingness); the mixed-DNA failures pass both numerical criteria and were failed on genotype evidence (DEC2, DEC21), four of them with low mapping rates.](figures/qc.png)

The fixed criteria fail only six low-depth samples (three also above 0.50 missingness); the mixed-DNA failures pass both numerical criteria and were failed on genotype evidence ([DEC2](decisions.md#dec2), [DEC21](decisions.md#dec21)), four of them with low mapping rates.

96 of 96 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Population structure

![European birds form one continuous cloud with no split by collection; the two East Asian birds separate on PC3 and the Greenland bird on PC4.](figures/pca.png)

European birds form one continuous cloud with no split by collection; the two East Asian birds separate on PC3 and the Greenland bird on PC4.

52 fitted, 5 projected, 39 not in the PCA. 36,408 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Four first-degree or likely first-degree pairs among passing wild birds; one of each is left out of the default cohort. Mixed-DNA samples raise KING with everyone and fail QC.](figures/relatedness.png)

Four first-degree or likely first-degree pairs among passing wild birds; one of each is left out of the default cohort. Mixed-DNA samples raise KING with everyone and fail QC.

4095 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[4095 of 4560 possible pairs (TSV)](kinship.tsv) among 96 samples were measured. 465 pairs have no usable measurement; a missing pair is not evidence that two samples are unrelated. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### Northwest Europe (Norway and reintroduced British and Irish birds)

93 samples. All Scottish releases used nestlings from Norway ("All three phases have used birds sourced from Norway" [D2]); the East Scotland birds came from western Norway [P1:Methods 2.1]; the Isle of Wight birds come from Scottish nests [D4] and the Irish birds from Norway [D5] [D6]. Genetically the collections overlap: the report PCA (38,527 sites; PC1 4.7%, PC2 3.2% of variance) shows one continuous cloud with Norway, East Scotland, West Scotland, Isle of Wight and Kerry birds interleaved, and first-degree relatives link Norway with East Scotland, the Isle of Wight and Kerry (pairs.tsv). One population of recent common (western Norwegian) ancestry; internal family structure, and the mixed-DNA samples cannot be placed genetically (assigned by collection, [DEC18](decisions.md#dec18)).

### East Asia

2 samples. The Hokkaido bird and the Korean wintering bird separate together from all European birds on PC3 of the report PCA (scores about -0.48 and -0.52 against at most 0.19 for European birds) and both sit apart from Europe in KING ([KS(SAMD00156790):median_king=-0.1231], [KS(SAMN08398476):median_king=-0.1660] against about -0.02 for European birds). Two birds only; breeding origin of the Korean bird unknown ([DEC18](decisions.md#dec18)).

### Greenland

1 samples. The Greenland male is recorded by its providers as Haliaeetus albicilla groenlandicus [D1] and is the most distinct and homozygous bird ([KS(SAMN02333670):filtered_F=0.5816], [KS(SAMN02333670):median_king=-0.9953]), alone on PC4 of the report PCA (-0.85). One bird of an isolated island population ([DEC18](decisions.md#dec18)).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
