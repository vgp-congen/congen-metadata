# catUst · *Catharus ustulatus* — sample QC

50 samples in `sample_sheet.csv`; reference assembly bCatUst1.pri.v2.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **38** of 50 |
| Fail: pool-seq | 4 |
| Fail: non-WGS data | 2 |
| Fail: QC problem | 8 |
| QC pass, *wild* | 38 |
| Coordinates / place recorded | 21 / 26 |

Some samples fail for more than one reason.

## Pool-seq (4)

### PRJNA275819 (4)

- **BioProject:** Draft genome plus whole-genome resequencing of pools from two subspecies groups.
- **Note:** The fifth sample in the project (`genome_reads`) is the genome individual.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN03353677 | coastal_1 | [comment] = wgs of pool | 9.0 | -0.26 |
| SAMN03353678 | coastal_2 | [comment] = wgs of pool | 12.3 | -0.47 |
| SAMN03353679 | inland_1 | [comment] = wgs of pool | 8.5 | -0.33 |
| SAMN03353680 | inland_2 | [comment] = wgs of pool | 6.8 | -0.21 |

## Non-WGS data (2)

### Reduced representation (2; source: run library names)

Runs named "GBS Lane 1" and "GBS Lane 2". SRA strategy OTHER.

| Sample | Name | Run library names |
|---|---|---|
| SAMN04998769 | GBS Lane 1 | GBS Lane 1 |
| SAMN04998770 | GBS Lane 2 | GBS Lane 2 |

## QC problems (8)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN04998769 | GBS Lane 1 | genotype missingness above the pipeline limit (f_miss 0.96), low depth (1.2×) | 2 of 2 | 1.2 | 0.963 | 87.0 |
| SAMN04998770 | GBS Lane 2 | genotype missingness above the pipeline limit (f_miss 0.97), low depth (1.1×) | 2 of 2 | 1.1 | 0.966 | 94.1 |
| SAMN35616303 | CH31H07_S81_L001 | low depth (3.8×) | 2 of 2 | 3.8 | 0.432 | 99.7 |
| SAMN35616311 | CI04H03_S91_L001 | low depth (4.7×) | 2 of 2 | 4.7 | 0.411 | 99.7 |
| SAMN37694631 | JF05K04 | low depth (4.2×) | 2 of 2 | 4.2 | 0.430 | 99.8 |
| SAMN37694689 | KF22K02 | low depth (2.7×) | 2 of 2 | 2.7 | 0.431 | 99.6 |
| SAMN37694810 | DH27H05 | low depth (4.7×) | 2 of 2 | 4.7 | 0.383 | 99.7 |
| SAMN37694826 | DH28H09 | low depth (4.0×) | 2 of 2 | 4.0 | 0.395 | 99.8 |

## Data types and genome samples

### Mate-pair (1; source: run library names)

Two runs, KF01K011MP2K and KF01K012MP4k: 2-kb and 4-kb mate-pair names. No short-insert run.

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN03353681 | genome_reads | KF01K011MP2K, KF01K012MP4k_1.fq | pass |

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN12618602 | bCatUst1 | bCatUst1_10X_3, bCatUst1_10X_2 | pass |

### Genome samples (1)

