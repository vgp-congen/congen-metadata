# halAlb · *Haliaeetus albicilla* — sample QC

96 samples in `sample_sheet.csv`; reference assembly bHalAlb1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **82** of 96 |
| Fail: QC problem | 14 |
| QC pass, *wild* | 80 |
| QC pass, *wild (possible)* | 1 |
| QC pass, *captive, origin unknown (possible)* | 1 |
| Coordinates / place recorded | 93 / 95 |

## QC problems (14)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMEA117070495 | 95600 | low mapping rate (34%) | 2 of 2 | 9.7 | 0.212 | 34.3 |
| SAMEA117070506 | 95611 | low depth (1.5×) | 2 of 2 | 1.5 | 0.449 | 11.7 |
| SAMEA117070512 | 95617 | low mapping rate (36%) | 2 of 2 | 7.4 | 0.231 | 36.2 |
| SAMEA117070513 | 95618 | genotype missingness above the pipeline limit (f_miss 0.84), low depth (0.3×) | 2 of 2 | 0.3 | 0.836 | 2.4 |
| SAMEA117070514 | 95619 | genotype missingness above the pipeline limit (f_miss 0.96), low depth (0.1×) | 2 of 2 | 0.1 | 0.963 | 2.3 |
| SAMEA117070529 | 95634 | low depth (1.9×) | 2 of 2 | 1.9 | 0.416 | 9.5 |
| SAMEA117070534 | 95639 | low depth (4.6×) | 2 of 2 | 4.6 | 0.240 | 19.6 |
| SAMEA117070537 | 95642 | low mapping rate (43%) | 2 of 2 | 11.9 | 0.195 | 43.3 |
| SAMEA117070552 | 95657 | low mapping rate (59%) | 1 of 2 | 12.2 | 0.191 | 59.3 |
| SAMEA117070557 | 95662 | low mapping rate (47%) | 2 of 2 | 7.0 | 0.215 | 47.3 |
| SAMEA117070558 | 95663 | low mapping rate (32%) | 2 of 2 | 9.0 | 0.187 | 32.1 |
| SAMEA117070570 | 95675 | low mapping rate (67%) | 1 of 2 | 18.4 | 0.150 | 67.0 |
| SAMEA117070576 | 95681 | low mapping rate (55%) | 1 of 2 | 16.7 | 0.150 | 54.9 |
| SAMEA117070577 | 95682 | genotype missingness above the pipeline limit (f_miss 0.65), low depth (1.1×) | 2 of 2 | 1.1 | 0.653 | 5.2 |

## Duplicates (0)

### Not duplicates, on review (6 pairs)

KING above 0.354, judged not to be duplicates on review; see the decision log. Both samples pass.

| Pair | KING | Names |
|---|---|---|
| SAMEA117070546 – SAMEA117070549 | 0.410 | 95651 / 95654 |
| SAMEA117070546 – SAMEA117070565 | 0.398 | 95651 / 95670 |
| SAMEA117070546 – SAMEA117070573 | 0.412 | 95651 / 95678 |
| SAMEA117070549 – SAMEA117070565 | 0.367 | 95654 / 95670 |
| SAMEA117070549 – SAMEA117070573 | 0.380 | 95654 / 95678 |
| SAMEA117070565 – SAMEA117070573 | 0.422 | 95670 / 95678 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 93 | PRJEB57283 | Records give coordinates, habitat "Fresh water / coastal", juvenile life stage, and wildlife and monitoring bodies as collectors (Natural Research, NINA, Forestry England, NPWS, SRUC, University of Edinburgh). Isle of Wight, County Kerry and East Coast Scotland hold reintroduced populations, so a recorded place may be a release area rather than a birthplace. | BioSample |
| wild | 1 | PRJDB7806 | A free-living bird found accidentally killed in Hokkaido; DNA was extracted from cultured skin cells. | BioProject; BioSample |
| wild (possible) | 1 | PRJNA212896 | BGI genome sample; the record gives country (Greenland) and sex only. Greenland is an unlikely source of a non-wild eagle. | BioSample |
| captive, origin unknown (possible) | 1 | PRJNA431699 | Isolate recorded as "captive individual". | record |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB57283 | 93 | geographic location (latitude/longitude) (93) | geographic location (country, region) (93) | United Kingdom: East Coast Scotland (36); Norway: Stjørdal Municipality (22); United Kingdom: Isle of Wight (20); Ireland: County Kerry (8); +1 more |
| PRJDB7806 | 1 | none (1) | geo_loc_name (1) | Japan: Hokkaido (1) |
| PRJNA212896 | 1 | none (1) | country (1) | Greenland (1) |
| PRJNA431699 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA117070483 | pass | excess heterozygosity (het_f -0.15) |
| SAMEA117070484 | pass | excess heterozygosity (het_f -0.19) |
| SAMEA117070490 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA117070491 | pass | excess heterozygosity (het_f -0.20) |
| SAMEA117070519 | pass | high missingness (f_miss 0.20) |
| SAMEA117070523 | pass | high missingness (f_miss 0.21) |
| SAMEA117070560 | pass | low mapping rate (77%) |
| SAMEA117070568 | pass | high missingness (f_miss 0.20) |
| SAMN02333670 | pass | high missingness (f_miss 0.24) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-16 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-02 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `7fe5444`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-16 · duplicates** · *decided by: human* · SAMEA117070546, SAMEA117070549, SAMEA117070565 and SAMEA117070573 (95651, 95654, 95670, 95678) are not duplicates. Their pairwise KING (0.367–0.422) is in the possible-duplicate range; they were removed from the duplicate calls on review because their records give distinct ToLIDs (bHalAlb66, bHalAlb69, bHalAlb85, bHalAlb93), distinct specimen IDs and distinct collection dates (2009, 2009, 2010, 2012), and KING is generally elevated in this species. *Evidence:* `sample_qc/biosamples.tsv` (tolid, specimen_id, collection date); `sample_qc/genomeark/plink.king`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · The 93 PRJEB57283 eagles are typed *wild*. Their records give coordinates, habitat "Fresh water / coastal", life stage juvenile (84; 9 not provided), and wildlife and monitoring bodies as collectors (Natural Research, NINA, Forestry England, NPWS, SRUC, University of Edinburgh). Isle of Wight, County Kerry and East Coast Scotland hold reintroduced populations, so the place recorded may be a release area rather than where a bird hatched; nothing in the records says any bird was captive. *Evidence:* `sample_qc/biosamples.tsv` (lifestage, habitat, collecting institution, geographic location); `sample_qc/bioprojects.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMD00156790 (PRJDB7806) is typed *wild*: the record gives biotic relationship "free living", Hokkaido, 2006, and the project describes skin from accidentally killed eagles. Its DNA came from cultured skin cells, recorded in `notes`. *Evidence:* `sample_qc/bioprojects.tsv` (description); `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN08398476 (PRJNA431699) is typed *captive, origin unknown (possible)*: its isolate is recorded as "captive individual", with no place or source. *Evidence:* `sample_qc/biosamples.tsv` (isolate).
- **2026-12-16 · sample type** · *decided by: human* · SAMN02333670 (PRJNA212896, a BGI genome sample) is typed *wild (possible)*: the record gives country (Greenland) and sex only, and Greenland is an unlikely source of a non-wild eagle. *Evidence:* `sample_qc/biosamples.tsv`; `sample_qc/bioprojects.tsv`.
