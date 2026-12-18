# latMac · *Lateolabrax maculatus* — sample QC

105 samples in `sample_sheet.csv`; reference assembly YSFRI_Lmacu_1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **101** of 105 |
| Fail: pool-seq | 2 |
| Fail: non-WGS data | 1 |
| Fail: QC problem | 2 |
| QC pass, *wild* | 95 |
| QC pass, *wild (possible)* | 5 |
| QC pass, *unknown* | 1 |
| Coordinates / place recorded | 100 / 102 |

Some samples fail for more than one reason.

## Pool-seq (2)

### PRJNA625614 (2)

- **BioProject:** BSA (bulked segregant analysis) of alkalinity resistance. BSA sequences pooled DNA from the phenotypic extremes.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN14603947 | LN_1_clean.fq | – | 29.2 | -0.65 |
| SAMN14603948 | LY_1_clean.fq | – | 34.1 | -0.68 |

## Non-WGS data (1)

### Hi-C or Chicago (1; source: BioProject)

BioProject PRJNA506801 is high-throughput chromosome conformation capture of liver; the run library is LMHiCLibrary01.

| Sample | Name | Run library names |
|---|---|---|
| SAMN10473954 | LM_OUC00001 | LMHiCLibrary01 |

## QC problems (2)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN07654063 | LM_0001 | high missingness (f_miss 0.26) | 1 of 2 | 14.8 | 0.264 | 99.0 |
| SAMN10473954 | LM_OUC00001 | high missingness (f_miss 0.33) | 1 of 2 | 33.2 | 0.330 | 99.0 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 95 | PRJNA701455 | Mature fish from the 2023 climate-adaptation study, collected at 14 sites along the coast of China (ten each from the Bohai and Beibu Gulfs, five from each other site); the paper treats them as wild populations. | BioSample; paper: Evolutionary Applications 2023, [doi:10.1111/eva.13551](https://doi.org/10.1111/eva.13551) |
| wild | 1 | PRJNA407434 | The 2019 genome fish: per the paper, a wild adult female collected in Xiamen Bay, Fujian, and sampled for blood. | BioSample; paper: Frontiers in Genetics 2019, [doi:10.3389/fgene.2019.00275](https://doi.org/10.3389/fgene.2019.00275) |
| wild | 1 | PRJNA506801 | Hi-C library from the same 2019 genome project. The paper describes one wild Xiamen Bay female and Hi-C run in parallel from snap-frozen muscle, which matches this record's tissue and storage note (isolate isowild00001); that it is the same fish is an inference. | BioSample; paper: Frontiers in Genetics 2019, [doi:10.3389/fgene.2019.00275](https://doi.org/10.3389/fgene.2019.00275) |
| wild (possible) | 5 | PRJNA701455 | The five Shenzhen (SZ) fish of the 2023 climate-adaptation study. The paper says they were obtained near the main cultivation area, share ancestry with the Bohai Gulf fish rather than their neighbours, and might be aquaculture escapes or their offspring. | BioSample; paper: Evolutionary Applications 2023, [doi:10.1111/eva.13551](https://doi.org/10.1111/eva.13551) |
| captive breeding | 2 | PRJNA625614 | Pooled fin clips of juveniles from an alkalinity-tolerance bulk-segregant experiment; the records give artificial breeding and birth location Shandong. | BioSample |
| unknown | 1 | PRJNA320912 | Testis of a one-year-old male from a 2016 de novo genome project; the record gives "strain: China" and nothing on origin, and no paper was found for it. | BioSample |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA701455 | 100 | paper (decision log) (100) | paper (decision log) (100) | China: Fangchenggang (10); China: Haikanggang (10); China: Tianjin (10); China: Tieshangang (10); +10 more |
| PRJNA625614 | 2 | none (2) | geo_loc_name (2) | China: Shandong (2) |
| PRJNA320912 | 1 | none (1) | none (1) | – |
| PRJNA407434 | 1 | none (1) | none (1) | – |
| PRJNA506801 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN17882425 | pass | excess heterozygosity (het_f -0.10) |
| SAMN17882445 | pass | excess heterozygosity (het_f -0.11) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-02 (review tool 0.2.0a1); reviewer 2 finished 2026-12-02 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-01 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `c2fefba`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · The 100 fish of the 2023 climate-adaptation study take the locality and coordinates that the paper's Table S1 gives for their site code (the record's isolate field). The records give no location. Table S2 lists all 100 sample names, and the per-site counts match Table S1. *Evidence:* paper Tables S1 and S2 ([doi:10.1111/eva.13551](https://doi.org/10.1111/eva.13551)); `sample_qc/biosamples.tsv` (isolate, genotype).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 95 samples (PRJNA701455): typed *wild*. Mature fish from the 2023 climate-adaptation study, collected at 14 sites along the coast of China (ten each from the Bohai and Beibu Gulfs, five from each other site); the paper treats them as wild populations. *Evidence:* [doi:10.1111/eva.13551](https://doi.org/10.1111/eva.13551); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN07654063 (PRJNA407434): typed *wild*. The 2019 genome fish: per the paper, a wild adult female collected in Xiamen Bay, Fujian, and sampled for blood. *Evidence:* [doi:10.3389/fgene.2019.00275](https://doi.org/10.3389/fgene.2019.00275); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN10473954 (PRJNA506801): typed *wild*. Hi-C library from the same 2019 genome project. The paper describes one wild Xiamen Bay female and Hi-C run in parallel from snap-frozen muscle, which matches this record's tissue and storage note (isolate isowild00001); that it is the same fish is an inference. *Evidence:* [doi:10.3389/fgene.2019.00275](https://doi.org/10.3389/fgene.2019.00275); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJNA701455): typed *wild (possible)*. The five Shenzhen (SZ) fish of the 2023 climate-adaptation study. The paper says they were obtained near the main cultivation area, share ancestry with the Bohai Gulf fish rather than their neighbours, and might be aquaculture escapes or their offspring. *Evidence:* [doi:10.1111/eva.13551](https://doi.org/10.1111/eva.13551); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN14603947, SAMN14603948 (PRJNA625614): typed *captive breeding*. Pooled fin clips of juveniles from an alkalinity-tolerance bulk-segregant experiment; the records give artificial breeding and birth location Shandong. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN04959071 (PRJNA320912): typed *unknown*. Testis of a one-year-old male from a 2016 de novo genome project; the record gives "strain: China" and nothing on origin, and no paper was found for it. *Evidence:* `sample_qc/biosamples.tsv`.
