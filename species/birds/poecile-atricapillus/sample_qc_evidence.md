# poeAtr · *Poecile atricapillus* — sample QC

35 samples in `sample_sheet.csv`; reference assembly bPoeAtr1.hap1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **35** of 35 |
| QC pass, *wild* | 35 |
| Coordinates / place recorded | 18 / 35 |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`bPoeAtr1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN12253993 | pass | review: called the reference-genome individual |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 33 | PRJNA893818 | Chickadees from the Boulder County, Colorado hybridization study, which the paper names this project as its data: adults caught by hand at nest boxes, banded and bled, plus allopatric black-capped chickadees from Missouri, New York and Pennsylvania. Which birds here are allopatric is not in the records. | BioProject; BioSample; paper: Evolution 2025, [doi:10.1093/evolut/qpaf198](https://doi.org/10.1093/evolut/qpaf198) |
| wild | 1 | PRJNA545868 | B10K genome bird OUT-0023: a male with a Cornell University Museum of Vertebrates voucher (CUMV:Bird:55912), blood, collected in December 2014 at 42.48 N, 76.45 W (Ithaca, New York). | BioSample |
| wild | 1 | PRJNA893818 | Black-capped x mountain chickadee hybrid from the Boulder County study: its band number reads 10_Hybrid_2130_17976, and it has the strongest excess heterozygosity of the 35 samples (het_f -0.42). The paper reports one F1 detected, a bird sequenced because its phenotype suggested an F1. | BioSample; paper: Evolution 2025, [doi:10.1093/evolut/qpaf198](https://doi.org/10.1093/evolut/qpaf198) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA893818 | 34 | none (17); Dryad BirdsBanded.csv (decision log) (17) | Dryad BirdsBanded.csv (decision log) (27); Dryad chickadee_wgs_ADULTS.csv / wgs_gghybrid_loci_1.csv (decision log) (3); Dryad NestlingsBanded.csv (decision log) (4) | USA: Boulder County, Colorado (34) |
| PRJNA545868 | 1 | lat_lon (1) | geo_loc_name (1) | USA (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN12253993 | pass | missingness high for its depth (f_miss 0.19 at 18.6×) |
| SAMN31432734 | pass | excess heterozygosity (het_f -0.42); black-capped x mountain chickadee hybrid |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-09 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `6be4689`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · Banding sites for 27 of the 33 study birds, from the paper's Dryad dataset ([doi:10.5061/dryad.n2z34tnbc](https://doi.org/10.5061/dryad.n2z34tnbc), BirdsBanded.csv), matched by USGS band number (sample 2830_31804 is band 2830-31804). All 27 were banded in 2017 or 2018 at backyard sites in Boulder County. 17 birds at sites with coordinates consistent with their recorded elevation get those coordinates rounded to 0.01 degree, since the sites are private homes. Two sites (3 birds) give coordinates that land in the mountains west of Boulder, at odds with their recorded elevations of about 1,620-1,660 m, and three sites (7 birds) give none; these 10 get the place only. Not in the table: 2830_31820, 2830_31838 to 2830_31841, 2018_47 and 10_Hybrid_2130_17976.
- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · The 7 study birds missing from BirdsBanded.csv are placed in Boulder County from other files in the same Dryad dataset: chickadee_wgs_ADULTS.csv, a list of 183 sequenced adults that holds none of the allopatric birds' IDs, and wgs_gghybrid_loci_1.csv, the hybrid-index table, whose population labels mark the allopatric comparison birds (Allo_BCCH, Allo_MOCH) apart from the Boulder birds. 2830_31820, 2830_31838 to 2830_31841 and 2130-17976 carry Boulder labels (BCCH; Hybrid for 2130-17976), and none of the 34 study birds here is in an allopatric group. 2018_47 is on the adult list but has no hybrid-index row. 2830_31838 to 2830_31841 are not on the adult list; NestlingsBanded.csv, from the same dataset, lists them as day-12 nestlings from one nest (2018-2), banded on 7 June 2018 at the study's Boulder site (BLD). Place only, no coordinates.
- **2026-12-18 · QC flag** · *decided by: human* · SAMN31432734 (10_Hybrid_2130_17976) is flagged as a black-capped x mountain chickadee hybrid; its sample type stays wild.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 33 samples (PRJNA893818): typed *wild*. Chickadees from the Boulder County, Colorado hybridization study, which the paper names this project as its data: adults caught by hand at nest boxes, banded and bled, plus allopatric black-capped chickadees from Missouri, New York and Pennsylvania. Which birds here are allopatric is not in the records. *Evidence:* [doi:10.1093/evolut/qpaf198](https://doi.org/10.1093/evolut/qpaf198); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12253993 (PRJNA545868): typed *wild*. B10K genome bird OUT-0023: a male with a Cornell University Museum of Vertebrates voucher (CUMV:Bird:55912), blood, collected in December 2014 at 42.48 N, 76.45 W (Ithaca, New York). *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMN31432734 (PRJNA893818): typed *wild*. Black-capped x mountain chickadee hybrid from the Boulder County study: its band number reads 10_Hybrid_2130_17976, and it has the strongest excess heterozygosity of the 35 samples (het_f -0.42). The paper reports one F1 detected, a bird sequenced because its phenotype suggested an F1. *Evidence:* [doi:10.1093/evolut/qpaf198](https://doi.org/10.1093/evolut/qpaf198); `sample_qc/biosamples.tsv`.
