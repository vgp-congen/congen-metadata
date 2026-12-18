# hypAmp · *Hyperoodon ampullatus* — sample QC

35 samples in `sample_sheet.csv`; reference assembly mHypAmp2.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **33** of 35 |
| Fail: QC problem | 1 |
| Fail: duplicate | 1 |
| QC pass, *wild* | 33 |
| Coordinates / place recorded | 35 / 35 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN26138172 | NBW-2016-05-715-506 | too low sequencing depth, low depth (2.4×) | 2 of 2 | 2.4 | 0.400 | 99.7 |

## Duplicates (1)

KING ≥ 0.49, or KING > 0.354 with name-match evidence, or judged a duplicate on review at any KING (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN26138166 (Hyam-2016-06-pooled) | SAMN26138173 (NBW-2016-06) | 0.294 | duplicate on review; see the decision log |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 34 | PRJNA809035 | Skin biopsies from the 2022 North Atlantic resequencing study. Per the paper, the tissue samples were collected from live wild animals, 2003-2019, on the Scotian Shelf and off Newfoundland, Labrador, the Canadian Arctic and Jan Mayen. | BioSample; paper: Molecular Ecology 2022, [doi:10.1111/mec.16643](https://doi.org/10.1111/mec.16643) |
| wild | 1 | PRJNA809035 | BKW0485, the individual behind the study's draft reference genome. Per the paper, that reference came from a Scotian Shelf whale dart-biopsied alive in 2016 and was sequenced as 10x linked reads; this sample's record gives Scotian Shelf, 2016, and its SRA run (SRR21676923) is described as 10x linked reads. | BioSample; SRA; paper: Molecular Ecology 2022, [doi:10.1111/mec.16643](https://doi.org/10.1111/mec.16643) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA809035 | 35 | lat_lon (35) | geo_loc_name (35) | Atlantic Ocean: Arctic (10); Atlantic Ocean: Scotian Shelf (9); Atlantic Ocean: Jan Mayen (7); Atlantic Ocean: Newfoundland (6); +1 more |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN26138175 | pass | high missingness (f_miss 0.21) |
| SAMN26138184 | pass | high missingness (f_miss 0.20) |
| SAMN26138189 | pass | high missingness (f_miss 0.20) |
| SAMN26138195 | pass | high missingness (f_miss 0.20) |
| SAMN26138198 | pass | high missingness (f_miss 0.20) |
| SAMN26138205 | pass | high missingness (f_miss 0.21) |
| SAMN26263697 | pass | missingness high for its depth (f_miss 0.22 at 28.6×); PCA outlier |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-15 (review tool 0.2.0a1); reviewer 2 finished 2026-11-23 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `59ba434`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · duplicates** · *decided by: human* · Hyam-2016-06-pooled (SAMN26138166) and NBW-2016-06 (SAMN26138173; KING 0.294) are the same whale. Both records carry whale ID BKW0489 and the same Newfoundland position and year (48.21 N 47.00 W, 2016). The study's own kinship script names this pair as a duplicate and removes one of them. Their KING is the highest in the species; the next pairs are 0.258 and 0.220, then nothing above 0.05. The deeper sample passes. *Evidence:* `sample_qc/biosamples.tsv` (BKW_ID, lat_lon, collection_date); `sample_qc/genomeark/plink.king`; study code, `resequencing_data/21b-examine_kinship.R` in [edegreef/NBW-resequencing](https://github.com/edegreef/NBW-resequencing); paper ([doi:10.1111/mec.16643](https://doi.org/10.1111/mec.16643)).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 34 samples (PRJNA809035): typed *wild*. Skin biopsies from the 2022 North Atlantic resequencing study. Per the paper, the tissue samples were collected from live wild animals, 2003-2019, on the Scotian Shelf and off Newfoundland, Labrador, the Canadian Arctic and Jan Mayen. *Evidence:* [doi:10.1111/mec.16643](https://doi.org/10.1111/mec.16643); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN26263697 (PRJNA809035): typed *wild*. BKW0485, the individual behind the study's draft reference genome. Per the paper, that reference came from a Scotian Shelf whale dart-biopsied alive in 2016 and was sequenced as 10x linked reads; this sample's record gives Scotian Shelf, 2016, and its SRA run (SRR21676923) is described as 10x linked reads. *Evidence:* [doi:10.1111/mec.16643](https://doi.org/10.1111/mec.16643); `sample_qc/biosamples.tsv`.
