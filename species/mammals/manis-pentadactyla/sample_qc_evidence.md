# manPen · *Manis pentadactyla* — sample QC

60 samples in `sample_sheet.csv`; reference assembly mManPen7.hap1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **57** of 60 |
| Fail: duplicate | 3 |
| QC pass, *wild* | 56 |
| QC pass, *unknown* | 1 |
| Coordinates / place recorded | 28 / 36 |

## Duplicates (3)

KING ≥ 0.49, or KING > 0.354 with name-match evidence or judged a duplicate on review (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN04155648 (zh01) | SAMN11464727 (MP11) | 0.490 | duplicate on review; see the decision log |
| SAMN11464726 (MP10) | SAMN11464725 (MP09) | 0.477 | duplicate on review; see the decision log |
| SAMN43044518 (MPP11) | SAMN43044519 (MPP12) | 0.445 | duplicate on review; see the decision log |

## Data types and genome samples

### Genome samples (2)

Records that carry the reference individual's ToLID (`mManPen7`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN04155648 | fail | review: called the reference-genome individual |
| SAMN11464812 | pass | review: called the reference-genome individual |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 33 | PRJNA1144830 | Muscle from 33 Taiwan pangolins (2001-2020). The 2025 study's Table S1 gives each one's sampling area across the island and most of their coordinates, and the paper analyses them as Taiwan's Northern and non-Northern populations. It does not say how the animals were obtained. | BioSample; paper: Sci China Life Sci 2025, [doi:10.1007/s11427-024-2904-6](https://doi.org/10.1007/s11427-024-2904-6) (Table S1) |
| wild | 21 | PRJNA529540 | Chinese pangolins of the 2020 study, collected between 1990 and 2017 by the Germplasm Bank of Wild Species (CAS), the Guangzhou Wildlife Rescue Center and the Nujiang Forest Public Security Bureau. The paper says some were sampled in Yunnan and the rest came from seizures of illegal wildlife trade with unknown sampling locations; its Supplementary Table 3, which says which, was not read. | BioSample; paper: Natl Sci Rev 2020, [doi:10.1093/nsr/nwaa031](https://doi.org/10.1093/nsr/nwaa031) |
| wild | 2 | PRJNA1144830 | MP95 and MP96 from the 2025 Taiwan pangolin study. Its Table S1 gives only the province (Zhejiang, 2024; Hainan, 2018) and no coordinates, and the paper does not say how they were obtained. | BioSample; paper: Sci China Life Sci 2025, [doi:10.1007/s11427-024-2904-6](https://doi.org/10.1007/s11427-024-2904-6) (Table S1) |
| wild | 1 | PRJNA20331 | The female Chinese pangolin of the 2016 pangolin genome paper, which says only that it is from Taiwan. The 2025 Taiwan study lists it as MPP34 (MP07), in the Northern population. | BioSample; paper: Genome Res 2016, [doi:10.1101/gr.203521.115](https://doi.org/10.1101/gr.203521.115); paper: Sci China Life Sci 2025, [doi:10.1007/s11427-024-2904-6](https://doi.org/10.1007/s11427-024-2904-6) (Table S2) |
| wild | 1 | PRJNA298142 | zh01, muscle collected in 2005 and recorded as Yunnan, provided by the Kunming Institute of Zoology. No paper describing the animal was found. | BioSample |
| wild | 1 | PRJNA529512, PRJNA529513 | MP20, the de novo genome individual of the 2020 study, which the paper says was confiscated in Yunnan Province. | BioSample; paper: Natl Sci Rev 2020, [doi:10.1093/nsr/nwaa031](https://doi.org/10.1093/nsr/nwaa031) |
| unknown | 1 | PRJNA1114675 | MP-LG, blood from an adult male in a genome-assembly project for both Asian pangolins. No paper describing the animal was found, and the record gives no origin. | BioProject; BioSample |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1144830 | 35 | paper (decision log) (28); none (7) | paper (decision log) (33); geo_loc_name (2) | China: Taiwan, Nantou (8); China: Taiwan, Chiayi (5); China: Taiwan, Kaohsiung (3); China: Taiwan, north of the island (3); +11 more |
| PRJNA529540 | 21 | none (21) | none (21) | – |
| PRJNA20331 | 1 | none (1) | country (1) | Taiwan (1) |
| PRJNA298142 | 1 | none (1) | none (1) | – |
| PRJNA529512, PRJNA529513 | 1 | none (1) | none (1) | – |
| PRJNA1114675 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN11464812 | pass | somewhat aberrant depth vs misssingness relationship |
| SAMN43044508 | pass | somewhat aberrant depth vs misssingness relationship |
| SAMN43044509 | pass | high missingness (f_miss 0.22); somewhat aberrant depth vs misssingness relationship |
| SAMN43044510 | pass | somewhat aberrant depth vs misssingness relationship |
| SAMN43044520 | pass | somewhat aberrant depth vs misssingness relationship |
| SAMN43044525 | pass | somewhat aberrant depth vs misssingness relationship |
| SAMN43044533 | pass | somewhat aberrant depth vs misssingness relationship |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-12-03). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-09 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `7bc6740`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · The 33 Taiwan pangolins take the sampling area and coordinates in Table S1 of the 2025 Taiwan study, matched by isolate name (MPP01-MPP33); their records give only "China: Taiwan". Five have only a part of the island and no coordinates. MPP01-MPP03 share one Kaohsiung position. *Evidence:* Sci China Life Sci 2025, [doi:10.1007/s11427-024-2904-6](https://doi.org/10.1007/s11427-024-2904-6), Table S1.
- **2026-12-17 · duplicates** · *decided by: human* · zh01 (SAMN04155648) and MP11 (SAMN11464727; KING 0.490) are duplicates. Both were collected in 2005, both are recorded from Yunnan, and both come from Kunming collections. The three pairs called here are the only pairs above KING 0.078 in the species. The deeper sample, MP11 (33.7x against 21.6x), passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/qc_report.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · duplicates** · *decided by: human* · MP09 (SAMN11464725) and MP10 (SAMN11464726; KING 0.477) are duplicates. Both are from the 2020 study and both were collected in 2017. The deeper sample, MP09 (34.4x against 32.3x), passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/qc_report.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · duplicates** · *decided by: human* · MPP11 (SAMN43044518) and MPP12 (SAMN43044519; KING 0.445) are duplicates. Both are males collected on 2011-05-18, and Table S1 of the 2025 Taiwan study gives them the same Chiayi coordinates. The deeper sample, MPP12 (10.0x against 9.7x), passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/qc_report.tsv`; `sample_qc/biosamples.tsv`; paper ([doi:10.1007/s11427-024-2904-6](https://doi.org/10.1007/s11427-024-2904-6)), Table S1.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 33 samples (PRJNA1144830): typed *wild*. Muscle from 33 Taiwan pangolins (2001-2020). The 2025 study's Table S1 gives each one's sampling area across the island and most of their coordinates, and the paper analyses them as Taiwan's Northern and non-Northern populations. It does not say how the animals were obtained. *Evidence:* [doi:10.1007/s11427-024-2904-6](https://doi.org/10.1007/s11427-024-2904-6); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: human* · 21 samples (PRJNA529540): typed *wild*. Chinese pangolins of the 2020 study, collected between 1990 and 2017 by the Germplasm Bank of Wild Species (CAS), the Guangzhou Wildlife Rescue Center and the Nujiang Forest Public Security Bureau. The paper says some were sampled in Yunnan and the rest came from seizures of illegal wildlife trade with unknown sampling locations; its Supplementary Table 3, which says which, was not read. *Evidence:* [doi:10.1093/nsr/nwaa031](https://doi.org/10.1093/nsr/nwaa031); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: human* · SAMN43044541, SAMN43044542 (PRJNA1144830): typed *wild*. MP95 and MP96 from the 2025 Taiwan pangolin study. Its Table S1 gives only the province (Zhejiang, 2024; Hainan, 2018) and no coordinates, and the paper does not say how they were obtained. *Evidence:* [doi:10.1007/s11427-024-2904-6](https://doi.org/10.1007/s11427-024-2904-6); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: human* · SAMN01943338 (PRJNA20331): typed *wild*. The female Chinese pangolin of the 2016 pangolin genome paper, which says only that it is from Taiwan. The 2025 Taiwan study lists it as MPP34 (MP07), in the Northern population. *Evidence:* [doi:10.1101/gr.203521.115](https://doi.org/10.1101/gr.203521.115); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: human* · SAMN04155648 (PRJNA298142): typed *wild*. zh01, muscle collected in 2005 and recorded as Yunnan, provided by the Kunming Institute of Zoology. No paper describing the animal was found. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: human* · SAMN11464812 (PRJNA529512, PRJNA529513): typed *wild*. MP20, the de novo genome individual of the 2020 study, which the paper says was confiscated in Yunnan Province. *Evidence:* [doi:10.1093/nsr/nwaa031](https://doi.org/10.1093/nsr/nwaa031); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN41491307 (PRJNA1114675): typed *unknown*. MP-LG, blood from an adult male in a genome-assembly project for both Asian pangolins. No paper describing the animal was found, and the record gives no origin. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
