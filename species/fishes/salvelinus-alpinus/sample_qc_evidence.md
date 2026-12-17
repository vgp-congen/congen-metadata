# salAlp · *Salvelinus alpinus* — sample QC

148 samples in `sample_sheet.csv`; reference assembly fSalAlp3.hap1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **127** of 148 |
| Fail: non-WGS data | 21 |
| Fail: QC problem | 21 |
| QC pass, *wild* | 91 |
| QC pass, *cross/hybrid* | 3 |
| QC pass, *domesticated* | 33 |
| Coordinates / place recorded | 22 / 91 |

Some samples fail for more than one reason.

## Non-WGS data (21)

### Methylation (21; source: paper)

The paper (Sperm DNA methylation landscape … in a non-model teleost using EM-seq, PMC12056074) built NEBNext Enzymatic Methyl-seq libraries from Arctic charr milt and deposited them as PRJNA803600. SRA strategy is OTHER.

| Sample | Name | Run library names |
|---|---|---|
| SAMN25660337 | s-2020-293 | Lib_1 |
| SAMN25660341 | s-2020-320 | Lib_5 |
| SAMN25660342 | s-2020-326 | Lib_6 |
| SAMN25660343 | s-2020-337 | Lib_7 |
| SAMN25660348 | s-2020-368 | Lib_12 |
| SAMN25660349 | s-2020-309 | Lib_13 |
| SAMN25660351 | s-2020-322 | Lib_15 |
| SAMN25660352 | s-2020-336 | Lib_16 |
| SAMN25660353 | s-2020-339 | Lib_17 |
| SAMN25660354 | s-2020-348 | Lib_18 |
| SAMN25660356 | s-2020-353 | Lib_20 |
| SAMN25660363 | AC-2017-s-390 | Lib_27 |
| SAMN25660364 | AC-2017-s-391 | Lib_28 |
| SAMN25660366 | AC-2017-s-395 | Lib_30 |
| SAMN25660367 | AC-2017-s-396 | Lib_31 |
| SAMN25660368 | AC-2017-s-397 | Lib_32 |
| SAMN25660372 | AC-2017-s-403 | Lib_36 |
| SAMN25660373 | AC-2017-s-405 | Lib_37 |
| SAMN25660378 | AC-2017-s-374 | Lib_42 |
| SAMN25660383 | AC-2017-s-416 | Lib_47 |
| SAMN25660384 | AC-2017-s-417 | Lib_48 |

