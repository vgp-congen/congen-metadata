# neoNeb · *Neofelis nebulosa* — sample QC

31 samples in `sample_sheet.csv`; reference assembly mNeoNeb1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **23** of 31 |
| Fail: non-WGS data | 1 |
| Fail: QC problem | 2 |
| Fail: duplicate | 5 |
| QC pass, *wild* | 2 |
| QC pass, *captive breeding* | 5 |
| QC pass, *captive, origin unknown* | 2 |
| QC pass, *unknown* | 14 |
| Coordinates / place recorded | 4 / 10 |

## Non-WGS data (1)

### Hi-C or Chicago (1; source: run library name)

Run library NNE20_HIC.

| Sample | Name | Run library names |
|---|---|---|
| SAMN32324429 | Neofelis_nebulosa_nebulosa-genomic_HIC | NNE20_HIC |

## QC problems (2)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN12307471 | Mainland Clouded Leopard | high missingness (f_miss 0.20) | 1 of 2 | 10.6 | 0.204 | 99.3 |
| SAMN14352199 | Neofelis_nebulosa | low depth (4.0×) | 2 of 2 | 4.0 | 0.191 | 100.0 |

## Duplicates (5)

KING ≥ 0.49, or KING > 0.354 with name-match evidence or judged a duplicate on review (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN32324408 (Neofelis_nebulosa_nebulosa-S2) | SAMN32324409 (Neofelis_nebulosa_nebulosa-S3) | 0.475 | duplicate on review; see the decision log |
| SAMN32324421 (Neofelis_nebulosa_nebulosa-S15) | SAMN32324417 (Neofelis_nebulosa_nebulosa-S11) | 0.434 | duplicate on review; see the decision log |
| SAMN38116528 (SB1276) | SAMN40727540 (Jao Chu) | 0.500 | kinship ≥ 0.49 |
| SAMN38116529 (SB1278) | SAMN40727539 (Hannibal) | 0.500 | kinship ≥ 0.49 |
| SAMN40727541 (Ta Moon) | SAMN46900642 (SB1434) | 0.500 | kinship ≥ 0.49 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 1 | PRJNA914225 | S3: Table S1 gives its origin as Hekou, Yunnan, and the BioSample gives birth-location coordinates there. | BioSample; paper: Science Advances 2023, [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143), Table S1 |
| wild | 1 | PRJNA914225 | S5: Table S1 gives its origin as Ruili, Yunnan, and the BioSample gives birth-location coordinates there. | BioSample; paper: Science Advances 2023, [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143), Table S1 |
| captive breeding | 5 | PRJNA1031634 | Blood drawn 2022-12-29 from five animals of the clouded leopard conservation breeding colony at the Smithsonian's National Zoo and Conservation Biology Institute, Front Royal, Virginia (stated in the BioProject). | BioProject; BioSample |
| captive breeding | 3 | PRJNA1092733 | Hannibal, Jao Chu and Ta Moon: Smithsonian National Zoo animals with recorded birth dates, sequenced for a pedigree study of mutation rates (2025 Genome Biology and Evolution paper). Each is also in PRJNA1031634 under its studbook number (KING 0.500). | BioProject; BioSample; paper: Genome Biology and Evolution 2025, [doi:10.1093/gbe/evaf060](https://doi.org/10.1093/gbe/evaf060) |
| captive breeding | 1 | PRJNA555324 | Male SaMing-1434 from the Smithsonian Conservation Biology Institute, Front Royal, born 2009-03-24: the same studbook number and birth date as Ta Moon (SB1434). The 2022 iScience paper says its mainland clouded leopard genome came from a zoo animal. | BioSample; paper: iScience 2022, [doi:10.1016/j.isci.2022.105647](https://doi.org/10.1016/j.isci.2022.105647) |
| captive, origin unknown | 2 | PRJNA914225 | S20 and its Hi-C library: Table S1 gives its origin as Guangzhou Zoo. | paper: Science Advances 2023, [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143), Table S1 |
| captive, origin unknown | 1 | PRJNA914225 | S1: the paper's Table S1 gives its origin as Kunming Zoo, Yunnan. The BioSample coordinates are in Kunming. | BioSample; paper: Science Advances 2023, [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143), Table S1 |
| unknown | 14 | PRJNA914225 | S6 to S19: Table S1 lists each as a National Museums Scotland specimen with a registration number from 1996 to 2015 (it gives S7 and S8 the same number, NMS.Z.1996.140.1; one is female, one male, KING -0.158). The paper says the muscle was taken from these museum specimens and supplied through the CryoArks biobank. Nothing recorded says whether the animals were wild-born or captive-bred, and none of them is in the museum's online catalogue. | paper: Science Advances 2023, [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143), Table S1 |
| unknown | 2 | PRJNA914225 | S2 and S4: Table S1 gives only "China" as origin. The paper says its mainland clouded leopards came from zoo and museum specimens. S2's BioSample has coordinates near Kunming; S4's has none. | BioSample; paper: Science Advances 2023, [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143), Table S1 |
| unknown | 1 | PRJNA611920 | Blood from an adult (CL1) used as the outgroup in the 2020 PNAS lion paper; no source in the record or the paper's main text. | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA914225 | 21 | birth location (4); none (17) | none (19); project (2) | China: Yunnan, Hekou (1); China: Yunnan, Ruili (1) |
| PRJNA1031634 | 5 | none (5) | geo_loc_name (5) | USA: Front Royal (5) |
| PRJNA1092733 | 3 | none (3) | geo_loc_name (3) | USA: Washington, DC (3) |
| PRJNA555324 | 1 | none (1) | none (1) | – |
| PRJNA611920 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-26 (review tool 0.2.0a1); reviewer 2 finished 2026-12-02 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `d58da7b`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · duplicates** · *decided by: human* · S2 (SAMN32324408) and S3 (SAMN32324409) are duplicates: KING 0.475 at 24x and 33x, and neither has kinship above 0 with any other sample. Both are female liver samples (recorded as liver1 and liver2). Their origins disagree: the paper's Table S1 gives S2 as "China", with BioSample coordinates near Kunming, and S3 as Hekou, Yunnan. The records cannot show which origin belongs to the animal. The deeper sample passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/qc_report.tsv`; `sample_qc/biosamples.tsv`; [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143) (Table S1).
- **2026-12-18 · duplicates** · *decided by: human* · S11 (SAMN32324417) and S15 (SAMN32324421) are duplicates: KING 0.434 at about 22x each, against 0.13 to 0.16 for their pairs with S9 and S16. Both are female. Table S1 gives them different National Museums Scotland registration numbers (NMS.Z.2000.143 and NMS.Z.2015.75). The deeper sample passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/qc_report.tsv`; [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143) (Table S1).
- **2026-12-18 · sample type** · *decided by: human* · SAMN32324409 (PRJNA914225): typed *wild*. S3: Table S1 gives its origin as Hekou, Yunnan, and the BioSample gives birth-location coordinates there. *Evidence:* [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMN32324411 (PRJNA914225): typed *wild*. S5: Table S1 gives its origin as Ruili, Yunnan, and the BioSample gives birth-location coordinates there. *Evidence:* [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJNA1031634): typed *captive breeding*. Blood drawn 2022-12-29 from five animals of the clouded leopard conservation breeding colony at the Smithsonian's National Zoo and Conservation Biology Institute, Front Royal, Virginia (stated in the BioProject). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN40727539, SAMN40727540, SAMN40727541 (PRJNA1092733): typed *captive breeding*. Hannibal, Jao Chu and Ta Moon: Smithsonian National Zoo animals with recorded birth dates, sequenced for a pedigree study of mutation rates (2025 Genome Biology and Evolution paper). Each is also in PRJNA1031634 under its studbook number (KING 0.500). *Evidence:* [doi:10.1093/gbe/evaf060](https://doi.org/10.1093/gbe/evaf060); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12307471 (PRJNA555324): typed *captive breeding*. Male SaMing-1434 from the Smithsonian Conservation Biology Institute, Front Royal, born 2009-03-24: the same studbook number and birth date as Ta Moon (SB1434). The 2022 iScience paper says its mainland clouded leopard genome came from a zoo animal. *Evidence:* [doi:10.1016/j.isci.2022.105647](https://doi.org/10.1016/j.isci.2022.105647); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN32324426, SAMN32324429 (PRJNA914225): typed *captive, origin unknown*. S20 and its Hi-C library: Table S1 gives its origin as Guangzhou Zoo. *Evidence:* [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN32324407 (PRJNA914225): typed *captive, origin unknown*. S1: the paper's Table S1 gives its origin as Kunming Zoo, Yunnan. The BioSample coordinates are in Kunming. *Evidence:* [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · 14 samples (PRJNA914225): typed *unknown*. S6 to S19: Table S1 lists each as a National Museums Scotland specimen with a registration number from 1996 to 2015 (it gives S7 and S8 the same number, NMS.Z.1996.140.1; one is female, one male, KING -0.158). The paper says the muscle was taken from these museum specimens and supplied through the CryoArks biobank. Nothing recorded says whether the animals were wild-born or captive-bred, and none of them is in the museum's online catalogue. *Evidence:* [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN32324408, SAMN32324410 (PRJNA914225): typed *unknown*. S2 and S4: Table S1 gives only "China" as origin. The paper says its mainland clouded leopards came from zoo and museum specimens. S2's BioSample has coordinates near Kunming; S4's has none. *Evidence:* [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN14352199 (PRJNA611920): typed *unknown*. Blood from an adult (CL1) used as the outgroup in the 2020 PNAS lion paper; no source in the record or the paper's main text. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
