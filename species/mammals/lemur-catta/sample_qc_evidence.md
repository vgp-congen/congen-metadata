# lemCat · *Lemur catta* — sample QC

12 samples in `sample_sheet.csv`; reference assembly mLemCat1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **4** of 12 |
| Fail: duplicate | 8 |
| QC pass, *captive breeding* | 2 |
| QC pass, *captive, origin unknown* | 2 |
| Coordinates / place recorded | 1 / 2 |

## Duplicates (8)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMEA5533102 (0f31beae-4eeb-11e9-9de7-68b59976a384) | SAMEA5533100 (0ef7b7cc-4eeb-11e9-9de7-68b59976a384) | 0.494 | shared ID "rtld0001d" (RTLD0001d_lo0003 / RTLD0001d_lo0001); same name apart from a trailing number (RTLD0001d_lo0003 / RTLD0001d_lo0001) |
| SAMEA5533110 (1015d670-4eeb-11e9-9de7-68b59976a384) | SAMEA5533100 (0ef7b7cc-4eeb-11e9-9de7-68b59976a384) | 0.494 | shared ID "rtld0001d" (RTLD0001d_lo0011 / RTLD0001d_lo0001); same name apart from a trailing number (RTLD0001d_lo0011 / RTLD0001d_lo0001) |
| SAMEA5533105 (0f86a4b4-4eeb-11e9-9de7-68b59976a384) | SAMEA5533100 (0ef7b7cc-4eeb-11e9-9de7-68b59976a384) | 0.494 | shared ID "rtld0001d" (RTLD0001d_lo0006 / RTLD0001d_lo0001); same name apart from a trailing number (RTLD0001d_lo0006 / RTLD0001d_lo0001) |
| SAMEA5533103 (0f4e6572-4eeb-11e9-9de7-68b59976a384) | SAMEA5533100 (0ef7b7cc-4eeb-11e9-9de7-68b59976a384) | 0.493 | shared ID "rtld0001d" (RTLD0001d_lo0004 / RTLD0001d_lo0001); same name apart from a trailing number (RTLD0001d_lo0004 / RTLD0001d_lo0001) |
| SAMEA5533126 (11d25a38-4eeb-11e9-9de7-68b59976a384) | SAMEA5533122 (11629d92-4eeb-11e9-9de7-68b59976a384) | 0.494 | shared ID "rtld0001b" (RTLD0001b_lo0016 / RTLD0001b_lo0012); same name apart from a trailing number (RTLD0001b_lo0016 / RTLD0001b_lo0012) |
| SAMEA5533121 (11470910-4eeb-11e9-9de7-68b59976a384) | SAMEA5533122 (11629d92-4eeb-11e9-9de7-68b59976a384) | 0.494 | shared ID "rtld0001b" (RTLD0001b_lo0012 / RTLD0001b_lo0011); same name apart from a trailing number (RTLD0001b_lo0012 / RTLD0001b_lo0011) |
| SAMEA5533120 (112b4c0c-4eeb-11e9-9de7-68b59976a384) | SAMEA5533122 (11629d92-4eeb-11e9-9de7-68b59976a384) | 0.494 | shared ID "rtld0001b" (RTLD0001b_lo0012 / RTLD0001b_lo0010); same name apart from a trailing number (RTLD0001b_lo0012 / RTLD0001b_lo0010) |
| SAMEA5533123 (117d6ef6-4eeb-11e9-9de7-68b59976a384) | SAMEA5533122 (11629d92-4eeb-11e9-9de7-68b59976a384) | 0.493 | shared ID "rtld0001b" (RTLD0001b_lo0013 / RTLD0001b_lo0012); same name apart from a trailing number (RTLD0001b_lo0013 / RTLD0001b_lo0012) |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN12621102 | mLemCat1 | mLemCat1_10X_1, mLemCat1_10X_3 | pass |

### Genome samples (1)

Records that carry the reference individual's ToLID (`mLemCat1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN12621102 | pass | LibraryName: mLemCat1_10X_1; LibraryName: mLemCat1_10X_3; and 2 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| captive breeding | 1 | PRJEB59576 | PD_0620 from the 2023 primate diversity catalog. Its Data S1 row gives it as captive-born (C, against W for wild-born), female, sampled at the Duke Lemur Center in 2016. The BioSample record gives only the name. | BioSample; paper: Science 2023, [doi:10.1126/science.abn7829](https://doi.org/10.1126/science.abn7829) (Data S1) |
| captive breeding | 1 | PRJNA1008634 | mLemCat1, the VGP reference male: per its record, born at Copenhagen Zoo on 2015-03-11 and sampled there at nine months. | BioSample |
| captive, origin unknown | 10 | PRJEB32376 | Laser-microdissected colonic crypts and smooth muscle from two lemurs (RTLD0001b and RTLD0001d) in the 2022 somatic mutation study. Per the paper, colon was taken at necropsy, and its Supplementary Table 1 gives the lemurs' source as the Zoological Society of London. Nothing records where they were born. | BioSample; paper: Nature 2022, [doi:10.1038/s41586-022-04618-z](https://doi.org/10.1038/s41586-022-04618-z) (Supplementary Tables 1 and 2) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB32376 | 10 | none (10) | none (10) | – |
| PRJEB59576 | 1 | none (1) | paper (decision log) (1) | USA: Duke Lemur Center (1) |
| PRJNA1008634 | 1 | lat_lon (1) | geo_loc_name (1) | Denmark: Copenhagen Zoo (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `d969e98`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · PD_0620 takes the location the 2023 primate diversity catalog gives for it in Data S1: the Duke Lemur Center, where it was sampled in 2016. Data S1 gives no coordinates, and the BioSample record gives no place. *Evidence:* Science 2023, [doi:10.1126/science.abn7829](https://doi.org/10.1126/science.abn7829), Data S1.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA112483149 (PRJEB59576): typed *captive breeding*. PD_0620 from the 2023 primate diversity catalog. Its Data S1 row gives it as captive-born (C, against W for wild-born), female, sampled at the Duke Lemur Center in 2016. The BioSample record gives only the name. *Evidence:* [doi:10.1126/science.abn7829](https://doi.org/10.1126/science.abn7829); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12621102 (PRJNA1008634): typed *captive breeding*. mLemCat1, the VGP reference male: per its record, born at Copenhagen Zoo on 2015-03-11 and sampled there at nine months. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 10 samples (PRJEB32376): typed *captive, origin unknown*. Laser-microdissected colonic crypts and smooth muscle from two lemurs (RTLD0001b and RTLD0001d) in the 2022 somatic mutation study. Per the paper, colon was taken at necropsy, and its Supplementary Table 1 gives the lemurs' source as the Zoological Society of London. Nothing records where they were born. *Evidence:* [doi:10.1038/s41586-022-04618-z](https://doi.org/10.1038/s41586-022-04618-z); `sample_qc/biosamples.tsv`.
