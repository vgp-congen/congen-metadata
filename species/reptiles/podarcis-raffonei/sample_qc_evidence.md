# podRaf · *Podarcis raffonei* — sample QC

21 samples in `sample_sheet.csv`; reference assembly rPodRaf1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **21** of 21 |
| QC pass, *wild* | 21 |
| Coordinates / place recorded | 21 / 21 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 20 | PRJNA1089471 | Aeolian wall lizards from the La Canna stack (Filicudi) and the Strombolicchio islet; the paper says the lizards were sampled on these islets, a tail tip was taken, and each animal was released after sampling. | BioProject; BioSample; paper: Heredity 2026, [doi:10.1038/s41437-026-00835-8](https://doi.org/10.1038/s41437-026-00835-8) |
| wild | 1 | PRJNA715201 | Lund wall-lizard genome DB26218 (tail): the record says ecotype wild, the study sampled lizards in the field under collecting permits, and a later paper reuses it as an Aeolian wall lizard from Strombolicchio. | BioSample; paper: Molecular Biology and Evolution 2022, [doi:10.1093/molbev/msab311](https://doi.org/10.1093/molbev/msab311); paper: Heredity 2026, [doi:10.1038/s41437-026-00835-8](https://doi.org/10.1038/s41437-026-00835-8) |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1089471 | 20 | latitude/longitude (20) | geo_loc_name (20) | Italy: Filicudi, La Canna islet (10); Italy: Stromboli, Strombolicchio islet (10) |
| PRJNA715201 | 1 | paper (decision log) (1) | paper (decision log) (1) | Italy: Stromboli, Strombolicchio islet (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN40540466 | pass | low depth (9.9×) |
| SAMN40540468 | pass | low depth (9.7×) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-13 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `55a8a13`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · DB26218 (SAMN18355762) has no location in its record. The Heredity 2026 paper, which reuses this genome, calls it an Aeolian wall lizard from Strombolicchio; the coordinates are the paper's for the islet, the same as the records of the other Strombolicchio lizards.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 20 samples (PRJNA1089471): typed *wild*. Aeolian wall lizards from the La Canna stack (Filicudi) and the Strombolicchio islet; the paper says the lizards were sampled on these islets, a tail tip was taken, and each animal was released after sampling. *Evidence:* [doi:10.1038/s41437-026-00835-8](https://doi.org/10.1038/s41437-026-00835-8); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN18355762 (PRJNA715201): typed *wild*. Lund wall-lizard genome DB26218 (tail): the record says ecotype wild, the study sampled lizards in the field under collecting permits, and a later paper reuses it as an Aeolian wall lizard from Strombolicchio. *Evidence:* [doi:10.1093/molbev/msab311](https://doi.org/10.1093/molbev/msab311); `sample_qc/biosamples.tsv`.
