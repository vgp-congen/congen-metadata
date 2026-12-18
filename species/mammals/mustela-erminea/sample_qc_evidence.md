# musErm · *Mustela erminea* — sample QC

13 samples in `sample_sheet.csv`; reference assembly mMusErm1.Pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **12** of 13 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 12 |
| Coordinates / place recorded | 10 / 13 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN12611999 | Stoat sample for G10K-VGP reference genome | missingness high for its depth (f_miss 0.23 at 21.1×) | 1 of 2 | 21.1 | 0.230 | 99.3 |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN12611999 | Stoat sample for G10K-VGP reference genome | mMusErm1_10X_2 | fail |

### Genome samples (1)

Records that carry the reference individual's ToLID (`mMusErm1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN12611999 | fail | LibraryName: mMusErm1_10X_2; isolate: mMusErm1; and 1 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 10 | PRJNA448954 | Liver from ten Museum of Southwestern Biology voucher specimens collected 1980 to 2007 in southeast Alaska islands, British Columbia, Yukon, Vermont, New Mexico and Mongolia, used in the 2018 Communications Biology paper on hybridization in stoats. Each record names the collector and the place. | BioProject; BioSample; paper: Communications Biology 2018, [doi:10.1038/s42003-018-0058-y](https://doi.org/10.1038/s42003-018-0058-y) |
| wild | 2 | PRJNA1146985 | Muscle from two males from the Sakha Republic, Russia (one from Khandyga), 2020; the records give strain "wild". | BioProject; BioSample |
| wild | 1 | PRJNA1008644 | The VGP reference male, caught in native forest in the Coromandel, New Zealand, where stoats are an introduced, invasive population (its record says so). | BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA448954 | 10 | none (1); lat_lon (9) | birth location (10) | British Columbia, Canada (1); Prince of Wales Island, AK (1); Revillagigedo Island, AK (1); Vermont (1); +6 more |
| PRJNA1146985 | 2 | none (2) | geo_loc_name (2) | Russia: Republic of Sakha, Khandyga (1); Russia: Republic of Sakha (1) |
| PRJNA1008644 | 1 | lat_lon (1) | geo_loc_name (1) | New Zealand: Coromandel (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-07 (review tool 0.2.0a1); reviewer 2 finished 2026-12-07 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-07 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `aa11c1f`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 10 samples (PRJNA448954): typed *wild*. Liver from ten Museum of Southwestern Biology voucher specimens collected 1980 to 2007 in southeast Alaska islands, British Columbia, Yukon, Vermont, New Mexico and Mongolia, used in the 2018 Communications Biology paper on hybridization in stoats. Each record names the collector and the place. *Evidence:* [doi:10.1038/s42003-018-0058-y](https://doi.org/10.1038/s42003-018-0058-y); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN43185091, SAMN43185092 (PRJNA1146985): typed *wild*. Muscle from two males from the Sakha Republic, Russia (one from Khandyga), 2020; the records give strain "wild". *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12611999 (PRJNA1008644): typed *wild*. The VGP reference male, caught in native forest in the Coromandel, New Zealand, where stoats are an introduced, invasive population (its record says so). *Evidence:* `sample_qc/biosamples.tsv`.
