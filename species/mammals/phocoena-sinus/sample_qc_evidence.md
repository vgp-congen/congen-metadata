# phoSin · *Phocoena sinus* — sample QC

20 samples in `sample_sheet.csv`; reference assembly mPhoSin1.pri.

> [!WARNING]
> **Species note** · This species should be rerun before use. The run used only part of the public sequencing data for 9 of its 20 animals (see the `missing accessions` flags), and two samples fail to show known first-degree relatives. Per-sample heterozygosity and kinship from these files may be unreliable. (also in [`sample_qc_note.md`](sample_qc_note.md), shown in the README banner)

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **18** of 20 |
| Fail: QC problem | 2 |
| QC pass, *wild* | 18 |
| Coordinates / place recorded | 17 / 20 |

## QC problems (2)

Genotype missingness above the pipeline limit, a QC fail in a finished review ("Reviews": how many of the finished reviews), or a QC fail in the decision log.

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN20563464 | SWFSC_1663 | KING -0.501 with known 1st-degree relative suggests problem, PCA outlier | decision log | 18.6 | 0.048 | 99.9 |
| SAMN20563475 | SWFSC_185383 | KING -0.260 with known 1st-degree relative suggests problem, PCA outlier | decision log | 26.0 | 0.047 | 96.9 |

## Review QC fails overridden (2)

A finished review failed these samples on QC; the decision log passes them, and says why.

| Sample | Name | Review call | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN20563476 | SWFSC_185384 | low depth | 1 of 2 | 8.3 | 0.098 | 96.4 |
| SAMN20563477 | SWFSC_185385 | outlier PCA | 1 of 2 | 39.1 | 0.026 | 99.9 |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN12325353 | V02F | z0186935.HGLW3DSXX.1.10x.HudsonAlpha_d, mPhoSin1_10X_4 | pass |

### Genome samples (1)

Records that carry the reference individual's ToLID (`mPhoSin1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN12325353 | pass | LibraryName: mPhoSin1_10X_4; SampleName: mPhoSin1 Vaquita tissue for G10K-VGP reference ge…; and 2 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 19 | PRJNA751981 | Archival tissue from vaquitas of the northern Gulf of California collected in 1985–1993, 2004 and 2016–2017 (SWFSC and CONANP), including two mother–fetus pairs. The species has never been kept as a captive population. | BioProject; BioSample; paper: Science 2022, [doi:10.1126/science.abm1742](https://doi.org/10.1126/science.abm1742) |
| wild | 1 | PRJNA1008625, PRJNA751981 | Adult female V02F, captured in the northern Gulf of California in 2017 during an attempt to start a captive breeding programme; she died, and fibroblasts cultured from necropsy tissue were used for the reference genome. | BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA751981 | 19 | lat_lon (16); none (3) | geo_loc_name (19) | Mexico: Gulf of California (19) |
| PRJNA1008625, PRJNA751981 | 1 | lat_lon (1) | geo_loc_name (1) | Mexico: San Felipe, Baja California (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN12325353 | pass | missing accessions (SRR15435903, SRR15435904, SRR15435905) |
| SAMN20563461 | pass | missing accessions (SRR15435924) |
| SAMN20563462 | pass | missing accessions (SRR15435900) |
| SAMN20563468 | pass | missing accessions (SRR15435923) |
| SAMN20563469 | pass | missing accessions (SRR15435919) |
| SAMN20563476 | pass | missing accessions (SRR15435911) |
| SAMN20563477 | pass | missing accessions (SRR15435908) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-02 (review tool 0.2.0a1); reviewer 2 finished 2026-12-09 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `991120d`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · QC** · *decided by: human* · SWFSC_1663 (SAMN20563464) and SWFSC_185383 (SAMN20563475) fail: neither shows its known first-degree relative. SWFSC_1663 is the mother of the fetus SWFSC_1660 (SAMN20563463; KING -0.501), and the 2022 Science paper's kinship analysis found SWFSC_185383 and SWFSC_183496 (SAMN20563472; KING -0.260) to be first-degree relatives. The two other first-degree pairs the paper reports, both among samples without this problem, come out at KING 0.278 and 0.271. Both samples have tens of thousands of heterozygous calls at sites where every other vaquita is homozygous for the reference allele (26,438 and 21,355, against 150 to 530 for the 15 other samples), most with 10 to 30% of reads carrying the alternate allele. A reviewer flagged both for excess heterozygosity (het_f -1.61 and -1.52); those flags are not carried over, as the fails replace them. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/individuals.het`; GenomeArk `plink_input.vcf.gz` for the heterozygous calls; Robinson et al. 2022, Science, [doi:10.1126/science.abm1742](https://doi.org/10.1126/science.abm1742) (Table S1; fig. S3).
- **2026-12-18 · QC** · *decided by: human* · SWFSC_1663 (SAMN20563464) and SWFSC_185383 (SAMN20563475) are also failed as PCA outliers: in the PCA of all 20 samples they stand far apart from the others. *Evidence:* GenomeArk `plink.bed` (PCA, as the review tool computes it).
- **2026-12-18 · species note** · *decided by: human* · A species note is added, shown at the top of this file and in the README banner: the run used only part of the public data for nine animals, and two samples do not show known first-degree relatives (the QC entries in this log give the details). *Evidence:* `sample_qc_note.md`; the QC entries in this log.
- **2026-12-18 · QC** · *decided by: human* · The run that produced these data used only part of the public sequencing data for nine animals. For eight, Table S1 of the 2022 Science paper lists two HiSeq X runs, one from flowcell HCCLFCCXY and one from HCTTWCCXY; the sample sheet (`sample_sheet.csv`) has one of the two. For the reference-genome animal (mPhoSin1, SAMN12325353) the paper used four 10x runs (SRR15435901, SRR15435903 to SRR15435905); the sample sheet has SRR15435901 and SRR25743144, which has the same read and base counts as SRR15435901. All the missing runs are public under the right BioSamples. Each of these samples that is not failed is flagged with the runs it lacks; the two failed samples carry the same as a note. SWFSC_185384 (SAMN20563476) and SWFSC_185385 (SAMN20563477) pass with this flag instead of a reviewer's fails (low depth, 8.3x; PCA outlier): their depth is low because half their data was not used (the paper reports 24.0x for SWFSC_185384), and SWFSC_185385 is not apart from the others in the PCA. *Evidence:* `sample_sheet.csv`; `sample_qc/runs.tsv`; `sample_qc/reviews.json`; ENA run records; Robinson et al. 2022, Science, [doi:10.1126/science.abm1742](https://doi.org/10.1126/science.abm1742) (Table S1).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 19 samples (PRJNA751981): typed *wild*. Archival tissue from vaquitas of the northern Gulf of California collected in 1985–1993, 2004 and 2016–2017 (SWFSC and CONANP), including two mother–fetus pairs. The species has never been kept as a captive population. *Evidence:* [doi:10.1126/science.abm1742](https://doi.org/10.1126/science.abm1742); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12325353 (PRJNA1008625, PRJNA751981): typed *wild*. Adult female V02F, captured in the northern Gulf of California in 2017 during an attempt to start a captive breeding programme; she died, and fibroblasts cultured from necropsy tissue were used for the reference genome. *Evidence:* `sample_qc/biosamples.tsv`.
