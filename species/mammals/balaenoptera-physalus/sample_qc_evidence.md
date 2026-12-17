# balPhy · *Balaenoptera physalus* — sample QC

99 samples in `sample_sheet.csv`; reference assembly mBalPhy2.hap1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **97** of 99 |
| Fail: duplicate | 2 |
| QC pass, *wild* | 96 |
| QC pass, *lab strain/research colony* | 1 |
| Coordinates / place recorded | 38 / 59 |

## Duplicates (2)

KING ≥ 0.49, or KING > 0.354 with name-match evidence, or judged a duplicate on review at any KING (see the decision log). The deepest sample of each set passes unless the decision log names the sample to keep.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN20133633 (F89018) | SAMN27398039 (F8918) | 0.243 | duplicate on review; see the decision log |
| SAMN20133646 (F8901) | SAMN20193013 (F8902) | 0.447 | duplicate on review; see the decision log |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 50 | PRJNA938516 | Remote skin biopsies from free-ranging fin whales, 1995–2017: the eastern North Pacific whales collected by the NOAA Southwest Fisheries Science Center under US permits, the Gulf of California whales by PRIMMA-UABCS under Mexican permits. Each record gives the date and permit; sample IDs carry a location code (ENPAK, ENPBC, ENPCA, ENPOR, ENPWA, GOC). | BioSample; paper: Nature Communications 2023, [doi:10.1038/s41467-023-40052-z](https://doi.org/10.1038/s41467-023-40052-z) |
| wild | 38 | PRJNA740292 | Whales caught in Icelandic waters: the 1989 whales under a scientific whaling permit, the 2009 and 2018 whales in licensed commercial whaling. Each record gives the catch date, coordinates and sex, matching the paper's Table S1. Table S1 writes the 1989 IDs with three digits (F89001); some records shorten them (F8901), so F8918 and F89018 are both the paper's whale F89018. | BioSample; paper: Molecular Biology and Evolution 2022, [doi:10.1093/molbev/msac094](https://doi.org/10.1093/molbev/msac094), Table S1 |
| wild | 7 | PRJNA1268741 | Skin from dart biopsies of free-ranging fin whales: six Mediterranean whales sampled in 2018–2019 under an Italian research permit, and SOC01, one of seven Sea of Cortez (Gulf of California) whales the paper newly sequenced; the paper does not describe the Sea of Cortez sampling separately. | BioSample; paper: Genome Biology and Evolution 2026, [doi:10.1093/gbe/evag084](https://doi.org/10.1093/gbe/evag084) |
| wild | 1 | PRJNA72723 | FinWhale-01, sequenced for the 2014 minke whale genome paper: tissue from a dead stranded fin whale, collected by the NOAA Southwest Fisheries Science Center (SWFSC 134239). | BioSample; paper: Nature Genetics 2014, [doi:10.1038/ng.2835](https://doi.org/10.1038/ng.2835) |
| wild | 1 | PRJNA72723 | FinWhale-02, the fin whale genome of the 2017 FGF gene-family paper: a whale accidentally killed and investigated by the Korean maritime police. The paper gives no place or date. | paper: Scientific Reports 2017, [doi:10.1038/srep40233](https://doi.org/10.1038/srep40233) |
| wild | 1 | PRJNA512907 | Muscle from a female collected by The Marine Mammal Center under the NMFS Marine Mammal Health and Stranding Response Program permit (18786-04). No stranding place or date is given. | BioSample; DNA Zoo [README.json](https://dnazoo.s3.wasabisys.com/Balaenoptera_physalus/README.json) |
| lab strain/research colony | 1 | PRJNA389516 | A fin whale cell culture sequenced for the 2018 rorqual genome paper; the paper says its whale cell cultures were established by the first author in 1969–1974 but does not say where or how this whale was sampled. Typed lab strain/research colony as for the blue whale cell line from the same paper: a cell line held in laboratory culture for some 50 years is a risky basis for conservation genetics, and is better kept out of the default sample set. | paper: Science Advances 2018, [doi:10.1126/sciadv.aap9873](https://doi.org/10.1126/sciadv.aap9873) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA938516 | 50 | none (50) | geo_loc_name (43); paper (decision log) (7) | USA: outside coast of Alaska (12); USA: outside coast of California (9); Mexico: Bahia de Loreto, Gulf of California (6); Mexico: Bahia de Los Angeles, Gulf of California (5); +8 more |
| PRJNA740292 | 38 | lat_lon (38) | none (38) | – |
| PRJNA1268741 | 7 | none (7) | geo_loc_name (6); paper (decision log) (1) | Italy: Ligurian sea (6); Mexico: Gulf of California (1) |
| PRJNA72723 | 2 | none (2) | geo_loc_name (1); project (1) | Pacific Ocean: USA, west coast (1); South Korea (1) |
| PRJNA389516 | 1 | none (1) | none (1) | – |
| PRJNA512907 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN20133632 | pass | high missingness (f_miss 0.22) |
| SAMN20133633 | fail | high missingness (f_miss 0.24) |
| SAMN20192972 | pass | excess heterozygosity (het_f -0.21) |
| SAMN20193070 | pass | excess heterozygosity (het_f -0.10) |
| SAMN20193124 | pass | excess heterozygosity (het_f -0.30) |
| SAMN20322173 | pass | excess heterozygosity (het_f -0.18) |
| SAMN20322261 | pass | excess heterozygosity (het_f -0.12) |
| SAMN20325795 | pass | high missingness (f_miss 0.23) |
| SAMN20516725 | pass | excess heterozygosity (het_f -0.26) |
| SAMN20858611 | pass | excess heterozygosity (het_f -0.13) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-12-03). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-15 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `7ede9c1`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sequencing batch** · *decided by: human* · Ten runs of 1989 whales (F89018, F89019, F89020, F89030–F89033, F89035, F89036, F89038) form one sequencing batch. Each has 286–345 M read pairs of 2×151 bp, against 116–193 M for the project's other 28 runs; 22–29% read duplicates, against 5–14% for the other 28 except F8901 (26%); and mostly 93–96% properly paired reads (F89035: 99%), against 96–99%. Nine of the ten show excess heterozygosity (het_f -0.10 to -0.30); of the species' other 89 samples only F8908 does (-0.13). F89018 is the same whale as F8918, which was sequenced outside the batch, yet their KING is 0.243. The cause has not been tested: a mixed-DNA source and a library or sequencing artifact both fit these summary statistics, and allele balance at heterozygous sites, or a contamination estimate on the alignments, would tell them apart. The ten keep their QC status (F89018 fails as a duplicate) and carry a note. *Evidence:* `sample_qc/runs.tsv` (read counts, read lengths, library names); `sample_qc/genomeark/qc_report.tsv`; `sample_qc/genomeark/individuals.het`; `sample_qc/genomeark/plink.king`.
- **2026-12-17 · duplicates** · *decided by: human* · Two pairs of 1989 Icelandic samples are duplicates. F8901 and F8902 (SAMN20133646, SAMN20193013; KING 0.447) are listed in the paper's Table S1 as two whales (F89001, F89002), caught on 19 and 21 June 1989 at different positions, but neither has any other kinship above 0.021 in the species; their libraries have consecutive names (UKDSW05338, UKDSW05339). The deeper sample, F8902, passes. F8918 and F89018 (SAMN27398039, SAMN20133633) are one whale by Table S1, which lists only F89018, and their runs share the library name EDSW100007416-1A. Their kinship is 0.243, and the F89018 run shows excess heterozygosity (het_f -0.15). That run is one of ten high-output 2×151 runs of 1989 whales, nine of them with excess heterozygosity and all with 22–29% read duplicates, against 19% or less for every other run in the species but one (F8901, 26%). F8918 passes, although it is the shallower sample, because its run matches the other runs. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/individuals.het`; `sample_qc/genomeark/individuals.idepth`; `sample_qc/genomeark/qc_report.tsv`; `sample_qc/runs.tsv` (library names, read lengths); paper Table S1.
- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · Seven eastern North Pacific biopsy records give only "Pacific Ocean"; their sample IDs carry the 2023 paper's location codes (ENPCA, ENPOR, ENPWA), so the place is set to the matching coast. SOC01 records "USA: Gulf of California"; the Gulf of California is in Mexico, so the country is corrected.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 50 samples (PRJNA938516): typed *wild*. Remote skin biopsies from free-ranging fin whales, 1995–2017: the eastern North Pacific whales collected by the NOAA Southwest Fisheries Science Center under US permits, the Gulf of California whales by PRIMMA-UABCS under Mexican permits. Each record gives the date and permit; sample IDs carry a location code (ENPAK, ENPBC, ENPCA, ENPOR, ENPWA, GOC). *Evidence:* [doi:10.1038/s41467-023-40052-z](https://doi.org/10.1038/s41467-023-40052-z); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 38 samples (PRJNA740292): typed *wild*. Whales caught in Icelandic waters: the 1989 whales under a scientific whaling permit, the 2009 and 2018 whales in licensed commercial whaling. Each record gives the catch date, coordinates and sex, matching the paper's Table S1. Table S1 writes the 1989 IDs with three digits (F89001); some records shorten them (F8901), so F8918 and F89018 are both the paper's whale F89018. *Evidence:* [doi:10.1093/molbev/msac094](https://doi.org/10.1093/molbev/msac094); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 7 samples (PRJNA1268741): typed *wild*. Skin from dart biopsies of free-ranging fin whales: six Mediterranean whales sampled in 2018–2019 under an Italian research permit, and SOC01, one of seven Sea of Cortez (Gulf of California) whales the paper newly sequenced; the paper does not describe the Sea of Cortez sampling separately. *Evidence:* [doi:10.1093/gbe/evag084](https://doi.org/10.1093/gbe/evag084); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN02192672 (PRJNA72723): typed *wild*. FinWhale-01, sequenced for the 2014 minke whale genome paper: tissue from a dead stranded fin whale, collected by the NOAA Southwest Fisheries Science Center (SWFSC 134239). *Evidence:* [doi:10.1038/ng.2835](https://doi.org/10.1038/ng.2835); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN04486080 (PRJNA72723): typed *wild*. FinWhale-02, the fin whale genome of the 2017 FGF gene-family paper: a whale accidentally killed and investigated by the Korean maritime police. The paper gives no place or date. *Evidence:* [doi:10.1038/srep40233](https://doi.org/10.1038/srep40233).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN23245407 (PRJNA512907): typed *wild*. Muscle from a female collected by The Marine Mammal Center under the NMFS Marine Mammal Health and Stranding Response Program permit (18786-04). No stranding place or date is given. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN07201755 (PRJNA389516): typed *lab strain/research colony*. A fin whale cell culture sequenced for the 2018 rorqual genome paper; the paper says its whale cell cultures were established by the first author in 1969–1974 but does not say where or how this whale was sampled. Typed lab strain/research colony as for the blue whale cell line from the same paper: a cell line held in laboratory culture for some 50 years is a risky basis for conservation genetics, and is better kept out of the default sample set. *Evidence:* [doi:10.1126/sciadv.aap9873](https://doi.org/10.1126/sciadv.aap9873).