## QC problems (21)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN25660337 | s-2020-293 | genotype missingness above the pipeline limit (f_miss 0.57) | 1 of 2 | 12.1 | 0.566 | 81.4 |
| SAMN25660341 | s-2020-320 | genotype missingness above the pipeline limit (f_miss 0.58) | 1 of 2 | 14.8 | 0.575 | 82.2 |
| SAMN25660342 | s-2020-326 | genotype missingness above the pipeline limit (f_miss 0.57) | 1 of 2 | 11.4 | 0.569 | 81.7 |
| SAMN25660343 | s-2020-337 | genotype missingness above the pipeline limit (f_miss 0.59) | 1 of 2 | 16.8 | 0.589 | 80.1 |
| SAMN25660348 | s-2020-368 | genotype missingness above the pipeline limit (f_miss 0.56) | 1 of 2 | 9.8 | 0.557 | 82.8 |
| SAMN25660349 | s-2020-309 | genotype missingness above the pipeline limit (f_miss 0.56) | 1 of 2 | 9.9 | 0.563 | 81.0 |
| SAMN25660351 | s-2020-322 | genotype missingness above the pipeline limit (f_miss 0.56) | 1 of 2 | 9.6 | 0.558 | 83.1 |
| SAMN25660352 | s-2020-336 | genotype missingness above the pipeline limit (f_miss 0.57) | 1 of 2 | 12.8 | 0.575 | 81.2 |
| SAMN25660353 | s-2020-339 | genotype missingness above the pipeline limit (f_miss 0.58) | 1 of 2 | 13.7 | 0.584 | 80.5 |
| SAMN25660354 | s-2020-348 | genotype missingness above the pipeline limit (f_miss 0.58) | 1 of 2 | 14.0 | 0.576 | 83.7 |
| SAMN25660356 | s-2020-353 | genotype missingness above the pipeline limit (f_miss 0.57) | 1 of 2 | 11.5 | 0.568 | 82.1 |
| SAMN25660363 | AC-2017-s-390 | genotype missingness above the pipeline limit (f_miss 0.59) | 1 of 2 | 11.2 | 0.595 | 75.3 |
| SAMN25660364 | AC-2017-s-391 | genotype missingness above the pipeline limit (f_miss 0.59) | 1 of 2 | 11.6 | 0.592 | 76.3 |
| SAMN25660366 | AC-2017-s-395 | genotype missingness above the pipeline limit (f_miss 0.59) | 1 of 2 | 12.0 | 0.595 | 76.1 |
| SAMN25660367 | AC-2017-s-396 | genotype missingness above the pipeline limit (f_miss 0.59) | 1 of 2 | 12.7 | 0.591 | 76.4 |
| SAMN25660368 | AC-2017-s-397 | genotype missingness above the pipeline limit (f_miss 0.58) | 1 of 2 | 12.2 | 0.583 | 77.4 |
| SAMN25660372 | AC-2017-s-403 | genotype missingness above the pipeline limit (f_miss 0.59) | 1 of 2 | 13.0 | 0.591 | 76.2 |
| SAMN25660373 | AC-2017-s-405 | genotype missingness above the pipeline limit (f_miss 0.58) | 1 of 2 | 10.6 | 0.581 | 76.7 |
| SAMN25660378 | AC-2017-s-374 | genotype missingness above the pipeline limit (f_miss 0.59) | 1 of 2 | 11.7 | 0.587 | 76.7 |
| SAMN25660383 | AC-2017-s-416 | genotype missingness above the pipeline limit (f_miss 0.60) | 1 of 2 | 13.2 | 0.595 | 75.3 |
| SAMN25660384 | AC-2017-s-417 | genotype missingness above the pipeline limit (f_miss 0.59) | 1 of 2 | 10.4 | 0.586 | 76.1 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 58 | PRJNA1031558 | Adipose fin clips from adult charr across the Canadian Arctic (Nunavut, Nunavik), supplied by Fisheries and Oceans Canada and the Québec wildlife ministry; the project studies neutral and adaptive variation among populations. Place codes are in the records. | BioProject; BioSample |
| wild | 22 | PRJEB62707 | Conservation genomics of charr from the Ånnsjön Natura 2000 site, Sweden, collected 1976–2018, with coordinates. | BioProject; BioSample |
| wild | 11 | PRJNA808978 | Benthic and pelagic adults from Loch Dughaill; the project studies diversification among natural populations. The record names the loch only; the country is from the loch name. | BioProject; BioSample |
| cross/hybrid | 3 | PRJNA516628 | Crosses between two commercial lines (Tree River, Nauyuk Lake) from Icy Waters Arctic Charr; isolate names spell out the crosses, e.g. "TRm x TRf". | project + record |
| domesticated | 26 | PRJNA860083 | Project: selection in two farmed populations of Arctic charr; breed recorded as "Norwegian" or "Swedish". | project + record |
| domesticated | 21 | PRJNA803600 | Semen from 4-year-old males of the farmed "Arctic Superior" breed; the project studies fertility in farmed charr. | BioProject; BioSample |
| domesticated | 7 | PRJNA946925 | Project title gives breed "Arctic Superior" (a farmed charr line); sperm-quality study. | project + record |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1031558 | 58 | none (58) | geo_loc_name (58) | Canada: Nunavut, COP (14); Canada: Nunavut, SAT (13); Canada: Nunavut, ISU (10); Canada: Nunavik, IPI (8); +3 more |
| PRJNA860083 | 26 | none (26) | none (26) | – |
| PRJEB62707 | 22 | geographic location (latitude/longitude) (22) | geographic location (country, region) (22) | Sweden (22) |
| PRJNA803600 | 21 | none (21) | none (21) | – |
| PRJNA808978 | 11 | none (11) | description field + project (11) | Scotland: Loch Dughaill (11) |
| PRJNA946925 | 7 | none (7) | none (7) | – |
| PRJNA516628 | 3 | none (3) | none (3) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA113579313 | pass | low depth (9.7×) |
| SAMEA113579315 | pass | low depth (9.3×) |
| SAMEA113579316 | pass | low depth (8.7×) |
| SAMEA113579327 | pass | low depth (8.4×) |
| SAMEA113579331 | pass | low depth (10.0×) |
| SAMN25660348 | fail | low depth (9.8×) |
| SAMN25660349 | fail | low depth (9.9×) |
| SAMN25660351 | fail | low depth (9.6×) |
| SAMN26135495 | pass | low depth (7.5×) |
| SAMN26135496 | pass | low depth (7.6×) |
| SAMN26135500 | pass | low depth (9.4×) |
| SAMN26135501 | pass | low depth (8.2×) |
| SAMN26135503 | pass | low depth (7.4×) |
| SAMN26135504 | pass | low depth (9.5×) |
| SAMN26135509 | pass | low depth (9.6×) |
| SAMN26135511 | pass | low depth (7.7×) |
| SAMN26135513 | pass | low depth (9.0×) |
| SAMN26135515 | pass | low depth (7.8×) |
| SAMN29827586 | pass | low depth (9.8×) |
| SAMN47767024 | pass | low depth (7.2×) |
| SAMN47767027 | pass | low depth (9.4×) |
| SAMN47767028 | pass | low depth (7.8×) |
| SAMN47767029 | pass | low depth (10.0×) |
| SAMN47767030 | pass | low depth (8.7×) |
| SAMN47767076 | pass | low depth (9.2×) |
| SAMN47767089 | pass | low depth (8.7×) |
| SAMN47767091 | pass | low depth (9.3×) |
| SAMN47767116 | pass | low depth (9.5×) |
| SAMN47767119 | pass | low depth (9.2×) |
| SAMN47767296 | pass | low depth (8.9×) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-16 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-12). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-10 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-10 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `4507e77`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 58 samples (PRJNA1031558): typed *wild*. Adipose fin clips from adult charr across the Canadian Arctic (Nunavut, Nunavik), supplied by Fisheries and Oceans Canada and the Québec wildlife ministry; the project studies neutral and adaptive variation among populations. Place codes are in the records. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 22 samples (PRJEB62707): typed *wild*. Conservation genomics of charr from the Ånnsjön Natura 2000 site, Sweden, collected 1976–2018, with coordinates. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 11 samples (PRJNA808978): typed *wild*. Benthic and pelagic adults from Loch Dughaill; the project studies diversification among natural populations. The record names the loch only; the country is from the loch name. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN10792173, SAMN10792174, SAMN10792177 (PRJNA516628): typed *cross/hybrid*. Crosses between two commercial lines (Tree River, Nauyuk Lake) from Icy Waters Arctic Charr; isolate names spell out the crosses, e.g. "TRm x TRf". *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 26 samples (PRJNA860083): typed *domesticated*. Project: selection in two farmed populations of Arctic charr; breed recorded as "Norwegian" or "Swedish". *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 21 samples (PRJNA803600): typed *domesticated*. Semen from 4-year-old males of the farmed "Arctic Superior" breed; the project studies fertility in farmed charr. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 7 samples (PRJNA946925): typed *domesticated*. Project title gives breed "Arctic Superior" (a farmed charr line); sperm-quality study. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
