# acaLat · *Acanthopagrus latus* — sample QC

142 samples in `sample_sheet.csv`; reference assembly fAcaLat1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **122** of 142 |
| Fail: QC problem | 18 |
| Fail: duplicate | 2 |
| QC pass, *wild* | 121 |
| QC pass, *unknown* | 1 |
| Coordinates / place recorded | 61 / 141 |

## QC problems (18)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN53911193 | ZJ_01 | high missingness (f_miss 0.25), PCA outlier, low depth (5.5×), possibly admixed between populations | 2 of 2 | 5.5 | 0.250 | 92.2 |
| SAMN53911194 | ZJ_02 | high missingness (f_miss 0.25), PCA outlier, low depth (5.7×), possibly admixed between populations | 2 of 2 | 5.7 | 0.249 | 92.1 |
| SAMN53911195 | ZJ_03 | high missingness (f_miss 0.24), PCA outlier, low depth (6.1×), possibly admixed between populations | 2 of 2 | 6.1 | 0.245 | 91.9 |
| SAMN53911196 | ZJ_04 | high missingness (f_miss 0.24), PCA outlier, low depth (6.0×), possibly admixed between populations | 2 of 2 | 6.0 | 0.245 | 92.2 |
| SAMN53911197 | ZJ_05 | high missingness (f_miss 0.25), PCA outlier, low depth (5.8×), possibly admixed between populations | 2 of 2 | 5.8 | 0.247 | 92.0 |
| SAMN53911198 | ZJ_06 | high missingness (f_miss 0.25), PCA outlier, low depth (6.1×), possibly admixed between populations | 2 of 2 | 6.1 | 0.247 | 92.1 |
| SAMN53911199 | ZJ_07 | high missingness (f_miss 0.25), PCA outlier, low depth (5.9×), possibly admixed between populations | 2 of 2 | 5.9 | 0.247 | 91.0 |
| SAMN53911200 | ZJ_08 | high missingness (f_miss 0.24), PCA outlier, low depth (5.9×), possibly admixed between populations | 2 of 2 | 5.9 | 0.245 | 90.6 |
| SAMN53911201 | ZJ_09 | high missingness (f_miss 0.24), PCA outlier, low depth (6.1×), possibly admixed between populations | 2 of 2 | 6.1 | 0.244 | 91.7 |
| SAMN53911202 | ZJ_10 | high missingness (f_miss 0.25), PCA outlier, low depth (6.1×), possibly admixed between populations | 2 of 2 | 6.1 | 0.245 | 91.0 |
| SAMN53911203 | ZJ_11 | high missingness (f_miss 0.24), PCA outlier, low depth (6.0×), possibly admixed between populations | 2 of 2 | 6.0 | 0.244 | 92.3 |
| SAMN53911204 | ZJ_12 | high missingness (f_miss 0.25), PCA outlier, low depth (5.9×), possibly admixed between populations | 2 of 2 | 5.9 | 0.246 | 92.0 |
| SAMN53911205 | ZJ_13 | high missingness (f_miss 0.25), PCA outlier, low depth (5.7×), possibly admixed between populations | 2 of 2 | 5.7 | 0.247 | 91.6 |
| SAMN53911206 | ZJ_14 | high missingness (f_miss 0.24), PCA outlier, low depth (6.0×), possibly admixed between populations | 2 of 2 | 6.0 | 0.244 | 92.0 |
| SAMN53911207 | ZJ_15 | high missingness (f_miss 0.24), PCA outlier, low depth (6.2×), possibly admixed between populations | 2 of 2 | 6.2 | 0.242 | 91.8 |
| SAMN53911208 | ZJ_16 | high missingness (f_miss 0.24), PCA outlier, low depth (6.0×), possibly admixed between populations | 2 of 2 | 6.0 | 0.244 | 92.2 |
| SAMN53911209 | ZJ_17 | high missingness (f_miss 0.25), PCA outlier, low depth (5.6×), possibly admixed between populations | 2 of 2 | 5.6 | 0.247 | 92.2 |
| SAMN53911210 | ZJ_18 | high missingness (f_miss 0.24), PCA outlier, low depth (6.0×), possibly admixed between populations | 2 of 2 | 6.0 | 0.244 | 91.2 |

## Duplicates (2)

