# labBer · *Labrus bergylta* — sample QC

131 samples in `sample_sheet.csv`; reference assembly fLabBer1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **128** of 131 |
| Fail: non-WGS data | 1 |
| Fail: QC problem | 1 |
| Fail: duplicate | 2 |
| QC pass, *wild* | 128 |
| Coordinates / place recorded | 1 / 129 |

Some samples fail for more than one reason.

## Non-WGS data (1)

### Reduced representation (1; source: SRA fields)

SRA strategy OTHER, selection Restriction Digest, library "wrasse_div". The BioProject is a thesis that used high-throughput sequencing to develop a SNP panel; it does not name the library type.

| Sample | Name | Run library names |
|---|---|---|
| SAMEA2707596 | Wrasse_pool | wrasse_div |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMEA2707596 | Wrasse_pool | genotype missingness above the pipeline limit (f_miss 0.61) | 1 of 2 | 11.8 | 0.610 | 98.7 |

## Duplicates (2)

KING ≥ 0.49, or KING > 0.354 with name-match evidence or judged a duplicate on review (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN45926600 (065-BRK-P6) | SAMN45926601 (066-BRK-P7) | 0.411 | duplicate on review; see the decision log |
| SAMN45926654 (119-FLO-P-BG56) | SAMN45926653 (118-FLO-S-BG52) | 0.410 | duplicate on review; see the decision log |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 129 | PRJNA1197174 | Fin clips from the 2025 study of the plain and spotty colour morphs, sampled at Vigo and Barakaldo (Spain), Concarneau (France), and Flødevigen and Smøla (Norway). Per the paper, the fish were caught at these sites and killed on capture. | BioSample; paper: Molecular Ecology 2025, [doi:10.1111/mec.17732](https://doi.org/10.1111/mec.17732) |
| wild | 1 | PRJNA607895 | A Natural History Museum of Denmark specimen (ZMUC P2395577) sequenced for a mitogenome reference project; its record gives 2014 and coordinates in Køge Bay, Denmark. | BioSample |
| wild (possible) | 1 | PRJEB6999 | One barcoded, multiplexed library of 80 fish (Ardtoe, Berg, Mach and Shetland, 20 each) from a thesis on establishing captive broodstock for ballan wrasse hatcheries. The record names four places but not whether the fish were wild-caught broodstock or hatchery-bred. | BioSample; BioProject |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1197174 | 129 | none (129) | geo_loc_name (129) | Spain: Vigo (29); Norway: Flodevigen (27); France: Coastal Concarneau (26); Spain: Barakaldo (26); +1 more |
| PRJEB6999 | 1 | none (1) | none (1) | – |
| PRJNA607895 | 1 | lat_lon (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN45926582 | pass | excess heterozygosity (het_f -0.22) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-17 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-22 (review tool 0.2.0a1); reviewer 2 finished 2026-11-26 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `c5b17c9`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · duplicates** · *decided by: human* · 065-BRK-P6 (SAMN45926600) and 066-BRK-P7 (SAMN45926601; KING 0.411) are duplicates. Both are plain fish from Barakaldo, October 2015, with consecutive numbers, sequenced at 11.6x and 12.6x. They and the Flødevigen pair are the only pairs above KING 0.103 among the 129 study fish. The 2025 paper calls two Barakaldo fish likely first-degree relatives and drops one. The deeper sample passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/qc_report.tsv`; `sample_qc/biosamples.tsv`; paper ([doi:10.1111/mec.17732](https://doi.org/10.1111/mec.17732)).
- **2026-12-17 · duplicates** · *decided by: human* · 118-FLO-S-BG52 (SAMN45926653) and 119-FLO-P-BG56 (SAMN45926654; KING 0.410) are duplicates, although their records give different colour morphs (spotty, plain) and different BG numbers. Both are from Flødevigen, July 2018, sequenced at 14.7x and 10.6x. No other pair among the 129 study fish is above KING 0.103 apart from the Barakaldo pair. The deeper sample passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/qc_report.tsv`; `sample_qc/biosamples.tsv` (ecotype).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 129 samples (PRJNA1197174): typed *wild*. Fin clips from the 2025 study of the plain and spotty colour morphs, sampled at Vigo and Barakaldo (Spain), Concarneau (France), and Flødevigen and Smøla (Norway). Per the paper, the fish were caught at these sites and killed on capture. *Evidence:* [doi:10.1111/mec.17732](https://doi.org/10.1111/mec.17732); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN14333373 (PRJNA607895): typed *wild*. A Natural History Museum of Denmark specimen (ZMUC P2395577) sequenced for a mitogenome reference project; its record gives 2014 and coordinates in Køge Bay, Denmark. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA2707596 (PRJEB6999): typed *wild (possible)*. One barcoded, multiplexed library of 80 fish (Ardtoe, Berg, Mach and Shetland, 20 each) from a thesis on establishing captive broodstock for ballan wrasse hatcheries. The record names four places but not whether the fish were wild-caught broodstock or hatchery-bred. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
