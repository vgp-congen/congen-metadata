# friCoe · *Fringilla coelebs* — sample QC

25 samples in `sample_sheet.csv`; reference assembly bFriCoe1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **23** of 25 |
| Fail: non-WGS data | 1 |
| Fail: duplicate | 1 |
| QC pass, *wild* | 23 |
| Coordinates / place recorded | 25 / 25 |

## Non-WGS data (1)

### Hi-C or Chicago (1; source: run library name)

Run library "Chicago" (SRA strategy OTHER).

| Sample | Name | Run library names |
|---|---|---|
| SAMN16636146 | 112335 | Chicago |

## Duplicates (1)

KING ≥ 0.49, or KING > 0.354 with name-match evidence or judged a duplicate on review (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN16094458 (Fringilla coelebs CHASE8) | SAMN16094453 (Fringilla coelebs CHASE3) | 0.480 | duplicate on review; see the decision log |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 24 | PRJNA661201 | Blood from free-flying chaffinches caught by the MNCN group in 2016-2018 at one site on La Palma, Canary Islands (F. c. palmae, 15) and one in Segovia, mainland Spain (9), for the 2021 study of island songbird molecular evolution. Each record gives breed 'wild', coordinates, altitude, sex and an MNCN catalogue number. | BioSample; paper: Current Biology 2021, [doi:10.1016/j.cub.2020.12.040](https://doi.org/10.1016/j.cub.2020.12.040) |
| wild | 1 | PRJNA674347 | The reference-genome bird: per the genome paper, blood from a female captured in Torreiglesias, Segovia, in 2017. | BioSample; paper: Genome Biology and Evolution 2021, [doi:10.1093/gbe/evab034](https://doi.org/10.1093/gbe/evab034) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA661201 | 24 | lat_lon (24) | geo_loc_name (24) | Spain: La plama, Canary island (15); Spain: Segovia, Iberian Peninsula (9) |
| PRJNA674347 | 1 | lat_lon (1) | geo_loc_name (1) | Spain: Segovia, Torreiglesias (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN16636146 | fail | missingness high for its depth (f_miss 0.06 at 40.6×); low proper-pair rate (56%) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-16 (review tool 0.2.0a1); reviewer 2 finished 2026-12-02 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `6106fbd`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · duplicates** · *decided by: human* · CHASE3 and CHASE8 (SAMN16094453, SAMN16094458; KING 0.480) are duplicates despite their different names and MNCN numbers (1112273, 1112343). Both are males caught at the same Segovia site in 2018, on 28 April and 11 July. The next-highest pair in the species is 0.249, and the other Segovia pairs are near zero. The deeper sample passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/qc_report.tsv`; `sample_qc/biosamples.tsv` (MNCN_ID, collection date, sex, coordinates).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 24 samples (PRJNA661201): typed *wild*. Blood from free-flying chaffinches caught by the MNCN group in 2016-2018 at one site on La Palma, Canary Islands (F. c. palmae, 15) and one in Segovia, mainland Spain (9), for the 2021 study of island songbird molecular evolution. Each record gives breed 'wild', coordinates, altitude, sex and an MNCN catalogue number. *Evidence:* [doi:10.1016/j.cub.2020.12.040](https://doi.org/10.1016/j.cub.2020.12.040); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN16636146 (PRJNA674347): typed *wild*. The reference-genome bird: per the genome paper, blood from a female captured in Torreiglesias, Segovia, in 2017. *Evidence:* [doi:10.1093/gbe/evab034](https://doi.org/10.1093/gbe/evab034); `sample_qc/biosamples.tsv`.
