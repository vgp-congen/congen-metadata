# sprSpr · *Sprattus sprattus* — sample QC

19 samples in `sample_sheet.csv`; reference assembly fSprSpr1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **0** of 19 |
| Fail: pool-seq | 19 |
| Coordinates / place recorded | 19 / 19 |

## Pool-seq (19)

### PRJNA1023385 (19)

- **BioProject:** A collection of pool-seq reads from sprat populations.
- **Paper** (Genome Biol Evol 2024, [PMID 38918882](https://pubmed.ncbi.nlm.nih.gov/38918882/), [PMC11226789](https://pmc.ncbi.nlm.nih.gov/articles/PMC11226789/)): Pool-seq of 19 populations, 16–24 fish per pool, about 36× each.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN37653106 | P3-NOR2 | sample_type = pool | 59.2 | -0.43 |
| SAMN37653107 | P37-NOR3 | sample_type = pool | 48.7 | -0.29 |
| SAMN37653108 | P4-SOG2 | sample_type = pool | 43.2 | -0.27 |
| SAMN37653109 | P5-HAR1 | sample_type = pool | 50.0 | -0.28 |
| SAMN37653110 | P32-HAN | sample_type = pool | 37.3 | -1.00 |
| SAMN37653111 | P9-LAND15 | sample_type = pool | 51.6 | -0.27 |
| SAMN37653112 | P10-LAND19 | sample_type = pool | 46.0 | -0.28 |
| SAMN37653113 | P14-NS1 | sample_type = pool | 59.0 | -1.25 |
| SAMN37653114 | P16-NS3 | sample_type = pool | 38.2 | -0.22 |
| SAMN37653115 | P23-BoB | sample_type = pool | 38.5 | -0.71 |
| SAMN37653116 | P24-CEL | sample_type = pool | 43.8 | -0.26 |
| SAMN37653117 | P18-SK1 | sample_type = pool | 57.2 | -0.23 |
| SAMN37653118 | P21-SK5 | sample_type = pool | 36.1 | -0.23 |
| SAMN37653119 | P11-UV | sample_type = pool | 30.6 | -0.24 |
| SAMN37653120 | P25-AB | sample_type = pool | 38.6 | -0.27 |
| SAMN37653121 | P26-BBS | sample_type = pool | 37.4 | -0.27 |
| SAMN37653122 | P27-GD | sample_type = pool | 39.9 | -0.27 |
| SAMN37653123 | P39-GOTB | sample_type = pool | 35.6 | -0.26 |
| SAMN37653124 | P30-BS | sample_type = pool | 66.2 | -0.25 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 19 | PRJNA1023385 | Population-genomics paper that names this project as its data: pools of 16 to 24 wild sprat from 19 sites between Nordfjord, the Celtic Sea and the Black Sea, most taken from earlier stock-structure and survey sampling. Each record gives its site and coordinates. | BioProject; BioSample; paper: Genome Biology and Evolution 2024, [doi:10.1093/gbe/evae133](https://doi.org/10.1093/gbe/evae133) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1023385 | 19 | lat_lon (19) | geo_loc_name (19) | Norway: Nordfjord (2); Norway: Landvikvannet (2); North Sea (2); Denmark: Kattegat (2); +11 more |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN37653113 | fail | excess heterozygosity (het_f -1.25) |
| SAMN37653124 | fail | excess heterozygosity (het_f -0.25) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-02 (review tool 0.2.0a1); reviewer 2 finished 2026-12-08 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `75e8cf8`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 19 samples (PRJNA1023385): typed *wild*. Population-genomics paper that names this project as its data: pools of 16 to 24 wild sprat from 19 sites between Nordfjord, the Celtic Sea and the Black Sea, most taken from earlier stock-structure and survey sampling. Each record gives its site and coordinates. *Evidence:* [doi:10.1093/gbe/evae133](https://doi.org/10.1093/gbe/evae133); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
