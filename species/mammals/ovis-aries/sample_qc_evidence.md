# oviAri · *Ovis aries* — sample QC

26 samples in `sample_sheet.csv`; reference assembly T2T-sheep1.0.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **23** of 26 |
| Fail: non-WGS data | 1 |
| Fail: QC problem | 3 |
| QC pass, *wild* | 3 |
| QC pass, *cross/hybrid* | 1 |
| QC pass, *domesticated* | 19 |
| Coordinates / place recorded | 3 / 16 |

Some samples fail for more than one reason.

## Non-WGS data (1)

### Methylation (1; source: BioProject)

The BioProject is whole-genome bisulfite sequencing of milk samples; the run library is named "WGBS amplicon". Two papers cite it (PMC10472666, PMC11956460).

| Sample | Name | Run library names |
|---|---|---|
| SAMEA112160742 | Dmilk11C | WGBS amplicon DmC_hf_1 |

## QC problems (3)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMEA112160742 | Dmilk11C | high missingness (f_miss 0.24) | 1 of 3 | 7.7 | 0.239 | 72.3 |
| SAMN05285148 | NZCPWM100017160543 | low depth (4.0×) | 3 of 3 | 4.0 | 0.075 | 99.8 |
| SAMN06909321 | Ovis musimon | genotype missingness above the pipeline limit (f_miss 0.60) | 3 of 3 | 20.3 | 0.595 | 99.2 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 3 | PRJNA764308 | European mouflon MUF1, MUF2-1 and MUF3-1, strain recorded as 'Wild sheep'. The 2021 paper's Supplementary Data 1 places all three at one site in Finland, collected through Natural Resources Institute Finland, with category 'Wild type'. The paper describes continental European mouflon as reintroduced from Corsica. The project records every sample, wild snow, Dall and bighorn sheep included, as 12 months old and blood, so those values say nothing about these animals. | BioSample; paper: Communications Biology 2021, [doi:10.1038/s42003-021-02817-4](https://doi.org/10.1038/s42003-021-02817-4), Supplementary Data 1 |
| cross/hybrid | 1 | PRJNA835294 | X-471, a 2-month-old male in a China Agricultural University project on hybrids of Marco Polo sheep (argali) and Tibetan sheep; strain recorded as Tibetan sheep. | BioProject; BioSample |
| domesticated | 3 | PRJEB30931 | Sheep resequenced at the University of Bern for congenital traits; records give Valais Blacknose, North Country Cheviot and a Charolais x (Lleyn x Romney) cross. | BioProject; BioSample |
| domesticated | 2 | PRJNA509694 | New Zealand sheep breeds (Coopworth and a composite) from AgResearch's breed sequencing project. | BioProject; BioSample |
| domesticated | 2 | PRJNA523711 | Indigenous African sheep breeds from Cameroon and Ethiopia in the SheepGenomesDB African sheep project; records give breed codes. | BioProject; BioSample |
| domesticated | 2 | PRJNA647051 | Hu sheep, 6-month-old males, from Gansu Agricultural University. | BioSample |
| domesticated | 2 | PRJNA802268 | Yunnan sheep from Lanping (Nujiang) and Shangri-la, in a project resequencing 150 Yunnan sheep. | BioProject; BioSample |
| domesticated | 2 | PRJNA1159114 | Fat-tailed breeds Kharadi (Iraq) and Red Karaman (Turkey), in a project on the history of fat-tailed sheep. | BioProject; BioSample |
| domesticated | 2 | PRJNA1177205 | Duolang sheep, 3-year-old ewes from Xinjiang, in a project on multiple pregnancies. | BioProject; BioSample |
| domesticated | 1 | PRJEB56589 | Milk from an Assaf ewe in a feeding trial (bisulfite sequencing). | BioProject; BioSample |
| domesticated | 1 | PRJNA325682 | Border Leicester ram (semen) from the Australian Sheep CRC sequence collection. | BioProject; BioSample |
| domesticated | 1 | PRJNA784366 | Suffolk ewe SFK1, the individual behind the Suffolk reference assembly used in the ovine pangenome project. | BioProject; BioSample |
| domesticated | 1 | PRJNA827983 | Inner Mongolian sheep (the project covers Chahar, Ujimqin and Xiqi sheep); muscle. The record gives no breed. | BioProject; BioSample |
| domesticated | 1 | PRJNA1186817 | Tianhua mutton sheep, a 12-month-old ewe from Gansu. | BioSample |
| domesticated | 1 | PRJNA1250171 | Tianhua sheep from Gansu, in a Tianhua genome project. | BioProject; BioSample |
| unknown | 1 | PRJNA385882 | European mouflon (organism recorded as Ovis aries musimon) sequenced by Inner Mongolia Agricultural University for a genome assembly: a 3-year-old animal, venous blood, breed recorded as 'wild sheep'. No location is recorded. | BioProject; BioSample |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB30931 | 3 | none (3) | none (3) | – |
| PRJNA764308 | 3 | paper (decision log) (3) | paper (decision log) (3) | Finland (3) |
| PRJNA509694 | 2 | none (2) | geo_loc_name (2) | New Zealand (2) |
| PRJNA523711 | 2 | none (2) | birth location (2) | CM16 (1); ET100 (1) |
| PRJNA647051 | 2 | none (2) | none (2) | – |
| PRJNA802268 | 2 | none (2) | birth location (2) | Lanping, Nujiang, Yunnan, China (1); Shangri-la, Yunnan, China (1) |
| PRJNA1159114 | 2 | none (2) | geo_loc_name (2) | Iraq (1); Turkey (1) |
| PRJNA1177205 | 2 | none (2) | geo_loc_name (2) | China: XinJiang (2) |
| PRJEB56589 | 1 | none (1) | none (1) | – |
| PRJNA385882 | 1 | none (1) | none (1) | – |
| PRJNA325682 | 1 | none (1) | birth location (1) | Australia (1) |
| PRJNA784366 | 1 | none (1) | none (1) | – |
| PRJNA827983 | 1 | none (1) | none (1) | – |
| PRJNA835294 | 1 | none (1) | none (1) | – |
| PRJNA1186817 | 1 | none (1) | geo_loc_name (1) | China: Gansu (1) |
| PRJNA1250171 | 1 | none (1) | birth location (1) | Gansu (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA112160742 | fail | low mapping rate (72%) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-18 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (3 finished): reviewer 1 finished 2026-11-19 (review tool 0.2.0a1); reviewer 2 finished 2026-12-09 (review tool 0.2.0a1); reviewer 3 finished 2026-12-10 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `615527c`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · The three European mouflon have no location in their records. The 2021 paper's Supplementary Data 1 gives all three the same site in Finland, 61.477 N, 21.352 E. *Evidence:* paper ([doi:10.1038/s42003-021-02817-4](https://doi.org/10.1038/s42003-021-02817-4)), Supplementary Data 1.
- **2026-12-18 · sample type** · *decided by: human* · SAMN21500175, SAMN21500176, SAMN21500177 (PRJNA764308): typed *wild*. European mouflon MUF1, MUF2-1 and MUF3-1, strain recorded as 'Wild sheep'. The 2021 paper's Supplementary Data 1 places all three at one site in Finland, collected through Natural Resources Institute Finland, with category 'Wild type'. The paper describes continental European mouflon as reintroduced from Corsica. The project records every sample, wild snow, Dall and bighorn sheep included, as 12 months old and blood, so those values say nothing about these animals. *Evidence:* [doi:10.1038/s42003-021-02817-4](https://doi.org/10.1038/s42003-021-02817-4); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN28099837 (PRJNA835294): typed *cross/hybrid*. X-471, a 2-month-old male in a China Agricultural University project on hybrids of Marco Polo sheep (argali) and Tibetan sheep; strain recorded as Tibetan sheep. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA112775188, SAMEA5239890, SAMEA8492257 (PRJEB30931): typed *domesticated*. Sheep resequenced at the University of Bern for congenital traits; records give Valais Blacknose, North Country Cheviot and a Charolais x (Lleyn x Romney) cross. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN05285148, SAMN05285224 (PRJNA509694): typed *domesticated*. New Zealand sheep breeds (Coopworth and a composite) from AgResearch's breed sequencing project. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN11022558, SAMN11022721 (PRJNA523711): typed *domesticated*. Indigenous African sheep breeds from Cameroon and Ethiopia in the SheepGenomesDB African sheep project; records give breed codes. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN15575712, SAMN15575730 (PRJNA647051): typed *domesticated*. Hu sheep, 6-month-old males, from Gansu Agricultural University. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN25524948, SAMN25524982 (PRJNA802268): typed *domesticated*. Yunnan sheep from Lanping (Nujiang) and Shangri-la, in a project resequencing 150 Yunnan sheep. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN43821053, SAMN43821096 (PRJNA1159114): typed *domesticated*. Fat-tailed breeds Kharadi (Iraq) and Red Karaman (Turkey), in a project on the history of fat-tailed sheep. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN44414226, SAMN44414283 (PRJNA1177205): typed *domesticated*. Duolang sheep, 3-year-old ewes from Xinjiang, in a project on multiple pregnancies. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA112160742 (PRJEB56589): typed *domesticated*. Milk from an Assaf ewe in a feeding trial (bisulfite sequencing). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN07344165 (PRJNA325682): typed *domesticated*. Border Leicester ram (semen) from the Australian Sheep CRC sequence collection. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN23487767 (PRJNA784366): typed *domesticated*. Suffolk ewe SFK1, the individual behind the Suffolk reference assembly used in the ovine pangenome project. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN27647613 (PRJNA827983): typed *domesticated*. Inner Mongolian sheep (the project covers Chahar, Ujimqin and Xiqi sheep); muscle. The record gives no breed. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN44773879 (PRJNA1186817): typed *domesticated*. Tianhua mutton sheep, a 12-month-old ewe from Gansu. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN47932393 (PRJNA1250171): typed *domesticated*. Tianhua sheep from Gansu, in a Tianhua genome project. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMN06909321 (PRJNA385882): typed *unknown*. European mouflon (organism recorded as Ovis aries musimon) sequenced by Inner Mongolia Agricultural University for a genome assembly: a 3-year-old animal, venous blood, breed recorded as 'wild sheep'. No location is recorded. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
