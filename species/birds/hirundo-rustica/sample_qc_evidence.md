# hirRus · *Hirundo rustica* — sample QC

149 samples in `sample_sheet.csv`; reference assembly bHirRus1.pri.v3.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **145** of 149 |
| Fail: QC problem | 4 |
| QC pass, *wild* | 145 |
| Coordinates / place recorded | 1 / 2 |

## QC problems (4)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN43946467 | 2099_WGS | genotype missingness above the pipeline limit (f_miss 0.64), missingness high for its depth (f_miss 0.64 at 1.1×) | 1 of 2 | 1.1 | 0.636 | 98.9 |
| SAMN43946469 | 2093_WGS | low depth (2.9×), missingness high for its depth (f_miss 0.26 at 2.9×) | 2 of 2 | 2.9 | 0.264 | 98.8 |
| SAMN43946472 | 2023_WGS | missingness high for its depth (f_miss 0.25 at 5.7×) | 1 of 2 | 5.7 | 0.246 | 98.9 |
| SAMN43946490 | 2105_WGS | missingness high for its depth (f_miss 0.18 at 4.5×) | 1 of 2 | 4.5 | 0.179 | 99.2 |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN14675488 | bHirRus1_Muscle | bHirRus1_10x_3, bHirRus1_10X_3 | pass |

### Genome samples (1)

Records that carry the reference individual's ToLID (`bHirRus1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN14675488 | pass | LibraryName: bHirRus1_10x_3; LibraryName: bHirRus1_10X_3; and 4 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 147 | PRJNA323498 | Blood from adults of five subspecies and their contact zones across the Palearctic; the project studies subspecies boundaries. Each record gives the subspecies or contact zone. | BioProject; BioSample |
| wild | 1 | PRJNA545868 | Museum specimen (USNM 626475) collected in 2001, with coordinates. | BioSample |
| wild | 1 | PRJNA1008106, PRJNA688938 | The reference individual bHirRus1: a ringed adult female, recaptured in June 2018 at a farm near Milan, Italy (the same bird whose blood gave the earlier "Chelidonia" assembly), collected by University of Milan researchers. | BioSample; paper: Cell Reports 2023, [doi:10.1016/j.celrep.2023.111992](https://doi.org/10.1016/j.celrep.2023.111992) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA323498 | 147 | none (147) | none (147) | – |
| PRJNA545868 | 1 | lat_lon (1) | geo_loc_name (1) | USA (1) |
| PRJNA1008106, PRJNA688938 | 1 | none (1) | geo_loc_name (1) | Italy (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

- **Data use:** 1 sample (PRJNA688938) is under a publication embargo; check the project's terms before publishing.

| Sample | QC | Flags |
|---|---|---|
| SAMN43946408 | pass | missingness high for its depth (f_miss 0.21 at 7.6×) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-16 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-16 (review tool 0.2.0a1); reviewer 2 finished 2026-12-02 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `9699196`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 147 samples (PRJNA323498): typed *wild*. Blood from adults of five subspecies and their contact zones across the Palearctic; the project studies subspecies boundaries. Each record gives the subspecies or contact zone. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12253817 (PRJNA545868): typed *wild*. Museum specimen (USNM 626475) collected in 2001, with coordinates. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN14675488 (PRJNA1008106, PRJNA688938): typed *wild*. The reference individual bHirRus1: a ringed adult female, recaptured in June 2018 at a farm near Milan, Italy (the same bird whose blood gave the earlier "Chelidonia" assembly), collected by University of Milan researchers. *Evidence:* [doi:10.1016/j.celrep.2023.111992](https://doi.org/10.1016/j.celrep.2023.111992); `sample_qc/biosamples.tsv`.
