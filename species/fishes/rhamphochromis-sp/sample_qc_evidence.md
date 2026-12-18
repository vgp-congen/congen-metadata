# rhaSp · *Rhamphochromis sp* — sample QC

11 samples in `sample_sheet.csv`; reference assembly fRhaChi2.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **11** of 11 |
| QC pass, *wild* | 11 |
| Coordinates / place recorded | 11 / 11 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 9 | PRJEB21343 | Sanger Malawi cichlid project, whose samples were collected in Malawi under permit. Each record gives Lake Chilingali as the collection site, and eight give June 2009 as the collection date. The same paper reports field collections from Lake Chilingali in 2004-2011. | BioProject; BioSample; paper: Genome Research 2026, [doi:10.1101/gr.281193.125](https://doi.org/10.1101/gr.281193.125) |
| wild | 2 | PRJNA1241418 | Fin clips from a Rhamphochromis study that names this project as its data: fish caught with gill nets or by scuba, or bought from local fishermen, on expeditions to Lake Malawi and its satellite lakes in 2004-2011. These two were collected in July 2004. | BioProject; BioSample; paper: Genome Research 2026, [doi:10.1101/gr.281193.125](https://doi.org/10.1101/gr.281193.125) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB21343 | 9 | sample_description (decision log) (9) | sample_description (decision log) (9) | Malawi: Lake Chilingali (9) |
| PRJNA1241418 | 2 | sample_description (decision log) (2) | sample_description (decision log) (2) | Malawi: Lake Chilingali (2) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-16 (review tool 0.2.0a1); reviewer 2 finished 2026-11-23 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `84deda3`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · The 9 PRJEB21343 records give only Malawi as geo location, but each sample_description reads "Malawi : Lake Chilingali : Lake Chilingali : -12.94 : 34.21"; those coordinates reverse-geocode to Nkhotakota, Malawi. The 2 PRJNA1241418 records name Lake Chilingali but put it in Tanzania; the lake is in Malawi, and the paper places it in the Lake Malawi catchment. All 11 get Malawi: Lake Chilingali at the sample_description coordinates.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 9 samples (PRJEB21343): typed *wild*. Sanger Malawi cichlid project, whose samples were collected in Malawi under permit. Each record gives Lake Chilingali as the collection site, and eight give June 2009 as the collection date. The same paper reports field collections from Lake Chilingali in 2004-2011. *Evidence:* [doi:10.1101/gr.281193.125](https://doi.org/10.1101/gr.281193.125); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN47584600, SAMN47584601 (PRJNA1241418): typed *wild*. Fin clips from a Rhamphochromis study that names this project as its data: fish caught with gill nets or by scuba, or bought from local fishermen, on expeditions to Lake Malawi and its satellite lakes in 2004-2011. These two were collected in July 2004. *Evidence:* [doi:10.1101/gr.281193.125](https://doi.org/10.1101/gr.281193.125); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
