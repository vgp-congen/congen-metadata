# astCal · *Astatotilapia calliptera* — sample QC

149 samples in `sample_sheet.csv`; reference assembly fAstCal68.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **149** of 149 |
| QC pass, *wild* | 123 |
| QC pass, *wild (possible)* | 2 |
| QC pass, *cross/hybrid* | 19 |
| QC pass, *lab strain/research colony (possible)* | 5 |
| Coordinates / place recorded | 23 / 149 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 106 | PRJEB27804 | Population samples of Astatotilapia calliptera from Lake Masoko (Kisiba), a crater lake in southern Tanzania, where littoral and benthic ecomorphs are diverging along a depth gradient. The project describes them as further population samples from the lake for GWAS; 81 records give each fish's ecomorph (littoral, intermediate or benthic). No paper found names this project; Lake Masoko studies by the same group collect fish in the lake with nets and SCUBA. | BioProject; BioSample |
| wild | 9 | PRJEB21343 | Fish collected in 2017 from Lake Malombe (Chimwala), Malawi, and crater Lake Kingiri, Tanzania; each record gives the lake, site and depth zone. The project describes samples collected under permits and an access and benefit sharing agreement with the Government of Malawi. | BioProject; BioSample |
| wild | 5 | PRJEB1254 | River and lake populations of the Lake Malawi catchment, listed as field-collected samples ("A. calliptera Malawi catchment") in the 2018 Malawi cichlid paper's BioSample table. Each record names its site. | paper: Nature Ecology & Evolution 2018, [doi:10.1038/s41559-018-0717-x](https://doi.org/10.1038/s41559-018-0717-x), Supplementary Information (Table 4) |
| wild | 3 | PRJEB48921 | Three fish from the project's 2021 Tanzanian field samples: Astatotilapia from several crater lakes and from Lake Rukwa and its inflowing rivers. The records give no locality; the subject IDs begin 2021acTZ. | BioProject; BioSample |
| wild (possible) | 2 | PRJEB1254 | Two fish whose records name the lower and upper Itupi river, southern Tanzania. They are not in the 2018 paper's sample table. Two named sites along one river suggest field sampling, but an A. calliptera laboratory strain derived from the Itupi river is also in use (Genetics 2026). | BioSample; paper: Genetics 2026, [doi:10.1093/genetics/iyag300](https://doi.org/10.1093/genetics/iyag300) |
| cross/hybrid | 19 | PRJEB48145 | Project "WGS from laboratory crosses of cichlid fish": fish from laboratory crosses made to map traits. | project |
| lab strain/research colony (possible) | 4 | PRJEB48145 | Four adult females sampled on 15 March 2019 in the laboratory-cross project, three labelled F0 (founders, Madingley aquarium) and one from the Bangor University aquarium. The records do not say whether the founders were wild-caught or from laboratory stocks; the group's A. calliptera crosses use lab-reared fish of strains originally collected in the wild (Genetics 2026). | BioSample; paper: Genetics 2026, [doi:10.1093/genetics/iyag300](https://doi.org/10.1093/genetics/iyag300) |
| lab strain/research colony (possible) | 1 | PRJEB1254 | The record is named "A. calliptera Salima female offspring": a fish bred in captivity from Salima (Lake Malawi) stock. It is not in the 2018 paper's sample table, which used aquarium-bred trios from wild-caught parents; nothing says whether this fish's parents were wild-caught. Typed lab strain/research colony (possible) on review, as a laboratory-bred fish. | BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB27804 | 106 | none (106) | project (106) | Tanzania: Lake Masoko (106) |
| PRJEB48145 | 23 | geographic location (latitude/longitude) (23) | geographic location (country, region) (23) | United Kingdom: CAMBRIDGE UNIVERSITY / AQUARIA FACILITY (12); United Kingdom: UNIVERSITY OF CAMBRIDGE / MADINGLEY FISH TANK (10); United Kingdom: BANGOR UNIVERSITY / AQUARIA FACILITY (1) |
| PRJEB21343 | 9 | none (9) | paper (decision log) (9) | Tanzania: Lake Kingiri (5); Malawi: Lake Malombe, Chimwala (4) |
| PRJEB1254 | 8 | none (8) | sample description field + project (8) | Tanzania: Mbaka River (1); Malawi: Salima (1); Malawi/Tanzania: Songwe River, site 81 (1); Malawi: South Rukuru River, site 30 (1); +4 more |
| PRJEB48921 | 3 | none (3) | project (3) | Tanzania (3) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

