# symMel · *Symphodus melops* — sample QC

15 samples in `sample_sheet.csv`; reference assembly fSymMel2.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **15** of 15 |
| QC pass, *wild* | 15 |
| Coordinates / place recorded | 15 / 15 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 15 | PRJNA354496 | Corkwing wrasse from coastal sites in Sweden, Norway and Scotland (records: growth condition wild, rocky-shore biome, coordinates per site), sequenced by the University of Agder for the genome assembly and population SNP discovery. | BioProject; BioSample; paper: Genomics 2018, [doi:10.1016/j.ygeno.2018.04.009](https://doi.org/10.1016/j.ygeno.2018.04.009) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA354496 | 15 | lat_lon (15) | geo_loc_name (15) | Sweden (10); Norway (4); United Kingdom: Scotland (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN06046554 | pass | excess heterozygosity (het_f -0.32) |
| SAMN06046589 | pass | excess heterozygosity (het_f -0.11) |
| SAMN06046596 | pass | excess heterozygosity (het_f -0.41) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `d220998`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 15 samples (PRJNA354496): typed *wild*. Corkwing wrasse from coastal sites in Sweden, Norway and Scotland (records: growth condition wild, rocky-shore biome, coordinates per site), sequenced by the University of Agder for the genome assembly and population SNP discovery. *Evidence:* [doi:10.1016/j.ygeno.2018.04.009](https://doi.org/10.1016/j.ygeno.2018.04.009); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
