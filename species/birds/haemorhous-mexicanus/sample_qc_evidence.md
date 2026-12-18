# haeMex · *Haemorhous mexicanus* — sample QC

32 samples in `sample_sheet.csv`; reference assembly bHaeMex1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **32** of 32 |
| QC pass, *wild* | 32 |
| Coordinates / place recorded | 20 / 32 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 24 | PRJNA1077913 | Blood from house finches caught in mist nets, banded and released, for the 2024 comparative study of island and mainland birds: 12 from Guadalupe Island (Mexico), 10 from mainland California and 2 from Sierra Juarez (Baja California). | BioSample; paper: BMC Ecology and Evolution 2024, [doi:10.1186/s12862-024-02320-4](https://doi.org/10.1186/s12862-024-02320-4) |
| wild | 7 | PRJNA1101522 | Seven Museum of Comparative Zoology specimens (MCZ numbers between 364426 and 364440) collected in Texas in 2017, sequenced to genotype a chromosome-1 inversion for the 2024 house finch pangenome study. The records give coordinates. | BioSample; paper: PNAS 2024, [doi:10.1073/pnas.2409943121](https://doi.org/10.1073/pnas.2409943121) |
| wild | 1 | PRJNA1101522 | Museum of Comparative Zoology specimen MA_358_H (MCZ 365358), collected in 2018 in Cambridge, Massachusetts. Per the 2024 pangenome paper, house finches are native to the western US and were introduced to the eastern US by humans around 1940. A free-living bird of that population, typed wild. | BioSample; paper: PNAS 2024, [doi:10.1073/pnas.2409943121](https://doi.org/10.1073/pnas.2409943121) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1077913 | 24 | none (12); lat_lon (12) | geo_loc_name (24) | Mexico: Guadalupe island (12); USA: California (10); Mexico: Baja California, Sierra Juarez (2) |
| PRJNA1101522 | 8 | lat_lon (8) | geo_loc_name (8) | USA: Texas (7); USA: Massachusetts (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (3 finished): reviewer 1 finished 2026-12-03 (review tool 0.2.0a1); reviewer 2 finished 2026-12-10 (review tool 0.2.0a1); reviewer 3 finished 2026-12-15 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `cc6db10`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 24 samples (PRJNA1077913): typed *wild*. Blood from house finches caught in mist nets, banded and released, for the 2024 comparative study of island and mainland birds: 12 from Guadalupe Island (Mexico), 10 from mainland California and 2 from Sierra Juarez (Baja California). *Evidence:* [doi:10.1186/s12862-024-02320-4](https://doi.org/10.1186/s12862-024-02320-4); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 7 samples (PRJNA1101522): typed *wild*. Seven Museum of Comparative Zoology specimens (MCZ numbers between 364426 and 364440) collected in Texas in 2017, sequenced to genotype a chromosome-1 inversion for the 2024 house finch pangenome study. The records give coordinates. *Evidence:* [doi:10.1073/pnas.2409943121](https://doi.org/10.1073/pnas.2409943121); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: human* · SAMN41115030 (PRJNA1101522): typed *wild*. Museum of Comparative Zoology specimen MA_358_H (MCZ 365358), collected in 2018 in Cambridge, Massachusetts. Per the 2024 pangenome paper, house finches are native to the western US and were introduced to the eastern US by humans around 1940. A free-living bird of that population, typed wild. *Evidence:* [doi:10.1073/pnas.2409943121](https://doi.org/10.1073/pnas.2409943121); `sample_qc/biosamples.tsv`.
