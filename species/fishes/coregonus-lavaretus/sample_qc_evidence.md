# corLav · *Coregonus lavaretus* — sample QC

61 samples in `sample_sheet.csv`; reference assembly fCorLav1.hap1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **32** of 61 |
| Fail: non-WGS data | 29 |
| Fail: QC problem | 29 |
| QC pass, *wild* | 32 |
| Coordinates / place recorded | 0 / 61 |

Some samples fail for more than one reason.

## Non-WGS data (29)

### Methylation (29; source: paper)

The paper (Epigenetic and Genetic Differentiation Between Coregonus Species Pairs, PMC10849188) states that PRJNA559821 holds its whole-genome bisulfite sequencing; the matching WGS is in other projects. The BioProject is titled Whitefish_epigenetics. Runs are labelled WGS in SRA.

| Sample | Name | Run library names |
|---|---|---|
| SAMN12560601 | wgbs_Z3 | HI.4137.004.Index_7.Z3 |
| SAMN12560603 | wgbs_Z19 | HI.4151.003.Index_2.Z19 |
| SAMN12560604 | wgbs_Z15 | HI.4173.002.Index_19.Z15 |
| SAMN12560605 | wgbs_Z13 | HI.4137.006.Index_3.Z13 |
| SAMN12560606 | wgbs_Z12 | HI.4151.003.Index_13.Z12 |
| SAMN12560607 | wgbs_Z11 | HI.4151.007.Index_22.Z11 |
| SAMN12560608 | wgbs_Z1 | HI.4137.004.Index_18.Z1 |
| SAMN12560609 | wgbs_LF41 | HI.4137.007.Index_22.LF41 |
| SAMN12560611 | wgbs_LF38 | HI.4137.005.Index_5.LF38 |
| SAMN12560612 | wgbs_LF37 | HI.4151.004.Index_7.LF37 |
| SAMN12560614 | wgbs_LF35 | HI.4201.002.Index_15.LF35 |
| SAMN12560615 | wgbs_LF34 | HI.4151.004.Index_14.LF34 |
| SAMN12560616 | wgbs_LF33 | HI.4151.004.Index_18.LF33 |
| SAMN12560617 | wgbs_Z37 | HI.4137.007.Index_8.Z37 |
| SAMN12560618 | wgbs_Z35 | HI.4151.007.Index_25.Z35 |
| SAMN12560619 | wgbs_Z34 | HI.4151.005.Index_12.Z34 |
| SAMN12560620 | wgbs_Z31 | HI.4151.005.Index_1.Z31 |
| SAMN12560621 | wgbs_Z30 | HI.4173.001.Index_4.Z30 |
| SAMN12560622 | wgbs_Z29 | HI.4151.006.Index_8.Z29 |
| SAMN12560623 | wgbs_Z27 | HI.4137.007.Index_20.Z27 |
| SAMN12560624 | wgbs_Z23 | HI.4151.005.Index_19.Z23 |
| SAMN12560625 | wgbs_LF116 | HI.4201.002.Index_5.LF116 |
| SAMN12560626 | wgbs_LF115 | HI.4134.001.Index_27.LF115 |
| SAMN12560627 | wgbs_LF113 | HI.4151.008.Index_2.LF113 |
| SAMN12560628 | wgbs_LF112 | HI.4137.005.Index_4.LF112 |
| SAMN12560629 | wgbs_LF111 | HI.4173.001.Index_16.LF111 |
| SAMN12560630 | wgbs_LF109 | HI.4201.001.Index_27.LF109 |
| SAMN12560631 | wgbs_LF108p | HI.4151.006.Index_3.LF108p |
| SAMN12560632 | wgbs_LF107 | HI.4201.001.Index_16.LF107 |

