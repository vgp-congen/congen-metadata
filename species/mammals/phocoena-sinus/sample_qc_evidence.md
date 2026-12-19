# phoSin · *Phocoena sinus* — sample QC

20 samples in `sample_sheet.csv`; reference assembly mPhoSin1.pri.

> [!WARNING]
> **Species note** · This species has extremely low heterozygosity and seems to be unusually sensitive to aberrant regions of the genome, e.g. collapsed duplicates that create false heterozygotes. The paper that reported these samples used a depth filter and removed regions of the genome with excess SNP density (Robinson et al. 2022, Science, [doi:10.1126/science.abm1742](https://doi.org/10.1126/science.abm1742)). A similar strategy is recommended when analyzing these results to avoid artifacts. (also in [`sample_qc_note.md`](sample_qc_note.md), shown in the README banner)

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **20** of 20 |
| QC pass, *wild* | 20 |
| Coordinates / place recorded | 17 / 20 |

## Review QC fails overridden (2)

A finished review failed these samples on QC; the decision log passes them, and says why.

| Sample | Name | Review call | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN20563476 | SWFSC_185384 | low depth | 1 of 2 | 8.3 | 0.098 | 96.4 |
| SAMN20563477 | SWFSC_185385 | outlier PCA | 1 of 2 | 39.1 | 0.026 | 99.9 |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN12325353 | V02F | z0186935.HGLW3DSXX.1.10x.HudsonAlpha_d, mPhoSin1_10X_4 | pass |

### Genome samples (1)

Records that carry the reference individual's ToLID (`mPhoSin1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN12325353 | pass | LibraryName: mPhoSin1_10X_4; SampleName: mPhoSin1 Vaquita tissue for G10K-VGP reference ge…; and 2 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 19 | PRJNA751981 | Archival tissue from vaquitas of the northern Gulf of California collected in 1985–1993, 2004 and 2016–2017 (SWFSC and CONANP), including two mother–fetus pairs. The species has never been kept as a captive population. | BioProject; BioSample; paper: Science 2022, [doi:10.1126/science.abm1742](https://doi.org/10.1126/science.abm1742) |
| wild | 1 | PRJNA1008625, PRJNA751981 | Adult female V02F, captured in the northern Gulf of California in 2017 during an attempt to start a captive breeding programme; she died, and fibroblasts cultured from necropsy tissue were used for the reference genome. | BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA751981 | 19 | lat_lon (16); none (3) | geo_loc_name (19) | Mexico: Gulf of California (19) |
| PRJNA1008625, PRJNA751981 | 1 | lat_lon (1) | geo_loc_name (1) | Mexico: San Felipe, Baja California (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN20563464 | pass | excess heterozygosity (het_f -1.61) |
| SAMN20563475 | pass | excess heterozygosity (het_f -1.52) |
| SAMN20563476 | pass | low depth (8.3×) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-02 (review tool 0.2.0a1); reviewer 2 finished 2026-12-09 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `6fc7820`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · QC** · *decided by: human* · SWFSC_185385 (SAMN20563477) passes, overriding a reviewer's fail as a PCA outlier: it is not apart from the other samples in the PCA. *Evidence:* `sample_qc/reviews.json`; GenomeArk `plink.bed` (PCA, as the review tool computes it).
- **2026-12-18 · QC** · *decided by: Claude-proposed, human-confirmed* · SWFSC_185384 (SAMN20563476) passes with a reviewer's fail for low depth kept as a flag: mean depth is 8.3x, while the 2022 Science paper reports 24.0x for this animal, and the run used only part of its public sequencing data. *Evidence:* `sample_qc/genomeark/qc_report.tsv`; `sample_qc/reviews.json`; `sample_qc/runs.tsv`; Robinson et al. 2022, Science, [doi:10.1126/science.abm1742](https://doi.org/10.1126/science.abm1742) (Table S1).
- **2026-12-18 · QC** · *decided by: human* · SWFSC_1663 (SAMN20563464) and SWFSC_185383 (SAMN20563475) pass, with a reviewer's flags for excess heterozygosity. Their KING values with known first-degree relatives are negative (-0.501 with SWFSC_1663's fetus SWFSC_1660, SAMN20563463; -0.260 with SWFSC_183496, SAMN20563472, which the 2022 Science paper found to be a first-degree relative). Opposite homozygotes (IBS0) pick out both relationships: 0.44% and 0.23% of sites, against 0.47% to 1.28% for unrelated pairs among 15 of the other samples, and 1.13% or more and 0.73% or more for these two samples with each of 14 other samples. Both have far more heterozygous calls than the other vaquitas (35,251 and 32,505, against 9,210 to 12,657 for 16 of the other 18; SAMN12325353 and SAMN20563476 have 18,285 and 17,003), and KING-robust goes negative when one sample of a pair has many more heterozygous calls than the other. *Evidence:* GenomeArk `plink_input.vcf.gz` (IBS0 and heterozygous calls per sample); `sample_qc/genomeark/plink.king`; `sample_qc/reviews.json`; Robinson et al. 2022, Science, [doi:10.1126/science.abm1742](https://doi.org/10.1126/science.abm1742) (Table S1; fig. S3).
- **2026-12-18 · species note** · *decided by: human* · A species note is added, shown at the top of this file and in the README banner. In the QC SNP set, 2,584 of 102,362 sites (2.5%) have more heterozygotes than Hardy-Weinberg proportions allow (one-sided exact test, p < 0.01). They hold 20% to 27% of the heterozygous calls of each of 16 samples (all but SAMN12325353 and SAMN20563464, -475 and -476, which have more heterozygous calls). Without these sites, the median KING of unrelated pairs among 15 of those samples falls from 0.137 to 0.010, and the three related pairs the 2022 Science paper reports among them (mother and fetus; about 0.25; 0.079) come out at 0.202, 0.190 and 0.059, against 0.278, 0.271 and 0.174 with all sites. *Evidence:* GenomeArk `plink_input.vcf.gz`; `sample_qc/genomeark/plink.king`; Robinson et al. 2022, Science, [doi:10.1126/science.abm1742](https://doi.org/10.1126/science.abm1742).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 19 samples (PRJNA751981): typed *wild*. Archival tissue from vaquitas of the northern Gulf of California collected in 1985–1993, 2004 and 2016–2017 (SWFSC and CONANP), including two mother–fetus pairs. The species has never been kept as a captive population. *Evidence:* [doi:10.1126/science.abm1742](https://doi.org/10.1126/science.abm1742); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12325353 (PRJNA1008625, PRJNA751981): typed *wild*. Adult female V02F, captured in the northern Gulf of California in 2017 during an attempt to start a captive breeding programme; she died, and fibroblasts cultured from necropsy tissue were used for the reference genome. *Evidence:* `sample_qc/biosamples.tsv`.
