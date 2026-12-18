# panTro · *Pan troglodytes* — sample QC

10 samples in `sample_sheet.csv`; reference assembly NHGRI_mPanTro3-v2.1_pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **10** of 10 |
| QC pass, *captive breeding* | 5 |
| QC pass, *captive, origin unknown* | 5 |
| Coordinates / place recorded | 0 / 10 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| captive breeding | 5 | PRJNA1357362 | The F1 (2059, 2047, 2073) and F2 (1076, 1078) of a three-generation pedigree at the Primate Foundation of Arizona, Mesa; the BioProject names both parents of each, all of them colony animals in the pedigree. Blood collected 2005. | BioProject; BioSample; preprint: bioRxiv 2025, [doi:10.1101/2025.11.10.687682](https://doi.org/10.1101/2025.11.10.687682) |
| captive, origin unknown | 5 | PRJNA1357362 | The five founders (1031, 1034, 2003, 1059, 1064) of a three-generation pedigree at the Primate Foundation of Arizona, Mesa. Blood collected 2005. Nothing records whether they were born in the wild or in captivity. | BioProject; BioSample; preprint: bioRxiv 2025, [doi:10.1101/2025.11.10.687682](https://doi.org/10.1101/2025.11.10.687682) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1357362 | 10 | none (10) | geo_loc_name (10) | USA: Mesa, Arizona (10) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN53084325 | pass | excess heterozygosity (het_f -0.13) |
| SAMN53084326 | pass | excess heterozygosity (het_f -0.42) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-11 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `d3a47c1`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · note** · *decided by: human* · The genotypes do not support 1076's recorded father, 2059. Over about 88,000 autosomal sites called in both animals, the share where the two are homozygous for opposite alleles is 0.025 for 2059 and 1076. The other nine recorded parent-offspring pairs give 0.007-0.013; 1076 with its recorded half-uncles 2047 and 2073 gives 0.023 and 0.025; unrelated pairs give 0.032-0.041. 1076 with its recorded paternal grandmother, 1031, gives 0.036. Its recorded mother, 1059, fits (0.007). *Evidence:* GenomeArk QC genotypes (`qc/plink_input.vcf.gz`), autosomes only: count of sites where both animals are called homozygous for opposite alleles, divided by sites called in both; pedigree from the PRJNA1357362 BioProject description.
- **2026-12-18 · note** · *decided by: Claude-proposed, human-confirmed* · The 2025 preprint places four of the five founders with western chimpanzees (P. t. verus) and one with eastern (P. t. schweinfurthii), without saying which. 2003 is taken as the eastern founder: his share of opposite homozygotes with each female founder is 0.21, against 0.03-0.04 among the female founders. At 12,341 autosomal sites where 2003 is homozygous for an allele that all four female founders lack, the F1 (2047, 2059, 2073) carry it at 0.49 and the F2 at 0.28 (1076) and 0.22 (1078). The four female founders (1031, 1034, 1059, 1064) are noted as western, the F1 as western x eastern crosses and the F2 as about 1/4 eastern. *Evidence:* bioRxiv [doi:10.1101/2025.11.10.687682](https://doi.org/10.1101/2025.11.10.687682) (subspecies clustering of the founders); GenomeArk QC genotypes (`qc/plink_input.vcf.gz`), autosomes only.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJNA1357362): typed *captive breeding*. The F1 (2059, 2047, 2073) and F2 (1076, 1078) of a three-generation pedigree at the Primate Foundation of Arizona, Mesa; the BioProject names both parents of each, all of them colony animals in the pedigree. Blood collected 2005. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJNA1357362): typed *captive, origin unknown*. The five founders (1031, 1034, 2003, 1059, 1064) of a three-generation pedigree at the Primate Foundation of Arizona, Mesa. Blood collected 2005. Nothing records whether they were born in the wild or in captivity. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
