# smiCra · *Sminthopsis crassicaudata* — sample QC

13 samples in `sample_sheet.csv`; reference assembly ASM4859323v1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **1** of 13 |
| Fail: pool-seq | 8 |
| Fail: non-WGS data | 12 |
| Fail: QC problem | 4 |
| QC pass, *lab strain/research colony* | 1 |
| Coordinates / place recorded | 1 / 1 |

Some samples fail for more than one reason.

## Pool-seq (8)

### PRJEB102787 (8)

- **BioProject:** Enzymatic methyl-seq (a methylation assay, not standard WGS) across fat-tailed dunnart embryonic development.
- **Note:** The other four samples in the project are adult liver and sperm, also methyl-seq.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMEA120519483 |  | LibraryName = Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata…; Submitter Id = E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis… | 8.2 | 0.42 |
| SAMEA120519484 |  | LibraryName = Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata…; Submitter Id = E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis… | 14.8 | -0.01 |
| SAMEA120519485 |  | LibraryName = Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata…; Submitter Id = E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis… | 13.4 | 0.06 |
| SAMEA120519486 |  | LibraryName = Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata…; Submitter Id = E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis… | 10.9 | 0.21 |
| SAMEA120519487 |  | LibraryName = Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata…; Submitter Id = E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis… | 11.9 | 0.12 |
| SAMEA120519488 |  | LibraryName = Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata…; Submitter Id = E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis… | 9.6 | 0.57 |
| SAMEA120519489 |  | LibraryName = Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata…; Submitter Id = E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis… | 10.2 | 0.56 |
| SAMEA120519490 |  | LibraryName = Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata…; Submitter Id = E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis… | 10.7 | 0.53 |

## Non-WGS data (12)

### Methylation (12; source: BioProject)

The BioProject is "Enzymatic methyl-seq of embryonic development" and every run library is named for it. These are also the pooled-embryo samples in the pool document. SRA strategy is OTHER.

| Sample | Name | Run library names |
|---|---|---|
| SAMEA120519481 |  | Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) adult female liver, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) adult female liver, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) adult female liver, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) adult female liver, biological replicate 1_p |
| SAMEA120519482 |  | Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) adult female liver, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) adult female liver, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) adult female liver, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) adult female liver, biological replicate 2_p |
| SAMEA120519483 |  | Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E10 pooled embryos, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E10 pooled embryos, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E10 pooled embryos, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E10 pooled embryos, biological replicate 1_p |
| SAMEA120519484 |  | Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E10 pooled embryos, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E10 pooled embryos, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E10 pooled embryos, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E10 pooled embryos, biological replicate 2_p |
| SAMEA120519485 |  | Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E12 pooled embryos, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E12 pooled embryos, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E12 pooled embryos, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E12 pooled embryos, biological replicate 1_p |
| SAMEA120519486 |  | Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E12 pooled embryos, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E12 pooled embryos, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E12 pooled embryos, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E12 pooled embryos, biological replicate 2_p |
| SAMEA120519487 |  | Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E13 pooled embryos, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E13 pooled embryos, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E13 pooled embryos, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E13 pooled embryos, biological replicate 1_p |
| SAMEA120519488 |  | Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E13 pooled embryos, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E13 pooled embryos, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E13 pooled embryos, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E13 pooled embryos, biological replicate 2_p |
| SAMEA120519489 |  | Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E9 pooled embryos, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E9 pooled embryos, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E9 pooled embryos, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E9 pooled embryos, biological replicate 1_p |
| SAMEA120519490 |  | Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E9 pooled embryos, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E9 pooled embryos, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E9 pooled embryos, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E9 pooled embryos, biological replicate 2_p |
| SAMEA120519491 |  | Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) sperm, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) sperm, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) sperm, biological replicate 1_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) sperm, biological replicate 1_p |
| SAMEA120519492 |  | Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) sperm, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) sperm, biological replicate 2_p, Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) sperm, biological replicate 2_p |

## QC problems (4)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMEA120519488 |  | genotype missingness above the pipeline limit (f_miss 0.55) | 1 of 2 | 9.6 | 0.547 | 93.8 |
| SAMEA120519489 |  | genotype missingness above the pipeline limit (f_miss 0.56) | 1 of 2 | 10.2 | 0.565 | 94.8 |
| SAMEA120519490 |  | genotype missingness above the pipeline limit (f_miss 0.56) | 1 of 2 | 10.7 | 0.562 | 93.3 |
| SAMEA120519492 |  | genotype missingness above the pipeline limit (f_miss 0.53) | 1 of 2 | 13.3 | 0.532 | 95.1 |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (``) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN26430055 | pass | review: called the reference-genome individual |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| lab strain/research colony | 12 | PRJEB102787 | Methylation paper that names this data set (ArrayExpress E-MTAB-16076): embryos, gametes and adult tissues came from a long-term breeding colony at Macquarie University, which the paper describes as inbred. The records give the same colony. | BioProject; BioSample; paper: Nature Communications 2026, [doi:10.1038/s41467-026-73847-x](https://doi.org/10.1038/s41467-026-73847-x) |
| lab strain/research colony | 1 | PRJNA812859 | Strain, isolate and ecotype all recorded as "research colony". | record |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB102787 | 12 | none (12) | none (12) | – |
| PRJNA812859 | 1 | lat_lon (1) | geo_loc_name (1) | Australia (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA120519481 | fail | high missingness (f_miss 0.31) |
| SAMEA120519482 | fail | high missingness (f_miss 0.43) |
| SAMEA120519483 | fail | high missingness (f_miss 0.50) |
| SAMEA120519484 | fail | high missingness (f_miss 0.31) |
| SAMEA120519485 | fail | high missingness (f_miss 0.33) |
| SAMEA120519486 | fail | high missingness (f_miss 0.40) |
| SAMEA120519487 | fail | high missingness (f_miss 0.37) |
| SAMEA120519491 | fail | high missingness (f_miss 0.48) |

## Sources

- **GenomeArk QC files** (8), copied 2026-12-18 into `sample_qc/genomeark/`: 8 of 8 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-09 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `07b7859`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 12 samples (PRJEB102787): typed *lab strain/research colony*. Methylation paper that names this data set (ArrayExpress E-MTAB-16076): embryos, gametes and adult tissues came from a long-term breeding colony at Macquarie University, which the paper describes as inbred. The records give the same colony. *Evidence:* [doi:10.1038/s41467-026-73847-x](https://doi.org/10.1038/s41467-026-73847-x); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN26430055 (PRJNA812859): typed *lab strain/research colony*. Strain, isolate and ecotype all recorded as "research colony". *Evidence:* `sample_qc/biosamples.tsv`.
