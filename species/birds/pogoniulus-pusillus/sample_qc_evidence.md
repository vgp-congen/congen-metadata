# pogPus · *Pogoniulus pusillus* — sample QC

21 samples in `sample_sheet.csv`; reference assembly bPogPus1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **20** of 21 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 20 |
| Coordinates / place recorded | 19 / 21 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN15098508 | bPogPus1_blood | missingness high for its depth (f_miss 0.21 at 55.9×) | 1 of 2 | 55.9 | 0.209 | 98.7 |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN15098508 | bPogPus1_blood | bPogPus1_10X_1 | fail |

### Genome samples (1)

Records that carry the reference individual's ToLID (`bPogPus1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN15098508 | fail | LibraryName: bPogPus1_10X_1; SampleName: bPogPus1_blood; and 1 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 10 | PRJNA987636 | Tinkerbirds from fieldwork in Eswatini and South Africa (2015-2022): lured into mist nets with playback, measured, banded and bled, then released. This project holds the paper's red-fronted tinkerbirds. | BioProject; BioSample; paper: Nature Communications 2024, [doi:10.1038/s41467-024-47305-5](https://doi.org/10.1038/s41467-024-47305-5) |
| wild | 10 | PRJNA1241442, PRJNA1238086 | Red-fronted tinkerbirds sequenced for a phylogenomic and hybrid-zone study, which names this project as its newly sequenced WGS data: blood samples from fieldwork across the species range, from allopatric localities and localities near contact zones with yellow-fronted tinkerbird. | BioProject; BioSample; paper: Systematic Biology 2025, [doi:10.1093/sysbio/syaf033](https://doi.org/10.1093/sysbio/syaf033) |
| wild | 1 | PRJNA1008668 | VGP genome bird bPogPus1: an adult female, blood, collected in Eswatini in July 2019 by the lead investigator of the Eswatini fieldwork, in which tinkerbirds were mist-netted, bled and released. The rhythm paper used this genome as its reference. | BioSample; paper: Nature Communications 2024, [doi:10.1038/s41467-024-47305-5](https://doi.org/10.1038/s41467-024-47305-5) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA987636 | 10 | lat_lon (10) | geo_loc_name (10) | Eswatini: Big Bend (4); South Africa: Shongweni (3); South Africa: Lake Eland (1); South Africa: Doreen Clark (1); +1 more |
| PRJNA1241442 | 9 | lat_lon (8); none (1) | geo_loc_name (9) | Ethiopia: Dolo Mena (1); Ethiopia: Wondo Genet (1); Ethiopia: Checheho (1); Ethiopia: Lalibela (1); +5 more |
| PRJNA1008668 | 1 | none (1) | geo_loc_name (1) | Eswatini (1) |
| PRJNA1238086, PRJNA1241442 | 1 | lat_lon (1) | geo_loc_name (1) | Uganda: Greek River (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-02 (review tool 0.2.0a1); reviewer 2 finished 2026-12-07 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `6c93cc8`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 10 samples (PRJNA987636): typed *wild*. Tinkerbirds from fieldwork in Eswatini and South Africa (2015-2022): lured into mist nets with playback, measured, banded and bled, then released. This project holds the paper's red-fronted tinkerbirds. *Evidence:* [doi:10.1038/s41467-024-47305-5](https://doi.org/10.1038/s41467-024-47305-5); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 10 samples (PRJNA1241442, PRJNA1238086): typed *wild*. Red-fronted tinkerbirds sequenced for a phylogenomic and hybrid-zone study, which names this project as its newly sequenced WGS data: blood samples from fieldwork across the species range, from allopatric localities and localities near contact zones with yellow-fronted tinkerbird. *Evidence:* [doi:10.1093/sysbio/syaf033](https://doi.org/10.1093/sysbio/syaf033); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN15098508 (PRJNA1008668): typed *wild*. VGP genome bird bPogPus1: an adult female, blood, collected in Eswatini in July 2019 by the lead investigator of the Eswatini fieldwork, in which tinkerbirds were mist-netted, bled and released. The rhythm paper used this genome as its reference. *Evidence:* [doi:10.1038/s41467-024-47305-5](https://doi.org/10.1038/s41467-024-47305-5); `sample_qc/biosamples.tsv`.
