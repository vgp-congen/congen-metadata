# phoPho · *Phoxinus phoxinus* — sample QC

54 samples in `sample_sheet.csv`; reference assembly fPhoPho1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **42** of 54 |
| Fail: duplicate | 12 |
| QC pass, *wild* | 42 |
| Coordinates / place recorded | 26 / 54 |

## Duplicates (12)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN43956783 (AN02_fin) | SAMN43956784 (AN02_skin) | 0.434 | shared ID "an02" (AN02_skin / AN02_fin) |
| SAMN43956789 (AN09_fin) | SAMN43956790 (AN09_skin) | 0.427 | shared ID "an09" (AN09_skin / AN09_fin) |
| SAMN43956792 (AN10_skin) | SAMN43956791 (AN10_fin) | 0.431 | shared ID "an10" (AN10_skin / AN10_fin) |
| SAMN43956794 (AN11_skin) | SAMN43956793 (AN11_fin) | 0.379 | shared ID "an11" (AN11_skin / AN11_fin) |
| SAMN43956798 (AN17_skin) | SAMN43956797 (AN17_fin) | 0.428 | shared ID "an17" (AN17_skin / AN17_fin) |
| SAMN43956799 (AN18_fin) | SAMN43956800 (AN18_skin) | 0.421 | shared ID "an18" (AN18_skin / AN18_fin) |
| SAMN43956803 (AN23_skin) | SAMN43956801 (AN23_fin) | 0.435 | shared ID "an23" (AN23_skin / AN23_fin) |
| SAMN43956802 (AN23_gill) | SAMN43956801 (AN23_fin) | 0.434 | shared ID "an23" (AN23_gill / AN23_fin) |
| SAMN43956802 (AN23_gill) | SAMN43956803 (AN23_skin) | 0.431 | shared ID "an23" (AN23_skin / AN23_gill) |
| SAMN43956804 (AN24_fin) | SAMN43956805 (AN24_gill) | 0.429 | shared ID "an24" (AN24_gill / AN24_fin) |
| SAMN43956808 (AN25_skin) | SAMN43956807 (AN25_gill) | 0.440 | shared ID "an25" (AN25_skin / AN25_gill) |
| SAMN43956814 (AN32_skin) | SAMN43956813 (AN32_fin) | 0.436 | shared ID "an32" (AN32_skin / AN32_fin) |
| SAMN43956815 (AN33_fin) | SAMN43956816 (AN33_skin) | 0.425 | shared ID "an33" (AN33_skin / AN33_fin) |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 28 | PRJNA1166076 | Adult and juvenile minnows sampled from German streams by named collectors (fin clips, gill and skin swabs). | BioProject; BioSample |
| wild | 26 | PRJNA1288365 | Adults collected from Rhine, Meuse and Danube tributaries; the records say "wild type". | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1166076 | 28 | none (28) | geo_loc_name (28) | Germany: Salm river (11); Germany: Ruwer river (8); Germany: Holzbach river near Seifen (6); Germany: Hahnenbach river (3) |
| PRJNA1288365 | 26 | lat_lon (26) | geo_loc_name (26) | Germany: Agger (12); Germany: Naafbach (5); France: Anger (4); Germany: Suelz (3); +1 more |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN49844449 | pass | low depth (10.0×) |
| SAMN49844457 | pass | low depth (8.5×) |
| SAMN49844460 | pass | low depth (9.5×) |
| SAMN49844462 | pass | low depth (9.6×) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-16 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-02 (review tool 0.2.0a1); reviewer 2 finished 2026-12-10 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `f6e09d5`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 28 samples (PRJNA1166076): typed *wild*. Adult and juvenile minnows sampled from German streams by named collectors (fin clips, gill and skin swabs). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 26 samples (PRJNA1288365): typed *wild*. Adults collected from Rhine, Meuse and Danube tributaries; the records say "wild type". *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
