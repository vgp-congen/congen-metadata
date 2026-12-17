# ansAlb · *Anser albifrons* — sample QC

11 samples in `sample_sheet.csv`; reference assembly bAnsAlb1.hap1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **11** of 11 |
| QC pass, *wild* | 11 |
| Coordinates / place recorded | 0 / 10 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 10 | PRJEB35788 | Wintering geese sampled by G. Müskens (Wageningen Environmental Research) at three Dutch sites: Maren-Kessel (6), Lith (2) and Kollumerland (2), per the paper's Table S1. The same table marks a captive bird explicitly where one was used, and none of these is so marked. | paper: BMC Ecology and Evolution 2023, [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3), Table S1 |
| wild | 1 | PRJEB20373 | AnAl01U02, from the 19-goose phylogeny. The paper's Table S1 gives its source as "Collection Müskens": G. J. D. M. Müskens' field collection of wild geese, the same source as the 10 geese sampled at Dutch wintering sites. | paper: BMC Evolutionary Biology 2017, [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2), Table S1 |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB35788 | 10 | none (10) | name field + project (10) | Netherlands: Maren-Kessel (6); Netherlands: Lith (2); Netherlands: Kollumerland (2) |
| PRJEB20373 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-12-09). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-14 (review tool 0.2.0a1); reviewer 2 finished 2026-12-15 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `65b868e`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 10 samples (PRJEB35788): typed *wild*. Wintering geese sampled by G. Müskens (Wageningen Environmental Research) at three Dutch sites: Maren-Kessel (6), Lith (2) and Kollumerland (2), per the paper's Table S1. The same table marks a captive bird explicitly where one was used, and none of these is so marked. *Evidence:* [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3).
- **2026-12-17 · sample type** · *decided by: human* · SAMEA104378305 (PRJEB20373): typed *wild*. AnAl01U02, from the 19-goose phylogeny. The paper's Table S1 gives its source as "Collection Müskens": G. J. D. M. Müskens' field collection of wild geese, the same source as the 10 geese sampled at Dutch wintering sites. *Evidence:* [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2).
