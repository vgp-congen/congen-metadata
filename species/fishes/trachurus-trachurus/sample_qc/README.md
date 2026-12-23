# *Trachurus trachurus* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance](provenance.json)

**No default cohort.** 1 wild or possibly wild samples pass QC; review left none in the cohort. **1 of 12** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample QC](../sample_qc.tsv) · [Cohort membership](../unrelated.tsv) · [Populations](../populations.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **12** |  |
| Individual WGS of this species | **1** | −11 pools, non-WGS or other species |
| Pass QC | **1** |  |
| Wild or possibly wild | **1** |  |
| Eligible for selection | **0** | −1 withheld (see below) |
| Default cohort | **0** |  |
| Strict subset (also `dna_quality = pass`) | **0** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Atlantic | 10 | 0 | 0 | 0 | 0 |
| Western Mediterranean (Alboran Sea) | 1 | 0 | 0 | 0 | 0 |
| *Unassigned* | 1 | 1 | 1 | 0 | 0 |

For the default cohort, select rows with `in_set = yes` in [unrelated.tsv](../unrelated.tsv). Join tables on `sample_id`.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [NAF](https://www.ncbi.nlm.nih.gov/biosample/SAMN34252026/) (SAMN34252026) | Atlantic | **QC failure** | pool-seq |  |
| [NES](https://www.ncbi.nlm.nih.gov/biosample/SAMN34252027/) (SAMN34252027) | Atlantic | **QC failure** | pool-seq |  |
| [NOS1](https://www.ncbi.nlm.nih.gov/biosample/SAMN34252020/) (SAMN34252020) | Atlantic | **QC failure** | pool-seq |  |
| [NOS2](https://www.ncbi.nlm.nih.gov/biosample/SAMN34252021/) (SAMN34252021) | Atlantic | **QC failure** | pool-seq |  |
| [NPT1](https://www.ncbi.nlm.nih.gov/biosample/SAMN34252022/) (SAMN34252022) | Atlantic | **QC failure** | pool-seq |  |
| [NPT2](https://www.ncbi.nlm.nih.gov/biosample/SAMN34252024/) (SAMN34252024) | Atlantic | **QC failure** | pool-seq |  |
| [SPT1](https://www.ncbi.nlm.nih.gov/biosample/SAMN34252023/) (SAMN34252023) | Atlantic | **QC failure** | pool-seq |  |
| [SPT2](https://www.ncbi.nlm.nih.gov/biosample/SAMN34252025/) (SAMN34252025) | Atlantic | **QC failure** | pool-seq |  |
| [WIE1](https://www.ncbi.nlm.nih.gov/biosample/SAMN34252018/) (SAMN34252018) | Atlantic | **QC failure** | pool-seq |  |
| [WIE2](https://www.ncbi.nlm.nih.gov/biosample/SAMN34252019/) (SAMN34252019) | Atlantic | **QC failure** | pool-seq |  |
| [MED](https://www.ncbi.nlm.nih.gov/biosample/SAMN34252028/) (SAMN34252028) | Western Mediterranean (Alboran Sea) | **QC failure** | pool-seq |  |
| [5fa2ad267b7818000114573b](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7524436/) (SAMEA7524436) | — | **Reference animal** | genome individual (mapped assembly animal) | [DEC4](decisions.md#dec4), [DEC6](decisions.md#dec6), [DEC9](decisions.md#dec9) |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 1 pass.

## Sampling locations

![Biological provenance: eleven pool-seq samples (all fail QC as pools) from the North Sea to Mauritania and the Alboran Sea, and the genome individual fTraTra1 from Southampton Water, the only individual genome.](figures/map.png)

Biological provenance: eleven pool-seq samples (all fail QC as pools) from the North Sea to Mauritania and the Alboran Sea, and the genome individual fTraTra1 from Southampton Water, the only individual genome.

Marker size shows the number of samples at a site.

## Depth and missingness

![Depth against missingness: every sample passes the numerical criteria; the pools fail only because they are pools, and the genome individual is shallower (19×) than the high-depth pools.](figures/qc.png)

Depth against missingness: every sample passes the numerical criteria; the pools fail only because they are pools, and the genome individual is shallower (19×) than the high-depth pools.

12 of 12 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### Atlantic

10 samples. P1 finds low genome-wide differentiation among the Atlantic pools (global mean pool-FST 0.007) with a latitudinal pattern breaking near mid-Portugal that it attributes mainly to a 9.9 Mb putative inversion on chr 21 ('Putative chromosomal inversion on chromosome 21 underlies a latitudinal genetic cline' [P1:Figure 4]) and a North Sea signal at seven putatively adaptive loci [P1:3.1 Population genetic structure] [P1:Discussion]. Treated as one cline with internal structure (north vs south of mid-Portugal, North Sea), not separate populations. NPT2 and SPT2 were excluded from P1's structure analyses; P1 reports they 'showed similar genetic patterns as the other Portuguese samples' at outlier loci [P1:Supporting Information, Extended Materials and Methods]. All are pools: these are pool memberships, not individuals.

### Western Mediterranean (Alboran Sea)

1 samples. P1: 'the largest genomic differences exist between the western Mediterranean Sea and all Atlantic samples (mean pool-FST = 0.010–0.012)', with divergence 'across the entire genome' rather than at a few loci [P1:3.1 Population genetic structure] [P1:Discussion]. One pool only; P1 notes the Alboran Sea is a mixing area and the sample 'could be a mix of Atlantic and Mediterranean individuals' [P1:Discussion].

## Evidence and history

[Current decisions](decisions.md) · [Decision log](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
