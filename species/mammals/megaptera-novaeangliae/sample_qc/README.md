# *Megaptera novaeangliae* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**3 of 16** samples in the default cohort across 2 populations. **3 of 16** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **16** |  |
| Individual WGS of this species | **15** | −1 pools, non-WGS or other species |
| Pass QC | **3** | −12 failed QC |
| Wild or possibly wild | **3** |  |
| Eligible for selection | **3** |  |
| Default cohort | **3** |  |
| Strict subset (also `dna_quality = pass`) | **3** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| North Atlantic | 2 | 1 | 1 | 1 | 1 |
| Southern Ocean | 12 | 0 | 0 | 0 | 0 |
| *Unassigned* | 2 | 2 | 2 | 2 | 2 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Salt](https://www.ncbi.nlm.nih.gov/biosample/SAMN10585801/) (SAMN10585801) | North Atlantic | **QC failure** | non-WGS: Hi-C/Chicago | [DEC5](decisions.md#dec5), [DEC9](decisions.md#dec9) |
| [SG07](https://www.ncbi.nlm.nih.gov/biosample/SAMN47936822/) (SAMN47936822) | Southern Ocean | **QC failure** | QC fail: pervasive spurious C&gt;T/G&gt;A heterozygotes consistent with post-mortem DNA damage | [DEC2](decisions.md#dec2) |
| [SG15](https://www.ncbi.nlm.nih.gov/biosample/SAMN47936823/) (SAMN47936823) | Southern Ocean | **QC failure** | QC fail: pervasive spurious C&gt;T/G&gt;A heterozygotes consistent with post-mortem DNA damage | [DEC2](decisions.md#dec2) |
| [SG26](https://www.ncbi.nlm.nih.gov/biosample/SAMN47936824/) (SAMN47936824) | Southern Ocean | **QC failure** | QC fail: pervasive spurious C&gt;T/G&gt;A heterozygotes consistent with post-mortem DNA damage | [DEC2](decisions.md#dec2) |
| [SG36](https://www.ncbi.nlm.nih.gov/biosample/SAMN47936825/) (SAMN47936825) | Southern Ocean | **QC failure** | QC fail: pervasive spurious C&gt;T/G&gt;A heterozygotes consistent with post-mortem DNA damage | [DEC2](decisions.md#dec2) |
| [SG37](https://www.ncbi.nlm.nih.gov/biosample/SAMN47936826/) (SAMN47936826) | Southern Ocean | **QC failure** | QC fail: pervasive spurious C&gt;T/G&gt;A heterozygotes consistent with post-mortem DNA damage | [DEC2](decisions.md#dec2) |
| [SG38](https://www.ncbi.nlm.nih.gov/biosample/SAMN47936827/) (SAMN47936827) | Southern Ocean | **QC failure** | QC fail: pervasive spurious C&gt;T/G&gt;A heterozygotes consistent with post-mortem DNA damage | [DEC2](decisions.md#dec2) |
| [SG39](https://www.ncbi.nlm.nih.gov/biosample/SAMN47936828/) (SAMN47936828) | Southern Ocean | **QC failure** | QC fail: pervasive spurious C&gt;T/G&gt;A heterozygotes consistent with post-mortem DNA damage | [DEC2](decisions.md#dec2) |
| [SG42](https://www.ncbi.nlm.nih.gov/biosample/SAMN47936829/) (SAMN47936829) | Southern Ocean | **QC failure** | QC fail: pervasive spurious C&gt;T/G&gt;A heterozygotes consistent with post-mortem DNA damage | [DEC2](decisions.md#dec2) |
| [SG44](https://www.ncbi.nlm.nih.gov/biosample/SAMN47936830/) (SAMN47936830) | Southern Ocean | **QC failure** | QC fail: pervasive spurious C&gt;T/G&gt;A heterozygotes consistent with post-mortem DNA damage | [DEC2](decisions.md#dec2) |
| [SG45](https://www.ncbi.nlm.nih.gov/biosample/SAMN47936831/) (SAMN47936831) | Southern Ocean | **QC failure** | QC fail: pervasive spurious C&gt;T/G&gt;A heterozygotes consistent with post-mortem DNA damage | [DEC2](decisions.md#dec2) |
| [SG51](https://www.ncbi.nlm.nih.gov/biosample/SAMN47936832/) (SAMN47936832) | Southern Ocean | **QC failure** | QC fail: pervasive spurious C&gt;T/G&gt;A heterozygotes consistent with post-mortem DNA damage | [DEC2](decisions.md#dec2) |
| [SG54](https://www.ncbi.nlm.nih.gov/biosample/SAMN47936833/) (SAMN47936833) | Southern Ocean | **QC failure** | QC fail: pervasive spurious C&gt;T/G&gt;A heterozygotes consistent with post-mortem DNA damage | [DEC2](decisions.md#dec2) |

<details>
<summary>Samples in the default cohort (3)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Mno_8087](https://www.ncbi.nlm.nih.gov/biosample/SAMN07201759/) (SAMN07201759) | North Atlantic | pass |
| [Humpback](https://www.ncbi.nlm.nih.gov/biosample/SAMN37420686/) (SAMN37420686) | — | pass |
| [Sample2559](https://www.ncbi.nlm.nih.gov/biosample/SAMN25565065/) (SAMN25565065) | — | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 3 pass.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **3 of 3** samples in the default cohort.

## Depth and missingness

![Every sample clears the depth and missingness criteria; the 12 historical bones (crosses) fail by judgement for DNA damage and Salt fails as non-WGS, so their failures do not show on these axes.](figures/qc.png)

Every sample clears the depth and missingness criteria; the 12 historical bones (crosses) fail by judgement for DNA damage and Salt fails as non-WGS, so their failures do not show on these axes.

16 of 16 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Damage-inflated heterozygote calls push the historical bones far below the modern whales in F; the modern whales' high F (about 0.89) is an artefact of a panel built mostly from damage sites, not inbreeding (their transversion F is 0.09-0.13).](figures/heterozygosity.png)

Damage-inflated heterozygote calls push the historical bones far below the modern whales in F; the modern whales' high F (about 0.89) is an artefact of a panel built mostly from damage sites, not inbreeding (their transversion F is 0.09-0.13).

15 of 16 samples have filtered estimates. Pipeline F is available for 15 of them.

## Populations

### North Atlantic

2 samples. Published ocean-basin structure: PC1 separates North Atlantic from Southern Ocean humpbacks [P1:Supplementary Text, fig. S4]. Assignment is extrapolated from each whale's documented ocean basin: Salt was biopsied in the Gulf of Maine [P2:Methods] (the same region as P1's North Atlantic samples) and P2 calls the Árnason whale "a second North Atlantic humpback whale" [P2:Results]. Not tested with our data: Salt is non-WGS and the QC panel is dominated by damage sites; Mno_8087 is less similar to the two undocumented modern whales than they are to each other (filtered KING -0.12 vs -0.02), consistent with a different basin.

### Southern Ocean

12 samples. Direct assignment by P1: all 12 historical bones are "Southern Ocean", epoch "Historical" [P1:Table S2], and P1's PCA places the historical and contemporary Southern Ocean samples in one cluster apart from the North Atlantic [P1:Supplementary Text, fig. S4]. These are early 20th-century (pre-depletion) animals; P1 reports some temporal differentiation at K = 3 [P1:Supplementary Text]. All fail QC here.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
