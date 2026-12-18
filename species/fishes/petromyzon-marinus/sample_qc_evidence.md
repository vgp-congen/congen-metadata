# petMar · *Petromyzon marinus* — sample QC

14 samples in `sample_sheet.csv`; reference assembly UKy_Petmar_22M1.pri1.0.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **9** of 14 |
| Fail: QC problem | 4 |
| Fail: duplicate | 1 |
| QC pass, *wild* | 9 |
| Coordinates / place recorded | 4 / 11 |

## QC problems (4)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN52826238 | Petromyzon_marinus_USNM:FISH:477833 | low depth (2.9×) | 2 of 2 | 2.9 | 0.364 | 99.2 |
| SAMN55037059 | Petromyzon_marinus_USNM:FISH:423959 | low depth (2.4×) | 2 of 2 | 2.4 | 0.455 | 99.8 |
| SAMN55037060 | Petromyzon_marinus_USNM:FISH:423829 | low depth (2.5×) | 2 of 2 | 2.5 | 0.414 | 99.6 |
| SAMN57239938 | Petromyzon_marinus_USNM:FISH:483638 | low depth (2.5×) | 2 of 2 | 2.5 | 0.443 | 99.8 |

## Duplicates (1)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN23067069 (Blood DNA Male7219) | SAMN44282437 (Petromyzon marinus liver DNA) | 0.475 | shared ID "male7219" (Liver DNA Male7219 / Blood DNA Male7219) |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 4 | PRJNA1024071 | Fin clips from adult sea lampreys collected in the Oir river, France, in June 2020. | BioSample |
| wild | 4 | PRJNA720393 | Smithsonian (USNM) museum vouchers with field collection records: two from NOAA trawl surveys off the US Atlantic coast (2024), two from electrofishing in Maryland tributaries of Chesapeake Bay (2012, 2013). | BioProject; BioSample |
| wild | 2 | PRJNA779416 | Blood and liver DNA from one adult male (Male7219) from the Great Lakes; the records give strain "wild". | BioSample |
| wild | 2 | PRJNA420358 | Two larvae sequenced for a study of lamprey cytidine deaminase genes; the paper says its animals were collected from different locations over several years. | BioProject; BioSample; paper: PNAS 2018, [doi:10.1073/pnas.1720871115](https://doi.org/10.1073/pnas.1720871115) |
| wild | 1 | PRJNA1024071 | Larvae from Leonardtown, Maryland. | BioSample |
| wild | 1 | PRJNA385973 | Blood DNA from an adult male (Male1.2015); the record gives strain "Wild" and ecotype Great Lakes. | BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1024071 | 5 | none (5) | geo_loc_name (5) | France: Oir river (4); USA: Leonardtown, MD (1) |
| PRJNA720393 | 4 | lat_lon (4) | geo_loc_name (4) | Atlantic Ocean: USA (2); USA: Maryland, Caroline County, Gravelly Branch, Choptank River (1); USA: Maryland, Harford County, Bush River, Otter Point Creek (1) |
| PRJNA779416 | 2 | none (2) | geo_loc_name (2) | USA: Great Lakes (2) |
| PRJNA420358 | 2 | none (2) | none (2) | – |
| PRJNA385973 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-10 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-10 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `bd76f25`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN37687925, SAMN37687927, SAMN37687929, SAMN37687931 (PRJNA1024071): typed *wild*. Fin clips from adult sea lampreys collected in the Oir river, France, in June 2020. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN52826238, SAMN55037059, SAMN55037060, SAMN57239938 (PRJNA720393): typed *wild*. Smithsonian (USNM) museum vouchers with field collection records: two from NOAA trawl surveys off the US Atlantic coast (2024), two from electrofishing in Maryland tributaries of Chesapeake Bay (2012, 2013). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN44282437, SAMN23067069 (PRJNA779416): typed *wild*. Blood and liver DNA from one adult male (Male7219) from the Great Lakes; the records give strain "wild". *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN08109816, SAMN08109817 (PRJNA420358): typed *wild*. Two larvae sequenced for a study of lamprey cytidine deaminase genes; the paper says its animals were collected from different locations over several years. *Evidence:* [doi:10.1073/pnas.1720871115](https://doi.org/10.1073/pnas.1720871115); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN37687933 (PRJNA1024071): typed *wild*. Larvae from Leonardtown, Maryland. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN06921184 (PRJNA385973): typed *wild*. Blood DNA from an adult male (Male1.2015); the record gives strain "Wild" and ecotype Great Lakes. *Evidence:* `sample_qc/biosamples.tsv`.