Records that carry the reference individual's ToLID (`bCatUst1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN12618602 | pass | LibraryName: bCatUst1_10X_3; LibraryName: bCatUst1_10X_2; and 2 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 17 | PRJNA1024534 | Birds caught in the coastal-inland hybrid zone, with capture coordinates. The records labelled Washington and Alaska match the Cle Elum and Hyder hybrid-zone capture sites in the 2024 PNAS paper. The project studies hybrid survival on migration, using detection rates of tagged birds. | BioProject; BioSample; paper: PNAS 2024, [doi:10.1073/pnas.2313442121](https://doi.org/10.1073/pnas.2313442121) |
| wild | 13 | PRJNA979932 | Birds listed as hybrids in the 2024 PNAS paper's Dataset S3 (10 radio-tagged juveniles, 3 adults with archival tags), from the hybrid zone between the coastal and inland subspecies groups (the paper's sites are Hope and Pemberton, British Columbia; Hyder, Alaska; Cle Elum, Washington). Adults were tagged and recaptured, juveniles radio-tagged and released. Neither the records nor Dataset S3 give a site for each bird. The paper notes that some birds were held in captivity for an earlier transcriptomic study, without saying which. | BioProject; paper: PNAS 2024, [doi:10.1073/pnas.2313442121](https://doi.org/10.1073/pnas.2313442121), Dataset S3 |
| wild | 9 | PRJNA979932 | Adults listed as pure (parental) birds in the 2024 PNAS paper's Dataset S3, carrying archival tags; the paper's parental sites are Porpoise Bay, Pacific Spirit Park, Kamloops and Kelowna, British Columbia. Neither the records nor Dataset S3 give a site for each bird. | BioProject; paper: PNAS 2024, [doi:10.1073/pnas.2313442121](https://doi.org/10.1073/pnas.2313442121), Dataset S3 |
| wild | 5 | PRJNA275819 | Adult males from coastal and inland populations next to the hybrid zone in British Columbia: four pools (which fail as pool-seq) and the bird behind the 2015 draft genome, per the records and the 2015 migratory-divide paper. | BioSample; paper: Molecular Ecology 2015, [doi:10.1111/mec.13150](https://doi.org/10.1111/mec.13150) |
| wild | 2 | PRJNA321499 | Genotyping-by-sequencing lanes pooling birds from hybrid populations; they fail as non-WGS. | BioProject; BioSample |
| wild | 2 | PRJNA761298 | Museum specimens (MCZ-348330 from Costa Rica, NYSM-15384 from Maine), the two Swainson's thrushes resequenced in the 2022 Bicknell's and Gray-cheeked thrush paper. | BioSample; paper: Genome Biology and Evolution 2022, [doi:10.1093/gbe/evab255](https://doi.org/10.1093/gbe/evab255) |
| wild | 1 | PRJNA1008127 | bCatUst1, the VGP reference bird: an adult female sampled at Kamloops, British Columbia, in 2018. | BioSample |
| wild | 1 | PRJNA1130443 | Cleveland Museum of Natural History specimen 72718, collected in Minnesota in 2011, from a comparative phylogeography study of North American migratory birds. | BioSample; preprint: bioRxiv 2024, [doi:10.1101/2024.06.28.601242](https://doi.org/10.1101/2024.06.28.601242) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA979932 | 22 | none (22) | none (22) | – |
| PRJNA1024534 | 17 | lat_lon (17) | geo_loc_name (17) | Canada: Pemberton (10); Canada: Washington (4); Canada: Alaska (2); Canada: Hope (1) |
| PRJNA275819 | 5 | none (5) | geo_loc_name (5) | Canada: Vancouver, British Columbia (1); Canada: Sunshine Coasta, British Columbia, Canada (1); Canada: Kelowna, British Columbia, Canada (1); Canada: Kamloops, British Columbia, Canada (1); +1 more |
| PRJNA321499 | 2 | none (2) | none (2) | – |
| PRJNA761298 | 2 | lat_lon (2) | geo_loc_name (2) | Costa Rica: Costa Rica (1); USA: Maine (1) |
| PRJNA1008127 | 1 | lat_lon (1) | geo_loc_name (1) | Canada: Kamloops (1) |
| PRJNA1130443 | 1 | geo_loc_name (coordinates at end) (1) | geo_loc_name (1) | USA: Minnesota, Forest Service Road 464 (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN03353678 | fail | excess heterozygosity (het_f -0.47) |
| SAMN03353679 | fail | excess heterozygosity (het_f -0.33) |
| SAMN35616070 | pass | high missingness (f_miss 0.35) |
| SAMN35616143 | pass | high missingness (f_miss 0.34) |
| SAMN35616229 | pass | high missingness (f_miss 0.35) |
| SAMN35616267 | pass | high missingness (f_miss 0.41) |
| SAMN35616268 | pass | high missingness (f_miss 0.36) |
| SAMN35616269 | pass | high missingness (f_miss 0.36) |
| SAMN35616306 | pass | high missingness (f_miss 0.36) |
| SAMN35616313 | pass | high missingness (f_miss 0.42) |
| SAMN35616316 | pass | high missingness (f_miss 0.39) |
| SAMN35616343 | pass | high missingness (f_miss 0.32) |
| SAMN35616345 | pass | high missingness (f_miss 0.30) |
| SAMN35616347 | pass | high missingness (f_miss 0.24) |
| SAMN35616350 | pass | high missingness (f_miss 0.21) |
| SAMN35616357 | pass | high missingness (f_miss 0.34) |
| SAMN37694567 | pass | high missingness (f_miss 0.41) |
| SAMN37694572 | pass | high missingness (f_miss 0.40) |
| SAMN37694577 | pass | high missingness (f_miss 0.36) |
| SAMN37694578 | pass | high missingness (f_miss 0.24) |
| SAMN37694626 | pass | high missingness (f_miss 0.35) |
| SAMN37694642 | pass | high missingness (f_miss 0.39) |
| SAMN37694654 | pass | high missingness (f_miss 0.37) |
| SAMN37694684 | pass | high missingness (f_miss 0.25) |
| SAMN37694729 | pass | high missingness (f_miss 0.30) |
| SAMN37694730 | pass | high missingness (f_miss 0.33) |
| SAMN37694766 | pass | high missingness (f_miss 0.40) |
| SAMN37694793 | pass | high missingness (f_miss 0.37) |
| SAMN37694822 | pass | high missingness (f_miss 0.34) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-17 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-26 (review tool 0.2.0a1); reviewer 2 finished 2026-12-08 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `cf481c5`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 17 samples (PRJNA1024534): typed *wild*. Birds caught in the coastal-inland hybrid zone, with capture coordinates. The records labelled Washington and Alaska match the Cle Elum and Hyder hybrid-zone capture sites in the 2024 PNAS paper. The project studies hybrid survival on migration, using detection rates of tagged birds. *Evidence:* [doi:10.1073/pnas.2313442121](https://doi.org/10.1073/pnas.2313442121); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 13 samples (PRJNA979932): typed *wild*. Birds listed as hybrids in the 2024 PNAS paper's Dataset S3 (10 radio-tagged juveniles, 3 adults with archival tags), from the hybrid zone between the coastal and inland subspecies groups (the paper's sites are Hope and Pemberton, British Columbia; Hyder, Alaska; Cle Elum, Washington). Adults were tagged and recaptured, juveniles radio-tagged and released. Neither the records nor Dataset S3 give a site for each bird. The paper notes that some birds were held in captivity for an earlier transcriptomic study, without saying which. *Evidence:* [doi:10.1073/pnas.2313442121](https://doi.org/10.1073/pnas.2313442121); `sample_qc/bioprojects.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 9 samples (PRJNA979932): typed *wild*. Adults listed as pure (parental) birds in the 2024 PNAS paper's Dataset S3, carrying archival tags; the paper's parental sites are Porpoise Bay, Pacific Spirit Park, Kamloops and Kelowna, British Columbia. Neither the records nor Dataset S3 give a site for each bird. *Evidence:* [doi:10.1073/pnas.2313442121](https://doi.org/10.1073/pnas.2313442121); `sample_qc/bioprojects.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJNA275819): typed *wild*. Adult males from coastal and inland populations next to the hybrid zone in British Columbia: four pools (which fail as pool-seq) and the bird behind the 2015 draft genome, per the records and the 2015 migratory-divide paper. *Evidence:* [doi:10.1111/mec.13150](https://doi.org/10.1111/mec.13150); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN04998769, SAMN04998770 (PRJNA321499): typed *wild*. Genotyping-by-sequencing lanes pooling birds from hybrid populations; they fail as non-WGS. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN21302709, SAMN21302710 (PRJNA761298): typed *wild*. Museum specimens (MCZ-348330 from Costa Rica, NYSM-15384 from Maine), the two Swainson's thrushes resequenced in the 2022 Bicknell's and Gray-cheeked thrush paper. *Evidence:* [doi:10.1093/gbe/evab255](https://doi.org/10.1093/gbe/evab255); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12618602 (PRJNA1008127): typed *wild*. bCatUst1, the VGP reference bird: an adult female sampled at Kamloops, British Columbia, in 2018. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN42203754 (PRJNA1130443): typed *wild*. Cleveland Museum of Natural History specimen 72718, collected in Minnesota in 2011, from a comparative phylogeography study of North American migratory birds. *Evidence:* `sample_qc/biosamples.tsv`.
