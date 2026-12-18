# cucCan · *Cuculus canorus* — sample QC

323 samples in `sample_sheet.csv`; reference assembly bCucCan1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **304** of 323 |
| Fail: QC problem | 15 |
| Fail: duplicate | 4 |
| QC pass, *wild* | 304 |
| Coordinates / place recorded | 217 / 323 |

## QC problems (15)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN15783692 | 114_CC_BTO_ENG_M | low mapping rate (77%) | 1 of 2 | 9.1 | 0.077 | 77.5 |
| SAMN15783695 | 117_CC_BTO_ENG_M | low mapping rate (87%) | 1 of 2 | 8.7 | 0.069 | 87.0 |
| SAMN15783698 | 120_CC_BTO_ENG_F | low mapping rate (87%) | 1 of 2 | 10.0 | 0.050 | 87.0 |
| SAMN16824929 | 121_CC_BTO_ENG_M | low mapping rate (88%) | 1 of 2 | 10.7 | 0.048 | 87.9 |
| SAMN16824937 | 129_CC_BTO_ENG_M | low mapping rate (87%) | 1 of 2 | 12.3 | 0.057 | 87.4 |
| SAMN16824940 | 132_CC_BTO_ENG_M | low mapping rate (81%) | 1 of 2 | 9.1 | 0.064 | 80.7 |
| SAMN16824941 | 133_CC_BTO_ENG_M | low mapping rate (80%) | 1 of 2 | 9.7 | 0.068 | 80.3 |
| SAMN16824943 | 135_CC_BTO_ENG_M | low mapping rate (89%) | 1 of 2 | 11.9 | 0.067 | 88.7 |
| SAMN16824945 | 137_CC_BTO_ENG_M | low mapping rate (78%) | 1 of 2 | 8.7 | 0.073 | 78.4 |
| SAMN16824947 | 139_CC_BTO_BLR_M | low mapping rate (69%) | 1 of 2 | 7.7 | 0.080 | 69.4 |
| SAMN18521658 | 222_CC_IBS_CHN_F | low mapping rate (77%) | 1 of 2 | 5.6 | 0.098 | 76.5 |
| SAMN18521663 | 227_CC_IBS_CHN_M | low mapping rate (75%) | 1 of 2 | 10.3 | 0.047 | 74.8 |
| SAMN18521675 | 239_CC_ORW_CHN_F | low mapping rate (87%) | 1 of 2 | 11.3 | 0.053 | 86.9 |
| SAMN18521677 | 241_CC_ORW_CHN_M | low mapping rate (83%) | 1 of 2 | 9.7 | 0.060 | 83.0 |
| SAMN18521680 | 244_CC_ORW_CHN_M | low mapping rate (86%) | 1 of 2 | 10.3 | 0.048 | 85.7 |

## Duplicates (4)

