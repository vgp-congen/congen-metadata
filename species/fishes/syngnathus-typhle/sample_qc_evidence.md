# synTyp · *Syngnathus typhle* — sample QC

26 samples in `sample_sheet.csv`; reference assembly SynTyp1_v1.hap1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **26** of 26 |
| QC pass, *wild* | 26 |
| Coordinates / place recorded | 2 / 25 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 24 | PRJEB48726 | Broadnosed pipefish caught by beach seine in eelgrass habitat along the Norwegian coast (Skagerrak and west coast), 2018–2019. The paper's data statement names this project; records give the locality and habitat (seagrass meadow). | BioProject; BioSample; paper: Molecular Ecology 2022, [doi:10.1111/mec.16415](https://doi.org/10.1111/mec.16415) |
| wild | 1 | PRJEB32126 | Genome fish for the broadnosed pipefish assembly, caught with hand nets near shore at Strande, Baltic Sea, Germany, on 2013-06-16 (SI Appendix Table S1; the record gives the same date). | BioProject; BioSample; paper: PNAS 2020, [doi:10.1073/pnas.1916251117](https://doi.org/10.1073/pnas.1916251117) (SI Appendix Table S1) |
| wild | 1 | PRJNA607895 | Danish museum specimen (record: ZMUC P2395517, collected 2017 by an ichthyologist, with coordinates in the Øresund), deposited by the University of Copenhagen for mitogenome references; no paper. | BioProject; BioSample |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB48726 | 24 | none (24) | paper (decision log) (24) | Norway: Stavanger (4); Norway: Lillesand (4); Norway: Ålesund (4); Norway: Egersund (3); +4 more |
| PRJEB32126 | 1 | paper (decision log) (1) | paper (decision log) (1) | Germany: Strande, Baltic Sea (1) |
| PRJNA607895 | 1 | lat_lon (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-22 (review tool 0.2.0a1); reviewer 2 finished 2026-12-10 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-10 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `5466d14`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · Place names for the 24 Norwegian fish (PRJEB48726) come from each record's description field, which gives the sampling locality (Sogne and Alesund written as Søgne and Ålesund, as in the paper). The paper's Table 1 lists the same localities; Manger is not in the table and lies in the Bergen area, where the paper sampled. No coordinates are given per fish. *Evidence:* `sample_qc/biosamples.tsv` (description); Molecular Ecology 2022 Table 1 ([doi:10.1111/mec.16415](https://doi.org/10.1111/mec.16415)).
- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · The genome fish (SAMEA5563360, PRJEB32126) has no coordinates in its record. SI Appendix Table S1 of the PNAS 2020 genome paper gives its sampling site as Strande, Baltic Sea, Germany, 54°25'54"N 10°10'15"E, on 16.06.13, the collection date in the record. *Evidence:* `sample_qc/biosamples.tsv` (collection date); PNAS 2020 SI Appendix Table S1 ([doi:10.1073/pnas.1916251117](https://doi.org/10.1073/pnas.1916251117)).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 24 samples (PRJEB48726): typed *wild*. Broadnosed pipefish caught by beach seine in eelgrass habitat along the Norwegian coast (Skagerrak and west coast), 2018–2019. The paper's data statement names this project; records give the locality and habitat (seagrass meadow). *Evidence:* [doi:10.1111/mec.16415](https://doi.org/10.1111/mec.16415); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA5563360 (PRJEB32126): typed *wild*. Genome fish for the broadnosed pipefish assembly, caught with hand nets near shore at Strande, Baltic Sea, Germany, on 2013-06-16 (SI Appendix Table S1; the record gives the same date). *Evidence:* [doi:10.1073/pnas.1916251117](https://doi.org/10.1073/pnas.1916251117); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN14333275 (PRJNA607895): typed *wild*. Danish museum specimen (record: ZMUC P2395517, collected 2017 by an ichthyologist, with coordinates in the Øresund), deposited by the University of Copenhagen for mitogenome references; no paper. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
