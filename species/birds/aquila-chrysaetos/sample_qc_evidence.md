# aquChr · *Aquila chrysaetos* — sample QC

18 samples in `sample_sheet.csv`; reference assembly bAquChr1.4.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **17** of 18 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 17 |
| Coordinates / place recorded | 0 / 18 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMEA994725 | bAquChr1 | missingness high for its depth (f_miss 0.21 at 15.4×) | 1 of 2 | 15.4 | 0.211 | 97.0 |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`bAquChr1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMEA994725 | fail | sample name: bAquChr1; BioSample text: …stitute’s capabilities and will provide reference genomes for the global scientific co |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 17 | PRJDB13385 | Every record gives the birth location "Wild". Tissue (liver, blood, muscle, feather, foot pad) came from the Swiss Ornithological Institute (nine Swiss birds), the South Scotland Golden Eagle Project (five Scottish birds), the Natural History Museum Vienna (foot pads of an Italian and a Norwegian bird) and the University of Copenhagen (a Latvian bird). No paper describing the project was found. | BioSample; BioProject |
| wild | 1 | PRJEB22206 | The reference individual bAquChr1 (specimen GE037-17): a female that died of natural causes, collected about 15 km from Fort Augustus in the Scottish Highlands; the heart was taken at autopsy. | paper: Wellcome Open Research 2021, [doi:10.12688/wellcomeopenres.16631.1](https://doi.org/10.12688/wellcomeopenres.16631.1) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJDB13385 | 17 | none (17) | description field + project (17) | Switzerland (9); United Kingdom: Scotland (5); Italy (1); Latvia (1); +1 more |
| PRJEB22206 | 1 | none (1) | project (1) | United Kingdom: Scotland, near Fort Augustus (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

- **Data use:** 1 sample (PRJEB22206) is a pre-publication release; check the project's terms before publishing.

| Sample | QC | Flags |
|---|---|---|
| SAMEA994725 | fail | high missingness (f_miss 0.21); excess heterozygosity (het_f -0.13) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-16 (review tool 0.2.0a1); reviewer 2 finished 2026-11-23 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `93115c1`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 17 samples (PRJDB13385): typed *wild*. Every record gives the birth location "Wild". Tissue (liver, blood, muscle, feather, foot pad) came from the Swiss Ornithological Institute (nine Swiss birds), the South Scotland Golden Eagle Project (five Scottish birds), the Natural History Museum Vienna (foot pads of an Italian and a Norwegian bird) and the University of Copenhagen (a Latvian bird). No paper describing the project was found. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA994725 (PRJEB22206): typed *wild*. The reference individual bAquChr1 (specimen GE037-17): a female that died of natural causes, collected about 15 km from Fort Augustus in the Scottish Highlands; the heart was taken at autopsy. *Evidence:* [doi:10.12688/wellcomeopenres.16631.1](https://doi.org/10.12688/wellcomeopenres.16631.1).
