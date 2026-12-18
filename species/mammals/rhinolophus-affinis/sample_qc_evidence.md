# rhiAff · *Rhinolophus affinis* — sample QC

24 samples in `sample_sheet.csv`; reference assembly ASM4372806v1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **22** of 24 |
| Fail: duplicate | 2 |
| QC pass, *wild* | 22 |
| Coordinates / place recorded | 1 / 8 |

## Duplicates (2)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN41257755 (Rhinolophus_affinis-S4) | SAMN19821493 (190116) | 0.498 | kinship ≥ 0.49 |
| SAMN41257756 (Rhinolophus_affinis-S5) | SAMN19821494 (190117) | 0.498 | kinship ≥ 0.49 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 22 | PRJNA993631 | Genome and population study that names this project as its data. The genome bat was an adult male caught by mist net in a cave in Yunnan; the 21 resequenced bats were sampled by wing-membrane biopsy from three wild subspecies (12 himalayanus, 4 macrurus, 5 hainanus). | BioProject; BioSample; paper: Zoological Research 2024, [doi:10.24272/j.issn.2095-8137.2024.027](https://doi.org/10.24272/j.issn.2095-8137.2024.027) |
| wild | 2 | PRJNA740148 | Mitonuclear study that names this project as one of its data sets: 10 adult male R. a. himalayanus caught in one cave in Anhui province in 2019, two of which (Him-16, Him-17) were used for whole-genome resequencing. | BioProject; BioSample; paper: Frontiers in Zoology 2021, [doi:10.1186/s12983-021-00424-x](https://doi.org/10.1186/s12983-021-00424-x) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA993631 | 22 | genome paper (decision log) (1); none (21) | genome paper (decision log) (1); none (16); subspecies, Table S1 (decision log) (5) | China: Hainan (5); China: Yunnan province (1) |
| PRJNA740148 | 2 | none (2) | mitonuclear paper (decision log) (2) | China: Anhui province (2) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-10 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `d7588b6`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · The genome bat's record gives only China: Yunnan province; the genome paper gives its capture cave at N25 03 16.7, E103 22 52.5. The two PRJNA740148 records give no location; the mitonuclear paper says all its bats came from one cave in Anhui province. The genome paper's Table S1 lists the 21 resequenced bats by field name and subspecies but gives no sites.
- **2026-12-18 · location** · *decided by: human* · Table S1 of the genome paper lists S6-S10 (field names 190504, 190505, 190506, 54zhongjuji, 57zhongju) as R. a. hainanus, which both papers describe as the island subspecies of Hainan. These five get China: Hainan. The other resequenced bats' field names do not establish a site, so they stay blank.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 22 samples (PRJNA993631): typed *wild*. Genome and population study that names this project as its data. The genome bat was an adult male caught by mist net in a cave in Yunnan; the 21 resequenced bats were sampled by wing-membrane biopsy from three wild subspecies (12 himalayanus, 4 macrurus, 5 hainanus). *Evidence:* [doi:10.24272/j.issn.2095-8137.2024.027](https://doi.org/10.24272/j.issn.2095-8137.2024.027); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN19821493, SAMN19821494 (PRJNA740148): typed *wild*. Mitonuclear study that names this project as one of its data sets: 10 adult male R. a. himalayanus caught in one cave in Anhui province in 2019, two of which (Him-16, Him-17) were used for whole-genome resequencing. *Evidence:* [doi:10.1186/s12983-021-00424-x](https://doi.org/10.1186/s12983-021-00424-x); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
