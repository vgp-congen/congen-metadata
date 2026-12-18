# pasDom · *Passer domesticus* — sample QC

27 samples in `sample_sheet.csv`; reference assembly bPasDom1.hap1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **27** of 27 |
| QC pass, *wild* | 27 |
| Coordinates / place recorded | 0 / 27 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 9 | PRJEB27649 | House sparrows from Sales, France (records: 'House sparrow, F/M, Sales_France'). Birds from the University of Oslo study of house sparrow commensalism, which sequenced house sparrows and the non-commensal Bactrianus sparrow, a divergent lineage of the Near East. | BioProject; BioSample; paper: Proceedings of the Royal Society B 2018, [doi:10.1098/rspb.2018.1246](https://doi.org/10.1098/rspb.2018.1246) |
| wild | 6 | PRJNA255814 | Adult males from house sparrow island populations in northern Norway, which the 2017 paper says were caught with mist nets and bled; the records themselves hold no place or date. | BioProject; paper: Science Advances 2017, [doi:10.1126/sciadv.1602996](https://doi.org/10.1126/sciadv.1602996) |
| wild | 4 | PRJEB27649 | Male Bactrianus sparrows from Chokpak, Kazakhstan. Birds from the University of Oslo study of house sparrow commensalism, which sequenced house sparrows and the non-commensal Bactrianus sparrow, a divergent lineage of the Near East. | BioProject; BioSample; paper: Proceedings of the Royal Society B 2018, [doi:10.1098/rspb.2018.1246](https://doi.org/10.1098/rspb.2018.1246) |
| wild | 3 | PRJEB27649 | Male Bactrianus sparrows from Golestan, Iran. Birds from the University of Oslo study of house sparrow commensalism, which sequenced house sparrows and the non-commensal Bactrianus sparrow, a divergent lineage of the Near East. | BioProject; BioSample; paper: Proceedings of the Royal Society B 2018, [doi:10.1098/rspb.2018.1246](https://doi.org/10.1098/rspb.2018.1246) |
| wild | 3 | PRJEB27649 | Male Bactrianus sparrows from Kardeh, Iran. Birds from the University of Oslo study of house sparrow commensalism, which sequenced house sparrows and the non-commensal Bactrianus sparrow, a divergent lineage of the Near East. | BioProject; BioSample; paper: Proceedings of the Royal Society B 2018, [doi:10.1098/rspb.2018.1246](https://doi.org/10.1098/rspb.2018.1246) |
| wild | 1 | PRJEB27649 | A male house sparrow from Oslo, Norway. Birds from the University of Oslo study of house sparrow commensalism, which sequenced house sparrows and the non-commensal Bactrianus sparrow, a divergent lineage of the Near East. | BioProject; BioSample; paper: Proceedings of the Royal Society B 2018, [doi:10.1098/rspb.2018.1246](https://doi.org/10.1098/rspb.2018.1246) |
| wild | 1 | PRJNA255814 | 8887266, the bird sequenced for the 2017 house sparrow genome assembly (not the current reference, bPasDom1): a female sampled as a fledgling in 2002 on Aldra, northern Norway, an island population monitored individual by individual since 1998. The 2017 paper chose her for her inbreeding (pedigree F 0.3125) and low heterozygosity. | BioSample; paper: Science Advances 2017, [doi:10.1126/sciadv.1602996](https://doi.org/10.1126/sciadv.1602996) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB27649 | 20 | none (20) | project (20) | France: Sales (9); Kazakhstan: Chokpak (4); Iran: Golestan (3); Iran: Kardeh (3); +1 more |
| PRJNA255814 | 7 | none (7) | geo_loc_name (1); project (6) | Norway: northern Norway island populations (6); Norway: Luroey municipality, Aldra (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN02929199 | pass | high missingness (f_miss 0.21); high duplicate rate (49%) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-16 (review tool 0.2.0a1); reviewer 2 finished 2026-11-26 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `90f4abc`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 9 samples (PRJEB27649): typed *wild*. House sparrows from Sales, France (records: 'House sparrow, F/M, Sales_France'). Birds from the University of Oslo study of house sparrow commensalism, which sequenced house sparrows and the non-commensal Bactrianus sparrow, a divergent lineage of the Near East. *Evidence:* [doi:10.1098/rspb.2018.1246](https://doi.org/10.1098/rspb.2018.1246); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 6 samples (PRJNA255814): typed *wild*. Adult males from house sparrow island populations in northern Norway, which the 2017 paper says were caught with mist nets and bled; the records themselves hold no place or date. *Evidence:* [doi:10.1126/sciadv.1602996](https://doi.org/10.1126/sciadv.1602996); `sample_qc/bioprojects.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA4785093, SAMEA4785095, SAMEA4785098, SAMEA4785101 (PRJEB27649): typed *wild*. Male Bactrianus sparrows from Chokpak, Kazakhstan. Birds from the University of Oslo study of house sparrow commensalism, which sequenced house sparrows and the non-commensal Bactrianus sparrow, a divergent lineage of the Near East. *Evidence:* [doi:10.1098/rspb.2018.1246](https://doi.org/10.1098/rspb.2018.1246); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA4785112, SAMEA4785119, SAMEA4785120 (PRJEB27649): typed *wild*. Male Bactrianus sparrows from Golestan, Iran. Birds from the University of Oslo study of house sparrow commensalism, which sequenced house sparrows and the non-commensal Bactrianus sparrow, a divergent lineage of the Near East. *Evidence:* [doi:10.1098/rspb.2018.1246](https://doi.org/10.1098/rspb.2018.1246); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA4785113, SAMEA4785114, SAMEA4785115 (PRJEB27649): typed *wild*. Male Bactrianus sparrows from Kardeh, Iran. Birds from the University of Oslo study of house sparrow commensalism, which sequenced house sparrows and the non-commensal Bactrianus sparrow, a divergent lineage of the Near East. *Evidence:* [doi:10.1098/rspb.2018.1246](https://doi.org/10.1098/rspb.2018.1246); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA4785111 (PRJEB27649): typed *wild*. A male house sparrow from Oslo, Norway. Birds from the University of Oslo study of house sparrow commensalism, which sequenced house sparrows and the non-commensal Bactrianus sparrow, a divergent lineage of the Near East. *Evidence:* [doi:10.1098/rspb.2018.1246](https://doi.org/10.1098/rspb.2018.1246); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN02929199 (PRJNA255814): typed *wild*. 8887266, the bird sequenced for the 2017 house sparrow genome assembly (not the current reference, bPasDom1): a female sampled as a fledgling in 2002 on Aldra, northern Norway, an island population monitored individual by individual since 1998. The 2017 paper chose her for her inbreeding (pedigree F 0.3125) and low heterozygosity. *Evidence:* [doi:10.1126/sciadv.1602996](https://doi.org/10.1126/sciadv.1602996); `sample_qc/biosamples.tsv`.
