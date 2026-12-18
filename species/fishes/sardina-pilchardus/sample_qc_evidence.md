# sarPil · *Sardina pilchardus* — sample QC

43 samples in `sample_sheet.csv`; reference assembly fSarPil1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **8** of 43 |
| Fail: pool-seq | 34 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 8 |
| Coordinates / place recorded | 43 / 43 |

## Pool-seq (34)

### PRJNA1215307 (34)

- **BioProject:** Whole-genome pool-seq of 34 collections, 25 fish each.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN46401022 | Bristol Channel_BRC_J | LibraryName = Pool23; Sex = pooled male and female | 87.8 | -0.51 |
| SAMN46401023 | English Channel_ENC_A | LibraryName = Pool22; Sex = pooled male and female | 90.7 | -0.51 |
| SAMN46401024 | English Channel_ENC_J | LibraryName = Pool24; Sex = pooled male and female | 93.4 | -0.51 |
| SAMN46401025 | Northern France_NFR_A | LibraryName = Pool19; Sex = pooled male and female | 90.1 | -0.52 |
| SAMN46401026 | Northern France_NFR_J | LibraryName = Pool18; Sex = pooled male and female | 93.3 | -0.51 |
| SAMN46401027 | Central France_CFR_J | LibraryName = Pool20; Sex = pooled male and female | 84.6 | -0.52 |
| SAMN46401028 | Central France_CFR_A | LibraryName = Pool21; Sex = pooled male and female | 91.7 | -0.51 |
| SAMN46401029 | Northern Spain_NSR_A | LibraryName = Pool33 | 94.9 | -0.53 |
| SAMN46401030 | Northern Spain_NSA_A | LibraryName = Pool12; Sex = pooled male and female | 87.6 | -0.51 |
| SAMN46401031 | Northern Spain_NSB_J | LibraryName = Pool34; Sex = pooled male and female | 89.1 | -0.52 |
| SAMN46401032 | Northern Spain_NSC_A | LibraryName = Pool32; Sex = pooled male and female | 92.5 | -0.53 |
| SAMN46401033 | Northern Spain_NSS_A | LibraryName = Pool31; Sex = pooled male and female | 91.7 | -0.53 |
| SAMN46401034 | Northern Portugal_NPO_A | LibraryName = Pool7; Sex = pooled male and female | 95.2 | -0.52 |
| SAMN46401035 | Central Portugal_CPL_A | LibraryName = Pool8; Sex = pooled male and female | 91.3 | -0.53 |
| SAMN46401036 | Southern Portugal_SPA_J | LibraryName = Pool9; Sex = pooled male and female | 93.6 | -0.53 |
| SAMN46401037 | Southern Portugal_SPA_A | LibraryName = Pool3; Sex = pooled male and female | 92.1 | -0.54 |
| SAMN46401038 | Gulf of Cadiz_CAD1_J | LibraryName = Pool4; Sex = pooled male and female | 89.5 | -0.53 |
| SAMN46401039 | Gulf of Cadiz_CAD2_J | LibraryName = Pool5; Sex = pooled male and female | 86.7 | -0.53 |
| SAMN46401040 | Gulf of Cadiz_CAD3_A | LibraryName = Pool6; Sex = pooled male and female | 94.9 | -0.53 |
| SAMN46401041 | Canary Islands_CAN_A | LibraryName = Pool11; Sex = pooled male and female | 88.7 | -0.49 |
| SAMN46401042 | Canary Islands_CAN_J | LibraryName = Pool10; Sex = pooled male and female | 92.9 | -0.51 |
| SAMN46401043 | Northern Morocco_NMO_A | LibraryName = Pool27; Sex = pooled male and female | 94.9 | -0.53 |
| SAMN46401044 | Northern Morocco_NMO_J | LibraryName = Pool28 | 92.9 | -0.53 |
| SAMN46401045 | Central Morocco_CMO_J | LibraryName = Pool30; Sex = pooled male and female | 92.2 | -0.53 |
| SAMN46401046 | Central Morocco_CMO_A | LibraryName = Pool29; Sex = pooled male and female | 93.0 | -0.54 |
| SAMN46401047 | Southern Morocco_SMO_J | LibraryName = Pool26; Sex = pooled male and female | 93.0 | -0.47 |
| SAMN46401048 | Mediterranean Morocco_MMO_A | LibraryName = Pool25; Sex = pooled male and female | 92.1 | -0.53 |
| SAMN46401049 | Spain_Torrevieja_TOR_A | LibraryName = Pool15; Sex = pooled male and female | 91.0 | -0.48 |
| SAMN46401050 | Spain_Tarragona_TAR_A | LibraryName = Pool14; Sex = pooled male and female | 91.4 | -0.49 |
| SAMN46401051 | France_Lyon Gulf_LYG_A | LibraryName = Pool13; Sex = pooled male and female | 93.5 | -0.50 |
| SAMN46401052 | Northern Adriatic Sea_ADR_A | LibraryName = Pool17; Sex = pooled male and female | 92.6 | -0.46 |
| SAMN46401053 | Ionian Sea_ION_A | LibraryName = Pool16; Sex = pooled male and female | 93.2 | -0.48 |
| SAMN46401054 | Northern Aegean Sea_AEG_J | LibraryName = Pool2; Sex = pooled male and female | 91.8 | -0.48 |
| SAMN46401055 | Northern Aegean Sea_AEG_A | LibraryName = Pool1; Sex = pooled male and female | 88.3 | -0.46 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN29996646 | S1 | genotype missingness above the pipeline limit (f_miss 0.97), low depth (0.1×) | 2 of 2 | 0.1 | 0.969 | 0.9 |

