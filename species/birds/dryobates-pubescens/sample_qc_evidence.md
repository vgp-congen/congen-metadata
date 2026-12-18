# dryPub · *Dryobates pubescens* — sample QC

21 samples in `sample_sheet.csv`; reference assembly bDryPub1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **20** of 21 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 20 |
| Coordinates / place recorded | 9 / 20 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN12629497 | bDryPub1 | missingness high for its depth (f_miss 0.19 at 23.6×) | 1 of 2 | 23.6 | 0.192 | 99.0 |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN12629497 | bDryPub1 | bDryPub1_10X_4 | fail |

### Genome samples (1)

Records that carry the reference individual's ToLID (`bDryPub1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN12629497 | fail | LibraryName: bDryPub1_10X_4; isolate: bDryPub1; and 1 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 10 | PRJNA1264660 | Smithsonian (USNM) museum specimens collected 1999-2016 in Virginia and Maryland, each with a specimen voucher and county. | BioProject; BioSample |
| wild | 8 | PRJNA917637 | Museum specimens (FMNH, MMNH, MSB, UWBM, LSUMZ) collected 1998-2014 across the species' range, with coordinates, from the paper on Downy and Hairy Woodpecker phylogeography during the Ice Age. | BioSample; paper: Molecular Ecology 2023, [doi:10.1111/mec.16841](https://doi.org/10.1111/mec.16841) |
| wild | 1 | PRJNA212874 | The 2014 avian comparative-genomics bird (BGI_N307): a female from the USA. The record gives no source beyond the country. | BioProject; BioSample |
| wild | 1 | PRJNA464344 | Muscle from a University of Kansas museum specimen (KU 15939), sequenced for a study of transposable elements in Piciformes. | BioProject; BioSample |
| wild | 1 | PRJNA1462765 | The VGP reference bird bDryPub1: an adult female collected on 2019-04-02 in North Carolina by Fuxjager lab researchers (Wake Forest University), with coordinates. | BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1264660 | 10 | none (10) | geo_loc_name (10) | USA: Dorchester Co., Maryland (4); USA: Bath Co., Virginia (1); USA: Wise Co., Virginia (1); USA: Smyth Co., Virginia (1); +3 more |
| PRJNA917637 | 8 | lat_lon (8) | geo_loc_name (8) | USA: MN (2); USA: NM (2); USA: WA (2); USA: LA (2) |
| PRJNA212874 | 1 | none (1) | country (1) | USA (1) |
| PRJNA464344 | 1 | none (1) | none (1) | – |
| PRJNA1462765 | 1 | lat_lon (1) | geo_loc_name (1) | USA: North Carolina (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-08 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `5851ef7`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 10 samples (PRJNA1264660): typed *wild*. Smithsonian (USNM) museum specimens collected 1999-2016 in Virginia and Maryland, each with a specimen voucher and county. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 8 samples (PRJNA917637): typed *wild*. Museum specimens (FMNH, MMNH, MSB, UWBM, LSUMZ) collected 1998-2014 across the species' range, with coordinates, from the paper on Downy and Hairy Woodpecker phylogeography during the Ice Age. *Evidence:* [doi:10.1111/mec.16841](https://doi.org/10.1111/mec.16841); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN02314405 (PRJNA212874): typed *wild*. The 2014 avian comparative-genomics bird (BGI_N307): a female from the USA. The record gives no source beyond the country. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN09081280 (PRJNA464344): typed *wild*. Muscle from a University of Kansas museum specimen (KU 15939), sequenced for a study of transposable elements in Piciformes. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12629497 (PRJNA1462765): typed *wild*. The VGP reference bird bDryPub1: an adult female collected on 2019-04-02 in North Carolina by Fuxjager lab researchers (Wake Forest University), with coordinates. *Evidence:* `sample_qc/biosamples.tsv`.
