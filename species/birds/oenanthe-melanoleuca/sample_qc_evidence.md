# oenMel · *Oenanthe melanoleuca* — sample QC

139 samples in `sample_sheet.csv`; reference assembly OMel1.0.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **138** of 139 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 138 |
| Coordinates / place recorded | 139 / 139 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN42026478 | GEO-DGJ-2017-006 | genotype missingness above the pipeline limit (f_miss 0.85), low depth (0.3×) | 2 of 2 | 0.3 | 0.852 | 98.2 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 139 | PRJNA1128009 | Blood from adult males sampled 2017 to 2019 across the breeding range (Iran, Georgia, Greece, Bulgaria, Italy, Bosnia and Herzegovina, Montenegro, Romania), submitted by the Swiss Ornithological Institute for a range-wide study of plumage colour in the black-eared wheatear complex. Each record gives the country and coordinates; sample names encode country, site and year. 74 of the BioSamples give the organism as Oenanthe melanoleuca x Oenanthe pleschanka (46 from Iran, 23 from Georgia, 3 from Romania, 2 from Bulgaria); each carries that as a note. | BioProject; BioSample; paper: Science 2025, [doi:10.1126/science.ado8005](https://doi.org/10.1126/science.ado8005) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1128009 | 139 | lat_lon (139) | geo_loc_name (139) | Iran (60); Georgia (31); Greece (15); Bulgaria (9); +4 more |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (9), copied 2026-12-18 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-10 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-10 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `584189a`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · data type** · *decided by: human* · 138 of the 139 birds are 10x linked-read libraries (10X Genomics Chromium): Table S1 of the 2025 Science paper gives each one's library type as Linked. Birds are matched to Table S1 by sample name, because its accession column is out of step in places (11 of the 138 are missing from it or listed against another bird's row). GEO-DGJ-2017-006 (SAMN42026478) is not in Table S1, so its library type is not recorded. *Evidence:* [doi:10.1126/science.ado8005](https://doi.org/10.1126/science.ado8005), Supplementary Materials, Table S1 (library type column and footnote); `sample_qc/runs.tsv` (sample names).
- **2026-12-18 · note** · *decided by: human* · The 74 birds whose BioSample gives the organism as Oenanthe melanoleuca x Oenanthe pleschanka carry that label as a note. *Evidence:* `sample_qc/biosamples.tsv` (organism).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 139 samples (PRJNA1128009): typed *wild*. Blood from adult males sampled 2017 to 2019 across the breeding range (Iran, Georgia, Greece, Bulgaria, Italy, Bosnia and Herzegovina, Montenegro, Romania), submitted by the Swiss Ornithological Institute for a range-wide study of plumage colour in the black-eared wheatear complex. Each record gives the country and coordinates; sample names encode country, site and year. 74 of the BioSamples give the organism as Oenanthe melanoleuca x Oenanthe pleschanka (46 from Iran, 23 from Georgia, 3 from Romania, 2 from Bulgaria); each carries that as a note. *Evidence:* [doi:10.1126/science.ado8005](https://doi.org/10.1126/science.ado8005); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
