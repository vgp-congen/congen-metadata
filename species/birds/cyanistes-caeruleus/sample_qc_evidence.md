# cyaCae · *Cyanistes caeruleus* — sample QC

76 samples in `sample_sheet.csv`; reference assembly bCyaCae1.hap1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **76** of 76 |
| QC pass, *wild* | 76 |
| Coordinates / place recorded | 0 / 76 |

## Data types and genome samples

### 10x linked reads (75; source: BioProject)

The BioProject says all 75 blue tits were sequenced with 10x Genomics linked reads. The run records say WGS / RANDOM and the library names (P11557_…, P14757_…) do not say. The paper (PMID 34995389) is not open access.

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 75 | PRJNA759394 | Adult blue tits (blood) from a single wild central-European breeding population; the paper analyses the birds' arrival at the breeding site. | BioProject; BioSample; paper: Mol Ecol 2022, [doi:10.1111/mec.16345](https://doi.org/10.1111/mec.16345) |
| wild | 1 | PRJNA284903 | Adult male, blood, collected at Westerholz, Germany, by a named collector. | BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA759394 | 75 | none (75) | project (75) | Central Europe (one population) (75) |
| PRJNA284903 | 1 | none (1) | geo_loc_name (1) | Germany: Westerholz (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN03734925 | pass | missingness low for its depth (f_miss 0.12 at 19.3×) |
| SAMN21168625 | pass | missingness high for its depth (f_miss 0.25 at 50.2×) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-16 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-15 (review tool 0.2.0a1); reviewer 2 finished 2026-12-02 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `271f767`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 75 samples (PRJNA759394): typed *wild*. Adult blue tits (blood) from a single wild central-European breeding population; the paper analyses the birds' arrival at the breeding site. *Evidence:* [doi:10.1111/mec.16345](https://doi.org/10.1111/mec.16345); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN03734925 (PRJNA284903): typed *wild*. Adult male, blood, collected at Westerholz, Germany, by a named collector. *Evidence:* `sample_qc/biosamples.tsv`.
