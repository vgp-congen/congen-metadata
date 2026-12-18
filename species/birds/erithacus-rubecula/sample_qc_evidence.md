# eriRub · *Erithacus rubecula* — sample QC

65 samples in `sample_sheet.csv`; reference assembly bEriRub2.2.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **64** of 65 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 64 |
| Coordinates / place recorded | 1 / 64 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMEA4760689 | bEriRub2 | missingness high for its depth (f_miss 0.20 at 77.4×) | 2 of 2 | 77.4 | 0.203 | 98.5 |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`bEriRub2`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMEA4760689 | fail | sample name: bEriRub2; BioSample text: …stitute’s capabilities and will provide reference genomes for the global scientific co |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 63 | PRJEB71790 | Blood from robins sampled at 17 localities across Spain (including Ceuta) between 2004 and the 2010s, named by ring number, with collection dates and a recorded migratory phenotype (migratory, sedentary or partial). No paper was found. | BioProject; BioSample |
| wild | 1 | PRJEB22206 | The Wellcome Sanger 25 Genomes robin (bEriRub2): a female provided by Jenny Dunn, received in 2017. The record gives no collection place or source. | BioProject; BioSample |
| wild | 1 | PRJNA545868 | B10K bird OUT-0015: blood from a male provided by Henrik Mouritsen's group, with coordinates at Oldenburg, Germany, where that group studies the magnetic compass of migratory robins. | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB71790 | 63 | none (63) | geographic location (country, region) (63) | Spain: Sierra Ojén, SCT: San Carlos Tiradero (18); Spain: Guadarrama, La Herrería (7); Spain: Sierra de la Demanda, Valmala (BU) (6); Spain: Alava, Guevara Rio. Vitoria (VI) (4); +13 more |
| PRJEB22206 | 1 | none (1) | none (1) | – |
| PRJNA545868 | 1 | lat_lon (1) | geo_loc_name (1) | Germany (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

- **Data use:** 1 sample (PRJEB22206) is a pre-publication release; check the project's terms before publishing.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-23 (review tool 0.2.0a1); reviewer 2 finished 2026-12-08 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `773beaa`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 63 samples (PRJEB71790): typed *wild*. Blood from robins sampled at 17 localities across Spain (including Ceuta) between 2004 and the 2010s, named by ring number, with collection dates and a recorded migratory phenotype (migratory, sedentary or partial). No paper was found. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA4760689 (PRJEB22206): typed *wild*. The Wellcome Sanger 25 Genomes robin (bEriRub2): a female provided by Jenny Dunn, received in 2017. The record gives no collection place or source. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12253986 (PRJNA545868): typed *wild*. B10K bird OUT-0015: blood from a male provided by Henrik Mouritsen's group, with coordinates at Oldenburg, Germany, where that group studies the magnetic compass of migratory robins. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