## Data types and genome samples

### Genome samples (2)

Records that carry the reference individual's ToLID (`fSarPil1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMEA4809152 | pass | review: called the reference-genome individual |
| SAMN09664902 | pass | review: called the reference-genome individual |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 34 | PRJNA1215307 | Pool-seq data for a range-wide study of 34 sardine populations from 32 Northeast Atlantic and Mediterranean sites; every record gives breed as wild-caught. | BioProject; BioSample; paper: Molecular Ecology 2025, [doi:10.1111/mec.70027](https://doi.org/10.1111/mec.70027) |
| wild | 7 | PRJNA688514 | Population study that names this project as its data: sardines from 16 sites between the Azores and the Aegean, most bought at local fish markets and the rest from oceanographic surveys or collaborators. | BioProject; BioSample; paper: Genes 2024, [doi:10.3390/genes15020170](https://doi.org/10.3390/genes15020170) |
| wild | 1 | PRJEB27990 | Genome paper: sardines caught in commercial fishing off Olhão, Portugal, were kept live at the IPMA experimental fish culture facility, and one adult female was sampled. The record says it had been held in captivity for 17 months. | BioProject; BioSample; paper: GigaScience 2019, [doi:10.1093/gigascience/giz059](https://doi.org/10.1093/gigascience/giz059) |
| wild | 1 | PRJNA481265 | Genome paper: one fish caught off Esposende, Portugal, under the IPMA national biological sampling programme. | BioProject; BioSample; paper: Genes 2018, [doi:10.3390/genes9100485](https://doi.org/10.3390/genes9100485) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1215307 | 34 | lat_lon (34) | geo_loc_name (34) | Spain: Atlantic Ocean (5); Morocco: Atlantic ocean (5); France: Atlantic Ocean (4); Portugal (4); +10 more |
| PRJNA688514 | 7 | Genes 2024 Table 1 (decision log) (7) | geo_loc_name (2); Genes 2024 Table 1 (decision log) (5) | Greece: Aegean Sea (2); Italy: Trieste, Adriatic Sea (2); Portugal: Azores (1); Portugal: Madeira (1); +1 more |
| PRJEB27990 | 1 | lat_lon (1) | geographic location (country, region) (1) | Portugal: Algarve (1) |
| PRJNA481265 | 1 | lat_lon (1) | geo_loc_name (1) | Portugal: Esposende (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA4809152 | pass | high missingness (f_miss 0.22) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-18 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-28). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-14 (review tool 0.2.0a1); reviewer 2 finished 2026-12-09 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `b968dec`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · The PRJNA688514 records give only a country or island group and no coordinates. Table 1 of the population paper gives coordinates per site; each record title names its site (Azores, Madeira, Greece, Trieste, Canary Islands), matched to the Azores, Madeira, Aegean Sea, Adriatic Sea and Canary Islands rows.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 34 samples (PRJNA1215307): typed *wild*. Pool-seq data for a range-wide study of 34 sardine populations from 32 Northeast Atlantic and Mediterranean sites; every record gives breed as wild-caught. *Evidence:* [doi:10.1111/mec.70027](https://doi.org/10.1111/mec.70027); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 7 samples (PRJNA688514): typed *wild*. Population study that names this project as its data: sardines from 16 sites between the Azores and the Aegean, most bought at local fish markets and the rest from oceanographic surveys or collaborators. *Evidence:* [doi:10.3390/genes15020170](https://doi.org/10.3390/genes15020170); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA4809152 (PRJEB27990): typed *wild*. Genome paper: sardines caught in commercial fishing off Olhão, Portugal, were kept live at the IPMA experimental fish culture facility, and one adult female was sampled. The record says it had been held in captivity for 17 months. *Evidence:* [doi:10.1093/gigascience/giz059](https://doi.org/10.1093/gigascience/giz059); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN09664902 (PRJNA481265): typed *wild*. Genome paper: one fish caught off Esposende, Portugal, under the IPMA national biological sampling programme. *Evidence:* [doi:10.3390/genes9100485](https://doi.org/10.3390/genes9100485); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