KING ≥ 0.49, or KING > 0.354 with name-match evidence or judged a duplicate on review (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN43268702 (XM3) | SAMN42898525 (WA10) | 0.427 | duplicate on review; see the decision log |
| SAMN53911174 (ZH_03) | SAMN53911190 (ZH_19) | 0.423 | duplicate on review; see the decision log |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 80 | PRJNA1380438 | Pangenome study: the paper and its supplement describe the 80 resequenced fish as wild (abstract; Fig. S5). Records name Chaozhou, Quanzhou, Zhuhai or Zhanjiang in the description; the paper places the 18 Zhanjiang fish in a divergent clade. | BioSample; paper: iScience 2026, [doi:10.1016/j.isci.2026.115539](https://doi.org/10.1016/j.isci.2026.115539), Table S1, Fig. S5 |
| wild | 50 | PRJNA1149977 | Collected in the coastal waters off Beihai, Zhanjiang, Dongshan, Xiamen and Quanzhou, ten per site, in September–October 2022. The paper notes hatchery releases for stock enhancement along this coast. | BioSample; paper: Animals 2025, [doi:10.3390/ani15050745](https://doi.org/10.3390/ani15050745) |
| wild | 10 | PRJNA1141615 | Hand-caught in the waters around Wuyu Island, Fujian, in October 2022, all from one catch. | BioSample; paper: Animals 2024, [doi:10.3390/ani14162339](https://doi.org/10.3390/ani14162339) |
| wild | 1 | PRJNA688781 | The mitogenome specimen BH201905310002, collected at Weizhou Island, Beihai, Guangxi, in 2019. | BioSample; paper: Mitochondrial DNA B 2021, [doi:10.1080/23802359.2021.1907804](https://doi.org/10.1080/23802359.2021.1907804) |
| unknown | 1 | PRJNA647536 | The genome-assembly individual XLZ-2019, a functional female; its record gives no origin and the project links no paper. | BioSample; BioProject |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1380438 | 80 | none (80) | geo_loc_name (80) | China: Guangdong (80) |
| PRJNA1149977 | 50 | paper (decision log) (50) | geo_loc_name (50) | China: the waters near Dongshan County (10); China: the waters near Quanzhou City (10); China: the waters near Beihai City (10); China: the waters near Xiamen City (10); +1 more |
| PRJNA1141615 | 10 | paper (decision log) (10) | geo_loc_name (10) | China: Wuyu Island, Fujian Province (10) |
| PRJNA647536 | 1 | none (1) | none (1) | – |
| PRJNA688781 | 1 | paper (decision log) (1) | paper (decision log) (1) | China: Guangxi, Beihai, Weizhou Island (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN42898516 | pass | low depth (5.2×) |
| SAMN42898521 | pass | PCA outlier |
| SAMN53911172 | pass | PCA outlier |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-16 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-11 (review tool 0.2.0a1); reviewer 2 finished 2026-12-12 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `a39d5f0`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-16 · location** · *decided by: human* · Coordinates for 61 samples whose records give none are taken from the papers. The 50 PRJNA1149977 fish get the site coordinates in Table 1 of Li et al. 2025 for Beihai, Zhanjiang, Dongshan, Xiamen and Quanzhou, matched by the place in each record; the ten PRJNA1141615 fish (WA1–WA10) get the same table's Wuyu (WA) site. Table 1 gives degrees, minutes and seconds, converted to decimals; these are one point per site, not per fish. The mitogenome specimen SAMN17188822 gets the Weizhou Island collection point given by Pan et al. 2021, and that place, since its record gives neither. *Evidence:* Li et al. 2025, Animals, [doi:10.3390/ani15050745](https://doi.org/10.3390/ani15050745), Table 1; Pan et al. 2021, Mitochondrial DNA B, [doi:10.1080/23802359.2021.1907804](https://doi.org/10.1080/23802359.2021.1907804).
- **2026-12-16 · duplicates** · *decided by: human* · SAMN42898525 and SAMN43268702 (WA10 and XM3, KING 0.427), and SAMN53911174 and SAMN53911190 (ZH_03 and ZH_19, KING 0.423), are duplicates although their names differ. KING in this species shows no widespread elevated relatedness: apart from these two pairs, the only pair of passing samples above 0.044 is at 0.159, and nearly all pairs are below 0.03. Each pair is taken to be one fish under two names, possibly a labelling or upload error; the deeper sample of each pair passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/biosamples.tsv` (names).
- **2026-12-16 · sample type** · *decided by: human* · 80 samples (PRJNA1380438): typed *wild*. Pangenome study: the paper and its supplement describe the 80 resequenced fish as wild (abstract; Fig. S5). Records name Chaozhou, Quanzhou, Zhuhai or Zhanjiang in the description; the paper places the 18 Zhanjiang fish in a divergent clade. *Evidence:* [doi:10.1016/j.isci.2026.115539](https://doi.org/10.1016/j.isci.2026.115539); `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 50 samples (PRJNA1149977): typed *wild*. Collected in the coastal waters off Beihai, Zhanjiang, Dongshan, Xiamen and Quanzhou, ten per site, in September–October 2022. The paper notes hatchery releases for stock enhancement along this coast. *Evidence:* [doi:10.3390/ani15050745](https://doi.org/10.3390/ani15050745); `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 10 samples (PRJNA1141615): typed *wild*. Hand-caught in the waters around Wuyu Island, Fujian, in October 2022, all from one catch. *Evidence:* [doi:10.3390/ani14162339](https://doi.org/10.3390/ani14162339); `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: human* · SAMN17188822 (PRJNA688781): typed *wild*. The mitogenome specimen BH201905310002, collected at Weizhou Island, Beihai, Guangxi, in 2019. *Evidence:* [doi:10.1080/23802359.2021.1907804](https://doi.org/10.1080/23802359.2021.1907804); `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN15589920 (PRJNA647536): typed *unknown*. The genome-assembly individual XLZ-2019, a functional female; its record gives no origin and the project links no paper. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
