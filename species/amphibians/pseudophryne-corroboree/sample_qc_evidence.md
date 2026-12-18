# pseCor · *Pseudophryne corroboree* — sample QC

20 samples in `sample_sheet.csv`; reference assembly aPseCor3.hap2.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **20** of 20 |
| QC pass, *wild* | 20 |
| Coordinates / place recorded | 0 / 20 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 20 | PRJNA1088171 | Wild-caught founders of the captive breeding program: the paper sequenced toe clips from 20 wild-caught founding frogs, from 10 of the 15 historical populations, to design its SNP array. Each record gives the frog's source population as birth location; two records leave it blank. | BioProject; BioSample; paper: Molecular Ecology Resources 2026, [doi:10.1111/1755-0998.70080](https://doi.org/10.1111/1755-0998.70080) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1088171 | 20 | none (20) | BioSample birth location (decision log) (18); geo_loc_name (2) | Australia: Manjar (4); Australia: Upper Cool Plains (2); Australia: Snakey Plain (2); Australia: Hell Hole (2); +7 more |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN40463429 | pass | high depth for the species (27.1×) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-08 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `0218990`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · Every record gives geo_loc_name as Australia only, which by the rules outranks birth location. Here birth location names each wild-caught founder's source population, where the frog was taken from the wild, so it is used as the place for the 18 frogs that have one, as written in the record. The other 2 keep Australia.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 20 samples (PRJNA1088171): typed *wild*. Wild-caught founders of the captive breeding program: the paper sequenced toe clips from 20 wild-caught founding frogs, from 10 of the 15 historical populations, to design its SNP array. Each record gives the frog's source population as birth location; two records leave it blank. *Evidence:* [doi:10.1111/1755-0998.70080](https://doi.org/10.1111/1755-0998.70080); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
