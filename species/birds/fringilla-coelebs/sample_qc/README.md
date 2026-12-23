# *Fringilla coelebs* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**8 of 25** samples in the default cohort across 2 populations. **23 of 25** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **25** |  |
| Individual WGS of this species | **24** | −1 pools, non-WGS or other species |
| Pass QC | **23** | −1 failed QC |
| Wild or possibly wild | **23** |  |
| Eligible for selection | **8** | −15 withheld (see below) |
| Default cohort | **8** |  |
| Strict subset (also `dna_quality = pass`) | **8** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| La Palma | 15 | 15 | 15 | 0 | 0 |
| Iberian mainland (Segovia) | 10 | 8 | 8 | 8 | 8 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [112335](https://www.ncbi.nlm.nih.gov/biosample/SAMN16636146/) (SAMN16636146) | Iberian mainland (Segovia) | **QC failure** | non-WGS: Hi-C/Chicago | [DEC5](decisions.md#dec5) |
| [Fringilla coelebs CHASE8](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094458/) (SAMN16094458) | Iberian mainland (Segovia) | **QC failure** | duplicate of SAMN16094453 | [DEC3](decisions.md#dec3) |
| [Fringilla coelebs palmae CHAFU1](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094436/) (SAMN16094436) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [Fringilla coelebs palmae CHAFU10](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094445/) (SAMN16094445) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [Fringilla coelebs palmae CHAFU11](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094446/) (SAMN16094446) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [Fringilla coelebs palmae CHAFU12](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094447/) (SAMN16094447) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [Fringilla coelebs palmae CHAFU2](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094437/) (SAMN16094437) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [Fringilla coelebs palmae CHAFU3](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094438/) (SAMN16094438) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [Fringilla coelebs palmae CHAFU4](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094439/) (SAMN16094439) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [Fringilla coelebs palmae CHAFU5](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094440/) (SAMN16094440) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [Fringilla coelebs palmae CHAFU6](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094441/) (SAMN16094441) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [Fringilla coelebs palmae CHAFU7](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094442/) (SAMN16094442) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [Fringilla coelebs palmae CHAFU8](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094443/) (SAMN16094443) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [Fringilla coelebs palmae CHAFU9](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094444/) (SAMN16094444) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [Fringilla coelebs palmae CHASE10](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094448/) (SAMN16094448) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [Fringilla coelebs palmae CHASE11](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094449/) (SAMN16094449) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |
| [Fringilla coelebs palmae CHASE12](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094450/) (SAMN16094450) | La Palma | **Ancestry** | flag: genetically divergent (another species or a highly structured population) |  |

<details>
<summary>Samples in the default cohort (8)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Fringilla coelebs CHASE1](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094451/) (SAMN16094451) | Iberian mainland (Segovia) | pass |
| [Fringilla coelebs CHASE2](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094452/) (SAMN16094452) | Iberian mainland (Segovia) | pass |
| [Fringilla coelebs CHASE3](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094453/) (SAMN16094453) | Iberian mainland (Segovia) | pass |
| [Fringilla coelebs CHASE4](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094454/) (SAMN16094454) | Iberian mainland (Segovia) | pass |
| [Fringilla coelebs CHASE5](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094455/) (SAMN16094455) | Iberian mainland (Segovia) | pass |
| [Fringilla coelebs CHASE6](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094456/) (SAMN16094456) | Iberian mainland (Segovia) | pass |
| [Fringilla coelebs CHASE7](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094457/) (SAMN16094457) | Iberian mainland (Segovia) | pass |
| [Fringilla coelebs CHASE9](https://www.ncbi.nlm.nih.gov/biosample/SAMN16094459/) (SAMN16094459) | Iberian mainland (Segovia) | pass |

</details>

## Open questions

1 question is still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC2](decisions.md#dec2) | Should the 15 La Palma chaffinches, recorded as Fringilla coelebs palmae, be treated as another species (Canary Islands chaffinch, Fringilla canariensis), as genetically divergent members of F. coelebs, or as an ordinary F. coelebs population? | interim: not another species: NCBI Taxonomy, the records and the source paper P1 place palmae in F. coelebs, so other_problem stays none and the birds keep their QC pass with the note recorded subspecies: palmae. Because they are set apart far beyond ordinary population structure (filtered heterozygosity 0.034-0.040 against 0.216-0.219 in Segovia; mean Fst 0.44 [P3:Table 1]) and Birds of the World 2022 (cited by P3) and P5 place the Canary Islands lineage in a separate species, they carry flag: genetically divergent (another species or a highly structured population) and stay out of the default cohort, which becomes Segovia-only. A human should decide which taxonomy the project follows; if F. canariensis, these 15 fail as other species: Fringilla canariensis; if F. coelebs sensu lato, the flag is removed and up to 13 La Palma birds join the cohort. | 15 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 23 pass.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **8 of 8** samples in the default cohort.

## Sampling locations

![Two sampling areas, one shared coordinate each: 15 La Palma birds (Canary Islands; withheld as genetically divergent while DEC2 is open) and nine Segovia birds plus the Torreiglesias assembly specimen on the Iberian mainland.](figures/map.png)

Two sampling areas, one shared coordinate each: 15 La Palma birds (Canary Islands; withheld as genetically divergent while [DEC2](decisions.md#dec2) is open) and nine Segovia birds plus the Torreiglesias assembly specimen on the Iberian mainland.

Marker size shows the number of samples at a site.

## Kinship

![Within La Palma, CHAFU9 is parent or offspring of CHAFU3 and CHAFU6 (KING 0.23-0.26, IBS0 near zero) and a tier of second-degree ties follows; in Segovia only CHASE3 and CHASE8 stand out, as one genome (KING 0.50). Between-population pairs fall far below zero.](figures/relatedness.png)

Within La Palma, CHAFU9 is parent or offspring of CHAFU3 and CHAFU6 (KING 0.23-0.26, IBS0 near zero) and a tier of second-degree ties follows; in Segovia only CHASE3 and CHASE8 stand out, as one genome (KING 0.50). Between-population pairs fall far below zero.

276 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[276 of 276 possible pairs (TSV)](kinship.tsv) among 24 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Filtered F separates the two populations, not good and bad samples: La Palma birds sit near 0.76 and Segovia birds near -0.40 because F is measured against allele frequencies pooled across both; within each population values are tight at every depth (14-23x).](figures/heterozygosity.png)

Filtered F separates the two populations, not good and bad samples: La Palma birds sit near 0.76 and Segovia birds near -0.40 because F is measured against allele frequencies pooled across both; within each population values are tight at every depth (14-23x).

24 of 25 samples have filtered estimates.

## Populations

### La Palma

15 samples. The island population sampled as F. coelebs palmae, one of the island-continental pairs of P1 [P1:Key Resources Table]; strongly differentiated from the Iberian mainland (mean Fst 0.44 between Segovia and La Palma chaffinches [P3:Table 1]; filtered heterozygosity at panel sites 0.034-0.040 against 0.216-0.219; between-population filtered KING -3.8 to -4.8 with no overlap). Its species status is open ([DEC2](decisions.md#dec2)). One sampling site; the group includes a parent-offspring family (CHAFU3, CHAFU6, CHAFU9) and several weaker ties ([DEC4](decisions.md#dec4)), not a separate population.

### Iberian mainland (Segovia)

10 samples. The continental population of P1 [P1:Key Resources Table], sampled at one Segovia site, plus the P4 assembly specimen from Torreiglesias, 37 km away in the same province [P4:Materials and Methods]. The nine resequenced birds form one cluster with no relatives beyond the background ([DEC1](decisions.md#dec1)); SAMN16636146 is not in the genetic panel (Chicago library) and is placed here by locality and subspecies record (nominate coelebs). Leaves finer Iberian structure unresolved.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
