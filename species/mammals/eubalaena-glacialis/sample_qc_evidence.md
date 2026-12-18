# eubGla · *Eubalaena glacialis* — sample QC

15 samples in `sample_sheet.csv`; reference assembly mEubGla1.1.hap2.+ XY.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **15** of 15 |
| QC pass, *wild* | 14 |
| QC pass, *lab strain/research colony* | 1 |
| Coordinates / place recorded | 0 / 13 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 12 | PRJNA914998 | Skin biopsies from free-ranging North Atlantic right whales sampled in the Northwest Atlantic under regional and federal permits, from the North Atlantic Right Whale Consortium's DNA bank at Saint Mary's University; each record gives the whale's catalog ID (NEA), sex and age class. The paper's Table S1 has more collection detail, but its supplement could not be downloaded (bot check). | BioSample; paper: Molecular Ecology 2023, [doi:10.1111/mec.17099](https://doi.org/10.1111/mec.17099) |
| wild | 1 | PRJNA512907 | DNA Zoo whale: kidney from a male, provided by the National Marine Mammal Tissue Bank (NIST). The record gives no place, and its collection date is a placeholder (1900-01-01). | BioProject; BioSample |
| wild | 1 | PRJNA1018098 | Whale Z 28311, sequenced for the study of hair-keratin genes repurposed as baleen genes; the record gives only 'Atlantic Ocean'. | BioProject; BioSample |
| lab strain/research colony | 1 | PRJNA389516 | A right whale cell culture (F68) sequenced for the 2018 rorqual genome paper; the paper says its whale cell cultures were established by the first author in 1969-1974 but does not say where or how this whale was sampled. Typed lab strain/research colony as for the blue and fin whale cell lines from the same paper: a cell line held in laboratory culture for some 50 years is a risky basis for conservation genetics, and is better kept out of the default sample set. | paper: Science Advances 2018, [doi:10.1126/sciadv.aap9873](https://doi.org/10.1126/sciadv.aap9873) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA914998 | 12 | none (12) | project (12) | Northwest Atlantic (12) |
| PRJNA389516 | 1 | none (1) | none (1) | – |
| PRJNA512907 | 1 | none (1) | none (1) | – |
| PRJNA1018098 | 1 | none (1) | geo_loc_name (1) | Atlantic Ocean (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN07201758 | pass | low depth (9.9×) |
| SAMN32366534 | pass | missingness high for its depth (f_miss 0.07 at 33.3×); PCA outlier |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-09 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `6360e3d`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 12 samples (PRJNA914998): typed *wild*. Skin biopsies from free-ranging North Atlantic right whales sampled in the Northwest Atlantic under regional and federal permits, from the North Atlantic Right Whale Consortium's DNA bank at Saint Mary's University; each record gives the whale's catalog ID (NEA), sex and age class. The paper's Table S1 has more collection detail, but its supplement could not be downloaded (bot check). *Evidence:* [doi:10.1111/mec.17099](https://doi.org/10.1111/mec.17099); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN14122067 (PRJNA512907): typed *wild*. DNA Zoo whale: kidney from a male, provided by the National Marine Mammal Tissue Bank (NIST). The record gives no place, and its collection date is a placeholder (1900-01-01). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN37420687 (PRJNA1018098): typed *wild*. Whale Z 28311, sequenced for the study of hair-keratin genes repurposed as baleen genes; the record gives only 'Atlantic Ocean'. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN07201758 (PRJNA389516): typed *lab strain/research colony*. A right whale cell culture (F68) sequenced for the 2018 rorqual genome paper; the paper says its whale cell cultures were established by the first author in 1969-1974 but does not say where or how this whale was sampled. Typed lab strain/research colony as for the blue and fin whale cell lines from the same paper: a cell line held in laboratory culture for some 50 years is a risky basis for conservation genetics, and is better kept out of the default sample set. *Evidence:* [doi:10.1126/sciadv.aap9873](https://doi.org/10.1126/sciadv.aap9873).
