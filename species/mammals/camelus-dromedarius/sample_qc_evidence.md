# camDro · *Camelus dromedarius* — sample QC

109 samples in `sample_sheet.csv`; reference assembly mCamDro1.pat.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **102** of 109 |
| Fail: QC problem | 1 |
| Fail: duplicate | 6 |
| QC pass, *cross/hybrid* | 2 |
| QC pass, *domesticated* | 100 |
| Coordinates / place recorded | 3 / 109 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN04455907 | Camelus dromedarius (Targui breed) | high missingness (f_miss 0.57) | 1 of 1 | 3.2 | 0.570 | 98.0 |

## Duplicates (6)

KING ≥ 0.49, or KING > 0.354 with name-match evidence or judged a duplicate on review (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMEA117485877 (Racing_10) | SAMEA117485876 (Racing_9) | 0.470 | duplicate on review; see the decision log |
| SAMEA117485871 (Racing_3) | SAMEA117485876 (Racing_9) | 0.455 | duplicate on review; see the decision log |
| SAMEA117485878 (Racing_11) | SAMEA117485872 (Racing_5) | 0.470 | duplicate on review; see the decision log |
| SAMN03365959 (Drom800) | SAMN03252735 (Varis) | 0.479 | identical name "Drom800" (isolate, sample name, title of one, isolate of the other) |
| SAMN06759214 (Sample_200) | SAMN06759212 (Sample_194) | 0.437 | duplicate on review; see the decision log |
| SAMN25390691 (ID2) | SAMN06759213 (Sample_199) | 0.413 | duplicate on review; see the decision log |

## Data types and genome samples

### Genome samples (2)

Records that carry the reference individual's ToLID (`mCamDro1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN39296381 | pass | [comment]: The Arabian camel (Camelus dromedarius ) is a one…; BioSample text: …lus dromedarius (Arabian camel) for VGP reference genome, mCamDro2 SAMN39296381 G10K 2 |
| SAMN39296382 | pass | [comment]: The Arabian camel (Camelus dromedarius ) is a one…; BioSample text: …lus dromedarius (Arabian camel) for VGP reference genome, mCamDro3 SAMN39296382 G10K 2 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| cross/hybrid | 2 | PRJNA808262 | Records describe each animal as the offspring of a dromedary and a Bactrian camel (isolates Ardabil3Hybrid and Ardabil4Hybrid), in a project on introgression between Iranian dromedaries and Bactrian camels. | BioProject; BioSample |
| domesticated | 30 | PRJEB67314 | Hair from dromedaries in Oman; the 2023 paper describes 29 animals from Muscat, Al-Batinah and Al-Sharqiya (the project holds 30 records) and calls the dromedary a domestic species. Records give the country only. | BioProject; paper: Frontiers in Veterinary Science 2023, [doi:10.3389/fvets.2023.1296610](https://doi.org/10.3389/fvets.2023.1296610) |
| domesticated | 21 | PRJEB66318 | Blood from dromedaries in Saudi Arabia, Oman and Kuwait; the 2024 selection paper analyses 40 dromedaries from Arabian Peninsula populations and calls the dromedary a domestic species. | BioProject; paper: Animal 2024, [doi:10.1016/j.animal.2024.101098](https://doi.org/10.1016/j.animal.2024.101098) |
| domesticated | 15 | PRJEB75021 | Blood from dromedaries in Kuwait and Saudi Arabia, part of the 60 Arabian Peninsula dromedaries in the 2024 copy-number paper. | BioProject; paper: Scientific Reports 2024, [doi:10.1038/s41598-024-77773-0](https://doi.org/10.1038/s41598-024-77773-0) |
| domesticated | 11 | PRJEB82798 | Blood from racing dromedaries in Oman (records Racing_N), part of the 34 racing camels in the 2025 paper, which compares them with non-racing dromedaries. | BioProject; paper: Animal 2025, [doi:10.1016/j.animal.2025.101467](https://doi.org/10.1016/j.animal.2025.101467) |
| domesticated | 9 | PRJEB15365 | Solid-coloured and white-spotted camels from the USA and Qatar; the 2017 paper says one spotted and eight solid camels were whole-genome sequenced as part of a separate project. | BioSample; paper: Genes 2017, [doi:10.3390/genes8030102](https://doi.org/10.3390/genes8030102) |
| domesticated | 4 | PRJNA383081 | Breed recorded as Iran Dromedary, in a project that sequences Bactrian camels worldwide. | BioSample |
| domesticated | 3 | PRJNA276064 | Breeds Magaheem, Homor and Wadda from the Al Jouf camel breeding centre, Saudi Arabia, per the record description; resequenced for the 2020 paper on domestication in Old World camels. | BioSample; paper: Communications Biology 2020, [doi:10.1038/s42003-020-1039-5](https://doi.org/10.1038/s42003-020-1039-5) |
| domesticated | 2 | PRJNA269274, PRJNA276064 | Varis (isolate Drom800), a domestic dromedary of African origin kept at Eithental, Austria; the individual behind the 2019 North African dromedary assembly. The second record is the same isolate in the 2020 resequencing project. | BioProject; BioSample; paper: Molecular Ecology Resources 2019, [doi:10.1111/1755-0998.13020](https://doi.org/10.1111/1755-0998.13020) |
| domesticated | 1 | PRJNA234474 | Breed recorded as Arabia, Riyadh; the dromedary of the 2014 camelid-genomes paper, which describes dromedaries as livestock. | BioSample; paper: Nature Communications 2014, [doi:10.1038/ncomms6188](https://doi.org/10.1038/ncomms6188) |
| domesticated | 1 | PRJNA276064 | Drom439; the record description reads 'Qatar, Jordan border'. Resequenced for the 2020 domestication paper. | BioSample; paper: Communications Biology 2020, [doi:10.1038/s42003-020-1039-5](https://doi.org/10.1038/s42003-020-1039-5) |
| domesticated | 1 | PRJNA276064 | Drom802 from the Camelicious dairy farm, Dubai, per the record description; resequenced for the 2020 domestication paper. | BioSample; paper: Communications Biology 2020, [doi:10.1038/s42003-020-1039-5](https://doi.org/10.1038/s42003-020-1039-5) |
| domesticated | 1 | PRJNA276064 | Drom806, bred at Kisima Farm, Kenya, per the record description; resequenced for the 2020 domestication paper. | BioSample; paper: Communications Biology 2020, [doi:10.1038/s42003-020-1039-5](https://doi.org/10.1038/s42003-020-1039-5) |
| domesticated | 1 | PRJNA276064 | Drom816, breed Arabi/Hamari, from Khartoum, Sudan, per the record; resequenced for the 2020 domestication paper. | BioSample; paper: Communications Biology 2020, [doi:10.1038/s42003-020-1039-5](https://doi.org/10.1038/s42003-020-1039-5) |
| domesticated | 1 | PRJNA276064, PRJNA510735 | Drom820 from Quetta, Pakistan, per the record description; resequenced for the 2020 domestication paper. | BioSample; paper: Communications Biology 2020, [doi:10.1038/s42003-020-1039-5](https://doi.org/10.1038/s42003-020-1039-5) |
| domesticated | 1 | PRJNA310822 | Breed recorded as Targui, from El Golea, Algeria. | BioSample |
| domesticated | 1 | PRJNA416695 | Breed recorded as Yazdi; a domestic dromedary from Yazd province, Iran, per the project. | BioProject; BioSample |
| domesticated | 1 | PRJNA416700 | Breed recorded as Trodi; a domestic dromedary from Semnan province, Iran, per the project. | BioProject; BioSample |
| domesticated | 1 | PRJNA801784 | Iranian dromedary (ecotype recorded as Iran) sequenced for selection signatures; the record holds nothing else on origin. The dromedary survives only as a domestic or feral animal. | BioProject; BioSample |
| domesticated | 1 | PRJNA1141624 | mCamDro2, father of the reference individual, bred at a camel breeding farm in Qatar, per the project and record. | BioProject; BioSample |
| domesticated | 1 | PRJNA1141699 | mCamDro3, mother of the reference individual, bred at a camel breeding farm in Qatar, per the project and record. | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB67314 | 30 | none (30) | geographic location (country, region) (30) | Oman (30) |
| PRJEB66318 | 21 | none (21) | geographic location (country, region) (21) | Saudi Arabia (10); Oman (6); Kuwait (5) |
| PRJEB75021 | 15 | none (15) | geographic location (country, region) (15) | Kuwait (10); Saudi Arabia (5) |
| PRJEB82798 | 11 | none (11) | geographic location (country, region) (11) | Oman (11) |
| PRJEB15365 | 9 | none (9) | geographic location (country, region) (9) | Qatar (5); USA (4) |
| PRJNA276064 | 8 | none (8) | project (8) | Saudi Arabia: Al Jouf camel breeding centre (3); Qatar, Jordan border (1); Austria: Eithental (1); United Arab Emirates: Dubai, Camelicious dairy farm (1); +2 more |
| PRJNA383081 | 4 | none (4) | geo_loc_name (4) | Iran (4) |
| PRJNA808262 | 2 | none (2) | birth location (2) | Moghan (1); Meshkin (1) |
| PRJNA234474 | 1 | none (1) | country (1) | Saudi Arabia: Riyadh (1) |
| PRJNA269274 | 1 | none (1) | geo_loc_name (1) | Austria: Eithental (1) |
| PRJNA276064, PRJNA510735 | 1 | none (1) | project (1) | Pakistan: Quetta (1) |
| PRJNA310822 | 1 | lat_lon (1) | geo_loc_name (1) | Algeria (1) |
| PRJNA416695 | 1 | none (1) | geo_loc_name (1) | Iran: Yazd province (1) |
| PRJNA416700 | 1 | none (1) | geo_loc_name (1) | Iran: Semnan province (1) |
| PRJNA801784 | 1 | none (1) | project (1) | Iran (1) |
| PRJNA1141624 | 1 | lat_lon (1) | geo_loc_name (1) | Qatar: Mr. Shabat bin Saqar Al-Muraikhi camel breeding farm (1) |
| PRJNA1141699 | 1 | lat_lon (1) | geo_loc_name (1) | Qatar: Mr. Shabat bin Saqar Al-Muraikhi camel breeding farm (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA114604919 | pass | high missingness (f_miss 0.21) |
| SAMEA114604921 | pass | high missingness (f_miss 0.20) |
| SAMEA114604922 | pass | high missingness (f_miss 0.20) |
| SAMEA114604924 | pass | high missingness (f_miss 0.20) |
| SAMEA114604926 | pass | high missingness (f_miss 0.21) |
| SAMEA114604928 | pass | high missingness (f_miss 0.21) |
| SAMEA114604930 | pass | high missingness (f_miss 0.20) |
| SAMEA114604932 | pass | high missingness (f_miss 0.21) |
| SAMEA114604933 | pass | high missingness (f_miss 0.22) |
| SAMEA114604934 | pass | high missingness (f_miss 0.21) |
| SAMEA114604943 | pass | excess heterozygosity (het_f -0.14) |
| SAMN03365955 | pass | high missingness (f_miss 0.20) |
| SAMN03365957 | pass | high missingness (f_miss 0.20) |
| SAMN03365961 | pass | high missingness (f_miss 0.20) |
| SAMN03365963 | pass | high missingness (f_miss 0.20) |
| SAMN06759211 | pass | high missingness (f_miss 0.22) |
| SAMN06759212 | pass | excess heterozygosity (het_f -0.13) |
| SAMN06759213 | pass | high missingness (f_miss 0.23) |
| SAMN26082893 | pass | high missingness (f_miss 0.33) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-12-03). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (1 finished): reviewer 1 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `8c6f8fa`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · duplicates** · *decided by: human* · Six pairs are duplicates despite their different names. Among the racing camels (PRJEB82798, all collected on 2024-08-15): Racing_5 and Racing_11 (SAMEA117485872, SAMEA117485878; KING 0.470), and the set Racing_3, Racing_9 and Racing_10 (SAMEA117485871, SAMEA117485876, SAMEA117485877; KING 0.455 to 0.470); every other racing pair is at most 0.089. Among the Iranian camels: Sample_194 and Sample_200 (SAMN06759212, SAMN06759214; KING 0.437, both PRJNA383081), and Sample_199 and ID2 (SAMN06759213, SAMN25390691; KING 0.413, PRJNA383081 and PRJNA801784). The highest other pair in the species is 0.294. The deepest sample of each set passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/individuals.idepth`; `sample_qc/biosamples.tsv` (name, collection date).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN26082892, SAMN26082893 (PRJNA808262): typed *cross/hybrid*. Records describe each animal as the offspring of a dromedary and a Bactrian camel (isolates Ardabil3Hybrid and Ardabil4Hybrid), in a project on introgression between Iranian dromedaries and Bactrian camels. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 30 samples (PRJEB67314): typed *domesticated*. Hair from dromedaries in Oman; the 2023 paper describes 29 animals from Muscat, Al-Batinah and Al-Sharqiya (the project holds 30 records) and calls the dromedary a domestic species. Records give the country only. *Evidence:* [doi:10.3389/fvets.2023.1296610](https://doi.org/10.3389/fvets.2023.1296610); `sample_qc/bioprojects.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 21 samples (PRJEB66318): typed *domesticated*. Blood from dromedaries in Saudi Arabia, Oman and Kuwait; the 2024 selection paper analyses 40 dromedaries from Arabian Peninsula populations and calls the dromedary a domestic species. *Evidence:* [doi:10.1016/j.animal.2024.101098](https://doi.org/10.1016/j.animal.2024.101098); `sample_qc/bioprojects.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 15 samples (PRJEB75021): typed *domesticated*. Blood from dromedaries in Kuwait and Saudi Arabia, part of the 60 Arabian Peninsula dromedaries in the 2024 copy-number paper. *Evidence:* [doi:10.1038/s41598-024-77773-0](https://doi.org/10.1038/s41598-024-77773-0); `sample_qc/bioprojects.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 11 samples (PRJEB82798): typed *domesticated*. Blood from racing dromedaries in Oman (records Racing_N), part of the 34 racing camels in the 2025 paper, which compares them with non-racing dromedaries. *Evidence:* [doi:10.1016/j.animal.2025.101467](https://doi.org/10.1016/j.animal.2025.101467); `sample_qc/bioprojects.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 9 samples (PRJEB15365): typed *domesticated*. Solid-coloured and white-spotted camels from the USA and Qatar; the 2017 paper says one spotted and eight solid camels were whole-genome sequenced as part of a separate project. *Evidence:* [doi:10.3390/genes8030102](https://doi.org/10.3390/genes8030102); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN06759211, SAMN06759212, SAMN06759213, SAMN06759214 (PRJNA383081): typed *domesticated*. Breed recorded as Iran Dromedary, in a project that sequences Bactrian camels worldwide. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN03365956, SAMN03365957, SAMN03365958 (PRJNA276064): typed *domesticated*. Breeds Magaheem, Homor and Wadda from the Al Jouf camel breeding centre, Saudi Arabia, per the record description; resequenced for the 2020 paper on domestication in Old World camels. *Evidence:* [doi:10.1038/s42003-020-1039-5](https://doi.org/10.1038/s42003-020-1039-5); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN03252735, SAMN03365959 (PRJNA269274, PRJNA276064): typed *domesticated*. Varis (isolate Drom800), a domestic dromedary of African origin kept at Eithental, Austria; the individual behind the 2019 North African dromedary assembly. The second record is the same isolate in the 2020 resequencing project. *Evidence:* [doi:10.1111/1755-0998.13020](https://doi.org/10.1111/1755-0998.13020); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN03000646 (PRJNA234474): typed *domesticated*. Breed recorded as Arabia, Riyadh; the dromedary of the 2014 camelid-genomes paper, which describes dromedaries as livestock. *Evidence:* [doi:10.1038/ncomms6188](https://doi.org/10.1038/ncomms6188); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN03365955 (PRJNA276064): typed *domesticated*. Drom439; the record description reads 'Qatar, Jordan border'. Resequenced for the 2020 domestication paper. *Evidence:* [doi:10.1038/s42003-020-1039-5](https://doi.org/10.1038/s42003-020-1039-5); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN03365960 (PRJNA276064): typed *domesticated*. Drom802 from the Camelicious dairy farm, Dubai, per the record description; resequenced for the 2020 domestication paper. *Evidence:* [doi:10.1038/s42003-020-1039-5](https://doi.org/10.1038/s42003-020-1039-5); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN03365961 (PRJNA276064): typed *domesticated*. Drom806, bred at Kisima Farm, Kenya, per the record description; resequenced for the 2020 domestication paper. *Evidence:* [doi:10.1038/s42003-020-1039-5](https://doi.org/10.1038/s42003-020-1039-5); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN03365962 (PRJNA276064): typed *domesticated*. Drom816, breed Arabi/Hamari, from Khartoum, Sudan, per the record; resequenced for the 2020 domestication paper. *Evidence:* [doi:10.1038/s42003-020-1039-5](https://doi.org/10.1038/s42003-020-1039-5); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN03365963 (PRJNA276064, PRJNA510735): typed *domesticated*. Drom820 from Quetta, Pakistan, per the record description; resequenced for the 2020 domestication paper. *Evidence:* [doi:10.1038/s42003-020-1039-5](https://doi.org/10.1038/s42003-020-1039-5); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN04455907 (PRJNA310822): typed *domesticated*. Breed recorded as Targui, from El Golea, Algeria. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN07962184 (PRJNA416695): typed *domesticated*. Breed recorded as Yazdi; a domestic dromedary from Yazd province, Iran, per the project. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN07962211 (PRJNA416700): typed *domesticated*. Breed recorded as Trodi; a domestic dromedary from Semnan province, Iran, per the project. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN25390691 (PRJNA801784): typed *domesticated*. Iranian dromedary (ecotype recorded as Iran) sequenced for selection signatures; the record holds nothing else on origin. The dromedary survives only as a domestic or feral animal. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN39296381 (PRJNA1141624): typed *domesticated*. mCamDro2, father of the reference individual, bred at a camel breeding farm in Qatar, per the project and record. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN39296382 (PRJNA1141699): typed *domesticated*. mCamDro3, mother of the reference individual, bred at a camel breeding farm in Qatar, per the project and record. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
