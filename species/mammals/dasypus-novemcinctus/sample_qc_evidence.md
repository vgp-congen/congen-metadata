# dasNov · *Dasypus novemcinctus* — sample QC

11 samples in `sample_sheet.csv`; reference assembly mDasNov1.1.hap2.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **10** of 11 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 10 |
| Coordinates / place recorded | 0 / 0 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN51799584 | DNO0001 | low mapping rate (75%), PCA outlier | 1 of 2 | 16.4 | 0.051 | 74.8 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 6 | PRJNA1333566 | Armadillos sequenced at Texas A&M for a recombination map. The records give only an isolate name and sex, and no paper was found; the source is not recorded. | BioProject; BioSample |
| wild | 5 | PRJNA591897 | Five litters of monozygotic quadruplets from the paper on stochastic allelic expression. Pregnant females were captured in the wild and taken to a holding facility at the University of the Ozarks, Arkansas, where the pups were born; at four to five months the young went to the National Hansen's Disease Program in Baton Rouge. The paper calls them wild-caught quadruplets. Each sample is one litter: the paper pooled DNA from all four siblings (three for litter 16-30) for whole-genome sequencing. Capture sites are not given. | BioProject; BioSample; paper: Nature Communications 2023, [doi:10.1038/s41467-023-43024-5](https://doi.org/10.1038/s41467-023-43024-5) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1333566 | 6 | none (6) | none (6) | – |
| PRJNA591897 | 5 | none (5) | none (5) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-11 (review tool 0.2.0a1); reviewer 2 finished 2026-12-15 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `c0627e1`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · pool-seq** · *decided by: human* · The five PRJNA591897 samples pass although each is DNA pooled from one litter: the 2023 paper pooled DNA from the four siblings of each quadruplet litter (three for litter 16-30). Nine-banded armadillo quadruplets are monozygotic, so each pool carries one genotype, and the five look like single animals (missingness 0.023 to 0.025, het_f 0.08 to 0.11, 27 to 33x depth). Each counts as one individual for its litter. *Evidence:* paper: Nature Communications 2023, [doi:10.1038/s41467-023-43024-5](https://doi.org/10.1038/s41467-023-43024-5) (methods, whole-genome sequencing); `sample_qc/genomeark/individuals.imiss`; `sample_qc/genomeark/individuals.het`; `sample_qc/genomeark/qc_report.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 6 samples (PRJNA1333566): typed *wild*. Armadillos sequenced at Texas A&M for a recombination map. The records give only an isolate name and sex, and no paper was found; the source is not recorded. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJNA591897): typed *wild*. Five litters of monozygotic quadruplets from the paper on stochastic allelic expression. Pregnant females were captured in the wild and taken to a holding facility at the University of the Ozarks, Arkansas, where the pups were born; at four to five months the young went to the National Hansen's Disease Program in Baton Rouge. The paper calls them wild-caught quadruplets. Each sample is one litter: the paper pooled DNA from all four siblings (three for litter 16-30) for whole-genome sequencing. Capture sites are not given. *Evidence:* [doi:10.1038/s41467-023-43024-5](https://doi.org/10.1038/s41467-023-43024-5); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
