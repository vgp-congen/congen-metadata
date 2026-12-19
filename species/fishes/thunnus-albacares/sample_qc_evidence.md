# thuAlb · *Thunnus albacares* — sample QC

11 samples in `sample_sheet.csv`; reference assembly fThuAlb1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **10** of 11 |
| Fail: duplicate | 1 |
| QC pass, *wild* | 10 |
| Coordinates / place recorded | 1 / 11 |

## Duplicates (1)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN36466074 (YFTg_2) | SAMN36466073 (YFTg_1) | 0.484 | shared ID "yftg" (YFTg_2 / YFTg_1) |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`fThuAlb1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMEA8654761 | pass | tolid: fThuAlb1 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 8 | PRJEB14402 | Yellowfin tuna sampled at eight localities across the species' range (USA, Cabo Verde, Ivory Coast, South Africa, Oman, Indonesia, Japan, El Salvador) for a global population study; the paper's data statement names this project. The paper does not use the words wild-caught. | BioProject; paper: Genome Biology and Evolution 2017, [doi:10.1093/gbe/evx067](https://doi.org/10.1093/gbe/evx067) |
| wild | 2 | PRJNA504596 | Records give strain "Wild-caught", Gulf of Mexico, adult, with replicate labels Genome_1 and Genome_2. The paper built the draft genome and a linkage map from a controlled cross; it does not say which fish the two genome libraries came from. | BioSample; paper: Molecular Biology Reports 2024, [doi:10.1007/s11033-023-09117-6](https://doi.org/10.1007/s11033-023-09117-6) |
| wild | 1 | PRJEB45133 | Tree of Life reference genome fish: an adult collected by CSIRO in the Coral Sea in 2013, habitat "Sea". | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB14402 | 8 | none (8) | paper (decision log) (8) | Cabo Verde: Mindelo (2); Côte d'Ivoire: Abidjan (2); USA: Rhode Island (2); Japan: Sagami Bay or Okinawa (1); +1 more |
| PRJNA504596 | 2 | none (2) | geo_loc_name (2) | USA: Gulf of Mexico (2) |
| PRJEB45133 | 1 | geographic location (latitude/longitude) (1) | geographic location (country, region) (1) | Australia: Coral Sea (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA8654761 | pass | PCA outlier |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-09 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `12142bc`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · The eight PRJEB14402 records give no location. Their names carry the paper's site codes (CAP, IVO, JAP, OMA, USA), and the methods name the locality for each code; JAP covers two localities, Sagami Bay and Okinawa. Coordinates may be in the paper's supplementary table S1, which was not retrieved. *Evidence:* `sample_qc/biosamples.tsv` (name); Genome Biology and Evolution 2017 methods ([doi:10.1093/gbe/evx067](https://doi.org/10.1093/gbe/evx067)).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 8 samples (PRJEB14402): typed *wild*. Yellowfin tuna sampled at eight localities across the species' range (USA, Cabo Verde, Ivory Coast, South Africa, Oman, Indonesia, Japan, El Salvador) for a global population study; the paper's data statement names this project. The paper does not use the words wild-caught. *Evidence:* [doi:10.1093/gbe/evx067](https://doi.org/10.1093/gbe/evx067); `sample_qc/bioprojects.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN36466073, SAMN36466074 (PRJNA504596): typed *wild*. Records give strain "Wild-caught", Gulf of Mexico, adult, with replicate labels Genome_1 and Genome_2. The paper built the draft genome and a linkage map from a controlled cross; it does not say which fish the two genome libraries came from. *Evidence:* [doi:10.1007/s11033-023-09117-6](https://doi.org/10.1007/s11033-023-09117-6); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA8654761 (PRJEB45133): typed *wild*. Tree of Life reference genome fish: an adult collected by CSIRO in the Coral Sea in 2013, habitat "Sea". *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
