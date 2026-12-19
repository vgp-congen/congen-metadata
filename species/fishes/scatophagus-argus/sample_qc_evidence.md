# scaArg · *Scatophagus argus* — sample QC

12 samples in `sample_sheet.csv`; reference assembly fScaArg1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **10** of 12 |
| Fail: non-WGS data | 1 |
| Fail: QC problem | 1 |
| QC pass, *wild (possible)* | 1 |
| QC pass, *hatchery/farmed stock (possible)* | 8 |
| QC pass, *unknown* | 1 |
| Coordinates / place recorded | 2 / 2 |

## Non-WGS data (1)

### Hi-C or Chicago (1; source: run library name)

Run library muscle_genome_Hic.

| Sample | Name | Run library names |
|---|---|---|
| SAMN15158754 | Zhuhai | muscle_genome_Hic |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN33355758 | Scatophagus argus | excess heterozygosity (het_f -0.70), PCA outlier | 1 of 3 | 81.5 | 0.021 | 98.5 |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN12623616 | Spotted scat sample for G10K-VGP reference genome | fScaArg1_10X_2 | pass |

### Genome samples (1)

Records that carry the reference individual's ToLID (`fScaArg1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN12623616 | pass | LibraryName: fScaArg1_10X_2; isolate: fScaArg1; and 1 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild (possible) | 1 | PRJNA688809 | Mitogenome paper: collected at Weizhou Island, Beihai, Guangxi, with the whole-body voucher deposited at a Guangxi aquaculture key laboratory. The paper does not say how the fish was obtained. | BioProject; BioSample; paper: Mitochondrial DNA Part B 2021, [doi:10.1080/23802359.2021.1959445](https://doi.org/10.1080/23802359.2021.1959445) |
| hatchery/farmed stock (possible) | 6 | PRJNA637812 | Six adult blood samples (three female, three male), each with isolate Zhuhai. A sex-chromosome paper from the same lab names this project as its Illumina data and says its sequenced S. argus were bought from a fry culture farm in Zhuhai and raised at the Donghai Island cultivation base. | BioProject; BioSample; paper: Communications Biology 2025, [doi:10.1038/s42003-025-08056-1](https://doi.org/10.1038/s42003-025-08056-1) |
| hatchery/farmed stock (possible) | 2 | PRJNA559409 | Genome-survey paper: one female and one male obtained from the Donghai Island cultivation base in Zhanjiang. A later paper from the same lab says its S. argus were bought from a fry culture farm in Zhuhai and moved to that base. The 2019 paper notes that most S. argus fingerlings in culture come from wild capture, so these fish may be wild-born. | BioProject; BioSample; paper: Animals 2019, [doi:10.3390/ani9121117](https://doi.org/10.3390/ani9121117); paper: Communications Biology 2025, [doi:10.1038/s42003-025-08056-1](https://doi.org/10.1038/s42003-025-08056-1) |
| hatchery/farmed stock (possible) | 1 | PRJNA637812 | Genome paper: the genome female (muscle for genome sequencing and Hi-C) was reared at the Guangdong Ocean University breeding center. A later paper from the same lab says its S. argus genome fish were bought from a fry culture farm in Zhuhai. | BioProject; BioSample; paper: Genome Biology and Evolution 2021, [doi:10.1093/gbe/evab092](https://doi.org/10.1093/gbe/evab092); paper: Communications Biology 2025, [doi:10.1038/s42003-025-08056-1](https://doi.org/10.1038/s42003-025-08056-1) |
| unknown | 1 | PRJNA1008551 | VGP reference fish (fScaArg1) provided by the Institute of Molecular and Cell Biology, Singapore. The record gives Singapore and no origin. | BioProject; BioSample |
| unknown | 1 | PRJNA936574 | No project or record information on where the animals came from. | – |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA637812 | 7 | none (7) | none (7) | – |
| PRJNA559409 | 2 | none (2) | none (2) | – |
| PRJNA1008551 | 1 | lat_lon (1) | geo_loc_name (1) | Singapore (1) |
| PRJNA688809 | 1 | mitogenome paper (decision log) (1) | mitogenome paper (decision log) (1) | China: Guangxi, Weizhou Island (1) |
| PRJNA936574 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN15158754 | fail | high missingness (f_miss 0.25) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (3 finished): reviewer 1 finished 2026-12-01 (review tool 0.2.0a1); reviewer 2 finished 2026-12-02 (review tool 0.2.0a1); reviewer 3 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `62b164a`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · The PRJNA688809 record gives no location; the mitogenome paper gives the collection site as Weizhou Island, Beihai, Guangxi (21.027201 N, 109.133285 E).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN17189441 (PRJNA688809): typed *wild (possible)*. Mitogenome paper: collected at Weizhou Island, Beihai, Guangxi, with the whole-body voucher deposited at a Guangxi aquaculture key laboratory. The paper does not say how the fish was obtained. *Evidence:* [doi:10.1080/23802359.2021.1959445](https://doi.org/10.1080/23802359.2021.1959445); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 6 samples (PRJNA637812): typed *hatchery/farmed stock (possible)*. Six adult blood samples (three female, three male), each with isolate Zhuhai. A sex-chromosome paper from the same lab names this project as its Illumina data and says its sequenced S. argus were bought from a fry culture farm in Zhuhai and raised at the Donghai Island cultivation base. *Evidence:* [doi:10.1038/s42003-025-08056-1](https://doi.org/10.1038/s42003-025-08056-1); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12541485, SAMN12541486 (PRJNA559409): typed *hatchery/farmed stock (possible)*. Genome-survey paper: one female and one male obtained from the Donghai Island cultivation base in Zhanjiang. A later paper from the same lab says its S. argus were bought from a fry culture farm in Zhuhai and moved to that base. The 2019 paper notes that most S. argus fingerlings in culture come from wild capture, so these fish may be wild-born. *Evidence:* [doi:10.3390/ani9121117](https://doi.org/10.3390/ani9121117); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN15158754 (PRJNA637812): typed *hatchery/farmed stock (possible)*. Genome paper: the genome female (muscle for genome sequencing and Hi-C) was reared at the Guangdong Ocean University breeding center. A later paper from the same lab says its S. argus genome fish were bought from a fry culture farm in Zhuhai. *Evidence:* [doi:10.1093/gbe/evab092](https://doi.org/10.1093/gbe/evab092); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12623616 (PRJNA1008551): typed *unknown*. VGP reference fish (fScaArg1) provided by the Institute of Molecular and Cell Biology, Singapore. The record gives Singapore and no origin. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN33355758 (PRJNA936574): typed *unknown*. Nothing in the records, project or papers says where these animals came from.
