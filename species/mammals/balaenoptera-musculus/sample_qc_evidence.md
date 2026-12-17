# balMus · *Balaenoptera musculus* — sample QC

22 samples in `sample_sheet.csv`; reference assembly mBalMus1.pri.v3.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **21** of 22 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 20 |
| QC pass, *lab strain/research colony* | 1 |
| Coordinates / place recorded | 20 / 21 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN12287136 | JJ_BM4_2016_0621 | missingness high for its depth (f_miss 0.18 at 29.1×) | 2 of 2 | 29.1 | 0.177 | 98.7 |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN12287136 | JJ_BM4_2016_0621 | mBalMus1_10x_1 | fail |

### Genome samples (1)

Records that carry the reference individual's ToLID (`mBalMus1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN12287136 | fail | LibraryName: mBalMus1_10x_1; SampleName: mBalMus1 Blue whale tissue for G10K-VGP reference…; and 1 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 14 | PRJNA955240 | Skin biopsies from NOAA Southwest Fisheries Science Center research cruises in the eastern North Pacific and eastern tropical Pacific, 1996–2006 (isolation sources BIOPSY-SWFSC-*), each record with date and coordinates. The paper analyses them as one North and equatorial Pacific population. | BioSample; paper: Molecular Ecology 2025, [doi:10.1111/mec.17619](https://doi.org/10.1111/mec.17619) |
| wild | 6 | PRJNA955240 | Six skin biopsies taken off Western Australia in January to March 2000–2004 and held in the NOAA Southwest Fisheries Science Center tissue collection (isolation source AUSTRALIA-WAM-BANNIS). The paper treats them as pygmy blue whales (B. m. brevicauda). | BioSample; paper: Molecular Ecology 2025, [doi:10.1111/mec.17619](https://doi.org/10.1111/mec.17619) |
| wild | 1 | PRJNA1008646, PRJNA554522, PRJNA554523 | The VGP reference-genome whale (mBalMus1): a male sampled off Santa Barbara, California, in 2016 under research permit 14097; epidermis and blubber, with fibroblasts cultured at the Morgridge Institute for Research. | BioSample; BioProject |
| lab strain/research colony | 1 | PRJNA389516 | A blue whale cell culture sequenced for the 2018 rorqual genome paper; the paper says its whale cell cultures were established by the first author in 1969–1974 but does not say where or how this whale was sampled. Typed lab strain/research colony on review: a cell line held in laboratory culture for some 50 years is a risky basis for conservation genetics, and is better kept out of the default sample set. | paper: Science Advances 2018, [doi:10.1126/sciadv.aap9873](https://doi.org/10.1126/sciadv.aap9873) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA955240 | 20 | lat_lon (19); none (1) | geo_loc_name (20) | Mexico (6); Australia (6); USA (5); Ecuador (2); +1 more |
| PRJNA389516 | 1 | none (1) | none (1) | – |
| PRJNA1008646, PRJNA554522, PRJNA554523 | 1 | lat_lon (1) | geo_loc_name (1) | Pacific Ocean: Santa Barbara (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-11 (review tool 0.2.0a1); reviewer 2 finished 2026-11-23 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-11-11 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `bbefad5`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 14 samples (PRJNA955240): typed *wild*. Skin biopsies from NOAA Southwest Fisheries Science Center research cruises in the eastern North Pacific and eastern tropical Pacific, 1996–2006 (isolation sources BIOPSY-SWFSC-*), each record with date and coordinates. The paper analyses them as one North and equatorial Pacific population. *Evidence:* [doi:10.1111/mec.17619](https://doi.org/10.1111/mec.17619); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 6 samples (PRJNA955240): typed *wild*. Six skin biopsies taken off Western Australia in January to March 2000–2004 and held in the NOAA Southwest Fisheries Science Center tissue collection (isolation source AUSTRALIA-WAM-BANNIS). The paper treats them as pygmy blue whales (B. m. brevicauda). *Evidence:* [doi:10.1111/mec.17619](https://doi.org/10.1111/mec.17619); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12287136 (PRJNA1008646, PRJNA554522, PRJNA554523): typed *wild*. The VGP reference-genome whale (mBalMus1): a male sampled off Santa Barbara, California, in 2016 under research permit 14097; epidermis and blubber, with fibroblasts cultured at the Morgridge Institute for Research. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: human* · SAMN07201754 (PRJNA389516): typed *lab strain/research colony*. A blue whale cell culture sequenced for the 2018 rorqual genome paper; the paper says its whale cell cultures were established by the first author in 1969–1974 but does not say where or how this whale was sampled. Typed lab strain/research colony on review: a cell line held in laboratory culture for some 50 years is a risky basis for conservation genetics, and is better kept out of the default sample set. *Evidence:* [doi:10.1126/sciadv.aap9873](https://doi.org/10.1126/sciadv.aap9873).
