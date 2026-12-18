# geoTri · *Geothlypis trichas* — sample QC

25 samples in `sample_sheet.csv`; reference assembly bGeoTri1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **11** of 25 |
| Fail: pool-seq | 13 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 11 |
| Coordinates / place recorded | 17 / 25 |

## Pool-seq (13)

### PRJNA734331 (13)

- **BioProject:** Whole genome and transcriptome sequences for studying ornaments; the description does not mention pooling.
- **Paper** (PNAS 2022, [PMID 35165176](https://pubmed.ncbi.nlm.nih.gov/35165176/), [PMC8872772](https://pmc.ncbi.nlm.nih.gov/articles/PMC8872772/)): Pool-seq of males with large versus small ornaments (top and bottom quartiles), 35–47 males per pool.
- **Note:** Eight samples have no pool wording at all; their names (`NYHIBib`, `WILOMask`, …) are population × high/low × bib/mask, which is the paper's design.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN19678190 | NYHIBib | – | 33.6 | -0.68 |
| SAMN19678191 | NYHIMask | – | 35.0 | -0.69 |
| SAMN19678192 | NYLOBib | – | 35.3 | -0.66 |
| SAMN19678193 | NYLOMask | – | 31.5 | -0.67 |
| SAMN19678194 | WIHIBib | – | 39.0 | -0.69 |
| SAMN19678195 | WIHIMask | – | 32.6 | -0.65 |
| SAMN19678196 | WILOBib | – | 33.5 | -0.66 |
| SAMN19678197 | WILOMask | – | 33.4 | -0.71 |
| SAMN43438091 | Common_yellowthroat_AZ_pool.bam | SampleName = Common_yellowthroat_AZ_pool.bam; [id: Sample name] = Common_yellowthroat_AZ_pool.bam | 33.5 | -0.16 |
| SAMN43438092 | Common_yellowthroat_FL_pool.bam | SampleName = Common_yellowthroat_FL_pool.bam; [id: Sample name] = Common_yellowthroat_FL_pool.bam | 11.8 | -0.62 |
| SAMN43438094 | Common_yellowthroat_NY_pool.bam | SampleName = Common_yellowthroat_NY_pool.bam; [id: Sample name] = Common_yellowthroat_NY_pool.bam | 12.7 | -0.63 |
| SAMN43438095 | Common_yellowthroat_WI_pool.bam | SampleName = Common_yellowthroat_WI_pool.bam; [id: Sample name] = Common_yellowthroat_WI_pool.bam | 11.5 | -0.59 |
| SAMN43438096 | Common_yellowthroat_WI_female_pool.bam | SampleName = Common_yellowthroat_WI_female_pool.bam; [id: Sample name] = Common_yellowthroat_WI_female_pool.bam | 29.9 | -0.55 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN12631222 | bGeoTri1 | missingness high for its depth (f_miss 0.17 at 15.2×) | 1 of 2 | 15.2 | 0.173 | 95.0 |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN12631222 | bGeoTri1 | bGeoTri1_10X_7, bGeoTri1_10X_10, bGeoTri1_10X_9, bGeoTri1_10X_8, bGeoTri1_10X_5, bGeoTri1_10X_3 | fail |

### Genome samples (1)

Records that carry the reference individual's ToLID (`bGeoTri1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN12631222 | fail | LibraryName: bGeoTri1_10X_7; LibraryName: bGeoTri1_10X_10; and 9 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 13 | PRJNA734331 | Blood from adult yellowthroats in Wisconsin, New York, Florida and Arizona (2019), sequenced as pools for a study of ornamental traits (pools of high- and low-ornamented males by bib and mask). | BioProject; BioSample |
| wild | 11 | PRJNA1424374 | Blood from yellowthroats caught at breeding sites and banding stations across North America (1998-2017), from the 2025 study of the genetics of migration, which sampled 196 birds at 22 breeding locations. Each record gives coordinates and a migratory or resident phenotype. | BioSample; paper: Evolution Letters 2025, [doi:10.1093/evlett/qrae064](https://doi.org/10.1093/evlett/qrae064) |
| wild | 1 | PRJNA1320661 | The VGP reference bird bGeoTri1, collected in Wisconsin on 2013-05-26 by Peter Dunn (University of Wisconsin-Milwaukee). | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA734331 | 13 | none (8); lat_lon (5) | geo_loc_name (13) | USA: UW-Milwaukee Field Station, Saukville, WI (6); USA: Saratoga Springs, NY (5); USA: Sierra Vista, AZ (1); USA: Lake Placid, FL (1) |
| PRJNA1424374 | 11 | lat_lon (11) | geo_loc_name (11) | USA: Mitkof Island, AK (2); USA: Seely Lake, MT (2); Canada: Jasper National Park, AB (2); USA: Keyhole Banding Station, WY (2); +3 more |
| PRJNA1320661 | 1 | lat_lon (1) | geo_loc_name (1) | USA: Wisconsin (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN12631222 | fail | PCA outlier |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-19 (review tool 0.2.0a1); reviewer 2 finished 2026-11-22 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `f4597bb`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 13 samples (PRJNA734331): typed *wild*. Blood from adult yellowthroats in Wisconsin, New York, Florida and Arizona (2019), sequenced as pools for a study of ornamental traits (pools of high- and low-ornamented males by bib and mask). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 11 samples (PRJNA1424374): typed *wild*. Blood from yellowthroats caught at breeding sites and banding stations across North America (1998-2017), from the 2025 study of the genetics of migration, which sampled 196 birds at 22 breeding locations. Each record gives coordinates and a migratory or resident phenotype. *Evidence:* [doi:10.1093/evlett/qrae064](https://doi.org/10.1093/evlett/qrae064); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12631222 (PRJNA1320661): typed *wild*. The VGP reference bird bGeoTri1, collected in Wisconsin on 2013-05-26 by Peter Dunn (University of Wisconsin-Milwaukee). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
