# tetUro · *Tetrao urogallus* — sample QC

15 samples in `sample_sheet.csv`; reference assembly bTetUro1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **15** of 15 |
| QC pass, *wild* | 13 |
| QC pass, *captive breeding* | 2 |
| Coordinates / place recorded | 15 / 15 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 13 | PRJEB58761 | Adult capercaillie from the Tree of Life population project; records give natural habitats (old pine or spruce forest, pine forest), coordinates and regional collectors in Bulgaria, Austria, Slovakia and Sweden. | BioProject; BioSample |
| captive breeding | 2 | PRJEB58761 | Two juveniles whose records give the habitat as "hatching station" and the relationship as "Halfsibling?". Both carry the same coordinates, at Morávka, Czechia (the country field says Slovakia), about 3.5 km from the Lesy ČR capercaillie rearing station at Řepčonka, Krásná (OpenStreetMap). Czech news reports describe it as a captive-breeding and release station in the Beskydy, running since 2017, with a breeding flock imported from Poland and birds exchanged with breeders in Austria, Poland and France. | BioSample; OpenStreetMap; [polar.cz](https://polar.cz/porady/overwrite-docx/28309); [ČT24](https://ct24.ceskatelevize.cz/regiony/2607080-lesnici-vypustili-16-tetrevu-chteji-obnovit-jejich-zdecimovanou-populaci-v-beskydech) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB58761 | 15 | geographic location (latitude/longitude) (15) | geographic location (country, region) (15) | Bulgaria: Rhodope (5); Austria: Alps / Styria (5); Slovakia: Western Carpathians (4); Sweden: Våle (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-22 (review tool 0.2.0a1); reviewer 2 finished 2026-11-25 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `8f83b97`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 13 samples (PRJEB58761): typed *wild*. Adult capercaillie from the Tree of Life population project; records give natural habitats (old pine or spruce forest, pine forest), coordinates and regional collectors in Bulgaria, Austria, Slovakia and Sweden. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMEA111437131, SAMEA111437141 (PRJEB58761): typed *captive breeding*. Two juveniles whose records give the habitat as "hatching station" and the relationship as "Halfsibling?". Both carry the same coordinates, at Morávka, Czechia (the country field says Slovakia), about 3.5 km from the Lesy ČR capercaillie rearing station at Řepčonka, Krásná (OpenStreetMap). Czech news reports describe it as a captive-breeding and release station in the Beskydy, running since 2017, with a breeding flock imported from Poland and birds exchanged with breeders in Austria, Poland and France. *Evidence:* `sample_qc/biosamples.tsv`.
