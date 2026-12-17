# capHir · *Capra hircus* — sample QC

17 samples in `sample_sheet.csv`; reference assembly T2T-goat2.0.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **17** of 17 |
| QC pass, *cross/hybrid* | 2 |
| QC pass, *domesticated* | 15 |
| Coordinates / place recorded | 2 / 13 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| cross/hybrid | 1 | PRJNA504493 | Breed recorded as Nubian-Longlin goat, F1; the project studies F1 crosses between a Chinese breed and Nubian goats. | BioProject; BioSample |
| cross/hybrid | 1 | PRJNA699447 | Breed recorded as Yudong Shanyang, with breeding method 'crossbreed' and the description 'crossbreed (Boer goat x Huai goat)'. | BioSample |
| domesticated | 2 | PRJEB31857 | ADAPTmap goats uploaded for the VarGoats consortium (records MGCH-AND, Madagascar, and NZCH-BOE, New Zealand); the 2021 VarGoats data paper describes the dataset as domestic goats sampled worldwide. | BioProject; BioSample; paper: Genetics Selection Evolution 2021, [doi:10.1186/s12711-021-00659-6](https://doi.org/10.1186/s12711-021-00659-6) |
| domesticated | 2 | PRJNA310684 | Breed recorded as Booted Goat, in a project on Swiss goat breeds. | BioProject; BioSample |
| domesticated | 1 | PRJEB86514 | Indian native goat breed from its home tract (record SUR-63), in a project on Indian native goat breeds. | BioProject; BioSample |
| domesticated | 1 | PRJEB50463 | Icelandic breed, Iceland; VarGoats consortium data. | BioSample; paper: Genetics Selection Evolution 2021, [doi:10.1186/s12711-021-00659-6](https://doi.org/10.1186/s12711-021-00659-6) |
| domesticated | 1 | PRJEB37208 | VarGoats consortium goat ETCH-ABR-0034; the record holds only the name and an ear-tag DNA source. VarGoats names start with a country code, and in this dataset the code matches the recorded country for every other VarGoats goat (MG, NZ, FR, IS), so the place is read from it as Ethiopia. | BioSample; paper: Genetics Selection Evolution 2021, [doi:10.1186/s12711-021-00659-6](https://doi.org/10.1186/s12711-021-00659-6) |
| domesticated | 1 | PRJEB37122 | Savoie breed, France; VarGoats consortium data. | BioSample; paper: Genetics Selection Evolution 2021, [doi:10.1186/s12711-021-00659-6](https://doi.org/10.1186/s12711-021-00659-6) |
| domesticated | 1 | PRJNA611688 | Breed recorded as Yunshang black, in a project on litter size in Yunshang black goats. | BioProject; BioSample |
| domesticated | 1 | PRJNA671542 | A Boer goat, per the project and record. | BioProject; BioSample |
| domesticated | 1 | PRJNA801057 | Breed recorded as Iraq, in a project on hot-climate adaptation in goats from Iraq and Pakistan. The record gives Iraq in a field the location reader does not use. | BioProject; BioSample |
| domesticated | 1 | PRJNA941958 | Strain recorded as dairy goat, in a project on melatonin levels in dairy goats. | BioProject; BioSample |
| domesticated | 1 | PRJNA1063878 | Breed recorded as Fellata goat, an Ethiopian indigenous goat population. | BioProject; BioSample |
| domesticated | 1 | PRJNA1062089 | Breed recorded as Shanbei Cashmere Goat; one of the representative breeds in the 2024 goat pangenome paper. | BioSample; paper: Molecular Biology and Evolution 2024, [doi:10.1093/molbev/msae251](https://doi.org/10.1093/molbev/msae251) |
| domesticated | 1 | PRJNA1077730 | A Xinong Saanen dairy goat (polled), per the project. | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB31857 | 2 | lat_lon (1); none (1) | geographic location (country, region) (2) | Madagascar (1); New Zealand (1) |
| PRJNA310684 | 2 | none (2) | project (2) | Switzerland (2) |
| PRJEB86514 | 1 | none (1) | geographic location (country, region) (1) | India (1) |
| PRJEB50463 | 1 | lat_lon (1) | geographic location (country, region) (1) | Iceland (1) |
| PRJEB37208 | 1 | none (1) | project (1) | Ethiopia (1) |
| PRJEB37122 | 1 | none (1) | geographic location (country, region) (1) | France (1) |
| PRJNA504493 | 1 | none (1) | none (1) | – |
| PRJNA611688 | 1 | none (1) | none (1) | – |
| PRJNA671542 | 1 | none (1) | none (1) | – |
| PRJNA699447 | 1 | none (1) | birth location (1) | Henan,China (1) |
| PRJNA801057 | 1 | none (1) | project (1) | Iraq (1) |
| PRJNA941958 | 1 | none (1) | none (1) | – |
| PRJNA1063878 | 1 | none (1) | geo_loc_name (1) | Ethiopia: Benishangul-Gumuz, Kurmuk (1) |
| PRJNA1062089 | 1 | none (1) | geo_loc_name (1) | China: Shaanxi Province (1) |
| PRJNA1077730 | 1 | none (1) | geo_loc_name (1) | China: Shaanxi (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA117791219 | pass | excess heterozygosity (het_f -0.38) |
| SAMEA6619284 | pass | high missingness (f_miss 0.21) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (3 finished): reviewer 1 finished 2026-12-09 (review tool 0.2.0a1); reviewer 2 finished 2026-12-11 (review tool 0.2.0a1); reviewer 3 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `28745de`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN10391534 (PRJNA504493): typed *cross/hybrid*. Breed recorded as Nubian-Longlin goat, F1; the project studies F1 crosses between a Chinese breed and Nubian goats. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN17776788 (PRJNA699447): typed *cross/hybrid*. Breed recorded as Yudong Shanyang, with breeding method 'crossbreed' and the description 'crossbreed (Boer goat x Huai goat)'. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA5555687, SAMEA5555809 (PRJEB31857): typed *domesticated*. ADAPTmap goats uploaded for the VarGoats consortium (records MGCH-AND, Madagascar, and NZCH-BOE, New Zealand); the 2021 VarGoats data paper describes the dataset as domestic goats sampled worldwide. *Evidence:* [doi:10.1186/s12711-021-00659-6](https://doi.org/10.1186/s12711-021-00659-6); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN10743912, SAMN10743927 (PRJNA310684): typed *domesticated*. Breed recorded as Booted Goat, in a project on Swiss goat breeds. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA117791219 (PRJEB86514): typed *domesticated*. Indian native goat breed from its home tract (record SUR-63), in a project on Indian native goat breeds. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA12598460 (PRJEB50463): typed *domesticated*. Icelandic breed, Iceland; VarGoats consortium data. *Evidence:* [doi:10.1186/s12711-021-00659-6](https://doi.org/10.1186/s12711-021-00659-6); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA6619284 (PRJEB37208): typed *domesticated*. VarGoats consortium goat ETCH-ABR-0034; the record holds only the name and an ear-tag DNA source. VarGoats names start with a country code, and in this dataset the code matches the recorded country for every other VarGoats goat (MG, NZ, FR, IS), so the place is read from it as Ethiopia. *Evidence:* [doi:10.1186/s12711-021-00659-6](https://doi.org/10.1186/s12711-021-00659-6); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA6675403 (PRJEB37122): typed *domesticated*. Savoie breed, France; VarGoats consortium data. *Evidence:* [doi:10.1186/s12711-021-00659-6](https://doi.org/10.1186/s12711-021-00659-6); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN14422751 (PRJNA611688): typed *domesticated*. Breed recorded as Yunshang black, in a project on litter size in Yunshang black goats. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN16533909 (PRJNA671542): typed *domesticated*. A Boer goat, per the project and record. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN25290621 (PRJNA801057): typed *domesticated*. Breed recorded as Iraq, in a project on hot-climate adaptation in goats from Iraq and Pakistan. The record gives Iraq in a field the location reader does not use. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN33620009 (PRJNA941958): typed *domesticated*. Strain recorded as dairy goat, in a project on melatonin levels in dairy goats. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN39410416 (PRJNA1063878): typed *domesticated*. Breed recorded as Fellata goat, an Ethiopian indigenous goat population. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN40876990 (PRJNA1062089): typed *domesticated*. Breed recorded as Shanbei Cashmere Goat; one of the representative breeds in the 2024 goat pangenome paper. *Evidence:* [doi:10.1093/molbev/msae251](https://doi.org/10.1093/molbev/msae251); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN41901033 (PRJNA1077730): typed *domesticated*. A Xinong Saanen dairy goat (polled), per the project. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
