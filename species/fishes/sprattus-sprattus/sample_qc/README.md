# *Sprattus sprattus* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance](provenance.json)

**No default cohort.** None of the 19 samples is a wild or possibly wild sample that passes QC. **0 of 19** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample QC](../sample_qc.tsv) · [Cohort membership](../unrelated.tsv) · [Populations](../populations.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **19** |  |
| Individual WGS of this species | **0** | −19 pools, non-WGS or other species |
| Pass QC | **0** |  |
| Wild or possibly wild | **0** |  |
| Eligible for selection | **0** |  |
| Default cohort | **0** |  |
| Strict subset (also `dna_quality = pass`) | **0** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Oceanic | 6 | 0 | 0 | 0 | 0 |
| Coastal Norwegian fjords | 4 | 0 | 0 | 0 | 0 |
| Baltic | 4 | 0 | 0 | 0 | 0 |
| Black Sea | 1 | 0 | 0 | 0 | 0 |
| Landvikvannet | 2 | 0 | 0 | 0 | 0 |
| *Unassigned* | 2 | 0 | 0 | 0 | 0 |

For the default cohort, select rows with `in_set = yes` in [unrelated.tsv](../unrelated.tsv). Join tables on `sample_id`.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [P25-AB](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653120/) (SAMN37653120) | Baltic | **QC failure** | pool-seq |  |
| [P26-BBS](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653121/) (SAMN37653121) | Baltic | **QC failure** | pool-seq |  |
| [P27-GD](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653122/) (SAMN37653122) | Baltic | **QC failure** | pool-seq |  |
| [P39-GOTB](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653123/) (SAMN37653123) | Baltic | **QC failure** | pool-seq |  |
| [P30-BS](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653124/) (SAMN37653124) | Black Sea | **QC failure** | pool-seq |  |
| [P3-NOR2](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653106/) (SAMN37653106) | Coastal Norwegian fjords | **QC failure** | pool-seq |  |
| [P37-NOR3](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653107/) (SAMN37653107) | Coastal Norwegian fjords | **QC failure** | pool-seq | [DEC5](decisions.md#dec5) |
| [P4-SOG2](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653108/) (SAMN37653108) | Coastal Norwegian fjords | **QC failure** | pool-seq | [DEC5](decisions.md#dec5) |
| [P5-HAR1](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653109/) (SAMN37653109) | Coastal Norwegian fjords | **QC failure** | pool-seq | [DEC5](decisions.md#dec5) |
| [P10-LAND19](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653112/) (SAMN37653112) | Landvikvannet | **QC failure** | pool-seq | [DEC5](decisions.md#dec5) |
| [P9-LAND15](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653111/) (SAMN37653111) | Landvikvannet | **QC failure** | pool-seq | [DEC5](decisions.md#dec5) |
| [P14-NS1](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653113/) (SAMN37653113) | Oceanic | **QC failure** | pool-seq |  |
| [P16-NS3](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653114/) (SAMN37653114) | Oceanic | **QC failure** | pool-seq |  |
| [P18-SK1](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653117/) (SAMN37653117) | Oceanic | **QC failure** | pool-seq |  |
| [P21-SK5](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653118/) (SAMN37653118) | Oceanic | **QC failure** | pool-seq |  |
| [P23-BoB](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653115/) (SAMN37653115) | Oceanic | **QC failure** | pool-seq |  |
| [P24-CEL](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653116/) (SAMN37653116) | Oceanic | **QC failure** | pool-seq |  |
| [P11-UV](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653119/) (SAMN37653119) | — | **QC failure** | pool-seq |  |
| [P32-HAN](https://www.ncbi.nlm.nih.gov/biosample/SAMN37653110/) (SAMN37653110) | — | **QC failure** | pool-seq |  |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

## Sampling locations

![Sampling sites of the 19 pools, coloured by the paper’s population groups; every sample is a pool of many fish and fails QC, so none is usable as an individual genome (HAN and UV are unassigned admixed pools).](figures/map.png)

Sampling sites of the 19 pools, coloured by the paper’s population groups; every sample is a pool of many fish and fails QC, so none is usable as an individual genome (HAN and UV are unassigned admixed pools).

Marker size shows the number of samples at a site.

## Populations

### Oceanic

6 samples. Pettersson et al. place the North Sea (NS1, NS3), Bay of Biscay (BoB), Celtic Sea (CEL) and Kattegat (SK1, SK5) pools in one group: "The “Oceanic” group consists of oceanic samples from Kattegat, North Sea, Celtic Sea, and Bay of Biscay" [P1:Results, Overall Population Structure], with SNP-chip FST "essentially null among population samples within Coastal, Oceanic, and Baltic sprat" (0 to 0.006) [P1:Results]; table S1 genetic cluster "NorthSea, Bay of Biscay, Kategatt-Skagerrak" [P1:Table S1]. A study assignment of pools, not of individuals.

### Coastal Norwegian fjords

4 samples. The Nordfjord (NOR2, NOR3), Sognefjorden (SOG2) and Hardangerfjorden (HAR1) pools: "the “Coastal” group represents Norwegian coastal waters and fjords" [P1:Results, Overall Population Structure]; table S1 genetic cluster "Norwegian fjords" [P1:Table S1]. Separated from Oceanic by intermediate frequencies at six putative inversions [P1:Abstract]; the SNP-chip STRUCTURE runs call Coastal sprat admixed [P1:Results], so this group may grade into Oceanic.

### Baltic

4 samples. Arkona Basin, Bornholm Basin, Gdansk Deep and Gotland Basin pools (AB, BBS, GD, GOTB) form the Baltic part of the brackish clade and one homogeneous SNP-chip cluster (Puechmaille K = 5: "Landvikvannet, Oceanic, Baltic, and Adriatic–Black Sea") [P1:Results]; table S1 genetic cluster "Baltic" [P1:Table S1]. Kept apart from the Black Sea and Landvikvannet, which share inversion haplotypes with it but are disjunct water bodies with separate SNP-chip clusters.

### Black Sea

1 samples. The single Black Sea pool (BS), table S1 genetic cluster "Black Sea/Mediterranean" [P1:Table S1]; a separate SNP-chip cluster with the Adriatic sample (not sequenced) [P1:Results]. One pool.

### Landvikvannet

2 samples. The two Landvikvannet pools (LAND15, LAND19), a lake colonized about 150 years ago after a canal opened [P1:Discussion]; a separate SNP-chip cluster [P1:Results]; table S1 genetic cluster "Landvik" [P1:Table S1]. LAND19 is described as "a mixed sample" with some fish clustering with Coastal sprat [P1:Results].

## Evidence and history

[Current decisions](decisions.md) · [Decision log](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
