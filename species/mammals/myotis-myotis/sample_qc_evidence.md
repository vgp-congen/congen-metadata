# myoMyo · *Myotis myotis* — sample QC

11 samples in `sample_sheet.csv`; reference assembly mMyoMyo1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **9** of 11 |
| Fail: non-WGS data | 1 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 9 |
| Coordinates / place recorded | 2 / 11 |

## Non-WGS data (1)

### Hi-C or Chicago (1; source: run library name)

Run library mMyoMyo1_HIC_Phase.

| Sample | Name | Run library names |
|---|---|---|
| SAMN14734277 | mMyoMyo1 | mMyoMyo1_HIC_Phase |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN37977960 | MMY4_Myotis_myotis | genotype missingness above the pipeline limit (f_miss 0.52), low depth (3.7×) | 2 of 2 | 3.7 | 0.522 | 74.7 |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`mMyoMyo1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN14734277 | fail | LibraryName: mMyoMyo1_HIC_Phase; isolate: mMyoMyo1; and 1 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 7 | PRJNA1051501 | Wing punches from seven bats at the Simon a Juda mine, Moravia, Czech Republic, all taken on 2018-03-20 (a winter roost), supplied by Tomas Bartonicka for a Myotis phylogenomics project. | BioProject; BioSample |
| wild | 2 | PRJNA1031993 | Wing tissue from two bats collected in 2013 at Férel and Béganne, France, by Emma Teeling and Sebastien Puechmaille, for a phylogenomic study of Old World Myotis. | BioProject; BioSample |
| wild | 1 | PRJNA399444 | An adult (isolate US100) supplied by Emma Teeling (University College Dublin) for a Broad Institute draft assembly, with no place or date of its own. Presumed to be the Bat1K reference female (PRJNA628559), wild-caught at Limerzel, France, in 2015: KING 0.452 between the two and the same provider. Its location is taken from that record. | BioSample; PRJNA628559 BioSample; `sample_qc/genomeark/plink.king` |
| wild | 1 | PRJNA628559 | The Bat1K reference female, wild-caught at Limerzel, France, in 2015 (its BioProject says so). | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1051501 | 7 | none (7) | geo_loc_name (7) | Czech Republic: Simon a Juda Mine, Moravia (7) |
| PRJNA1031993 | 2 | none (2) | geo_loc_name (2) | France: Ferel (1); France: Beganne (1) |
| PRJNA399444 | 1 | Bat1K record (decision log) (1) | Bat1K record (decision log) (1) | France: Limerzel (1) |
| PRJNA628559 | 1 | lat_lon (1) | geo_loc_name (1) | France: Limerzel (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

- **Data use:** 1 sample (PRJNA628559) is under a publication embargo; check the project's terms before publishing.

| Sample | QC | Flags |
|---|---|---|
| SAMN37977959 | pass | missingness high for its depth (f_miss 0.08 at 16.4×); excess heterozygosity (het_f -0.03) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-18 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-10 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-10 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `58795b4`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: human* · US100 (SAMN07678038, the Broad DISCOVAR sample) has no place or date. It is presumed to be the Bat1K reference female mMyoMyo1 (SAMN14734277, PRJNA628559): KING 0.452 between the two, and both records name Emma Teeling (University College Dublin) as provider. Its location and coordinates are taken from the Bat1K record (Limerzel, France, 47.6333 N, 2.3500 W; collected 2015). The Bat1K sample fails as Hi-C data, so this pair is not compared in the duplicate step. *Evidence:* `sample_qc/biosamples.tsv`; `sample_qc/genomeark/plink.king`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 7 samples (PRJNA1051501): typed *wild*. Wing punches from seven bats at the Simon a Juda mine, Moravia, Czech Republic, all taken on 2018-03-20 (a winter roost), supplied by Tomas Bartonicka for a Myotis phylogenomics project. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN37977959, SAMN37977960 (PRJNA1031993): typed *wild*. Wing tissue from two bats collected in 2013 at Férel and Béganne, France, by Emma Teeling and Sebastien Puechmaille, for a phylogenomic study of Old World Myotis. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMN07678038 (PRJNA399444): typed *wild*. An adult (isolate US100) supplied by Emma Teeling (University College Dublin) for a Broad Institute draft assembly, with no place or date of its own. Presumed to be the Bat1K reference female (PRJNA628559), wild-caught at Limerzel, France, in 2015: KING 0.452 between the two and the same provider. Its location is taken from that record. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN14734277 (PRJNA628559): typed *wild*. The Bat1K reference female, wild-caught at Limerzel, France, in 2015 (its BioProject says so). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
