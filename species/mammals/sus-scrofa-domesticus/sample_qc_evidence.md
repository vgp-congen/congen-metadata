# susScr · *Sus scrofa domesticus* — sample QC

14 samples in `sample_sheet.csv`; reference assembly T2T_pig1.0.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **12** of 14 |
| Fail: pool-seq | 1 |
| Fail: duplicate | 1 |
| QC pass, *domesticated* | 12 |
| Coordinates / place recorded | 0 / 4 |

## Pool-seq (1)

### PRJNA238851 (1)

- **BioProject:** Tongcheng pig genome sequencing; the description does not mention pooling.
- **Paper** (Mol Ecol Resour 2015, [PMID 25132237](https://pubmed.ncbi.nlm.nih.gov/25132237/)): Not open access; the abstract does not say whether DNA was pooled.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN02646525 | Tongcheng_pool | SampleName = Tongcheng_pool; [id: Sample name] = Tongcheng_pool | 23.1 | -0.60 |

## Duplicates (1)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMEA115711046 (b32ccdca-23fa-11ef-8995-024293460e78) | SAMEA115711124 (b3aa9624-23fa-11ef-8995-024293460e78) | 0.447 | shared ID "sscrd0032b" (SSCRD0032b_lo0049 / SSCRD0032b_lo0006); same name apart from a trailing number (SSCRD0032b_lo0049 / SSCRD0032b_lo0006) |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| domesticated | 3 | PRJEB71922 | Domestic pig blood (records: Sus scrofa domesticus, common name domestic pig, United Kingdom) from a Wellcome Sanger study of somatic mutation in blood across mammals; no breed recorded. | BioProject; BioSample |
| domesticated | 3 | PRJNA531381 | Chinese indigenous pig breeds Daweizi and Shaziling (records: strain Chinese indigenous pigs; Hunan Agricultural University). | BioProject; BioSample |
| domesticated | 2 | PRJNA754250 | Chinese pig breeds Guizhonghua and Minbeihua (record breed field), from the 1k pigs project. | BioProject; BioSample |
| domesticated | 1 | PRJEB51909 | French Large White pig from the breed's 1977 ancestral line (records: strain LargeWhite, sub_strain 1977). | BioProject; BioSample |
| domesticated | 1 | PRJEB39374 | Swiss Large White pig (BioProject title; record title Large White). | BioProject; BioSample |
| domesticated | 1 | PRJNA238851 | Tongcheng pigs, a Chinese domestic breed (record breed field; biomaterial from Tongcheng County Animal Husbandry Bureau). | BioProject; BioSample; paper: Molecular Ecology Resources 2015, [doi:10.1111/1755-0998.12311](https://doi.org/10.1111/1755-0998.12311) |
| domesticated | 1 | PRJNA418771 | Nero Siciliano pig, an Italian breed (BioProject title; record breed NS). | BioProject; BioSample |
| domesticated | 1 | PRJNA842867 | Duroc pig (record breed field). | BioProject; BioSample |
| domesticated | 1 | PRJNA1147173 | Huai pig, a Chinese indigenous breed (record breed field; BioProject). | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB71922 | 3 | none (3) | geographic location (country, region) (3) | United Kingdom (3) |
| PRJNA531381 | 3 | none (3) | none (3) | – |
| PRJNA754250 | 2 | none (2) | none (2) | – |
| PRJEB51909 | 1 | none (1) | none (1) | – |
| PRJEB39374 | 1 | none (1) | none (1) | – |
| PRJNA238851 | 1 | none (1) | none (1) | – |
| PRJNA418771 | 1 | none (1) | none (1) | – |
| PRJNA842867 | 1 | none (1) | none (1) | – |
| PRJNA1147173 | 1 | none (1) | geo_loc_name (1) | China: Nanjing, Jiangsu (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN02646525 | fail | excess heterozygosity (het_f -0.60) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-10 (review tool 0.2.0a1); reviewer 2 finished 2026-12-15 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `734497e`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA115710963, SAMEA115711046, SAMEA115711124 (PRJEB71922): typed *domesticated*. Domestic pig blood (records: Sus scrofa domesticus, common name domestic pig, United Kingdom) from a Wellcome Sanger study of somatic mutation in blood across mammals; no breed recorded. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN22234328, SAMN22234330, SAMN22234332 (PRJNA531381): typed *domesticated*. Chinese indigenous pig breeds Daweizi and Shaziling (records: strain Chinese indigenous pigs; Hunan Agricultural University). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN20802202, SAMN20802257 (PRJNA754250): typed *domesticated*. Chinese pig breeds Guizhonghua and Minbeihua (record breed field), from the 1k pigs project. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA13915333 (PRJEB51909): typed *domesticated*. French Large White pig from the breed's 1977 ancestral line (records: strain LargeWhite, sub_strain 1977). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA7059338 (PRJEB39374): typed *domesticated*. Swiss Large White pig (BioProject title; record title Large White). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN02646525 (PRJNA238851): typed *domesticated*. Tongcheng pigs, a Chinese domestic breed (record breed field; biomaterial from Tongcheng County Animal Husbandry Bureau). *Evidence:* [doi:10.1111/1755-0998.12311](https://doi.org/10.1111/1755-0998.12311); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN08035066 (PRJNA418771): typed *domesticated*. Nero Siciliano pig, an Italian breed (BioProject title; record breed NS). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN28745148 (PRJNA842867): typed *domesticated*. Duroc pig (record breed field). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN43144123 (PRJNA1147173): typed *domesticated*. Huai pig, a Chinese indigenous breed (record breed field; BioProject). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
