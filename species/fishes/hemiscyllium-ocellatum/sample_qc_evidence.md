# hemOce · *Hemiscyllium ocellatum* — sample QC

12 samples in `sample_sheet.csv`; reference assembly sHemOce1.pat.X.cur..

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **12** of 12 |
| QC pass, *wild* | 12 |
| Coordinates / place recorded | 10 / 12 |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN22550098 | sHemOce1 | sHemOce1_10X_2, sHemOce1_10X_5, sHemOce1_10X_6, sHemOce1_10X_8 | pass |

### Genome samples (1)

Records that carry the reference individual's ToLID (`sHemOce1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN22550098 | pass | LibraryName: sHemOce1_10X_2; LibraryName: sHemOce1_10X_5; and 5 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 10 | PRJNA900175, PRJNA1008657 | Ten offspring of that pair, from eggs laid in captivity after the pair had been kept apart for about 10 months: the VGP reference sHemOce1 and nine siblings (ind1722-ind2046) sampled on 2019-01-02. Offspring of wild-caught parents are typed wild. | BioSample; paper: Nature Communications 2023, [doi:10.1038/s41467-023-42238-x](https://doi.org/10.1038/s41467-023-42238-x) |
| wild | 2 | PRJNA900175 | The breeding pair of the 2023 mutation-rate pedigree, sHemOce2 (female) and sHemOce3 (male), sampled for blood in 2019. Per the paper, the captive broodstock at Monash University's Aquacore facility was bought as mature adults from Cairns Marine, which collected wild epaulette sharks from waters around Cairns, Queensland. | BioSample; paper: Nature Communications 2023, [doi:10.1038/s41467-023-42238-x](https://doi.org/10.1038/s41467-023-42238-x) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA900175 | 11 | lat_lon (9); none (2) | geo_loc_name (9); paper (decision log) (2) | Australia (9); Australia: Queensland, waters around Cairns (2) |
| PRJNA1008657 | 1 | lat_lon (1) | geo_loc_name (1) | Australia: Clayton, Melbourne, Victoria (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-23 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `c649a5c`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · The two wild-caught parents, sHemOce2 and sHemOce3, take the collection area the 2023 paper gives for its broodstock: waters around Cairns, Queensland, where Cairns Marine caught them. Their BioSample records give only "Australia". The ten offspring keep their recorded place, Monash University, Clayton. *Evidence:* Nature Communications 2023, [doi:10.1038/s41467-023-42238-x](https://doi.org/10.1038/s41467-023-42238-x), Methods.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 10 samples (PRJNA900175, PRJNA1008657): typed *wild*. Ten offspring of that pair, from eggs laid in captivity after the pair had been kept apart for about 10 months: the VGP reference sHemOce1 and nine siblings (ind1722-ind2046) sampled on 2019-01-02. Offspring of wild-caught parents are typed wild. *Evidence:* [doi:10.1038/s41467-023-42238-x](https://doi.org/10.1038/s41467-023-42238-x); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN36403480, SAMN36403481 (PRJNA900175): typed *wild*. The breeding pair of the 2023 mutation-rate pedigree, sHemOce2 (female) and sHemOce3 (male), sampled for blood in 2019. Per the paper, the captive broodstock at Monash University's Aquacore facility was bought as mature adults from Cairns Marine, which collected wild epaulette sharks from waters around Cairns, Queensland. *Evidence:* [doi:10.1038/s41467-023-42238-x](https://doi.org/10.1038/s41467-023-42238-x); `sample_qc/biosamples.tsv`.
