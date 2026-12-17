# ambRad · *Amblyraja radiata* — sample QC

50 samples in `sample_sheet.csv`; reference assembly sAmbRad1.1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **49** of 50 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 49 |
| Coordinates / place recorded | 50 / 50 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN09948523 | Thorny skate tissue for G10K-VGP reference genome | high missingness (f_miss 0.21) | 1 of 2 | 16.5 | 0.213 | 97.7 |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN09948523 | Thorny skate tissue for G10K-VGP reference genome | sAmbRad1_10X_6, sAmbRad1_10X_5, sAmbRad1_10X_4, sAmbRad1_10X_12, sAmbRad1_10X_2, sAmbRad1_10X_1 | fail |

### Genome samples (1)

Records that carry the reference individual's ToLID (`sAmbRad1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN09948523 | fail | LibraryName: sAmbRad1_10X_6; LibraryName: sAmbRad1_10X_5; and 5 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 49 | PRJNA1189519 | Skates sampled at sea from ten regions across the North Atlantic range (Gulf of Maine, Newfoundland, Greenland, Iceland, Norway) for the population study; records give at-sea coordinates and, for most, a 2009–2013 collection date. The records place 17 in the Gulf of Maine and 10 in Norway; the paper lists 16 and 11 (including one from western Norway, which no record names). | BioSample; paper: Nature Communications 2025, [doi:10.1038/s41467-025-56126-z](https://doi.org/10.1038/s41467-025-56126-z), Methods, Table 1 |
| wild | 1 | PRJNA1008113 | The reference individual sAmbRad1: an adult male collected in the Gulf of Maine on 18 September 2017 by a New England Aquarium researcher, with coordinates. | BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1189519 | 49 | lat_lon (49) | geo_loc_name (49) | USA: Northwest Atlantic (17); Norway: Northeast Atlantic (10); Iceland: Northeast Atlantic (10); Greenland: Northeast Atlantic (7); +1 more |
| PRJNA1008113 | 1 | lat_lon (1) | geo_loc_name (1) | USA: Gulf of Main (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-09 (review tool 0.2.0a1); reviewer 2 finished 2026-12-10 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-10 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `c55e735`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 49 samples (PRJNA1189519): typed *wild*. Skates sampled at sea from ten regions across the North Atlantic range (Gulf of Maine, Newfoundland, Greenland, Iceland, Norway) for the population study; records give at-sea coordinates and, for most, a 2009–2013 collection date. The records place 17 in the Gulf of Maine and 10 in Norway; the paper lists 16 and 11 (including one from western Norway, which no record names). *Evidence:* [doi:10.1038/s41467-025-56126-z](https://doi.org/10.1038/s41467-025-56126-z); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN09948523 (PRJNA1008113): typed *wild*. The reference individual sAmbRad1: an adult male collected in the Gulf of Maine on 18 September 2017 by a New England Aquarium researcher, with coordinates. *Evidence:* `sample_qc/biosamples.tsv`.
