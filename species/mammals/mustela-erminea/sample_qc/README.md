# *Mustela erminea* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**3 of 13** samples in the default cohort across 4 populations. **6 of 13** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **13** |  |
| Individual WGS of this species | **6** | −7 pools, non-WGS or other species |
| Pass QC | **6** |  |
| Wild or possibly wild | **6** |  |
| Eligible for selection | **3** | −3 withheld (see below) |
| Default cohort | **3** |  |
| Strict subset (also `dna_quality = pass`) | **3** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Asian M. erminea (Beringian lineage) | 3 | 3 | 3 | 3 | 3 |
| East lineage (M. richardsonii under DEC1) | 5 | 0 | 0 | 0 | 0 |
| West lineage (M. richardsonii under DEC1) | 1 | 0 | 0 | 0 | 0 |
| North Pacific Coast island lineage (M. haidarum under DEC1) | 1 | 0 | 0 | 0 | 0 |
| *Unassigned* | 3 | 3 | 3 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [MSB148962](https://www.ncbi.nlm.nih.gov/biosample/SAMN08874299/) (SAMN08874299) | East lineage (M. richardsonii under DEC1) | **QC failure** | other species: Mustela richardsonii |  |
| [MSB149365](https://www.ncbi.nlm.nih.gov/biosample/SAMN08874300/) (SAMN08874300) | East lineage (M. richardsonii under DEC1) | **QC failure** | other species: Mustela richardsonii |  |
| [MSB152905](https://www.ncbi.nlm.nih.gov/biosample/SAMN08874294/) (SAMN08874294) | East lineage (M. richardsonii under DEC1) | **QC failure** | other species: Mustela richardsonii |  |
| [MSB199855](https://www.ncbi.nlm.nih.gov/biosample/SAMN08874296/) (SAMN08874296) | East lineage (M. richardsonii under DEC1) | **QC failure** | other species: Mustela richardsonii | [DEC7](decisions.md#dec7) |
| [MSB43333](https://www.ncbi.nlm.nih.gov/biosample/SAMN08874297/) (SAMN08874297) | East lineage (M. richardsonii under DEC1) | **QC failure** | other species: Mustela richardsonii |  |
| [MSB221783](https://www.ncbi.nlm.nih.gov/biosample/SAMN08874295/) (SAMN08874295) | North Pacific Coast island lineage (M. haidarum under DEC1) | **QC failure** | other species: Mustela haidarum |  |
| [MSB144524](https://www.ncbi.nlm.nih.gov/biosample/SAMN08874301/) (SAMN08874301) | West lineage (M. richardsonii under DEC1) | **QC failure** | other species: Mustela richardsonii |  |
| [MSB145234](https://www.ncbi.nlm.nih.gov/biosample/SAMN08874298/) (SAMN08874298) | — | **Ancestry** | flag: hybrid between Mustela erminea and Mustela richardsonii | [DEC2](decisions.md#dec2), [DEC6](decisions.md#dec6) |
| [MSB215111](https://www.ncbi.nlm.nih.gov/biosample/SAMN08874302/) (SAMN08874302) | — | **Ancestry** | flag: hybrid between Mustela erminea and Mustela richardsonii | [DEC2](decisions.md#dec2), [DEC6](decisions.md#dec6) |
| [Stoat sample for G10K-VGP reference genome](https://www.ncbi.nlm.nih.gov/biosample/SAMN12611999/) (SAMN12611999) | — | **Reference animal** | genome individual (mapped assembly animal) | [DEC3](decisions.md#dec3), [DEC4](decisions.md#dec4) |

<details>
<summary>Samples in the default cohort (3)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [MSB248153](https://www.ncbi.nlm.nih.gov/biosample/SAMN08874303/) (SAMN08874303) | Asian M. erminea (Beringian lineage) | pass |
| [Mustela erminea (E26) from Republic of Sakha, Russia](https://www.ncbi.nlm.nih.gov/biosample/SAMN43185092/) (SAMN43185092) | Asian M. erminea (Beringian lineage) | pass |
| [Mustela erminea (T136) from Khandyga, Republic of Sakha, Russia](https://www.ncbi.nlm.nih.gov/biosample/SAMN43185091/) (SAMN43185091) | Asian M. erminea (Beringian lineage) | pass |

</details>

## Open questions

1 question is still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC1](decisions.md#dec1) | Should this review follow the split of Mustela erminea sensu lato into M. erminea, M. richardsonii and M. haidarum, failing the North American samples identified as the latter two as other species? | interim: yes. BC, REV, VT, ANN, KUP and NM fail as other species: Mustela richardsonii and POW as other species: Mustela haidarum (direct identification by voucher-matched GenBank records and P2, NCBI Taxonomy names, genome-wide separation from the Eurasian M. erminea); SYT and YTAK, admixed between the East and Beringian lineages, pass QC with the named hybrid flag (DEC2) and stay out of the default cohort. If the dataset is meant as M. erminea sensu lato, all nine would pass with lineage notes and the default cohort would be rebuilt. | 9 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 5 pass · 1 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **3 of 3** samples in the default cohort.

**Stoat sample for G10K-VGP reference genome** (SAMN12611999) · pass with notes · outside the cohort  
10x; genome sample; introduced population (New Zealand); DNA quality note: raw calls show excess allele-imbalanced private heterozygotes with low Ti/Tv (10x library), most removed by standard filters

## Sampling locations

![Collecting sites by source group: only the Asian animals (Mongolia; Yakutia, no coordinates) are usable M. erminea; the North American museum specimens fail as other species or carry hybrid flags under open DEC1.](figures/map.png)

Collecting sites by source group: only the Asian animals (Mongolia; Yakutia, no coordinates) are usable M. erminea; the North American museum specimens fail as other species or carry hybrid flags under open [DEC1](decisions.md#dec1).

4 of 13 samples have no coordinates and are not shown (MSB museum stoats, East clade 2, Yakutian stoats 2). Marker size shows the number of samples at a site.

## Heterozygosity

![Filtered F against median genotype depth for the six kinship-cohort members: the two Alaska-Yukon hybrids are the most heterozygous, and the 10x genome sample sits with its Eurasian peers once filters remove its spurious heterozygotes.](figures/heterozygosity.png)

Filtered F against median genotype depth for the six kinship-cohort members: the two Alaska-Yukon hybrids are the most heterozygous, and the 10x genome sample sits with its Eurasian peers once filters remove its spurious heterozygotes.

6 of 13 samples have filtered estimates. Pipeline F is available for 6 of them.

## Depth and missingness

![Depth against missingness: every sample passes the numerical criteria; the 10x genome sample has the high missingness (0.23) reviewers noted, not counted under the 10x exception.](figures/qc.png)

Depth against missingness: every sample passes the numerical criteria; the 10x genome sample has the high missingness (0.23) reviewers noted, not counted under the 10x exception.

13 of 13 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Kinship

![Filtered KING against IBS0 for the six cohort members: no pair is closely related; the closest, T136 and E26 from Yakutia, sits at regional background.](figures/relatedness.png)

Filtered KING against IBS0 for the six cohort members: no pair is closely related; the closest, T136 and E26 from Yakutia, sits at regional background.

15 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 3 measured samples are assigned to no population; their pairs are shown separately.

[15 of 15 possible pairs (TSV)](kinship.tsv) among 6 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### Asian M. erminea (Beringian lineage)

3 samples. P1 places MON in the Beringia clade [P1:Supplementary Table 9]; P2 groups T136, E26 (Yakutia) and MON (Mongolia) as the M. erminea cluster [P2:Table ST12; Supplementary Results]. In our data they share the lowest opposite-homozygote rates (IBS0 0.020-0.024). Thinly sampled: two regions 2,500 km apart.

### East lineage (M. richardsonii under DEC1)

5 samples. P1 East clade [P1:Supplementary Table 9], from British Columbia, Vermont and southeast Alaska islands; P1 reports further substructure centred on Vermont [P1:Results]. Within-group IBS0 0.029-0.043 against 0.10-0.14 to the Asian M. erminea (exploratory run). All fail as other species under the [DEC1](decisions.md#dec1) interim.

### West lineage (M. richardsonii under DEC1)

1 samples. P1 West clade, "a highly distinctive West clade" [P1:Supplementary Table 9; Results]; the most divergent sample in our data (IBS0 0.12-0.20 to all others). A study grouping represented by one sample.

### North Pacific Coast island lineage (M. haidarum under DEC1)

1 samples. P1 NPC island clade, "NPC Island stoats, subspecies: M. e. haidarum" [P1:Supplementary Table 9; Discussion]; distinct from both East and Asian samples in our data. A study grouping represented by one sample.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
