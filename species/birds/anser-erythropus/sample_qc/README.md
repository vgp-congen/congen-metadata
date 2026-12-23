# *Anser erythropus* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**18 of 24** samples in the default cohort across 2 populations. **23 of 24** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **24** |  |
| Individual WGS of this species | **24** |  |
| Pass QC | **23** | −1 failed QC |
| Wild or possibly wild | **20** | −3 captive, bred line or unknown |
| Eligible for selection | **20** |  |
| Default cohort | **18** | −2 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **16** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Swedish (Fennoscandian, Swedish breeding population) | 11 | 11 | 11 | 10 | 8 |
| Russian and Norwegian (Western Main and Norwegian Fennoscandian) | 9 | 9 | 9 | 8 | 8 |
| *Unassigned* | 4 | 3 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [P7752_112](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456495/) (SAMEA7456495) | Russian and Norwegian (Western Main and Norwegian Fennoscandian) | **Relatedness** | Close relative of P7752_113 (high confidence). P7752_113 was kept | [DEC3](decisions.md#dec3), [DEC12](decisions.md#dec12) |
| [P7752_106](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456489/) (SAMEA7456489) | Swedish (Fennoscandian, Swedish breeding population) | **Relatedness** | Close relative of P7752_101 (high confidence). P7752_101 was kept | [DEC11](decisions.md#dec11) |
| [AnEr01U01](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104378304/) (SAMEA104378304) | — | **Sample type** | type captive (possible) | [DEC10](decisions.md#dec10) |
| [AnEr01U01b](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262532/) (SAMEA112262532) | — | **Sample type** | type unknown | [DEC8](decisions.md#dec8) |
| [AnEr01U02](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262533/) (SAMEA112262533) | — | **Sample type** | type captive (possible) | [DEC9](decisions.md#dec9) |
| [P7752_110](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456493/) (SAMEA7456493) | — | **QC failure** | QC fail: genotypes combine two birds (runs of lab IDs P7752_110 and P7752_111 merged) | [DEC4](decisions.md#dec4) |

<details>
<summary>Samples in the default cohort (18)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [P7752_113](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456496/) (SAMEA7456496) | Russian and Norwegian (Western Main and Norwegian Fennoscandian) | pass |
| [P7752_114](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456497/) (SAMEA7456497) | Russian and Norwegian (Western Main and Norwegian Fennoscandian) | pass |
| [P7752_115](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456498/) (SAMEA7456498) | Russian and Norwegian (Western Main and Norwegian Fennoscandian) | pass |
| [P7752_116](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456499/) (SAMEA7456499) | Russian and Norwegian (Western Main and Norwegian Fennoscandian) | pass |
| [P7752_117](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456500/) (SAMEA7456500) | Russian and Norwegian (Western Main and Norwegian Fennoscandian) | pass |
| [P7752_119](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456501/) (SAMEA7456501) | Russian and Norwegian (Western Main and Norwegian Fennoscandian) | pass |
| [P7752_120](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456502/) (SAMEA7456502) | Russian and Norwegian (Western Main and Norwegian Fennoscandian) | pass |
| [P7752_121](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456503/) (SAMEA7456503) | Russian and Norwegian (Western Main and Norwegian Fennoscandian) | pass |
| [AnEr01U03](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262534/) (SAMEA112262534) | Swedish (Fennoscandian, Swedish breeding population) | pass |
| [P7752_101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456484/) (SAMEA7456484) | Swedish (Fennoscandian, Swedish breeding population) | pass |
| [P7752_102](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456485/) (SAMEA7456485) | Swedish (Fennoscandian, Swedish breeding population) | pass |
| [P7752_103](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456486/) (SAMEA7456486) | Swedish (Fennoscandian, Swedish breeding population) | pass |
| [P7752_104](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456487/) (SAMEA7456487) | Swedish (Fennoscandian, Swedish breeding population) | pass with notes |
| [P7752_105](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456488/) (SAMEA7456488) | Swedish (Fennoscandian, Swedish breeding population) | pass with notes |
| [P7752_107](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456490/) (SAMEA7456490) | Swedish (Fennoscandian, Swedish breeding population) | pass |
| [P7752_108](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456491/) (SAMEA7456491) | Swedish (Fennoscandian, Swedish breeding population) | pass |
| [P7752_109](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456492/) (SAMEA7456492) | Swedish (Fennoscandian, Swedish breeding population) | pass |
| [P7752_111](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456494/) (SAMEA7456494) | Swedish (Fennoscandian, Swedish breeding population) | pass |

</details>

## Open questions

1 question is still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC8](decisions.md#dec8) | Is NRM 20036732 (AnEr01U01b), a Swedish museum specimen with no locality, date or captive label, a wild bird? | interim: unknown (type_basis paper), no location; out of the default cohort. Alternative: wild (possible), which would add one Swedish candidate. An enquiry to the Swedish Museum of Natural History about the specimen history could settle it | 1 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 21 pass · 2 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **16 of 18** samples in the default cohort.

**P7752_104** (SAMEA7456487) · pass with notes · in the default cohort  
reinforced population (Sweden: captive-bred birds released 1981-1999); DNA quality note: slight allele-balance shift toward other Swedish birds and raised other-allele reads at homozygous sites, while heterozygosity and genotype balance are ordinary

**P7752_105** (SAMEA7456488) · pass with notes · in the default cohort  
reinforced population (Sweden: captive-bred birds released 1981-1999); DNA quality note: heterozygote allele balance is shifted toward other Swedish birds and other-allele reads at homozygous sites rise with allele frequency, consistent with a low level of foreign DNA, while heterozygosity and genotype balance are ordinary

## Population structure

![PC1 separates the Swedish birds from the Russian and Norwegian birds, which form one cluster; captive and unknown-origin birds and the Swedish sibling pair SWE01-SWE06 lie between them.](figures/pca.png)

PC1 separates the Swedish birds from the Russian and Norwegian birds, which form one cluster; captive and unknown-origin birds and the Swedish sibling pair SWE01-SWE06 lie between them.

21 fitted, 2 projected, 1 not in the PCA. 49,016 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Two first-degree pairs (SWE01-SWE06, RUS13-RUS14) cost one sample each; the Swedish birds share many weaker ties, recorded but not pruned, and the merged two-bird sample SAMEA7456493 is related to almost everyone.](figures/relatedness.png)

Two first-degree pairs (SWE01-SWE06, RUS13-RUS14) cost one sample each; the Swedish birds share many weaker ties, recorded but not pruned, and the merged two-bird sample SAMEA7456493 is related to almost everyone.

276 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 4 measured samples are assigned to no population; their pairs are shown separately.

[276 of 276 possible pairs (TSV)](kinship.tsv) among 24 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Swedish birds are more homozygous than Russian and Norwegian birds, matching their published inbreeding; SAMEA7456493 shows the extreme heterozygote excess of two merged genomes and fails.](figures/heterozygosity.png)

Swedish birds are more homozygous than Russian and Norwegian birds, matching their published inbreeding; SAMEA7456493 shows the extreme heterozygote excess of two merged genomes and fails.

24 of 24 samples have filtered estimates. Pipeline F is available for 24 of them.

## Populations

### Swedish (Fennoscandian, Swedish breeding population)

11 samples. P1 finds the Swedish birds genetically distinct from Russian and Norwegian birds (weighted FST 0.068-0.069, permutation p &lt; 0.001) and markedly more inbred (FROH 0.082 vs 0.01) [P1:Supplementary Information 2.1.4] [P1:Results]; the ten P1 Swedish birds here (identities by file name, [DEC2](decisions.md#dec2)) and the NRM specimen from the same Hudiksvall moulting site (SAMEA112262534, P4) form the negative end of report PCA PC1 (-0.34 to -0.15). Residual structure: the first-degree pair SAMEA7456484-SAMEA7456489 sits between the two groups on PC1 (0.06 and 0.09), as P1 also found for SWE06 [P1:Supplementary Information 2.1.3]; the population was reinforced with captive-bred birds of mixed origin in 1981-1999 [P1:Introduction] and is a small, highly related group ([DEC14](decisions.md#dec14)). The merged sample SAMEA7456493 (two Swedish birds) is not an individual and is left unassigned

### Russian and Norwegian (Western Main and Norwegian Fennoscandian)

9 samples. P1: "the Norwegian and Russian LWfG birds are genetically indistinguishable (FST = 0, p = 0.471, Table S3)", explained by shared wintering and breeding grounds and male-mediated gene flow [P1:Discussion]; the nine birds here (Nenets Autonomous Okrug goslings and Finnmark birds, identities by file name, [DEC2](decisions.md#dec2)) form one tight cluster at the positive end of report PCA PC1 (0.18-0.25), with only the sibling pair SAMEA7456495-SAMEA7456496 slightly apart. The captive (SAMEA104378304, SAMEA112262533) and unknown-origin (SAMEA112262532) birds lie between the two populations on PC1 and are left unassigned

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
