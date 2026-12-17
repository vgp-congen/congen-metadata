# ansAns · *Anser anser* — sample QC

40 samples in `sample_sheet.csv`; reference assembly bAnsAns1.hap1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **39** of 40 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 12 |
| QC pass, *domesticated* | 26 |
| QC pass, *unknown* | 1 |
| Coordinates / place recorded | 0 / 13 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMEA112262522 | AnAn01U05 | high missingness (f_miss 0.21) | 1 of 2 | 21.6 | 0.212 | 98.4 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 13 | PRJEB35788 | Greylag geese from the paper's Table S1: two Swedish Museum of Natural History specimens (Uppland, Öland) and eleven birds sampled by M. Heikkinen in Iran, Kazakhstan, Greece and Finland. The same table marks a captive bird explicitly where one was used, and none of these is so marked. Their BioSample records carry no BioProject link; their runs are in PRJEB35788. The record name AnAn01U02b is the table's AnAn01U02. | paper: BMC Ecology and Evolution 2023, [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3), Table S1 |
| domesticated | 26 | PRJNA722049, PRJNA678815, PRJNA817006, PRJNA767757 | Named domestic goose breed (Roman, Landes, Yili, Landaise). | record |
| unknown | 1 | PRJEB20373 | AnAn01U02, from the 19-goose phylogeny. The paper's Table S1 gives its source only as "Collection Brenders". The same table uses "Collection" both for G. J. D. M. Müskens' field collection of wild geese and for private holders of species that do not occur wild in the Netherlands (for example Hawaiian and Emperor Geese), so it cannot tell a captive bird from a wild-caught one. Its BioSample record carries no BioProject link; its runs are in PRJEB20373. | paper: BMC Evolutionary Biology 2017, [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2), Table S1 |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB35788 | 13 | none (13) | name field + project (13) | Iran: Gilan (2); Iran: Fereydunkenar (2); Sweden: Uppland (1); Sweden: Öland (1); +7 more |
| PRJNA722049 | 9 | none (9) | none (9) | – |
| PRJNA678815 | 7 | none (7) | none (7) | – |
| PRJNA817006 | 6 | none (6) | none (6) | – |
| PRJNA767757 | 4 | none (4) | none (4) | – |
| PRJEB20373 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN21928429 | pass | excess heterozygosity (het_f -0.48) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-02 (review tool 0.2.0a1); reviewer 2 finished 2026-12-08 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-17 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `2a68811`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 13 samples (PRJEB35788): typed *wild*. Greylag geese from the paper's Table S1: two Swedish Museum of Natural History specimens (Uppland, Öland) and eleven birds sampled by M. Heikkinen in Iran, Kazakhstan, Greece and Finland. The same table marks a captive bird explicitly where one was used, and none of these is so marked. Their BioSample records carry no BioProject link; their runs are in PRJEB35788. The record name AnAn01U02b is the table's AnAn01U02. *Evidence:* [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 26 samples (PRJNA722049, PRJNA678815, PRJNA817006, PRJNA767757): typed *domesticated*. Named domestic goose breed (Roman, Landes, Yili, Landaise). *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA104378306 (PRJEB20373): typed *unknown*. AnAn01U02, from the 19-goose phylogeny. The paper's Table S1 gives its source only as "Collection Brenders". The same table uses "Collection" both for G. J. D. M. Müskens' field collection of wild geese and for private holders of species that do not occur wild in the Netherlands (for example Hawaiian and Emperor Geese), so it cannot tell a captive bird from a wild-caught one. Its BioSample record carries no BioProject link; its runs are in PRJEB20373. *Evidence:* [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2).
