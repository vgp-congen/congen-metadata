# cycLum · *Cyclopterus lumpus* — sample QC

66 samples in `sample_sheet.csv`; reference assembly fCycLum1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **64** of 66 |
| Fail: QC problem | 2 |
| QC pass, *wild* | 64 |
| Coordinates / place recorded | 1 / 65 |

## QC problems (2)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN12629502 | Lumpfish sample for G10K-VGP reference genome | missingness high for its depth (f_miss 0.27 at 21.1×), high missingness (f_miss 0.27), PCA outlier | 2 of 2 | 21.1 | 0.266 | 98.2 |
| SAMN23286145 | Atl_lmp | missingness high for its depth (f_miss 0.27 at 57.2×), high missingness (f_miss 0.27), PCA outlier | 2 of 2 | 57.2 | 0.268 | 98.3 |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN12629502 | Lumpfish sample for G10K-VGP reference genome | fCycLum1_10X_8, fCycLum1_10X_6, fCycLum1_10X_5 | fail |

### Genome samples (1)

Records that carry the reference individual's ToLID (`fCycLum1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN12629502 | fail | LibraryName: fCycLum1_10X_8; LibraryName: fCycLum1_10X_6; and 3 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 64 | PRJNA1218516 | Mature females from two Norwegian populations (Namdal and Soroya), caught with gillnets on their spawning grounds in 2021-2022; the paper compares spring and autumn spawners. | BioProject; BioSample; paper: Ecology and Evolution 2025, [doi:10.1002/ece3.70946](https://doi.org/10.1002/ece3.70946) |
| wild (possible) | 1 | PRJNA1462766 | The VGP reference fish fCycLum1: an adult male (muscle and heart) provided by Dalhousie University, collected 2018-11-29, recorded as 'Canada: Atlantic Ocean'. Its coordinates fall on the Dalhousie campus in Halifax rather than at sea, and neither the record nor the genome paper's abstract says whether the fish was wild-caught or reared; lumpfish are farmed in Atlantic Canada. | BioSample; paper: Molecular Ecology Resources 2022, [doi:10.1111/1755-0998.13565](https://doi.org/10.1111/1755-0998.13565) |
| captive, origin unknown | 1 | PRJNA781657 | A healthy mature female (blood) provided by the Santander lab at Memorial University's Ocean Sciences Centre, St. John's. That lab's published lumpfish come from the university's Joe Brown Aquatic Research Building; the papers do not say whether those fish are wild-caught broodstock or reared there. | BioSample; papers: Santander lab, Memorial University, e.g. Genes 2022 PMC8773022 and Pathogens 2022 PMC9692985 |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1218516 | 64 | none (64) | geo_loc_name (64) | Norway: Soroya (36); Norway: Namdal (28) |
| PRJNA1462766 | 1 | lat_lon (1) | geo_loc_name (1) | Canada: Atlantic Ocean (1) |
| PRJNA781657 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-07 (review tool 0.2.0a1); reviewer 2 finished 2026-12-15 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `27f302a`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 64 samples (PRJNA1218516): typed *wild*. Mature females from two Norwegian populations (Namdal and Soroya), caught with gillnets on their spawning grounds in 2021-2022; the paper compares spring and autumn spawners. *Evidence:* [doi:10.1002/ece3.70946](https://doi.org/10.1002/ece3.70946); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12629502 (PRJNA1462766): typed *wild (possible)*. The VGP reference fish fCycLum1: an adult male (muscle and heart) provided by Dalhousie University, collected 2018-11-29, recorded as 'Canada: Atlantic Ocean'. Its coordinates fall on the Dalhousie campus in Halifax rather than at sea, and neither the record nor the genome paper's abstract says whether the fish was wild-caught or reared; lumpfish are farmed in Atlantic Canada. *Evidence:* [doi:10.1111/1755-0998.13565](https://doi.org/10.1111/1755-0998.13565); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN23286145 (PRJNA781657): typed *captive, origin unknown*. A healthy mature female (blood) provided by the Santander lab at Memorial University's Ocean Sciences Centre, St. John's. That lab's published lumpfish come from the university's Joe Brown Aquatic Research Building; the papers do not say whether those fish are wild-caught broodstock or reared there. *Evidence:* `sample_qc/biosamples.tsv`.
