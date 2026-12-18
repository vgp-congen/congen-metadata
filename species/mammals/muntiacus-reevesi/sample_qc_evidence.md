# munRee · *Muntiacus reevesi* — sample QC

65 samples in `sample_sheet.csv`; reference assembly mMunRee1.2.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **63** of 65 |
| Fail: non-WGS data | 1 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 62 |
| QC pass, *captive, origin unknown* | 1 |
| Coordinates / place recorded | 62 / 62 |

## Non-WGS data (1)

### Hi-C or Chicago (1; source: run library names)

Three runs named XJM_Hi-C_L1/L6/L12.

| Sample | Name | Run library names |
|---|---|---|
| SAMN15339013 | Chinese muntjac | XJM_Hi-C_L6, XJM_Hi-C_L1, XJM_Hi-C_L12 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN11611988 | Muntiacus reevesi fibroblast cell line | missingness high for its depth (f_miss 0.20 at 29.4×) | 1 of 2 | 29.4 | 0.205 | 99.3 |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN11611988 | Muntiacus reevesi fibroblast cell line | 10X | fail |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 62 | PRJNA1033834 | Muscle from 62 muntjacs in seven mountain ranges of central and southern China (Dabashan, Dabieshan, Jiulingshan, Qinling, Wannan, Wulingshan, Wuyishan), collected 2008 to 2014; each record gives the range, a date and coordinates. The project studies genetic diversity across the species' Chinese range. No paper found. | BioProject; BioSample |
| captive, origin unknown | 1 | PRJNA438286 | A zoo animal: isolate CIJ-jz of the Ruminant Genome Project, whose record has no place, date or source. The project's 2019 supplementary sample table lists it as a Chinese muntjac, heart tissue, from San Diego Zoo and Ueno Zoo, Japan. Nothing records whether it was born in the wild or in captivity. | BioSample; paper: Science 2019, [doi:10.1126/science.aav6202](https://doi.org/10.1126/science.aav6202), supplementary sample table |
| lab strain/research colony | 1 | PRJNA542137 | A male fibroblast cell line from Malcolm Ferguson-Smith and Fengtang Yang at the University of Cambridge, used for the 2020 muntjac genome and chromatin paper. Typed as a laboratory cell line. | BioProject; BioSample |
| unknown | 1 | PRJNA640966 | Blood from a male (isolate NWPU-IOZ-04) used for Hi-C in the 2021 Nature Communications muntjac chromosome paper. The paper says only that blood, frozen tissue and cell lines were used; it does not say where this animal lived. | BioProject; BioSample; paper: Nature Communications 2021, [doi:10.1038/s41467-021-27091-0](https://doi.org/10.1038/s41467-021-27091-0) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1033834 | 62 | lat_lon (62) | geo_loc_name (62) | China: Jiulingshan (10); China: Dabashan (9); China: Dabieshan (9); China: Qinling (9); +3 more |
| PRJNA438286 | 1 | none (1) | none (1) | – |
| PRJNA542137 | 1 | none (1) | none (1) | – |
| PRJNA640966 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN38047295 | pass | PCA outlier |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-28). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-02 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `852be61`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 62 samples (PRJNA1033834): typed *wild*. Muscle from 62 muntjacs in seven mountain ranges of central and southern China (Dabashan, Dabieshan, Jiulingshan, Qinling, Wannan, Wulingshan, Wuyishan), collected 2008 to 2014; each record gives the range, a date and coordinates. The project studies genetic diversity across the species' Chinese range. No paper found. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMN08714475 (PRJNA438286): typed *captive, origin unknown*. A zoo animal: isolate CIJ-jz of the Ruminant Genome Project, whose record has no place, date or source. The project's 2019 supplementary sample table lists it as a Chinese muntjac, heart tissue, from San Diego Zoo and Ueno Zoo, Japan. Nothing records whether it was born in the wild or in captivity. *Evidence:* [doi:10.1126/science.aav6202](https://doi.org/10.1126/science.aav6202); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN11611988 (PRJNA542137): typed *lab strain/research colony*. A male fibroblast cell line from Malcolm Ferguson-Smith and Fengtang Yang at the University of Cambridge, used for the 2020 muntjac genome and chromatin paper. Typed as a laboratory cell line. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN15339013 (PRJNA640966): typed *unknown*. Blood from a male (isolate NWPU-IOZ-04) used for Hi-C in the 2021 Nature Communications muntjac chromosome paper. The paper says only that blood, frozen tissue and cell lines were used; it does not say where this animal lived. *Evidence:* [doi:10.1038/s41467-021-27091-0](https://doi.org/10.1038/s41467-021-27091-0); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