- **Data use:** 140 samples (PRJEB1254, PRJEB27804, PRJEB48145, PRJEB48921) are a pre-publication release; check the project's terms before publishing.

| Sample | QC | Flags |
|---|---|---|
| SAMEA11293783 | pass | high depth for the species (54.2×) |
| SAMEA11293784 | pass | high depth for the species (55.5×) |
| SAMEA11293785 | pass | high depth for the species (48.9×) |
| SAMEA115844153 | pass | excess heterozygosity (het_f -0.21) |
| SAMEA117806043 | pass | excess heterozygosity (het_f -0.23) |
| SAMEA117806044 | pass | excess heterozygosity (het_f -0.24) |
| SAMEA117806046 | pass | excess heterozygosity (het_f -0.23) |
| SAMEA117806047 | pass | excess heterozygosity (het_f -0.34) |
| SAMEA2661295 | pass | excess heterozygosity (het_f -0.16) |
| SAMEA2661383 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA2661389 | pass | excess heterozygosity (het_f -0.19) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-14 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `ec822f4`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · The nine 2017 fish take their lake from the record's sample description (for example "Malawi : Lake Malombe : Lake Malombe : Chimwala"); the country field alone gives only Malawi or Tanzania. *Evidence:* BioSample sample_description (PRJEB21343).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 106 samples (PRJEB27804): typed *wild*. Population samples of Astatotilapia calliptera from Lake Masoko (Kisiba), a crater lake in southern Tanzania, where littoral and benthic ecomorphs are diverging along a depth gradient. The project describes them as further population samples from the lake for GWAS; 81 records give each fish's ecomorph (littoral, intermediate or benthic). No paper found names this project; Lake Masoko studies by the same group collect fish in the lake with nets and SCUBA. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 9 samples (PRJEB21343): typed *wild*. Fish collected in 2017 from Lake Malombe (Chimwala), Malawi, and crater Lake Kingiri, Tanzania; each record gives the lake, site and depth zone. The project describes samples collected under permits and an access and benefit sharing agreement with the Government of Malawi. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJEB1254): typed *wild*. River and lake populations of the Lake Malawi catchment, listed as field-collected samples ("A. calliptera Malawi catchment") in the 2018 Malawi cichlid paper's BioSample table. Each record names its site. *Evidence:* [doi:10.1038/s41559-018-0717-x](https://doi.org/10.1038/s41559-018-0717-x).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA12814437, SAMEA12814442, SAMEA12814443 (PRJEB48921): typed *wild*. Three fish from the project's 2021 Tanzanian field samples: Astatotilapia from several crater lakes and from Lake Rukwa and its inflowing rivers. The records give no locality; the subject IDs begin 2021acTZ. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA3388877, SAMEA3388878 (PRJEB1254): typed *wild (possible)*. Two fish whose records name the lower and upper Itupi river, southern Tanzania. They are not in the 2018 paper's sample table. Two named sites along one river suggest field sampling, but an A. calliptera laboratory strain derived from the Itupi river is also in use (Genetics 2026). *Evidence:* [doi:10.1093/genetics/iyag300](https://doi.org/10.1093/genetics/iyag300); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 19 samples (PRJEB48145): typed *cross/hybrid*. Project "WGS from laboratory crosses of cichlid fish": fish from laboratory crosses made to map traits. *Evidence:* `sample_qc/bioprojects.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA11293783, SAMEA11293784, SAMEA11293785, SAMEA11293788 (PRJEB48145): typed *lab strain/research colony (possible)*. Four adult females sampled on 15 March 2019 in the laboratory-cross project, three labelled F0 (founders, Madingley aquarium) and one from the Bangor University aquarium. The records do not say whether the founders were wild-caught or from laboratory stocks; the group's A. calliptera crosses use lab-reared fish of strains originally collected in the wild (Genetics 2026). *Evidence:* [doi:10.1093/genetics/iyag300](https://doi.org/10.1093/genetics/iyag300); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: human* · SAMEA2661295 (PRJEB1254): typed *lab strain/research colony (possible)*. The record is named "A. calliptera Salima female offspring": a fish bred in captivity from Salima (Lake Malawi) stock. It is not in the 2018 paper's sample table, which used aquarium-bred trios from wild-caught parents; nothing says whether this fish's parents were wild-caught. Typed lab strain/research colony (possible) on review, as a laboratory-bred fish. *Evidence:* `sample_qc/biosamples.tsv`.
