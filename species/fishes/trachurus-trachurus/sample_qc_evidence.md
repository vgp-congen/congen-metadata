# traTra · *Trachurus trachurus* — sample QC

12 samples in `sample_sheet.csv`; reference assembly fTraTra1.2.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **1** of 12 |
| Fail: pool-seq | 11 |
| QC pass, *wild* | 1 |
| Coordinates / place recorded | 12 / 12 |

## Pool-seq (11)

### PRJNA957442 (11)

- **Paper** (Evol Appl 2023, [PMID 37360028](https://pubmed.ncbi.nlm.nih.gov/37360028/), [PMC10286234](https://pmc.ncbi.nlm.nih.gov/articles/PMC10286234/)): Pool-seq; each pool mixes equal amounts of DNA from 30–96 fish caught close together in space and time.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN34252018 | WIE1 | number_of_individuals = 51; sample_type = pool | 80.8 | -0.46 |
| SAMN34252019 | WIE2 | number_of_individuals = 62; sample_type = pool | 92.8 | -0.45 |
| SAMN34252020 | NOS1 | number_of_individuals = 96; sample_type = pool | 103.7 | -0.46 |
| SAMN34252021 | NOS2 | number_of_individuals = 70; sample_type = pool | 122.5 | -0.47 |
| SAMN34252022 | NPT1 | number_of_individuals = 64; sample_type = pool | 90.0 | -0.48 |
| SAMN34252023 | SPT1 | number_of_individuals = 30; sample_type = pool | 77.3 | -0.52 |
| SAMN34252024 | NPT2 | number_of_individuals = 47; sample_type = pool | 68.6 | -0.44 |
| SAMN34252025 | SPT2 | number_of_individuals = 48; sample_type = pool | 72.6 | -0.44 |
| SAMN34252026 | North Africa | number_of_individuals = 57; sample_type = pool | 98.8 | -0.43 |
| SAMN34252027 | NES | number_of_individuals = 96; sample_type = pool | 111.1 | -0.43 |
| SAMN34252028 | MED | number_of_individuals = 49; sample_type = pool | 108.2 | -0.60 |

## Review QC fails overridden (1)

A finished review failed these samples on QC; the decision log passes them, and says why.

| Sample | Name | Review call | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMEA7524436 | 5fa2ad267b7818000114573b | outlier in PCA and kinship analysis | 1 of 2 | 19.3 | 0.163 | 94.1 |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`fTraTra1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMEA7524436 | pass | GAL_sample_id: fTraTra1 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 11 | PRJNA957442 | Pools of 30-96 fish collected in 2015-2017 through fishery surveys, targeted fisheries and bycatch at 11 locations from the North Sea to Mauritania and the Alboran Sea; the paper's data statement names this project. | BioProject; BioSample; paper: Evolutionary Applications 2023, [doi:10.1111/eva.13559](https://doi.org/10.1111/eva.13559) |
| wild | 1 | PRJEB42236 | Darwin Tree of Life reference genome fish (fTraTra1): an adult collected in Southampton Water in 2017, habitat "Pelagic". | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA957442 | 11 | lat_lon (11) | geo_loc_name (11) | Ireland: west (2); North Sea: south (2); Portugal: northern (2); Portugal: southern (2); +3 more |
| PRJEB42236 | 1 | geographic location (latitude/longitude) (1) | geographic location (country, region) (1) | United Kingdom: Southampton Water (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN34252021 | fail | excess heterozygosity (het_f -0.47) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-15 (review tool 0.2.0a1); reviewer 2 finished 2026-12-15 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `c355880`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · QC** · *decided by: human* · The genome fish (fTraTra1) passes despite one reviewer's fail as an outlier in PCA and kinship; the other reviewer made no call. It is the only individual in the set; the other 11 samples are pools of 30-96 fish. Against the pools its KING is -0.057 to -0.002 (pools 0.31-0.38 with each other), het_f +0.21 (pools -0.43 to -0.60), missingness 0.16 (pools about 0.05), depth 19x (pools 69-122x) and mapping 94% (pools 98-99%). *Evidence:* `sample_qc/reviews.json`; `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/individuals.het`; `sample_qc/genomeark/individuals.imiss`; `sample_qc/genomeark/qc_report.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 11 samples (PRJNA957442): typed *wild*. Pools of 30-96 fish collected in 2015-2017 through fishery surveys, targeted fisheries and bycatch at 11 locations from the North Sea to Mauritania and the Alboran Sea; the paper's data statement names this project. *Evidence:* [doi:10.1111/eva.13559](https://doi.org/10.1111/eva.13559); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA7524436 (PRJEB42236): typed *wild*. Darwin Tree of Life reference genome fish (fTraTra1): an adult collected in Southampton Water in 2017, habitat "Pelagic". *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
