# micSal · *Micropterus salmoides* — sample QC

150 samples in `sample_sheet.csv`; reference assembly HNU_Msal_1.0.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **125** of 150 |
| Fail: pool-seq | 1 |
| Fail: duplicate | 24 |
| QC pass, *hatchery/farmed stock* | 106 |
| QC pass, *hatchery/farmed stock (possible)* | 3 |
| QC pass, *lab strain/research colony* | 16 |
| Coordinates / place recorded | 0 / 143 |

## Pool-seq (1)

### PRJNA785747 (1)

- **BioProject:** Male DNA pools and female DNA pools.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN23555494 | Female pool | LibraryName = Female pool; SampleName = Female pool | 34.1 | -0.87 |

## Duplicates (24)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN29572937 (JDF_1) | SAMN37286786 (F1) | 0.500 | kinship ≥ 0.49 |
| SAMN29572942 (JDF_6) | SAMN37286740 (M17) | 0.500 | kinship ≥ 0.49 |
| SAMN29572949 (JDF_13) | SAMN37286727 (M4) | 0.500 | kinship ≥ 0.49 |
| SAMN29572954 (JDF_18) | SAMN37286788 (F3) | 0.500 | kinship ≥ 0.49 |
| SAMN29572957 (JDF_21) | SAMN37286733 (M10) | 0.500 | kinship ≥ 0.49 |
| SAMN29572960 (JDF_24) | SAMN37286735 (M12) | 0.500 | kinship ≥ 0.49 |
| SAMN29572968 (YL_2) | SAMN37286796 (F11) | 0.500 | kinship ≥ 0.49 |
| SAMN29572972 (YL_6) | SAMN37286756 (M33) | 0.500 | kinship ≥ 0.49 |
| SAMN29572974 (YL_8) | SAMN37286757 (M34) | 0.500 | kinship ≥ 0.49 |
| SAMN29572975 (YL_9) | SAMN37286800 (F15) | 0.500 | kinship ≥ 0.49 |
| SAMN29572982 (YL_16) | SAMN37286803 (F18) | 0.500 | kinship ≥ 0.49 |
| SAMN29572984 (YL_18) | SAMN37286805 (F20) | 0.500 | kinship ≥ 0.49 |
| SAMN29572986 (YL_20) | SAMN37286750 (M27) | 0.500 | kinship ≥ 0.49 |
| SAMN29572988 (YL_22) | SAMN37286806 (F21) | 0.500 | kinship ≥ 0.49 |
| SAMN29572989 (YL_23) | SAMN37286807 (F22) | 0.500 | kinship ≥ 0.49 |
| SAMN29572994 (YL_28) | SAMN37286810 (F25) | 0.500 | kinship ≥ 0.49 |
| SAMN29572995 (YL_29) | SAMN37286811 (F26) | 0.500 | kinship ≥ 0.49 |
| SAMN29573001 (TL_5) | SAMN37286763 (M40) | 0.500 | kinship ≥ 0.49 |
| SAMN29573003 (TL_7) | SAMN37286764 (M41) | 0.500 | kinship ≥ 0.49 |
| SAMN29573005 (TL_9) | SAMN37286766 (M43) | 0.500 | kinship ≥ 0.49 |
| SAMN29573015 (TL_19) | SAMN37286822 (F37) | 0.500 | kinship ≥ 0.49 |
| SAMN29573035 (TWL_9) | SAMN37286785 (M62) | 0.500 | kinship ≥ 0.49 |
| SAMN29573036 (TWL_10) | SAMN37286768 (M45) | 0.500 | kinship ≥ 0.49 |
| SAMN29573042 (TWL_16) | SAMN37286773 (M50) | 0.500 | kinship ≥ 0.49 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| hatchery/farmed stock | 54 | PRJNA856472 | Fin clips from the four farmed populations of the 2023 Zoological Research paper: the Taiwan breeding population (TWL, Guangzhou Huaxuan Aquatic), the Youlu selected population (YL, Aiyu Breeding, Guangzhou), and the common breeding (TL) and Jiadefeng selected (JDF) populations of Foshan Xinrong Aquatic. That paper places Foshan Xinrong in Guangzhou and the 2024 Genes paper in Foshan, so TL and JDF get the province only. | BioSample; paper: Zoological Research 2023, [doi:10.24272/j.issn.2095-8137.2022.274](https://doi.org/10.24272/j.issn.2095-8137.2022.274); paper: Genes 2024, [doi:10.3390/genes15101307](https://doi.org/10.3390/genes15101307) |
| hatchery/farmed stock | 51 | PRJNA1012887 | Fin clips from 12-month-old males and females, submitted by BGI for a male genome assembly and sex-determination study. Every record gives breed "JDF", but each of the project's 120 WGS runs has the read and base counts of one of the 120 JDF, YL, TL and TWL runs of PRJNA856472: the same fish and data under new records. The 51 here are 10 JDF, 14 YL, 16 TL and 11 TWL fish; 24 of them fail as duplicates of their PRJNA856472 copies (KING 0.500). | BioProject; BioSample; paper: Zoological Research 2023, [doi:10.24272/j.issn.2095-8137.2022.274](https://doi.org/10.24272/j.issn.2095-8137.2022.274) |
| hatchery/farmed stock | 17 | PRJNA748185 | Larvae collected 2023-12-04 in Zhangzhou with strain "Taiwan", sequenced to find sex markers. Zhangzhou Qunfu Biotechnology keeps a Taiwan breeding population (2024 Genes paper); that these larvae came from it is an inference. | BioProject; BioSample; paper: Genes 2024, [doi:10.3390/genes15101307](https://doi.org/10.3390/genes15101307) |
| hatchery/farmed stock | 5 | PRJNA1086802 | Five two-year-old fish of the ZL1f4 population (breed "Zhejiang Black Bass No.1"), collected 2021-11 by the Hangzhou Academy of Agricultural Sciences. The 2026 Turkish Journal of Fisheries and Aquatic Sciences paper describes ZL1f4 as the fourth generation of a line selected for growth, founded in 2017 from the self-reproducing Bolongkeng Reservoir population in Quzhou. | BioProject; BioSample; paper: Turkish Journal of Fisheries and Aquatic Sciences 2026, [doi:10.4194/TRJFAS27297](https://doi.org/10.4194/TRJFAS27297) |
| hatchery/farmed stock | 3 | PRJNA858961 | Fin clips of the NB population of the 2022 Frontiers in Genetics paper, which the paper identifies as the "Youlu No.3" variety bred in 2019 by the Pearl River Fisheries Research Institute; the records give cultivar "Youlu 3". | BioSample; paper: Frontiers in Genetics 2022, [doi:10.3389/fgene.2022.936610](https://doi.org/10.3389/fgene.2022.936610) |
| hatchery/farmed stock (possible) | 3 | PRJNA748185 | Fin-ray samples submitted by Jimei University to the same sex-marker project, with no origin, place or date. Typed as possible farm stock because the project is aquaculture work on a farmed, introduced species. | BioProject; BioSample |
| hatchery/farmed stock (possible) | 1 | PRJNA785747 | A pool of female fin clips from the Protection Station of Polyploid Fish, Hunan Normal University (strain "FFK.HUNNU", one year old). Typed as possible farm stock: a university fish-breeding station. | BioSample |
| lab strain/research colony | 10 | PRJNA856472 | WL: the "US-introduced protospecies" of the 2023 Zoological Research paper, 29 fish obtained from Anhui Zhanglin Fishery Co., Ltd. (Tongling). The paper calls it a wild population introduced from the US and uses it as the unselected reference for four farmed populations; it has the fastest LD decay of the five. The paper does not say whether these fish were themselves imported or bred at the fishery from imported stock. The 2026 Turkish Journal of Fisheries and Aquatic Sciences paper describes Anhui Zhanglin's US-imported stock (its AL population) as a line reproducing in culture since import, and WL and AL group together on kinship. Typed lab strain/research colony on review: a maintained stock line, not farm production or free-living fish. | BioSample; paper: Zoological Research 2023, [doi:10.24272/j.issn.2095-8137.2022.274](https://doi.org/10.24272/j.issn.2095-8137.2022.274); paper: Turkish Journal of Fisheries and Aquatic Sciences 2026, [doi:10.4194/TRJFAS27297](https://doi.org/10.4194/TRJFAS27297) |
| lab strain/research colony | 6 | PRJNA1086802 | Two-year-old fish of the AL (2) and PL (4) populations of the 2026 Turkish Journal of Fisheries and Aquatic Sciences paper, collected 2021-11 by the Hangzhou Academy of Agricultural Sciences. The paper describes both as cultured populations descended from fish introduced from the US, AL by Anhui Zhanglin Fisheries and PL by Panzhihua Laibei Fisheries, kept at the Xiba Base of the Zhejiang Province Fisheries Technology Extension Station and reproducing in culture as inbred lines. The BioProject calls them "introduced cultured populations"; the records give breed "wild". Typed lab strain/research colony on review: maintained stock lines, not farm production or free-living fish. | BioProject; BioSample; paper: Turkish Journal of Fisheries and Aquatic Sciences 2026, [doi:10.4194/TRJFAS27297](https://doi.org/10.4194/TRJFAS27297) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA856472 | 64 | none (64) | sample-name site code + paper (54); project (10) | China: Guangzhou (32); China: Guangdong (22); China: Tongling (10) |
| PRJNA1012887 | 51 | none (51) | geo_loc_name (51) | China (51) |
| PRJNA748185 | 20 | none (20) | none (3); geo_loc_name (17) | China: Zhangzhou (17) |
| PRJNA1086802 | 11 | none (11) | geo_loc_name (11) | China: Hangzhou (5); China: Panzhihua (4); China: Tongling (2) |
| PRJNA858961 | 3 | none (3) | none (3) | – |
| PRJNA785747 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-16 (review tool 0.2.0a1); reviewer 2 finished 2026-12-09 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `9a877c5`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 54 samples (PRJNA856472): typed *hatchery/farmed stock*. Fin clips from the four farmed populations of the 2023 Zoological Research paper: the Taiwan breeding population (TWL, Guangzhou Huaxuan Aquatic), the Youlu selected population (YL, Aiyu Breeding, Guangzhou), and the common breeding (TL) and Jiadefeng selected (JDF) populations of Foshan Xinrong Aquatic. That paper places Foshan Xinrong in Guangzhou and the 2024 Genes paper in Foshan, so TL and JDF get the province only. *Evidence:* [doi:10.24272/j.issn.2095-8137.2022.274](https://doi.org/10.24272/j.issn.2095-8137.2022.274); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 51 samples (PRJNA1012887): typed *hatchery/farmed stock*. Fin clips from 12-month-old males and females, submitted by BGI for a male genome assembly and sex-determination study. Every record gives breed "JDF", but each of the project's 120 WGS runs has the read and base counts of one of the 120 JDF, YL, TL and TWL runs of PRJNA856472: the same fish and data under new records. The 51 here are 10 JDF, 14 YL, 16 TL and 11 TWL fish; 24 of them fail as duplicates of their PRJNA856472 copies (KING 0.500). *Evidence:* [doi:10.24272/j.issn.2095-8137.2022.274](https://doi.org/10.24272/j.issn.2095-8137.2022.274); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 17 samples (PRJNA748185): typed *hatchery/farmed stock*. Larvae collected 2023-12-04 in Zhangzhou with strain "Taiwan", sequenced to find sex markers. Zhangzhou Qunfu Biotechnology keeps a Taiwan breeding population (2024 Genes paper); that these larvae came from it is an inference. *Evidence:* [doi:10.3390/genes15101307](https://doi.org/10.3390/genes15101307); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJNA1086802): typed *hatchery/farmed stock*. Five two-year-old fish of the ZL1f4 population (breed "Zhejiang Black Bass No.1"), collected 2021-11 by the Hangzhou Academy of Agricultural Sciences. The 2026 Turkish Journal of Fisheries and Aquatic Sciences paper describes ZL1f4 as the fourth generation of a line selected for growth, founded in 2017 from the self-reproducing Bolongkeng Reservoir population in Quzhou. *Evidence:* [doi:10.4194/TRJFAS27297](https://doi.org/10.4194/TRJFAS27297); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN29761943, SAMN29761947, SAMN29761948 (PRJNA858961): typed *hatchery/farmed stock*. Fin clips of the NB population of the 2022 Frontiers in Genetics paper, which the paper identifies as the "Youlu No.3" variety bred in 2019 by the Pearl River Fisheries Research Institute; the records give cultivar "Youlu 3". *Evidence:* [doi:10.3389/fgene.2022.936610](https://doi.org/10.3389/fgene.2022.936610); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN20310102, SAMN20310227, SAMN20310276 (PRJNA748185): typed *hatchery/farmed stock (possible)*. Fin-ray samples submitted by Jimei University to the same sex-marker project, with no origin, place or date. Typed as possible farm stock because the project is aquaculture work on a farmed, introduced species. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN23555494 (PRJNA785747): typed *hatchery/farmed stock (possible)*. A pool of female fin clips from the Protection Station of Polyploid Fish, Hunan Normal University (strain "FFK.HUNNU", one year old). Typed as possible farm stock: a university fish-breeding station. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · 10 samples (PRJNA856472): typed *lab strain/research colony*. WL: the "US-introduced protospecies" of the 2023 Zoological Research paper, 29 fish obtained from Anhui Zhanglin Fishery Co., Ltd. (Tongling). The paper calls it a wild population introduced from the US and uses it as the unselected reference for four farmed populations; it has the fastest LD decay of the five. The paper does not say whether these fish were themselves imported or bred at the fishery from imported stock. The 2026 Turkish Journal of Fisheries and Aquatic Sciences paper describes Anhui Zhanglin's US-imported stock (its AL population) as a line reproducing in culture since import, and WL and AL group together on kinship. Typed lab strain/research colony on review: a maintained stock line, not farm production or free-living fish. *Evidence:* [doi:10.24272/j.issn.2095-8137.2022.274](https://doi.org/10.24272/j.issn.2095-8137.2022.274); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · 6 samples (PRJNA1086802): typed *lab strain/research colony*. Two-year-old fish of the AL (2) and PL (4) populations of the 2026 Turkish Journal of Fisheries and Aquatic Sciences paper, collected 2021-11 by the Hangzhou Academy of Agricultural Sciences. The paper describes both as cultured populations descended from fish introduced from the US, AL by Anhui Zhanglin Fisheries and PL by Panzhihua Laibei Fisheries, kept at the Xiba Base of the Zhejiang Province Fisheries Technology Extension Station and reproducing in culture as inbred lines. The BioProject calls them "introduced cultured populations"; the records give breed "wild". Typed lab strain/research colony on review: maintained stock lines, not farm production or free-living fish. *Evidence:* [doi:10.4194/TRJFAS27297](https://doi.org/10.4194/TRJFAS27297); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
