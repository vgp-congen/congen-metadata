# stuVul · *Sturnus vulgaris* — sample QC

78 samples in `sample_sheet.csv`; reference assembly bStuVul1.hap1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **56** of 78 |
| Fail: QC problem | 22 |
| QC pass, *wild* | 56 |
| Coordinates / place recorded | 55 / 77 |

## QC problems (22)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN04197005 | sv009 | genotype missingness above the pipeline limit (f_miss 0.95), low depth (0.1×) | 3 of 3 | 0.1 | 0.946 | 99.7 |
| SAMN04197009 | sv035 | genotype missingness above the pipeline limit (f_miss 0.88), low depth (0.2×) | 3 of 3 | 0.2 | 0.878 | 99.7 |
| SAMN04197010 | sv039 | genotype missingness above the pipeline limit (f_miss 0.91), low depth (0.2×) | 3 of 3 | 0.2 | 0.906 | 99.8 |
| SAMN04197011 | sv264 | genotype missingness above the pipeline limit (f_miss 0.92), low depth (0.1×) | 3 of 3 | 0.1 | 0.918 | 99.7 |
| SAMN04197012 | sv274 | genotype missingness above the pipeline limit (f_miss 0.87), low depth (0.2×) | 3 of 3 | 0.2 | 0.865 | 99.8 |
| SAMN04197013 | sv573 | genotype missingness above the pipeline limit (f_miss 0.98), low depth (0.1×) | 3 of 3 | 0.1 | 0.978 | 99.6 |
| SAMN04197014 | sv584 | genotype missingness above the pipeline limit (f_miss 0.96), low depth (0.1×) | 3 of 3 | 0.1 | 0.958 | 99.5 |
| SAMN04197015 | sv601 | genotype missingness above the pipeline limit (f_miss 0.96), low depth (0.1×) | 3 of 3 | 0.1 | 0.964 | 97.8 |
| SAMN04197016 | sv630 | genotype missingness above the pipeline limit (f_miss 0.88), low depth (0.2×) | 3 of 3 | 0.2 | 0.882 | 99.5 |
| SAMN04197017 | sv635 | genotype missingness above the pipeline limit (f_miss 0.95), low depth (0.1×) | 3 of 3 | 0.1 | 0.947 | 98.6 |
| SAMN04197018 | sv666 | genotype missingness above the pipeline limit (f_miss 0.97), low depth (0.1×) | 3 of 3 | 0.1 | 0.970 | 94.3 |
| SAMN04197019 | sv671 | genotype missingness above the pipeline limit (f_miss 0.95), low depth (0.1×) | 3 of 3 | 0.1 | 0.952 | 96.8 |
| SAMN04197020 | sv655 | genotype missingness above the pipeline limit (f_miss 0.95), low depth (0.1×) | 3 of 3 | 0.1 | 0.949 | 94.9 |
| SAMN04197021 | sv606 | genotype missingness above the pipeline limit (f_miss 0.99), low depth (0.0×) | 3 of 3 | 0.0 | 0.993 | 82.0 |
| SAMN04197022 | sv600 | genotype missingness above the pipeline limit (f_miss 0.92), low depth (0.2×) | 3 of 3 | 0.2 | 0.918 | 99.3 |
| SAMN04197023 | sv578 | genotype missingness above the pipeline limit (f_miss 0.98), low depth (0.0×) | 3 of 3 | 0.0 | 0.980 | 98.0 |
| SAMN04197024 | sv571 | genotype missingness above the pipeline limit (f_miss 0.96), low depth (0.1×) | 3 of 3 | 0.1 | 0.957 | 99.6 |
| SAMN04197025 | sv272 | genotype missingness above the pipeline limit (f_miss 0.87), low depth (0.2×) | 3 of 3 | 0.2 | 0.875 | 99.2 |
| SAMN04197026 | sv295 | genotype missingness above the pipeline limit (f_miss 0.88), low depth (0.2×) | 3 of 3 | 0.2 | 0.877 | 99.4 |
| SAMN04197027 | sv050 | genotype missingness above the pipeline limit (f_miss 0.90), low depth (0.2×) | 3 of 3 | 0.2 | 0.896 | 99.6 |
| SAMN04197028 | sv047 | genotype missingness above the pipeline limit (f_miss 0.93), low depth (0.1×) | 3 of 3 | 0.1 | 0.927 | 99.6 |
| SAMN18145494 | sv1000_unsw | missingness high for its depth (f_miss 0.21 at 56.0×) | 1 of 3 | 56.0 | 0.214 | 98.8 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 25 | PRJNA935977 | Invasion paper that names this project as its data (birds au09 to au33): starlings from sites across the invasive Australian range, including the Munglinup range edge in Western Australia. Each record gives a site and coordinates. | BioProject; BioSample; paper: Molecular Biology and Evolution 2023, [doi:10.1093/molbev/msad046](https://doi.org/10.1093/molbev/msad046) |
| wild | 24 | PRJNA938765 | Invasion study of whole genomes from the native range (England) and the invasive Australian and North American ranges, eight birds each; the 2023 paper from the same group gives this project as the source of these birds. Each record gives a site and coordinates. | BioProject; BioSample; paper: Molecular Ecology 2025, [doi:10.1111/mec.17195](https://doi.org/10.1111/mec.17195); paper: Molecular Biology and Evolution 2023, [doi:10.1093/molbev/msad046](https://doi.org/10.1093/molbev/msad046) |
| wild | 6 | PRJNA1164936, PRJNA1165315 | Starlings caught in New Zealand (Marlborough) for a study of the invasion history across Aotearoa New Zealand; the project calls them New Zealand caught individuals, and each record gives coordinates. | BioProject; BioSample; paper: Molecular Ecology 2025, [doi:10.1111/mec.17579](https://doi.org/10.1111/mec.17579) |
| wild | 1 | PRJNA293892 | North American starling genome (assembly GCF_001447265.1, vNA). The 2022 genome paper says the bird was collected in North America; the record gives no place or date. Typed wild on review. | BioProject; BioSample; paper: Molecular Ecology Resources 2022, [doi:10.1111/1755-0998.13679](https://doi.org/10.1111/1755-0998.13679) |
| wild | 1 | PRJNA706841 | Genome paper for the Australian starling assembly (vAU): the record gives a juvenile female collected at Orange, New South Wales, in February 2019. | BioProject; BioSample; paper: Molecular Ecology Resources 2022, [doi:10.1111/1755-0998.13679](https://doi.org/10.1111/1755-0998.13679) |
| wild (possible) | 21 | PRJNA214891 | Records give a Western Australian locality (Munglinup, Jerdacuttup or Coomalbidjup), a death date in 2003 and liver tissue. The project gives no other detail, and no paper was found. | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA935977 | 25 | lat_lon (25) | geo_loc_name (25) | Australia (25) |
| PRJNA938765 | 24 | lat_lon (24) | geo_loc_name (24) | Australia (8); USA (8); United Kingdom: England (8) |
| PRJNA214891 | 21 | none (21) | geo_loc_name (21) | Australia: Munglinup (18); Australia: Jerdacuttup (2); Australia: Coomalbidjup (1) |
| PRJNA1164936, PRJNA1165315 | 6 | lat_lon (6) | geo_loc_name (6) | New Zealand: Marlborough (6) |
| PRJNA293892 | 1 | none (1) | none (1) | – |
| PRJNA706841 | 1 | none (1) | geo_loc_name (1) | Australia: Orange NSW (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN18145494 | fail | high missingness (f_miss 0.21) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-18 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-11). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (3 finished): reviewer 1 finished 2026-12-07 (review tool 0.2.0a1); reviewer 2 finished 2026-12-12 (review tool 0.2.0a1); reviewer 3 finished 2026-12-15 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `84cb20f`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 25 samples (PRJNA935977): typed *wild*. Invasion paper that names this project as its data (birds au09 to au33): starlings from sites across the invasive Australian range, including the Munglinup range edge in Western Australia. Each record gives a site and coordinates. *Evidence:* [doi:10.1093/molbev/msad046](https://doi.org/10.1093/molbev/msad046); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 24 samples (PRJNA938765): typed *wild*. Invasion study of whole genomes from the native range (England) and the invasive Australian and North American ranges, eight birds each; the 2023 paper from the same group gives this project as the source of these birds. Each record gives a site and coordinates. *Evidence:* [doi:10.1111/mec.17195](https://doi.org/10.1111/mec.17195); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 6 samples (PRJNA1164936, PRJNA1165315): typed *wild*. Starlings caught in New Zealand (Marlborough) for a study of the invasion history across Aotearoa New Zealand; the project calls them New Zealand caught individuals, and each record gives coordinates. *Evidence:* [doi:10.1111/mec.17579](https://doi.org/10.1111/mec.17579); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMN04029017 (PRJNA293892): typed *wild*. North American starling genome (assembly GCF_001447265.1, vNA). The 2022 genome paper says the bird was collected in North America; the record gives no place or date. Typed wild on review. *Evidence:* [doi:10.1111/1755-0998.13679](https://doi.org/10.1111/1755-0998.13679); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN18145494 (PRJNA706841): typed *wild*. Genome paper for the Australian starling assembly (vAU): the record gives a juvenile female collected at Orange, New South Wales, in February 2019. *Evidence:* [doi:10.1111/1755-0998.13679](https://doi.org/10.1111/1755-0998.13679); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 21 samples (PRJNA214891): typed *wild (possible)*. Records give a Western Australian locality (Munglinup, Jerdacuttup or Coomalbidjup), a death date in 2003 and liver tissue. The project gives no other detail, and no paper was found. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
