# plePla · *Pleuronectes platessa* — sample QC

22 samples in `sample_sheet.csv`; reference assembly fPlePla1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **22** of 22 |
| QC pass, *wild* | 22 |
| Coordinates / place recorded | 13 / 22 |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`fPlePla1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMEA6517822 | pass | BioSample text: …me sequencing and de-novo assembly of a reference genome |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 21 | PRJEB36564 | Adult plaice in ripening or spawning condition caught on scientific surveys and by commercial fishing, from the Baltic Sea through the Kattegat to the North Sea, plus Icelandic waters as an outgroup (2015-2018). Table S1 lists each fish's site, date and whether it came from a survey or a commercial catch; its coordinates match the records, and it gives none for the Iceland fish. | BioSample; paper: Ecology and Evolution 2022, [doi:10.1002/ece3.9602](https://doi.org/10.1002/ece3.9602) |
| wild | 1 | PRJEB36560 | Reference-genome fish: a single adult female plaice from the Belt Sea (liver), caught on a scientific survey (Table S1). | BioSample; paper: Ecology and Evolution 2022, [doi:10.1002/ece3.9602](https://doi.org/10.1002/ece3.9602) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB36564 | 21 | geographic location (latitude/longitude) (12); none (9) | geographic location (21) | Iceland (9); Belt Sea (4); North Sea (4); Bornholm Basin (2); +2 more |
| PRJEB36560 | 1 | geographic location (latitude/longitude) (1) | geographic location (1) | Belt Sea (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-09 (review tool 0.2.0a1); reviewer 2 finished 2026-12-10 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-10 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `4b4d048`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 21 samples (PRJEB36564): typed *wild*. Adult plaice in ripening or spawning condition caught on scientific surveys and by commercial fishing, from the Baltic Sea through the Kattegat to the North Sea, plus Icelandic waters as an outgroup (2015-2018). Table S1 lists each fish's site, date and whether it came from a survey or a commercial catch; its coordinates match the records, and it gives none for the Iceland fish. *Evidence:* [doi:10.1002/ece3.9602](https://doi.org/10.1002/ece3.9602); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA6517822 (PRJEB36560): typed *wild*. Reference-genome fish: a single adult female plaice from the Belt Sea (liver), caught on a scientific survey (Table S1). *Evidence:* [doi:10.1002/ece3.9602](https://doi.org/10.1002/ece3.9602); `sample_qc/biosamples.tsv`.
