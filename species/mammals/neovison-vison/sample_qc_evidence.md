# neoVis · *Neovison vison* — sample QC

19 samples in `sample_sheet.csv`; reference assembly mNeoVis2.hap1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **16** of 19 |
| Fail: pool-seq | 2 |
| Fail: non-WGS data | 1 |
| Fail: QC problem | 3 |
| QC pass, *wild* | 7 |
| QC pass, *domesticated* | 9 |
| Coordinates / place recorded | 0 / 12 |

Some samples fail for more than one reason.

## Pool-seq (2)

### PRJNA687044 (2)

- **Pool-seq on review:** SAMN17132130, SAMN17132131; see the decision log.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN17132130 | GSM4983789 | – | 0.5 | 0.30 |
| SAMN17132131 | GSM4983788 | – | 0.5 | 0.34 |

## Non-WGS data (1)

### Hi-C or Chicago (1; source: run library name)

Run library mink-Hi-C.

| Sample | Name | Run library names |
|---|---|---|
| SAMN19764019 | M4711 | mink-Hi-C |

## QC problems (3)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN17132130 | GSM4983789 | genotype missingness above the pipeline limit (f_miss 0.94), low depth (0.5×) | 2 of 2 | 0.5 | 0.942 | 99.3 |
| SAMN17132131 | GSM4983788 | genotype missingness above the pipeline limit (f_miss 0.92), low depth (0.5×) | 2 of 2 | 0.5 | 0.923 | 99.3 |
| SAMN19764019 | M4711 | missingness high for its depth (f_miss 0.10 at 28.0×), low proper-pair rate (40%) | 1 of 2 | 28.0 | 0.097 | 99.9 |

## Review QC fails overridden (1)

A finished review failed these samples on QC; the decision log passes them, and says why.

| Sample | Name | Review call | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN43901137 | ME.NV.17T.19 | highest missingness, lowest depth sample | 1 of 2 | 6.8 | 0.124 | 90.4 |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`mNeoVis2`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN19764019 | fail | BioSample text: …of a female American mink generated for genome assembly mature M4711 Neogale vison bl; review: called the reference-genome individual |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 7 | PRJNA1164432 | Muscle and other tissue from seven mink from coastal and inland Maine (Newport, Holden, Bucksport, Albion, Fish River Lake, Big Nash Island), 2006 to 2022, for a project comparing modern and historical fur-bearers; some isolate names carry USFWS or Maine wildlife-agency prefixes. Wild Maine mink. | BioProject; BioSample |
| domesticated | 7 | PRJNA660737 | Fur-farm mink of named coat-colour breeds (Violet, Shadow Silverblue, Royal pastel), from the Institute of Cytology and Genetics farm in Novosibirsk and the Mermeriny fur farm in Tver, sequenced to find coat-colour genes. | BioProject; BioSample; paper: Scientific Reports 2019, [doi:10.1038/s41598-019-40918-7](https://doi.org/10.1038/s41598-019-40918-7) |
| domesticated | 2 | PRJNA687044 | Two pooled groups of farm mink infected with Aleutian disease virus (susceptible and resistant), for a disease-resistance association study. | BioProject; BioSample |
| domesticated | 1 | PRJEB15663 | The male pearl mink from the Aarhus University farm, Denmark, sequenced for the 2017 draft reference genome. | BioProject; paper: Scientific Reports 2017, [doi:10.1038/s41598-017-15169-z](https://doi.org/10.1038/s41598-017-15169-z) |
| domesticated | 1 | PRJEB16307 | The brown female mink from a private Danish farm, the second animal of the 2017 draft reference genome. | BioProject; paper: Scientific Reports 2017, [doi:10.1038/s41598-017-15169-z](https://doi.org/10.1038/s41598-017-15169-z) |
| domesticated | 1 | PRJNA741394 | A black female from Millbank Fur Farm, Rockwood, Ontario, sequenced for a reference assembly (stated in the BioProject). | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA660737 | 7 | none (7) | none (2); geo_loc_name (5) | Russia: Novosibirsk (4); Russia: Tver (1) |
| PRJNA1164432 | 7 | none (7) | geo_loc_name (7) | USA: Newport, ME (2); USA: Big Nash Island, Addison, ME (1); USA: Fish River Lake, ME (1); USA: Holden, ME (1); +2 more |
| PRJNA687044 | 2 | none (2) | none (2) | – |
| PRJEB15663 | 1 | none (1) | none (1) | – |
| PRJEB16307 | 1 | none (1) | none (1) | – |
| PRJNA741394 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN43901137 | pass | highest missingness, lowest depth sample (tissue: unknown gland) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-18 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-09 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `8582c3b`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · QC** · *decided by: human* · ME.NV.17T.19 (SAMN43901137, Fish River Lake, Maine) passes with a QC flag instead of a fail. One reviewer failed it as the highest-missingness, lowest-depth sample; the other made no call. It has missingness 0.124 at 6.8x and 89.7% properly paired reads, against 0.036 to 0.062 and 98.5 to 99.4% for the other six Maine mink; its het_f (0.23) is in their range (0.12 to 0.40). Its tissue is recorded as an unknown gland; the others are muscle or unrecorded. *Evidence:* `sample_qc/reviews.json`; `sample_qc/genomeark/qc_report.tsv`, `individuals.imiss`, `individuals.het`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · pool-seq** · *decided by: human* · Group A (SAMN17132131) and Group B (SAMN17132130) fail as pool-seq. The BioProject describes two groups of 97 Aleutian disease virus infected mink each, susceptible and resistant, and each BioSample is a whole group (titled Group A or Group B, with the group's phenotype). Each was sequenced to about 0.5x. *Evidence:* `sample_qc/bioprojects.tsv` (PRJNA687044); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 7 samples (PRJNA1164432): typed *wild*. Muscle and other tissue from seven mink from coastal and inland Maine (Newport, Holden, Bucksport, Albion, Fish River Lake, Big Nash Island), 2006 to 2022, for a project comparing modern and historical fur-bearers; some isolate names carry USFWS or Maine wildlife-agency prefixes. Wild Maine mink. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 7 samples (PRJNA660737): typed *domesticated*. Fur-farm mink of named coat-colour breeds (Violet, Shadow Silverblue, Royal pastel), from the Institute of Cytology and Genetics farm in Novosibirsk and the Mermeriny fur farm in Tver, sequenced to find coat-colour genes. *Evidence:* [doi:10.1038/s41598-019-40918-7](https://doi.org/10.1038/s41598-019-40918-7); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN17132130, SAMN17132131 (PRJNA687044): typed *domesticated*. Two pooled groups of farm mink infected with Aleutian disease virus (susceptible and resistant), for a disease-resistance association study. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA4493343 (PRJEB15663): typed *domesticated*. The male pearl mink from the Aarhus University farm, Denmark, sequenced for the 2017 draft reference genome. *Evidence:* [doi:10.1038/s41598-017-15169-z](https://doi.org/10.1038/s41598-017-15169-z); `sample_qc/bioprojects.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA4516831 (PRJEB16307): typed *domesticated*. The brown female mink from a private Danish farm, the second animal of the 2017 draft reference genome. *Evidence:* [doi:10.1038/s41598-017-15169-z](https://doi.org/10.1038/s41598-017-15169-z); `sample_qc/bioprojects.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN19764019 (PRJNA741394): typed *domesticated*. A black female from Millbank Fur Farm, Rockwood, Ontario, sequenced for a reference assembly (stated in the BioProject). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
