# phoPhc · *Phocoena phocoena* — sample QC

70 samples in `sample_sheet.csv`; reference assembly mPhoPho1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **65** of 70 |
| Fail: QC problem | 1 |
| Fail: duplicate | 4 |
| QC pass, *wild* | 65 |
| Coordinates / place recorded | 0 / 63 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN36664763 | A2016-05698 | genotype missingness above the pipeline limit (f_miss 0.58), low depth (3.0×) | 2 of 2 | 3.0 | 0.580 | 80.2 |

## Duplicates (4)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMEA5533081 (0cbb8218-4eeb-11e9-9de7-68b59976a384) | SAMEA5533082 (0cd7326a-4eeb-11e9-9de7-68b59976a384) | 0.492 | shared ID "porpd0001d" (PORPD0001d_lo0002 / PORPD0001d_lo0001); same name apart from a trailing number (PORPD0001d_lo0002 / PORPD0001d_lo0001) |
| SAMEA5533084 (0d16388e-4eeb-11e9-9de7-68b59976a384) | SAMEA5533082 (0cd7326a-4eeb-11e9-9de7-68b59976a384) | 0.492 | shared ID "porpd0001d" (PORPD0001d_lo0004 / PORPD0001d_lo0002); same name apart from a trailing number (PORPD0001d_lo0004 / PORPD0001d_lo0002) |
| SAMEA5533085 (0d33c55c-4eeb-11e9-9de7-68b59976a384) | SAMEA5533082 (0cd7326a-4eeb-11e9-9de7-68b59976a384) | 0.491 | shared ID "porpd0001d" (PORPD0001d_lo0005 / PORPD0001d_lo0002); same name apart from a trailing number (PORPD0001d_lo0005 / PORPD0001d_lo0002) |
| SAMEA5533087 (0d7330b6-4eeb-11e9-9de7-68b59976a384) | SAMEA5533082 (0cd7326a-4eeb-11e9-9de7-68b59976a384) | 0.491 | shared ID "porpd0001d" (PORPD0001d_lo0007 / PORPD0001d_lo0002); same name apart from a trailing number (PORPD0001d_lo0007 / PORPD0001d_lo0002) |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 57 | PRJNA997110 | North Atlantic, Belt Sea and Baltic porpoises from Canada, Iceland, Norway, Spain, Denmark, Germany, Sweden, Poland and Latvia. Skin samples from bycaught or stranded porpoises; the paper says no live porpoise was targeted. | BioProject; BioSample; paper: Molecular Ecology Resources 2025, [doi:10.1111/1755-0998.13860](https://doi.org/10.1111/1755-0998.13860) |
| wild | 5 | PRJEB32375 | Colonic crypts and smooth muscle from one stranded porpoise (PORPD0001), supplied by the UK Cetacean Strandings Investigation Programme. | BioSample; paper: Nature 2022, [doi:10.1038/s41586-022-04618-z](https://doi.org/10.1038/s41586-022-04618-z), Supplementary Tables 1–2 |
| wild | 5 | PRJNA997110 | Black Sea porpoises from Turkey (records: Phocoena phocoena relicta). Skin samples from bycaught or stranded porpoises; the paper says no live porpoise was targeted. | BioProject; BioSample; paper: Molecular Ecology Resources 2025, [doi:10.1111/1755-0998.13860](https://doi.org/10.1111/1755-0998.13860) |
| wild | 1 | PRJNA399454 | Adult (isolate BS71) supplied by the Museum of Vertebrate Zoology, UC Berkeley, for a draft genome; the record gives no origin. Typed wild because harbour porpoises are almost never bred in captivity. | BioSample |
| wild | 1 | PRJNA512907 | Kidney from the NIST National Marine Mammal Tissue Bank (DNA Zoo); the record gives no origin and a placeholder collection date. Typed wild because harbour porpoises are almost never bred in captivity. | BioSample |
| wild | 1 | PRJNA997110 | Porpoise from Spain recorded with ecotype Iberia. Skin samples from bycaught or stranded porpoises; the paper says no live porpoise was targeted. The paper suggests Iberian porpoises may belong to the proposed subspecies P. p. meridionalis. | BioProject; BioSample; paper: Molecular Ecology Resources 2025, [doi:10.1111/1755-0998.13860](https://doi.org/10.1111/1755-0998.13860) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA997110 | 63 | none (63) | geo_loc_name (63) | Germany (20); Sweden (16); Turkey (5); Canada (5); +6 more |
| PRJEB32375 | 5 | none (5) | none (5) | – |
| PRJNA399454 | 1 | none (1) | none (1) | – |
| PRJNA512907 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN36664762 | pass | excess heterozygosity (het_f -0.22) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-18 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-28). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-23 (review tool 0.2.0a1); reviewer 2 finished 2026-12-02 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `52e5adb`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 57 samples (PRJNA997110): typed *wild*. North Atlantic, Belt Sea and Baltic porpoises from Canada, Iceland, Norway, Spain, Denmark, Germany, Sweden, Poland and Latvia. Skin samples from bycaught or stranded porpoises; the paper says no live porpoise was targeted. *Evidence:* [doi:10.1111/1755-0998.13860](https://doi.org/10.1111/1755-0998.13860); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJEB32375): typed *wild*. Colonic crypts and smooth muscle from one stranded porpoise (PORPD0001), supplied by the UK Cetacean Strandings Investigation Programme. *Evidence:* [doi:10.1038/s41586-022-04618-z](https://doi.org/10.1038/s41586-022-04618-z); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJNA997110): typed *wild*. Black Sea porpoises from Turkey (records: Phocoena phocoena relicta). Skin samples from bycaught or stranded porpoises; the paper says no live porpoise was targeted. *Evidence:* [doi:10.1111/1755-0998.13860](https://doi.org/10.1111/1755-0998.13860); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMN07678060 (PRJNA399454): typed *wild*. Adult (isolate BS71) supplied by the Museum of Vertebrate Zoology, UC Berkeley, for a draft genome; the record gives no origin. Typed wild because harbour porpoises are almost never bred in captivity. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMN14122076 (PRJNA512907): typed *wild*. Kidney from the NIST National Marine Mammal Tissue Bank (DNA Zoo); the record gives no origin and a placeholder collection date. Typed wild because harbour porpoises are almost never bred in captivity. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN36664786 (PRJNA997110): typed *wild*. Porpoise from Spain recorded with ecotype Iberia. Skin samples from bycaught or stranded porpoises; the paper says no live porpoise was targeted. The paper suggests Iberian porpoises may belong to the proposed subspecies P. p. meridionalis. *Evidence:* [doi:10.1111/1755-0998.13860](https://doi.org/10.1111/1755-0998.13860); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
