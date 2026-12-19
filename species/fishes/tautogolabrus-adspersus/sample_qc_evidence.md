# tauAds · *Tautogolabrus adspersus* — sample QC

150 samples in `sample_sheet.csv`; reference assembly fTauAds1.pri.cur.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **131** of 150 |
| Fail: QC problem | 19 |
| QC pass, *wild* | 131 |
| Coordinates / place recorded | 150 / 150 |

## QC problems (19)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN35437261 | ALD2019-28 | low depth (2.8×) | 2 of 2 | 2.8 | 0.235 | 99.2 |
| SAMN35437401 | BTN2019_43 | low depth (5.0×) | 2 of 2 | 5.0 | 0.239 | 99.3 |
| SAMN35437671 | 431 | genotype missingness above the pipeline limit (f_miss 0.92), low depth (1.5×), missingness high for its depth (f_miss 0.92 at 1.5×) | 2 of 2 | 1.5 | 0.919 | 35.3 |
| SAMN35437676 | 436 | genotype missingness above the pipeline limit (f_miss 0.92), low depth (1.4×), missingness high for its depth (f_miss 0.92 at 1.4×) | 2 of 2 | 1.4 | 0.921 | 34.9 |
| SAMN35437677 | 437 | genotype missingness above the pipeline limit (f_miss 0.92), low depth (1.5×), missingness high for its depth (f_miss 0.92 at 1.5×) | 2 of 2 | 1.5 | 0.917 | 34.9 |
| SAMN35437680 | 440 | genotype missingness above the pipeline limit (f_miss 0.92), low depth (1.6×), missingness high for its depth (f_miss 0.92 at 1.6×) | 2 of 2 | 1.6 | 0.917 | 32.3 |
| SAMN35437682 | 442 | genotype missingness above the pipeline limit (f_miss 0.92), low depth (1.5×), missingness high for its depth (f_miss 0.92 at 1.5×) | 2 of 2 | 1.5 | 0.918 | 32.0 |
| SAMN35437683 | 443 | genotype missingness above the pipeline limit (f_miss 0.92), low depth (1.3×), missingness high for its depth (f_miss 0.92 at 1.3×) | 2 of 2 | 1.3 | 0.922 | 37.1 |
| SAMN35437689 | 449 | genotype missingness above the pipeline limit (f_miss 0.92), low depth (1.2×), missingness high for its depth (f_miss 0.92 at 1.2×) | 2 of 2 | 1.2 | 0.924 | 30.5 |
| SAMN35437690 | 450 | genotype missingness above the pipeline limit (f_miss 0.91), low depth (1.7×), missingness high for its depth (f_miss 0.91 at 1.7×) | 2 of 2 | 1.7 | 0.914 | 38.3 |
| SAMN35437693 | 453 | genotype missingness above the pipeline limit (f_miss 0.92), low depth (1.4×), missingness high for its depth (f_miss 0.92 at 1.4×) | 2 of 2 | 1.4 | 0.920 | 34.8 |
| SAMN35437697 | 457 | genotype missingness above the pipeline limit (f_miss 0.93), low depth (1.0×), missingness high for its depth (f_miss 0.93 at 1.0×) | 2 of 2 | 1.0 | 0.932 | 33.4 |
| SAMN35437707 | 467 | genotype missingness above the pipeline limit (f_miss 0.92), low depth (1.5×), missingness high for its depth (f_miss 0.92 at 1.5×) | 2 of 2 | 1.5 | 0.916 | 38.2 |
| SAMN35437708 | 468 | genotype missingness above the pipeline limit (f_miss 0.91), low depth (2.0×), missingness high for its depth (f_miss 0.91 at 2.0×) | 2 of 2 | 2.0 | 0.908 | 38.6 |
| SAMN35437711 | 471 | genotype missingness above the pipeline limit (f_miss 0.91), low depth (1.7×), missingness high for its depth (f_miss 0.91 at 1.7×) | 2 of 2 | 1.7 | 0.913 | 39.6 |
| SAMN35437712 | 472 | genotype missingness above the pipeline limit (f_miss 0.92), low depth (1.6×), missingness high for its depth (f_miss 0.92 at 1.6×) | 2 of 2 | 1.6 | 0.915 | 39.7 |
| SAMN35437714 | 474 | genotype missingness above the pipeline limit (f_miss 0.91), low depth (1.7×), missingness high for its depth (f_miss 0.91 at 1.7×) | 2 of 2 | 1.7 | 0.913 | 37.4 |
| SAMN35437716 | 476 | genotype missingness above the pipeline limit (f_miss 0.92), low depth (1.2×), missingness high for its depth (f_miss 0.92 at 1.2×) | 2 of 2 | 1.2 | 0.925 | 30.7 |
| SAMN35437718 | 478 | genotype missingness above the pipeline limit (f_miss 0.91), low depth (1.8×), missingness high for its depth (f_miss 0.91 at 1.8×) | 2 of 2 | 1.8 | 0.913 | 31.5 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 150 | PRJNA982083 | Wild cunner fin-clipped for a range-wide population study (803 fish from 20 sites, Newfoundland to New Jersey); the BioProject title is the paper's title, and records give strain "wild" and tissue fin clip. | BioProject; BioSample; paper: Molecular Ecology 2023, [doi:10.1111/mec.17063](https://doi.org/10.1111/mec.17063) |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA982083 | 150 | paper (decision log) (150) | paper (decision log) (150) | USA: Tuckerton, NJ (17); Canada: Brighton, NL (13); Canada: Alderney Landing Dartmouth, NS (12); Canada: Arnolds Cove, Placentia, NL (12); +14 more |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN35437291 | pass | excess heterozygosity (het_f -0.25) |
| SAMN35437851 | pass | excess heterozygosity (het_f -0.11) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-18 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-07 (review tool 0.2.0a1); reviewer 2 finished 2026-12-09 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-07 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `f90aa45`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · No record has coordinates. Each fish ID carries a site code (e.g. ALD2019, BTN2019, RODU2019; the 17 NS.1725 fish carry TUK2012, one written TTUK2012). Appendix S3 of the Molecular Ecology 2023 paper lists the 20 sampling sites with codes and coordinates; 18 of them occur here. Suffixed codes (RODU/RODM, RKHU/RKHM, PICU, VALM/VALF) were matched on their first three letters. *Evidence:* `sample_qc/biosamples.tsv` (fish_id); Molecular Ecology 2023 Appendix S3 ([doi:10.1111/mec.17063](https://doi.org/10.1111/mec.17063)).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 150 samples (PRJNA982083): typed *wild*. Wild cunner fin-clipped for a range-wide population study (803 fish from 20 sites, Newfoundland to New Jersey); the BioProject title is the paper's title, and records give strain "wild" and tissue fin clip. *Evidence:* [doi:10.1111/mec.17063](https://doi.org/10.1111/mec.17063); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
