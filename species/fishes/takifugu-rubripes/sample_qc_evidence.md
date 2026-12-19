# takRub · *Takifugu rubripes* — sample QC

62 samples in `sample_sheet.csv`; reference assembly fTakRub1.3.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **61** of 62 |
| Fail: duplicate | 1 |
| QC pass, *wild* | 29 |
| QC pass, *hatchery/farmed stock* | 26 |
| QC pass, *lab strain/research colony* | 2 |
| QC pass, *unknown* | 4 |
| Coordinates / place recorded | 60 / 60 |

## Duplicates (1)

KING ≥ 0.49, or KING > 0.354 with name-match evidence or judged a duplicate on review (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMD00144299 (Resequencing data of wild torafugu UT07) | SAMD00108306 (Father (Takifugu rubripes)) | 0.446 | duplicate on review; see the decision log |

## Data types and genome samples

### Genome samples (6)

Records that carry the reference individual's ToLID (`fTakRub1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMD00019953 | pass | BioSample text: …double-haploid Dramatic improvement in genome assembly achieved using doubled-haploi |
| SAMD00019954 | pass | BioSample text: …ubripes diploid Dramatic improvement in genome assembly achieved using doubled-haploi |
| SAMD00019985 | pass | BioSample text: …double-haploid Dramatic improvement in genome assembly achieved using doubled-haploi |
| SAMD00019986 | pass | BioSample text: …ubripes diploid Dramatic improvement in genome assembly achieved using doubled-haploi |
| SAMD00019987 | pass | BioSample text: …ubripes diploid Dramatic improvement in genome assembly achieved using doubled-haploi |
| SAMEA104384834 | pass | Sample Name: fTakRub1 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 19 | PRJDB7538 | Commercially wild-caught torafugu, resequenced to design an aquaculture SNP panel; the paper’s data statement names this project. Records call them wild torafugu but give the environment as "fish farm". | BioProject; BioSample; paper: Scientific Reports 2019, [doi:10.1038/s41598-019-43336-x](https://doi.org/10.1038/s41598-019-43336-x) |
| wild | 10 | PRJNA638440 | Wild torafugu sampled in the north Yellow Sea in 2018 (Table S1: 10 fish at 38°18′N, 123°12′E). The paper does not name this project, but its nine species, institution (Xiamen University) and sample sizes match it. | BioProject; BioSample; paper: Frontiers in Genetics 2021, [doi:10.3389/fgene.2021.625600](https://doi.org/10.3389/fgene.2021.625600) (Table S1) |
| wild | 1 | PRJDB6607 | Father of the lab hybrids (PRJDB6607). Typed from its duplicate SAMD00144299 (KING 0.446), one of the commercially wild-caught torafugu in PRJDB7538. Typed wild on review. | BioProject; BioSample; paper: Scientific Reports 2019, [doi:10.1038/s41598-019-43336-x](https://doi.org/10.1038/s41598-019-43336-x) |
| hatchery/farmed stock | 26 | PRJNA522329 | Torafugu from the Tanghai breeding base of the Chinese Academy of Fishery Sciences (Beidaihe Central Experiment Station), sampled for a five-species study of low-salinity tolerance. The paper does not name this project, but its five species, institution and sample sizes for the other species match it. | BioProject; BioSample; paper: Marine Biology 2020, [doi:10.1007/s00227-020-03705-x](https://doi.org/10.1007/s00227-020-03705-x) |
| lab strain/research colony | 2 | PRJDB3068 | Doubled-haploid torafugu (DH-1, DH-2) made by mitotic gynogenesis from the eggs of market fish WT-1; hatched June 2011 and sampled five months later. The paper confirms DH-1 is completely homozygous. | BioProject; BioSample; paper: Scientific Reports 2014, [doi:10.1038/srep06780](https://doi.org/10.1038/srep06780) |
| unknown | 3 | PRJDB3068 | Wild-type torafugu bought at fish markets (WT-1 and WT-2 in Akita Prefecture, 2010 and 2012; WT-3 in Shimonoseki, 2010). The paper does not say whether they were wild-caught or farmed. | BioProject; BioSample; paper: Scientific Reports 2014, [doi:10.1038/srep06780](https://doi.org/10.1038/srep06780) |
| unknown | 1 | PRJEB19273 | VGP genome fish (fTakRub1), provided by Byrappa Venkatesh; no record or paper says where it came from. | BioProject; BioSample |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA522329 | 26 | paper (decision log) (26) | paper (decision log) (26) | China: Tanghai breeding base, Beidaihe, Hebei (26) |
| PRJDB7538 | 19 | lat_lon (19) | geo_loc_name (19) | Japan: Fukui (10); Japan: Aichi (9) |
| PRJNA638440 | 10 | paper (decision log) (10) | paper (decision log) (10) | China: north Yellow Sea (10) |
| PRJDB3068 | 5 | lat_lon (5) | geo_loc_name (5) | Japan (5) |
| PRJDB6607 | 1 | none (1) | none (1) | – |
| PRJEB19273 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

- **Data use:** 1 sample (PRJEB19273) is a pre-publication release; check the project's terms before publishing.

| Sample | QC | Flags |
|---|---|---|
| SAMD00108306 | pass | sample type wild inferred from its duplicate SAMD00144299 (wild torafugu UT07) |
| SAMEA104384834 | pass | missingness high for its depth (f_miss 0.19 at 38.6×); excess heterozygosity (het_f -0.19) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-23 (review tool 0.2.0a1); reviewer 2 finished 2026-12-02 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `8e7fa79`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · The 10 Xiamen University fish (PRJNA638440) have no coordinates in their records. Table S1 of the Frontiers in Genetics 2021 paper gives one site for its 10 T. rubripes, 38°18′N 123°12′E in the north Yellow Sea, sampled in 2018. *Evidence:* Frontiers in Genetics 2021 Table S1 ([doi:10.3389/fgene.2021.625600](https://doi.org/10.3389/fgene.2021.625600)).
- **2026-12-18 · duplicates** · *decided by: human* · SAMD00108306 (PRJDB6607, "Father" of the lab hybrids, 54×) and SAMD00144299 (PRJDB7538, "wild torafugu UT07", Fukui, 10.9×) have KING 0.446; both projects are from the University of Tokyo. Both reviewers called them duplicates. The deeper sample, SAMD00108306, passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/biosamples.tsv` (title); `sample_qc/reviews.json`.
- **2026-12-18 · QC flag** · *decided by: human* · SAMD00108306 is typed wild from its duplicate, SAMD00144299, which the PRJDB7538 paper and records describe as a commercially wild-caught fish. Its own record and paper give no origin, so it carries a flag saying the type is inferred. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/biosamples.tsv`; Scientific Reports 2019 ([doi:10.1038/s41598-019-43336-x](https://doi.org/10.1038/s41598-019-43336-x)).
- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · The 26 CAFS fish (PRJNA522329) have no coordinates in their records. The Marine Biology 2020 paper gives the Tanghai breeding base, Beidaihe Central Experiment Station, as the source of its T. rubripes, at 39°48′58″N 119°31′32″E. *Evidence:* Marine Biology 2020 methods ([doi:10.1007/s00227-020-03705-x](https://doi.org/10.1007/s00227-020-03705-x)).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 19 samples (PRJDB7538): typed *wild*. Commercially wild-caught torafugu, resequenced to design an aquaculture SNP panel; the paper’s data statement names this project. Records call them wild torafugu but give the environment as "fish farm". *Evidence:* [doi:10.1038/s41598-019-43336-x](https://doi.org/10.1038/s41598-019-43336-x); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 10 samples (PRJNA638440): typed *wild*. Wild torafugu sampled in the north Yellow Sea in 2018 (Table S1: 10 fish at 38°18′N, 123°12′E). The paper does not name this project, but its nine species, institution (Xiamen University) and sample sizes match it. *Evidence:* [doi:10.3389/fgene.2021.625600](https://doi.org/10.3389/fgene.2021.625600); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMD00108306 (PRJDB6607): typed *wild*. Father of the lab hybrids (PRJDB6607). Typed from its duplicate SAMD00144299 (KING 0.446), one of the commercially wild-caught torafugu in PRJDB7538. Typed wild on review. *Evidence:* [doi:10.1038/s41598-019-43336-x](https://doi.org/10.1038/s41598-019-43336-x); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 26 samples (PRJNA522329): typed *hatchery/farmed stock*. Torafugu from the Tanghai breeding base of the Chinese Academy of Fishery Sciences (Beidaihe Central Experiment Station), sampled for a five-species study of low-salinity tolerance. The paper does not name this project, but its five species, institution and sample sizes for the other species match it. *Evidence:* [doi:10.1007/s00227-020-03705-x](https://doi.org/10.1007/s00227-020-03705-x); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMD00019953, SAMD00019985 (PRJDB3068): typed *lab strain/research colony*. Doubled-haploid torafugu (DH-1, DH-2) made by mitotic gynogenesis from the eggs of market fish WT-1; hatched June 2011 and sampled five months later. The paper confirms DH-1 is completely homozygous. *Evidence:* [doi:10.1038/srep06780](https://doi.org/10.1038/srep06780); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMD00019954, SAMD00019986, SAMD00019987 (PRJDB3068): typed *unknown*. Wild-type torafugu bought at fish markets (WT-1 and WT-2 in Akita Prefecture, 2010 and 2012; WT-3 in Shimonoseki, 2010). The paper does not say whether they were wild-caught or farmed. *Evidence:* [doi:10.1038/srep06780](https://doi.org/10.1038/srep06780); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA104384834 (PRJEB19273): typed *unknown*. VGP genome fish (fTakRub1), provided by Byrappa Venkatesh; no record or paper says where it came from. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
