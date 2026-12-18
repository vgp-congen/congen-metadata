# aulStu · *Aulonocara stuartgranti* — sample QC

35 samples in `sample_sheet.csv`; reference assembly fAulStu2.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **35** of 35 |
| QC pass, *wild* | 4 |
| QC pass, *wild (possible)* | 2 |
| QC pass, *cross/hybrid* | 24 |
| QC pass, *lab strain/research colony (possible)* | 4 |
| QC pass, *unknown* | 1 |
| Coordinates / place recorded | 28 / 34 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 4 | PRJEB21343 | Four fish collected in Lake Malawi in February 2016 and January 2017: Kampango Point and Viking Reef near Nkhata Bay, and Thumbi West Rock Garden in Lake Malawi National Park. Each record names the site, three with coordinates. The project describes samples collected under permits and an access and benefit sharing agreement with the Government of Malawi. | BioProject; BioSample |
| wild (possible) | 2 | PRJEB1254 | The father and mother of a parent-offspring trio from the Usisya region of Lake Malawi, listed as the A. stuartgranti "Lake Malawi trio" in the 2018 Malawi cichlid paper's BioSample table. The paper reared offspring of three species and sequenced both parents and one offspring; it does not say whether these parents were caught in the lake. A laboratory strain of A. stuartgranti originally collected near Usisya also exists (Genetics 2026), so the pair may have come from aquarium stock. | BioSample; paper: Nature Ecology & Evolution 2018, [doi:10.1038/s41559-018-0717-x](https://doi.org/10.1038/s41559-018-0717-x), Supplementary Information (Table 4); paper: Genetics 2026, [doi:10.1093/genetics/iyag300](https://doi.org/10.1093/genetics/iyag300) |
| cross/hybrid | 24 | PRJEB48145 | Project "WGS from laboratory crosses of cichlid fish": fish from laboratory crosses made to map traits. | project |
| lab strain/research colony (possible) | 3 | PRJEB1254 | Offspring of the Usisya pair, bred in captivity: SAMEA1920098 is the trio offspring in the 2018 paper's BioSample table, and two later records are named "female offspring 1" and "2", with the same Usisya region. Typed as laboratory-bred fish, as for the Salima offspring of A. calliptera. | BioSample; paper: Nature Ecology & Evolution 2018, [doi:10.1038/s41559-018-0717-x](https://doi.org/10.1038/s41559-018-0717-x), Supplementary Information (Table 4) |
| lab strain/research colony (possible) | 1 | PRJEB21343 | A fish from the Bangor University aquarium, submitted with the Lake Malawi field samples of the cichlid project. The record gives no collection date or origin. Typed as for the Bangor aquarium fish of A. calliptera. | BioSample |
| unknown | 1 | PRJEB1254 | Record named "Aulonocara stuartgranti maisoni", with the description "No collection site info". It is not in the 2018 paper's BioSample table, and nothing found says where the fish came from. | BioSample; paper: Nature Ecology & Evolution 2018, [doi:10.1038/s41559-018-0717-x](https://doi.org/10.1038/s41559-018-0717-x), Supplementary Information (Table 4) |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB48145 | 24 | geographic location (latitude/longitude) (24) | geographic location (country, region) (24) | United Kingdom: CAMBRIDGE UNIVERSITY / AQUARIA FACILITY (24) |
| PRJEB1254 | 6 | none (6) | none (1); sample description field + project (5) | Malawi: Usisya region (5) |
| PRJEB21343 | 5 | paper (decision log) (4); none (1) | paper (decision log) (5) | Malawi: Lake Malawi, Nkhata Bay, Viking Reef (2); Malawi: Lake Malawi, Nkhata Bay, Kampango Point (1); Malawi: Lake Malawi National Park, Thumbi West Rock Garden (1); United Kingdom: Bangor, Bangor University aquarium (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

- **Data use:** 30 samples (PRJEB1254, PRJEB48145) are a pre-publication release; check the project's terms before publishing.

| Sample | QC | Flags |
|---|---|---|
| SAMEA115844138 | pass | excess heterozygosity (het_f -0.47) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-08 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `9efc16a`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · The Lake Malawi field fish and the Bangor aquarium fish give their site and coordinates only in the free-text sample description; the place field says "Malawi" or "not provided". Places and coordinates are taken from the description.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA117805487, SAMEA117805547, SAMEA117805548, SAMEA117806099 (PRJEB21343): typed *wild*. Four fish collected in Lake Malawi in February 2016 and January 2017: Kampango Point and Viking Reef near Nkhata Bay, and Thumbi West Rock Garden in Lake Malawi National Park. Each record names the site, three with coordinates. The project describes samples collected under permits and an access and benefit sharing agreement with the Government of Malawi. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA1920096, SAMEA1920097 (PRJEB1254): typed *wild (possible)*. The father and mother of a parent-offspring trio from the Usisya region of Lake Malawi, listed as the A. stuartgranti "Lake Malawi trio" in the 2018 Malawi cichlid paper's BioSample table. The paper reared offspring of three species and sequenced both parents and one offspring; it does not say whether these parents were caught in the lake. A laboratory strain of A. stuartgranti originally collected near Usisya also exists (Genetics 2026), so the pair may have come from aquarium stock. *Evidence:* [doi:10.1038/s41559-018-0717-x](https://doi.org/10.1038/s41559-018-0717-x); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 24 samples (PRJEB48145): typed *cross/hybrid*. Project "WGS from laboratory crosses of cichlid fish": fish from laboratory crosses made to map traits. *Evidence:* `sample_qc/bioprojects.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA1920098, SAMEA2661292, SAMEA2661294 (PRJEB1254): typed *lab strain/research colony (possible)*. Offspring of the Usisya pair, bred in captivity: SAMEA1920098 is the trio offspring in the 2018 paper's BioSample table, and two later records are named "female offspring 1" and "2", with the same Usisya region. Typed as laboratory-bred fish, as for the Salima offspring of A. calliptera. *Evidence:* [doi:10.1038/s41559-018-0717-x](https://doi.org/10.1038/s41559-018-0717-x); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA117806133 (PRJEB21343): typed *lab strain/research colony (possible)*. A fish from the Bangor University aquarium, submitted with the Lake Malawi field samples of the cichlid project. The record gives no collection date or origin. Typed as for the Bangor aquarium fish of A. calliptera. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA1877489 (PRJEB1254): typed *unknown*. Record named "Aulonocara stuartgranti maisoni", with the description "No collection site info". It is not in the 2018 paper's BioSample table, and nothing found says where the fish came from. *Evidence:* [doi:10.1038/s41559-018-0717-x](https://doi.org/10.1038/s41559-018-0717-x); `sample_qc/biosamples.tsv`.
