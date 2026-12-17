# acrTri · *Acridotheres tristis* — sample QC

84 samples in `sample_sheet.csv`; reference assembly bAcrTri1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **82** of 84 |
| Fail: QC problem | 1 |
| Fail: duplicate | 1 |
| QC pass, *wild* | 82 |
| Coordinates / place recorded | 83 / 84 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN32935147 | AcTrisAU | missingness high for its depth (f_miss 0.23 at 68.1×) | 1 of 2 | 68.1 | 0.233 | 99.0 |

## Duplicates (1)

KING ≥ 0.49, or KING > 0.354 with name-match evidence or judged a duplicate on review (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN43980037 (J775) | SAMN43980036 (J774) | 0.479 | duplicate on review; see the decision log |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`bAcrTri1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN32935147 | fail | review: called the reference-genome individual |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 82 | PRJNA1054049 | Mynas from the native range (India) and from invasive populations (Fiji, South Africa, Australia, New Zealand), resequenced from the population-genomic sample sets. The 1975–1983 samples (India, Fiji, South Africa) are Royal Ontario Museum tissues; the Australian birds were sampled in 2014–2015; the New Zealand birds (2017–2020) were euthanized in myna control programmes. Invasive-range birds are free-living. | BioSample; paper: DNA Research 2024, [doi:10.1093/dnares/dsae005](https://doi.org/10.1093/dnares/dsae005); paper: Heredity 2023, [doi:10.1038/s41437-023-00621-w](https://doi.org/10.1038/s41437-023-00621-w); paper: Molecular Ecology 2025, [doi:10.1111/mec.17607](https://doi.org/10.1111/mec.17607) |
| wild | 1 | PRJNA830721 | A tissue sample (CM_2) collected in Assam, India, in the native range, on 1 October 2020, recorded from a forest biome. The project links no paper; a myna collected in its native range is taken to be wild. | BioSample; BioProject |
| wild | 1 | PRJNA928557 | The genome-assembly individual AcTrisAU: a male collected at Newcastle, Australia, on 15 July 2014 (Australian Museum O.76569), from the invasive population; its record says wild caught (its collection date, 2000-01-01, differs from the paper). | BioSample; paper: DNA Research 2024, [doi:10.1093/dnares/dsae005](https://doi.org/10.1093/dnares/dsae005) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1054049 | 82 | lat_lon (82) | geo_loc_name (82) | India (17); New Zealand (10); South Africa: South Africa (8); New Zealand: Napier (7); +8 more |
| PRJNA830721 | 1 | none (1) | geo_loc_name (1) | India: Assam (1) |
| PRJNA928557 | 1 | lat_lon (1) | geo_loc_name (1) | Australia: Newcastle (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN27737813 | pass | possibly admixed between populations; low depth (11.4×) |
| SAMN43980060 | pass | excess heterozygosity (het_f -0.14) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-11 (review tool 0.2.0a1); reviewer 2 finished 2026-12-11 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-11-11 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `081d1b9`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-16 · duplicates** · *decided by: human* · SAMN43980036 and SAMN43980037 (J774 and J775, KING 0.479, just under the 0.49 cutoff) are duplicates although their names differ. Both records are Cairns birds collected in 2014–2015 and submitted together; their recorded coordinates lie about 10 km apart. KING in this species shows no widespread elevated relatedness: the next-highest pair of passing samples is at 0.132, and 3,396 of 3,403 such pairs are below 0.044. The pair is taken to be one bird under two names; the deeper sample passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/biosamples.tsv` (names, places, coordinates).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 82 samples (PRJNA1054049): typed *wild*. Mynas from the native range (India) and from invasive populations (Fiji, South Africa, Australia, New Zealand), resequenced from the population-genomic sample sets. The 1975–1983 samples (India, Fiji, South Africa) are Royal Ontario Museum tissues; the Australian birds were sampled in 2014–2015; the New Zealand birds (2017–2020) were euthanized in myna control programmes. Invasive-range birds are free-living. *Evidence:* [doi:10.1093/dnares/dsae005](https://doi.org/10.1093/dnares/dsae005); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: human* · SAMN27737813 (PRJNA830721): typed *wild*. A tissue sample (CM_2) collected in Assam, India, in the native range, on 1 October 2020, recorded from a forest biome. The project links no paper; a myna collected in its native range is taken to be wild. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN32935147 (PRJNA928557): typed *wild*. The genome-assembly individual AcTrisAU: a male collected at Newcastle, Australia, on 15 July 2014 (Australian Museum O.76569), from the invasive population; its record says wild caught (its collection date, 2000-01-01, differs from the paper). *Evidence:* [doi:10.1093/dnares/dsae005](https://doi.org/10.1093/dnares/dsae005); `sample_qc/biosamples.tsv`.
