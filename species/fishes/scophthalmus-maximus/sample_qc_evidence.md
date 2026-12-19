# scoMax · *Scophthalmus maximus* — sample QC

15 samples in `sample_sheet.csv`; reference assembly fScoMax1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **15** of 15 |
| QC pass, *hatchery/farmed stock* | 11 |
| QC pass, *hatchery/farmed stock (possible)* | 3 |
| QC pass, *unknown* | 1 |
| Coordinates / place recorded | 11 / 11 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| hatchery/farmed stock | 11 | PRJNA649485 | Sex-determination paper that names this project as its data: the genome male came from a turbot farm, and the five resequenced WW females came from unrelated families in the breeding programme of a turbot company (WW fish take three generations to produce). Every record gives a turbot farm (indoor tanks) at Ribeira, Galicia, Spain. The paper reports that one WW female looked genetically male and was left out of its analysis, without saying which. | BioProject; BioSample; paper: Genomics 2021, [doi:10.1016/j.ygeno.2021.04.007](https://doi.org/10.1016/j.ygeno.2021.04.007) |
| hatchery/farmed stock (possible) | 2 | PRJNA542243 | Genome paper from the Yellow Sea Fisheries Research Institute: blood from one adult female and one adult male held in the institute laboratory. The paper does not say where the fish came from; it notes that turbot is native to the European Atlantic coast and was brought to China for aquaculture in the 1990s. The records carry the note "Wild-type" with no further detail. | BioProject; BioSample; paper: Scientific Data 2020, [doi:10.1038/s41597-020-0426-6](https://doi.org/10.1038/s41597-020-0426-6) |
| hatchery/farmed stock (possible) | 1 | PRJNA792617 | Genome paper from the Yellow Sea Fisheries Research Institute: muscle from one three-year-old super-female (WW) turbot. The paper does not say where the fish came from. A WW female inherited a W chromosome from each parent, so its father was a sex-reversed ZW male. | BioProject; BioSample; paper: Scientific Data 2022, [doi:10.1038/s41597-022-01458-4](https://doi.org/10.1038/s41597-022-01458-4) |
| unknown | 1 | PRJEB11743 | Genome paper from CNAG (sample SMAX1). The paper does not describe the sequenced fish, and the record gives no origin. | BioProject; BioSample; paper: DNA Research 2016, [doi:10.1093/dnares/dsw007](https://doi.org/10.1093/dnares/dsw007) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA649485 | 11 | lat_lon (11) | geo_loc_name (11) | Spain: Ribeira (11) |
| PRJNA542243 | 2 | none (2) | none (2) | – |
| PRJEB11743 | 1 | none (1) | none (1) | – |
| PRJNA792617 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN11618026 | pass | high depth for the species (39.3×) |
| SAMN11618027 | pass | excess heterozygosity (het_f -0.14) |
| SAMN15667284 | pass | high depth for the species (139.8×) |
| SAMN24443466 | pass | high depth for the species (75.6×) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-02 (review tool 0.2.0a1); reviewer 2 finished 2026-12-15 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `4ab05d8`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 11 samples (PRJNA649485): typed *hatchery/farmed stock*. Sex-determination paper that names this project as its data: the genome male came from a turbot farm, and the five resequenced WW females came from unrelated families in the breeding programme of a turbot company (WW fish take three generations to produce). Every record gives a turbot farm (indoor tanks) at Ribeira, Galicia, Spain. The paper reports that one WW female looked genetically male and was left out of its analysis, without saying which. *Evidence:* [doi:10.1016/j.ygeno.2021.04.007](https://doi.org/10.1016/j.ygeno.2021.04.007); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN11618026, SAMN11618027 (PRJNA542243): typed *hatchery/farmed stock (possible)*. Genome paper from the Yellow Sea Fisheries Research Institute: blood from one adult female and one adult male held in the institute laboratory. The paper does not say where the fish came from; it notes that turbot is native to the European Atlantic coast and was brought to China for aquaculture in the 1990s. The records carry the note "Wild-type" with no further detail. *Evidence:* [doi:10.1038/s41597-020-0426-6](https://doi.org/10.1038/s41597-020-0426-6); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN24443466 (PRJNA792617): typed *hatchery/farmed stock (possible)*. Genome paper from the Yellow Sea Fisheries Research Institute: muscle from one three-year-old super-female (WW) turbot. The paper does not say where the fish came from. A WW female inherited a W chromosome from each parent, so its father was a sex-reversed ZW male. *Evidence:* [doi:10.1038/s41597-022-01458-4](https://doi.org/10.1038/s41597-022-01458-4); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA3673148 (PRJEB11743): typed *unknown*. Genome paper from CNAG (sample SMAX1). The paper does not describe the sequenced fish, and the record gives no origin. *Evidence:* [doi:10.1093/dnares/dsw007](https://doi.org/10.1093/dnares/dsw007); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
