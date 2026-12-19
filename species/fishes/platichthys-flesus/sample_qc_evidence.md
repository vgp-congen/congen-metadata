# plaFle · *Platichthys flesus* — sample QC

53 samples in `sample_sheet.csv`; reference assembly fPlaFle2.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **53** of 53 |
| QC pass, *wild* | 52 |
| QC pass, *wild (possible)* | 1 |
| Coordinates / place recorded | 52 / 52 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 52 | PRJEB88594 | Flounders caught in Lake Pulmanki (Finnish Lapland), the Tanafjord and Varangerfjord (Norway), the Kattegat (Sweden) and at Figueira da Foz (Portugal), 2009–2018. These are the wild-caught flounders of the 2026 Evolution paper on Lake Pulmanki: the sample names carry the paper's site codes, and its sampling table gives the same sites and dates. | BioSample; paper: Evolution 2026, [doi:10.1093/evolut/qpag165](https://doi.org/10.1093/evolut/qpag165) |
| wild (possible) | 1 | PRJNA902967 | Fin clip (ENV1825) sequenced by the University of Lisbon for a reference database of fish genomes for eDNA work on Portuguese rivers; its assembly (GCA_029874915.1) is a reference genome in the 2025 eDNA metagenomics paper, which lists the species as native to the Ave basin it sampled. Neither the record nor the paper says where the fish came from. | BioProject; BioSample; paper: Molecular Ecology Resources 2025, [doi:10.1111/1755-0998.14105](https://doi.org/10.1111/1755-0998.14105) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB88594 | 52 | paper sampling table (decision log) (52) | geographic location (country, region) (52) | Finland: Lapland, Lake Pulmanki (16); Sweden: North Sea, Kattegat (12); Norway: Barents Sea, Tanafjord (10); Portugal: North Atlantic Ocean, Figueira Foz (10); +1 more |
| PRJNA902967 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA118444163 | pass | low depth (8.8×) |
| SAMEA118444168 | pass | low depth (9.9×) |
| SAMEA118444169 | pass | low depth (8.6×) |
| SAMEA118444170 | pass | low depth (8.2×) |
| SAMEA118444171 | pass | low depth (9.8×) |
| SAMEA118444172 | pass | low depth (8.5×) |
| SAMEA118444173 | pass | low depth (9.2×) |
| SAMEA118444174 | pass | low depth (8.5×) |
| SAMEA118444175 | pass | low depth (8.1×) |
| SAMEA118444177 | pass | low depth (9.7×) |
| SAMEA118444178 | pass | low depth (8.9×) |
| SAMEA118444179 | pass | low depth (9.8×) |
| SAMEA118444184 | pass | low depth (9.6×) |
| SAMEA118444185 | pass | low depth (9.1×) |
| SAMEA118444189 | pass | low depth (9.7×) |
| SAMEA118444202 | pass | low depth (9.5×) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-10 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `3fbcf8c`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: human* · Coordinates for the 52 PRJEB88594 flounders come from the sampling table of the 2026 Evolution paper, matched by the site code that begins each sample name: Varangerfjord (NES, 70.1464 N, 28.8992 E), Tanafjord (TAN, 70.5056 N, 28.4525 E), Lake Pulmanki (PUL, 69.9698 N, 28.0151 E), Kattegat (KAT, 57.2515 N, 12.1109 E) and Figueira da Foz (POR, 40.1482 N, 8.8744 W). The records give a place but no coordinates. The table's collection dates match the records, and so do its sample counts except Lake Pulmanki: 18 genomic samples in the table, 16 in this dataset. *Evidence:* `sample_qc/biosamples.tsv` (name, geographic location); Ferreira-Araújo et al. 2026, Evolution, [doi:10.1093/evolut/qpag165](https://doi.org/10.1093/evolut/qpag165) (sampling table).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 52 samples (PRJEB88594): typed *wild*. Flounders caught in Lake Pulmanki (Finnish Lapland), the Tanafjord and Varangerfjord (Norway), the Kattegat (Sweden) and at Figueira da Foz (Portugal), 2009–2018. These are the wild-caught flounders of the 2026 Evolution paper on Lake Pulmanki: the sample names carry the paper's site codes, and its sampling table gives the same sites and dates. *Evidence:* [doi:10.1093/evolut/qpag165](https://doi.org/10.1093/evolut/qpag165); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN31781931 (PRJNA902967): typed *wild (possible)*. Fin clip (ENV1825) sequenced by the University of Lisbon for a reference database of fish genomes for eDNA work on Portuguese rivers; its assembly (GCA_029874915.1) is a reference genome in the 2025 eDNA metagenomics paper, which lists the species as native to the Ave basin it sampled. Neither the record nor the paper says where the fish came from. *Evidence:* [doi:10.1111/1755-0998.14105](https://doi.org/10.1111/1755-0998.14105); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