## QC problems (29)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN12560601 | wgbs_Z3 | genotype missingness above the pipeline limit (f_miss 0.64), low depth (4.4×) | 2 of 2 | 4.4 | 0.636 | 95.2 |
| SAMN12560603 | wgbs_Z19 | genotype missingness above the pipeline limit (f_miss 0.62) | 2 of 2 | 5.5 | 0.615 | 95.0 |
| SAMN12560604 | wgbs_Z15 | genotype missingness above the pipeline limit (f_miss 0.63), low depth (4.5×) | 2 of 2 | 4.5 | 0.627 | 95.3 |
| SAMN12560605 | wgbs_Z13 | genotype missingness above the pipeline limit (f_miss 0.63), low depth (4.7×) | 2 of 2 | 4.7 | 0.631 | 95.0 |
| SAMN12560606 | wgbs_Z12 | genotype missingness above the pipeline limit (f_miss 0.63), low depth (4.2×) | 2 of 2 | 4.2 | 0.632 | 94.7 |
| SAMN12560607 | wgbs_Z11 | genotype missingness above the pipeline limit (f_miss 0.62), low depth (4.4×) | 2 of 2 | 4.4 | 0.620 | 95.6 |
| SAMN12560608 | wgbs_Z1 | genotype missingness above the pipeline limit (f_miss 0.63), low depth (4.5×) | 2 of 2 | 4.5 | 0.629 | 95.2 |
| SAMN12560609 | wgbs_LF41 | genotype missingness above the pipeline limit (f_miss 0.65), low depth (4.0×) | 2 of 2 | 4.0 | 0.646 | 95.1 |
| SAMN12560611 | wgbs_LF38 | genotype missingness above the pipeline limit (f_miss 0.64), low depth (3.9×) | 2 of 2 | 3.9 | 0.644 | 94.6 |
| SAMN12560612 | wgbs_LF37 | genotype missingness above the pipeline limit (f_miss 0.63), low depth (3.8×) | 2 of 2 | 3.8 | 0.634 | 94.8 |
| SAMN12560614 | wgbs_LF35 | genotype missingness above the pipeline limit (f_miss 0.66), low depth (3.4×) | 2 of 2 | 3.4 | 0.659 | 94.3 |
| SAMN12560615 | wgbs_LF34 | genotype missingness above the pipeline limit (f_miss 0.64), low depth (3.9×) | 2 of 2 | 3.9 | 0.637 | 94.4 |
| SAMN12560616 | wgbs_LF33 | genotype missingness above the pipeline limit (f_miss 0.65), low depth (3.5×) | 2 of 2 | 3.5 | 0.647 | 94.6 |
| SAMN12560617 | wgbs_Z37 | genotype missingness above the pipeline limit (f_miss 0.64), low depth (4.1×) | 2 of 2 | 4.1 | 0.640 | 94.9 |
| SAMN12560618 | wgbs_Z35 | genotype missingness above the pipeline limit (f_miss 0.62) | 2 of 2 | 5.0 | 0.623 | 95.5 |
| SAMN12560619 | wgbs_Z34 | genotype missingness above the pipeline limit (f_miss 0.63), low depth (4.3×) | 2 of 2 | 4.3 | 0.633 | 94.4 |
| SAMN12560620 | wgbs_Z31 | genotype missingness above the pipeline limit (f_miss 0.63), low depth (4.4×) | 2 of 2 | 4.4 | 0.630 | 95.1 |
| SAMN12560621 | wgbs_Z30 | genotype missingness above the pipeline limit (f_miss 0.61) | 2 of 2 | 5.5 | 0.607 | 95.5 |
| SAMN12560622 | wgbs_Z29 | genotype missingness above the pipeline limit (f_miss 0.62), low depth (4.3×) | 2 of 2 | 4.3 | 0.625 | 94.9 |
| SAMN12560623 | wgbs_Z27 | genotype missingness above the pipeline limit (f_miss 0.64), low depth (4.5×) | 2 of 2 | 4.5 | 0.635 | 95.5 |
| SAMN12560624 | wgbs_Z23 | genotype missingness above the pipeline limit (f_miss 0.63), low depth (4.5×) | 2 of 2 | 4.5 | 0.629 | 95.4 |
| SAMN12560625 | wgbs_LF116 | genotype missingness above the pipeline limit (f_miss 0.64), low depth (4.2×) | 2 of 2 | 4.2 | 0.637 | 94.4 |
| SAMN12560626 | wgbs_LF115 | genotype missingness above the pipeline limit (f_miss 0.62), low depth (5.0×) | 2 of 2 | 5.0 | 0.624 | 93.8 |
| SAMN12560627 | wgbs_LF113 | genotype missingness above the pipeline limit (f_miss 0.62) | 2 of 2 | 5.6 | 0.624 | 95.1 |
| SAMN12560628 | wgbs_LF112 | genotype missingness above the pipeline limit (f_miss 0.63), low depth (4.7×) | 2 of 2 | 4.7 | 0.633 | 95.2 |
| SAMN12560629 | wgbs_LF111 | genotype missingness above the pipeline limit (f_miss 0.62), low depth (4.3×) | 2 of 2 | 4.3 | 0.623 | 94.6 |
| SAMN12560630 | wgbs_LF109 | genotype missingness above the pipeline limit (f_miss 0.64), low depth (4.4×) | 2 of 2 | 4.4 | 0.637 | 94.0 |
| SAMN12560631 | wgbs_LF108p | genotype missingness above the pipeline limit (f_miss 0.64), low depth (3.6×) | 2 of 2 | 3.6 | 0.645 | 94.9 |
| SAMN12560632 | wgbs_LF107 | genotype missingness above the pipeline limit (f_miss 0.67), low depth (2.9×) | 2 of 2 | 2.9 | 0.665 | 93.8 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 30 | PRJNA1043102 | Lake whitefish from six populations, five fish each: Lakes Flynder, Glenstrup and Nors and the Nissum and Ringkoebing fjords in Denmark, and Achterwasser in Germany, collected 1995-2012. The paper says they were sampled by net fishing. | BioProject; BioSample; paper: Molecular Ecology 2024, [doi:10.1111/mec.17367](https://doi.org/10.1111/mec.17367) |
| wild | 29 | PRJNA559821 | Benthic and limnetic whitefish from Langfjordvatn, Norway (names LF) and Lake Zurich, Switzerland (names Z); strain recorded as wild. The paper says the fish were caught with gillnets. | BioSample; paper: Genome Biology and Evolution 2024, [doi:10.1093/gbe/evae013](https://doi.org/10.1093/gbe/evae013) |
| wild | 2 | PRJEB47792 | The two Norwegian C. lavaretus that the Alpine whitefish paper sampled as outgroups. The paper does not describe how they were caught. | BioProject; paper: Nature Communications 2022, [doi:10.1038/s41467-022-32181-8](https://doi.org/10.1038/s41467-022-32181-8) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1043102 | 30 | none (30) | geo_loc_name (30) | Denmark: Lake Glenstrup (5); Germany: Achterwasser (5); Denmark: Nissum Fjord (5); Denmark: Lake Flynder (5); +2 more |
| PRJNA559821 | 29 | none (29) | sample-name site code + paper (29) | Switzerland: Lake Zurich (15); Norway: Langfjordvatn (14) |
| PRJEB47792 | 2 | none (2) | project (2) | Norway (2) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (9), copied 2026-12-17 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-08 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `1170cd6`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 30 samples (PRJNA1043102): typed *wild*. Lake whitefish from six populations, five fish each: Lakes Flynder, Glenstrup and Nors and the Nissum and Ringkoebing fjords in Denmark, and Achterwasser in Germany, collected 1995-2012. The paper says they were sampled by net fishing. *Evidence:* [doi:10.1111/mec.17367](https://doi.org/10.1111/mec.17367); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 29 samples (PRJNA559821): typed *wild*. Benthic and limnetic whitefish from Langfjordvatn, Norway (names LF) and Lake Zurich, Switzerland (names Z); strain recorded as wild. The paper says the fish were caught with gillnets. *Evidence:* [doi:10.1093/gbe/evae013](https://doi.org/10.1093/gbe/evae013); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA13927290, SAMEA13927291 (PRJEB47792): typed *wild*. The two Norwegian C. lavaretus that the Alpine whitefish paper sampled as outgroups. The paper does not describe how they were caught. *Evidence:* [doi:10.1038/s41467-022-32181-8](https://doi.org/10.1038/s41467-022-32181-8); `sample_qc/bioprojects.tsv`.
