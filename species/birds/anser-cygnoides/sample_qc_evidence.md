# ansCyg · *Anser cygnoides* — sample QC

302 samples in `sample_sheet.csv`; reference assembly Taihu_goose_T2T_genome.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **259** of 302 |
| Fail: pool-seq | 11 |
| Fail: non-WGS data | 26 |
| Fail: QC problem | 15 |
| Fail: duplicate | 6 |
| QC pass, *wild (possible)* | 9 |
| QC pass, *captive, origin unknown* | 1 |
| QC pass, *domesticated* | 249 |
| Coordinates / place recorded | 1 / 100 |

Some samples fail for more than one reason.

## Pool-seq (11)

### PRJNA313495 (1)

- Only the sex field ("pooled male and female") says pooled. The project is about the origin of domestic ducks.
- **Pool-seq on review:** SAMN04562602; see the decision log.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN04562602 | 95-108taihugoose | Sex = pooled male and female | 31.1 | -0.17 |

### PRJNA1152750 (10)

- **BioProject:** Geese of three plumage colours; DNA mixed in equal amounts for pooled sequencing.
- **Paper** (Poultry Sci 2024, [PMID 39353325](https://pubmed.ncbi.nlm.nih.gov/39353325/), [PMC11472611](https://pmc.ncbi.nlm.nih.gov/articles/PMC11472611/)): Pools of 30 birds; each bird carried its own barcode and was sequenced at about 1.5×, over 30× per pool.
- **Note:** The 10 BioSamples are two colour groups × five libraries (`lib1`–`lib5`); within each group every sample has the same depth and het_f.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN43452793 | WB1 | – | 10.6 | -0.08 |
| SAMN43452794 | WB2 | – | 10.6 | -0.08 |
| SAMN43452795 | WB3 | – | 10.6 | -0.08 |
| SAMN43452796 | WB4 | – | 10.6 | -0.08 |
| SAMN43452797 | WB5 | – | 10.6 | -0.08 |
| SAMN43452798 | WW1 | – | 11.4 | -0.07 |
| SAMN43452799 | WW2 | – | 11.4 | -0.07 |
| SAMN43452800 | WW3 | – | 11.4 | -0.07 |
| SAMN43452801 | WW4 | – | 11.4 | -0.07 |
| SAMN43452802 | WW5 | – | 11.4 | -0.07 |

## Non-WGS data (26)

### RNA, ATAC and methylation (23; source: BioProject)

PRJNA835242 describes Hi-C, ATAC-seq and RNA-seq of goose embryos at four stages; PRJNA835238 is its RNA and methylation counterpart. The run library names end in _lncRNA, _ATAC, _RNAseq or _methy. All runs are labelled WGS / GENOMIC in SRA.

| Sample | Name | Run library names |
|---|---|---|
| SAMN28097507 | S13_1 | S13_1_RNAseq, S13_1_methy |
| SAMN28097508 | S13_2 | S13_2_RNAseq, S13_2_methy |
| SAMN28097509 | S13_4 | S13_4_RNAseq, S13_4_methy |
| SAMN28097510 | S17_3 | S17_3_RNAseq, S17_3_methy |
| SAMN28097511 | S17_4 | S17_4_methy, S17_4_RNAseq |
| SAMN28097512 | S17_6 | S17_6_RNAseq, S17_6_methy |
| SAMN28097513 | S21_1 | S21_1_methy, S21_1_RNAseq |
| SAMN28097514 | S21_2 | S21_2_RNAseq, S21_2_methy |
| SAMN28097515 | S21_4 | S21_4_methy, S21_4_RNAseq |
| SAMN28097516 | S28_2 | S28_2_methy, S28_2_RNAseq |
| SAMN28097517 | S28_4 | S28_4_RNAseq, S28_4_methy |
| SAMN28097518 | S28_5 | S28_5_RNAseq, S28_5_methy |
| SAMN28159899 | A_9_4 | A_9_4_ATAC, A_9_4_lncRNA |
| SAMN28159900 | A_9_5 | A_9_5_ATAC, A_9_5_lncRNA |
| SAMN28159901 | A_9_6 | A_9_6_ATAC, A_9_6_lncRNA |
| SAMN28159902 | A_13_6 | A_13_6_lncRNA, A_13_6_ATAC |
| SAMN28159903 | A_13_8 | A_13_8_ATAC, A_13_8_lncRNA |
| SAMN28159904 | A_17_3 | A_17_3_lncRNA, A_17_3_ATAC |
| SAMN28159905 | A_17_5 | A_17_5_lncRNA, A_17_5_ATAC |
| SAMN28159906 | A_17_7 | A_17_7_ATAC, A_17_7_lncRNA |
| SAMN28159907 | A_20_1 | A_20_1_lncRNA, A_20_1_ATAC |
| SAMN28159908 | A_20_2 | A_20_2_ATAC, A_20_2_lncRNA |
| SAMN28159909 | A_20_4 | A_20_4_ATAC, A_20_4_lncRNA |

### RNA (3; source: BioProject)

PRJNA868424 is a "transcriptome atlas of 34 goose tissues" built by lncRNA-seq. The run library names are tissue names (Testis, Vas_Deferen). The runs are labelled WGS / GENOMIC in SRA. A database paper (PMID 39874782) cites the project.

| Sample | Name | Run library names |
|---|---|---|
| SAMN30246266 | Male biological replicate 1 | M2-Vas_Deferen, M2-Testis |
| SAMN30246267 | Male biological replicate 2 | M3-Vas_Deferen, M3-Testis |
| SAMN30246268 | Male biological replicate 3 | M4-Vas_Deferen, M4-Testis |

## QC problems (15)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN28097507 | S13_1 | excess heterozygosity (het_f -3.66), high missingness (f_miss 0.49) | 2 of 3 | 16.7 | 0.487 | 77.1 |
| SAMN28097508 | S13_2 | excess heterozygosity (het_f -3.45), high missingness (f_miss 0.49) | 2 of 3 | 14.6 | 0.494 | 79.4 |
| SAMN28097509 | S13_4 | excess heterozygosity (het_f -3.32), high missingness (f_miss 0.50) | 2 of 3 | 13.8 | 0.497 | 78.5 |
| SAMN28097510 | S17_3 | excess heterozygosity (het_f -3.11), high missingness (f_miss 0.51) | 3 of 3 | 13.6 | 0.509 | 77.7 |
| SAMN28097511 | S17_4 | excess heterozygosity (het_f -3.32), high missingness (f_miss 0.49) | 2 of 3 | 14.7 | 0.492 | 77.9 |
| SAMN28097512 | S17_6 | excess heterozygosity (het_f -3.19), high missingness (f_miss 0.50) | 2 of 3 | 14.2 | 0.499 | 78.8 |
| SAMN28097513 | S21_1 | excess heterozygosity (het_f -3.15), high missingness (f_miss 0.51) | 3 of 3 | 12.8 | 0.505 | 78.8 |
| SAMN28097514 | S21_2 | high missingness (f_miss 0.51) | 3 of 3 | 13.5 | 0.506 | 78.1 |
| SAMN28097515 | S21_4 | high missingness (f_miss 0.51) | 3 of 3 | 14.5 | 0.505 | 76.8 |
| SAMN28097516 | S28_2 | high missingness (f_miss 0.51) | 3 of 3 | 12.1 | 0.514 | 78.7 |
| SAMN28097517 | S28_4 | high missingness (f_miss 0.52) | 3 of 3 | 14.6 | 0.524 | 76.0 |
| SAMN28097518 | S28_5 | high missingness (f_miss 0.51) | 3 of 3 | 12.5 | 0.514 | 78.0 |
| SAMN30246266 | Male biological replicate 1 | high missingness (f_miss 0.43) | 1 of 3 | 11.0 | 0.428 | 99.5 |
| SAMN30246267 | Male biological replicate 2 | high missingness (f_miss 0.44) | 1 of 3 | 10.8 | 0.436 | 99.7 |
| SAMN30246268 | Male biological replicate 3 | high missingness (f_miss 0.43) | 1 of 3 | 11.5 | 0.426 | 99.7 |

## Duplicates (6)

KING ≥ 0.49, or KING > 0.354 with name-match evidence or judged a duplicate on review (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN16814087 (LX10) | SAMN16814082 (LX05) | 0.471 | duplicate on review; see the decision log |
| SAMN16814083 (LX06) | SAMN16814086 (LX09) | 0.480 | duplicate on review; see the decision log |
| SAMN26740341 (ST1) | SAMN36175430 (ST01) | 0.500 | kinship ≥ 0.49 |
| SAMN26740350 (HY1) | SAMN36175366 (HY_B1) | 0.500 | kinship ≥ 0.49 |
| SAMN26740351 (HY2) | SAMN36175369 (HY_B4) | 0.500 | kinship ≥ 0.49 |
| SAMN26740352 (HY3) | SAMN36175375 (HY_Y2) | 0.500 | kinship ≥ 0.49 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild (possible) | 5 | PRJNA813978 | G_SW_1 to G_SW_5, recorded as "Wild swan goose" in the breed field of a project of 37 wild and domestic geese. No paper describes where they were sampled, and swan geese are also kept in captivity in China. | BioSample; BioProject |
| wild (possible) | 4 | PRJNA767757 | SG1 to SG4, the swan geese the paper uses as the wild ancestor of Chinese domestic geese. The paper does not say where they were sampled; its sample-source table lists only the domestic breeds. Three of the four are related to one another (KING 0.20 to 0.22). | paper: Journal of Animal Science and Biotechnology 2023, [doi:10.1186/s40104-022-00826-9](https://doi.org/10.1186/s40104-022-00826-9) |
| captive, origin unknown | 1 | PRJNA554206 | Blood from a three-year-old swan goose provided by the Silamulun Zoo of Tong Liao, Inner Mongolia. The paper calls it the "wild goose" to set the species apart from the domestic goose, and gives no origin for the bird. | paper: Scientific Reports 2016, [doi:10.1038/srep32961](https://doi.org/10.1038/srep32961) |
| domesticated | 255 | PRJNA678815, PRJNA989585, PRJNA813978, PRJNA722049, PRJNA575503, PRJNA662026, PRJNA671609, PRJNA1103430, PRJNA575114, PRJNA817006, PRJNA183603, PRJNA313495, PRJNA656093, PRJNA736831 | Named Chinese or European domestic goose breed in the breed field. | record |
| domesticated | 1 | PRJNA589208 | Titled "Chinese domestic goose" (Tianfu). | record |
| unknown | 36 | PRJNA835242, PRJNA835238, PRJNA1152750, PRJNA868424 | No project or record information on where the animals came from. | – |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA678815 | 60 | none (60) | none (60) | – |
| PRJNA989585 | 53 | none (53) | geo_loc_name (53) | China: Liaoning (46); China: Guangdong (4); China: Sichuan (1); China: Fujian (1); +1 more |
| PRJNA813978 | 37 | none (37) | none (37) | – |
| PRJNA722049 | 26 | none (26) | none (26) | – |
| PRJNA575503 | 22 | none (22) | birth location (22) | Jiangxi, China (22) |
| PRJNA662026 | 18 | none (18) | none (18) | – |
| PRJNA671609 | 18 | none (18) | none (18) | – |
| PRJNA835238, PRJNA835242 | 12 | none (12) | none (12) | – |
| PRJNA835242 | 11 | none (11) | none (11) | – |
| PRJNA1103430 | 10 | none (10) | geo_loc_name (10) | China: Guizhou Province, Bijie City, Dafang County (10) |
| PRJNA1152750 | 10 | none (10) | geo_loc_name (10) | China: Hunan (10) |
| PRJNA575114 | 8 | none (8) | none (8) | – |
| PRJNA767757 | 4 | none (4) | none (4) | – |
| PRJNA817006 | 4 | none (4) | none (4) | – |
| PRJNA868424 | 3 | none (3) | geo_loc_name (3) | China: Rongchang,Chongqing (3) |
| PRJNA183603 | 1 | none (1) | country (1) | China: Xianshan County, Zhejiang Province (1) |
| PRJNA313495 | 1 | none (1) | none (1) | – |
| PRJNA554206 | 1 | lat_lon (1) | geo_loc_name (1) | China: Inner Mongolia, Tong Liao, Silamulun Zoo (1) |
| PRJNA589208 | 1 | none (1) | none (1) | – |
| PRJNA656093 | 1 | none (1) | none (1) | – |
| PRJNA736831 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN04562602 | fail | excess heterozygosity (het_f -0.17) |
| SAMN28159899 | fail | domesticated breeds |
| SAMN28159900 | fail | domesticated breeds |
| SAMN28159901 | fail | domesticated breeds |
| SAMN28159902 | fail | domesticated breeds |
| SAMN28159903 | fail | domesticated breeds |
| SAMN28159904 | fail | domesticated breeds |
| SAMN28159905 | fail | domesticated breeds |
| SAMN28159906 | fail | high missingness (f_miss 0.21) |
| SAMN28159908 | fail | domesticated breeds |
| SAMN28159909 | fail | domesticated breeds |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (3 finished): reviewer 1 finished 2026-12-14 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1); reviewer 3 finished 2026-12-15 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `3b591de`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · pool-seq** · *decided by: human* · SAMN04562602 (95-108taihugoose) fails as pool-seq. Its KING with each of the 10 pool-seq samples in this species is 0.366 to 0.375, the same as those pools show with one another (0.36 to 0.38), while individual birds sit at -0.09 to 0.09 against the pools; its KING with every individual bird is at most 0.08. Its record gives its sex as "pooled male and female", its name reads as a range of birds, and its het_f is -0.17. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/biosamples.tsv` (sex, name); `sample_qc/genomeark/individuals.het`.
- **2026-12-17 · duplicates** · *decided by: human* · Two Lingxian white goose pairs are duplicates despite their different names: LX06 and LX09 (SAMN16814083, SAMN16814086; KING 0.480) and LX05 and LX10 (SAMN16814082, SAMN16814087; KING 0.471). The next-highest pair among the 23 Lingxian geese is 0.259, and apart from the pools and four exact duplicates no other pair in the species is above 0.354. The deeper sample of each pair passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/biosamples.tsv` (name).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJNA813978): typed *wild (possible)*. G_SW_1 to G_SW_5, recorded as "Wild swan goose" in the breed field of a project of 37 wild and domestic geese. No paper describes where they were sampled, and swan geese are also kept in captivity in China. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN21928433, SAMN21928434, SAMN21928435, SAMN21928436 (PRJNA767757): typed *wild (possible)*. SG1 to SG4, the swan geese the paper uses as the wild ancestor of Chinese domestic geese. The paper does not say where they were sampled; its sample-source table lists only the domestic breeds. Three of the four are related to one another (KING 0.20 to 0.22). *Evidence:* [doi:10.1186/s40104-022-00826-9](https://doi.org/10.1186/s40104-022-00826-9).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12257601 (PRJNA554206): typed *captive, origin unknown*. Blood from a three-year-old swan goose provided by the Silamulun Zoo of Tong Liao, Inner Mongolia. The paper calls it the "wild goose" to set the species apart from the domestic goose, and gives no origin for the bird. *Evidence:* [doi:10.1038/srep32961](https://doi.org/10.1038/srep32961).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 255 samples (PRJNA678815, PRJNA989585, PRJNA813978, PRJNA722049, PRJNA575503, PRJNA662026, PRJNA671609, PRJNA1103430, PRJNA575114, PRJNA817006, PRJNA183603, PRJNA313495, PRJNA656093, PRJNA736831): typed *domesticated*. Named Chinese or European domestic goose breed in the breed field. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN13281505 (PRJNA589208): typed *domesticated*. Titled "Chinese domestic goose" (Tianfu). *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 36 samples (PRJNA835242, PRJNA835238, PRJNA1152750, PRJNA868424): typed *unknown*. Nothing in the records, project or papers says where these animals came from.