KING ≥ 0.49, or KING > 0.354 with name-match evidence or judged a duplicate on review (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN14589825 (064_CC_GRW_BGR_M) | SAMN14589838 (077_CC_MSH_BGR_M) | 0.491 | kinship ≥ 0.49 |
| SAMN18520273 (192_CC_ORW_CHN_F) | SAMN18520269 (188_CC_ORW_CHN_F) | 0.485 | duplicate on review; see the decision log |
| SAMN18520291 (210_CC_ORW_CHN_F) | SAMN18520290 (209_CC_ORW_CHN_F) | 0.478 | duplicate on review; see the decision log |
| SAMN18521682 (246_CB_ASC_CHN_F) | SAMN18520298 (217_CB_ASC_CHN_F) | 0.483 | duplicate on review; see the decision log |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 168 | PRJNA614488 | Eggs, embryos, nestlings and adults from the Wolf lab's cuckoo projects, collected across Eurasia; records name the host species whose nest the cuckoo came from ('gens' in the ecotype field). Some records give the subspecies C. c. bakeri. | BioProject; BioSample |
| wild | 69 | PRJNA1170950, PRJNA614488 | Eggs, embryos, nestlings and adults from the Wolf lab's cuckoo projects, collected across Eurasia; records name the host species whose nest the cuckoo came from ('gens' in the ecotype field). | BioProject; BioSample |
| wild | 52 | PRJNA973617, PRJNA614488 | Female cuckoos for the 2024 plumage-polymorphism paper: 22 gray and rufous females from one locality in Hungary (Apaj), 16 historical specimens from the Berlin Natural History Museum (dry toepad skin), and females from elsewhere in the range. | BioSample; paper: Science Advances 2024, [doi:10.1126/sciadv.adl5255](https://doi.org/10.1126/sciadv.adl5255) |
| wild | 33 | PRJNA1170948, PRJNA614488 | Eggs, embryos, nestlings and adults from the Wolf lab's cuckoo projects, collected across Eurasia; records name the host species whose nest the cuckoo came from ('gens' in the ecotype field). | BioProject; BioSample |
| wild | 1 | PRJNA212870 | The 2014 avian comparative-genomics bird (BGI_N303): a male from Denmark. The record gives no source beyond the country. | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA614488 | 168 | none (62); lat_lon (106) | geo_loc_name (139); sample-name country code (decision log) (29) | China (43); Russia (41); Bulgaria (18); United Kingdom (18); +11 more |
| PRJNA1170950, PRJNA614488 | 69 | lat_lon (42); none (27) | geo_loc_name (51); sample-name country code (decision log) (18) | China (38); Finland (8); Bulgaria (6); Russia (6); +6 more |
| PRJNA973617 | 38 | lat_lon (38) | geo_loc_name (38) | Hungary (22); Russia (6); Ukraine (2); Estonia (1); +7 more |
| PRJNA1170948, PRJNA614488 | 32 | lat_lon (19); none (13) | geo_loc_name (24); sample-name country code (decision log) (8) | China (10); Bulgaria (7); Finland (5); Hungary (3); +4 more |
| PRJNA614488, PRJNA973617 | 14 | none (3); lat_lon (11) | geo_loc_name (14) | Russia (12); United Kingdom (2) |
| PRJNA212870 | 1 | none (1) | country (1) | Denmark (1) |
| PRJNA1170948 | 1 | lat_lon (1) | geo_loc_name (1) | Russia (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN02298149 | pass | excess heterozygosity (het_f -0.68) |
| SAMN14427344 | pass | excess heterozygosity (het_f -0.71) |
| SAMN14427349 | pass | excess heterozygosity (het_f -0.74) |
| SAMN15783695 | fail | excess heterozygosity (het_f -0.22) |
| SAMN16824930 | pass | excess heterozygosity (het_f -0.23) |
| SAMN16824937 | fail | excess heterozygosity (het_f -0.34) |
| SAMN35327862 | pass | high missingness (f_miss 0.21) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-10 (review tool 0.2.0a1); reviewer 2 finished 2026-12-11 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-10 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `ca0a559`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · duplicates** · *decided by: human* · Three pairs of Chinese nestlings are duplicates despite their different names and isolate IDs: 188 and 192 (SAMN18520269, SAMN18520273; KING 0.485; same site, 2020), 209 and 210 (SAMN18520290, SAMN18520291; KING 0.478; sites about 13 km apart, 2019) and 217 and 246 (SAMN18520298, SAMN18521682; KING 0.483; same site, 2020, though their records give different egg types). Most pairs in this species are near 0.04. Both 209 and 210 are also about 0.40 with 239 (SAMN18521675), which fails for its low mapping rate. The deepest sample of each pair passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/qc_report.tsv`; `sample_qc/biosamples.tsv` (isolate, site, year, egg type).
- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · The fourth part of each Wolf-lab sample name is a country code (e.g. 064_CC_GRW_BGR_M, Bulgaria). In the 229 samples that have both a recorded country and a coded name, the two agree every time. The 55 samples with no place in their record get the country from that code (BGR Bulgaria, FIN Finland, CHN China, POL Poland, SPA Spain, CZE Czech Republic, HUN Hungary, DEU Germany). *Evidence:* `sample_qc/runs.tsv` (sample names); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 168 samples (PRJNA614488): typed *wild*. Eggs, embryos, nestlings and adults from the Wolf lab's cuckoo projects, collected across Eurasia; records name the host species whose nest the cuckoo came from ('gens' in the ecotype field). Some records give the subspecies C. c. bakeri. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 69 samples (PRJNA1170950, PRJNA614488): typed *wild*. Eggs, embryos, nestlings and adults from the Wolf lab's cuckoo projects, collected across Eurasia; records name the host species whose nest the cuckoo came from ('gens' in the ecotype field). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 52 samples (PRJNA973617, PRJNA614488): typed *wild*. Female cuckoos for the 2024 plumage-polymorphism paper: 22 gray and rufous females from one locality in Hungary (Apaj), 16 historical specimens from the Berlin Natural History Museum (dry toepad skin), and females from elsewhere in the range. *Evidence:* [doi:10.1126/sciadv.adl5255](https://doi.org/10.1126/sciadv.adl5255); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 33 samples (PRJNA1170948, PRJNA614488): typed *wild*. Eggs, embryos, nestlings and adults from the Wolf lab's cuckoo projects, collected across Eurasia; records name the host species whose nest the cuckoo came from ('gens' in the ecotype field). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN02298149 (PRJNA212870): typed *wild*. The 2014 avian comparative-genomics bird (BGI_N303): a male from Denmark. The record gives no source beyond the country. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
