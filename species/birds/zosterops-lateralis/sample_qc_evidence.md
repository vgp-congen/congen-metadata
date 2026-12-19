# zosLat · *Zosterops lateralis* — sample QC

12 samples in `sample_sheet.csv`; reference assembly bZosLat1.hap1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **12** of 12 |
| QC pass, *wild* | 12 |
| Coordinates / place recorded | 12 / 12 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 12 | PRJNA1264480 | Silvereyes from four mainland Australian subspecies, blood-sampled for a phylogenomic study of the silvereye species complex; the paper says birds were caught in the wild with mist nets or hand traps and released at the capture site, and its data statement names this project. | BioProject; BioSample; paper: Molecular Ecology 2025, [doi:10.1111/mec.17830](https://doi.org/10.1111/mec.17830) |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1264480 | 12 | paper (decision log) (12) | geo_loc_name (12) | Australia: Adelaide (4); Australia: Queensland (3); Australia: Victoria (3); Australia: Perth (2) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-23 (review tool 0.2.0a1); reviewer 2 finished 2026-12-07 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-07 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `9396bac`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · No record has coordinates. The paper's Table S1 gives latitude and longitude for each bird, matched on sample name (B116, B70, B81, DP129-DP196, SE525, SE526). The Brisbane and Adelaide points fall on a house, a detached building and a residential street (OpenStreetMap), so they are rounded to 0.01 degrees. The two records that say "Australia: Perth" (SE525, SE526) have Table S1 coordinates in south-west Western Australia, about 330 km and 280 km from Perth; the table keeps the record's place name. *Evidence:* `sample_qc/biosamples.tsv` (sample name, geo loc name); Molecular Ecology 2025 Table S1 ([doi:10.1111/mec.17830](https://doi.org/10.1111/mec.17830)); OpenStreetMap reverse lookup.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 12 samples (PRJNA1264480): typed *wild*. Silvereyes from four mainland Australian subspecies, blood-sampled for a phylogenomic study of the silvereye species complex; the paper says birds were caught in the wild with mist nets or hand traps and released at the capture site, and its data statement names this project. *Evidence:* [doi:10.1111/mec.17830](https://doi.org/10.1111/mec.17830); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
