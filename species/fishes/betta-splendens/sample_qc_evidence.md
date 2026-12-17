# betSpl · *Betta splendens* — sample QC

150 samples in `sample_sheet.csv`; reference assembly fBetSpl5.4.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **147** of 150 |
| Fail: non-WGS data | 1 |
| Fail: QC problem | 2 |
| QC pass, *wild* | 22 |
| QC pass, *wild (possible)* | 7 |
| QC pass, *ornamental/pet trade* | 116 |
| QC pass, *ornamental/pet trade (possible)* | 2 |
| Coordinates / place recorded | 0 / 36 |

## Non-WGS data (1)

### Hi-C or Chicago (1; source: BioSample text)

The BioSample describes this fish as the individual used for Bionano and Hi-C data for the genome assembly. The run library name (RHC01199) does not say.

| Sample | Name | Run library names |
|---|---|---|
| SAMN14986802 | BettaSRF1.0(2) | RHC01199 |

## QC problems (2)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMD00177062 | betta_reseq_27 | missingness high for its depth (f_miss 0.30 at 19.1×) | 1 of 2 | 19.1 | 0.303 | 83.4 |
| SAMEA104381745 | fBetSpl1 | missingness high for its depth (f_miss 0.24 at 34.1×) | 1 of 2 | 34.1 | 0.242 | 98.0 |

## Data types and genome samples

### Genome samples (3)

Records that carry the reference individual's ToLID (`fBetSpl5`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMD00135363 | pass | BioSample text: …le tail yellow female betta for de novo genome assembly Singapore 1 Betta splendens 2 |
| SAMD00135364 | pass | BioSample text: …uble tail albino male betta for de novo genome assembly Singapore 1 Betta splendens 2 |
| SAMN14986802 | fail | BioSample text: …or generating Bionano and Hi-C data for genome assembly Adult Solid Red Betta splende |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 16 | PRJEB25124 | SplKan fish: wild-caught at Kanchanaburi, Thailand, and imported by Aquarium Glaser in 2017, per the 2022 domestication paper's Table S1, which lists each Sanger sample ID. | Sanger sample ID; paper: Science Advances 2022, [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950), Table S1 |
| wild | 3 | PRJEB19273 | SplChi0–2 (fBetSpl7–9): wild-caught at Chiang Mai, Thailand, in 2017, per the 2022 domestication paper's Table S1; two are recorded as juveniles. | Sanger sample ID; paper: Science Advances 2022, [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950), Table S1 |
| wild | 2 | PRJEB19273 | SplBan0 (the reference fish fBetSpl5) and SplBan1: wild-caught at Bang Phlat, Thailand, in 2017, per the 2022 domestication paper's Table S1. The paper finds ornamental ancestry in both and leaves them out of its diversity and demographic analyses. | Sanger sample ID; paper: Science Advances 2022, [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950), Table S1 |
| wild | 1 | PRJEB19273 | The record names the fish fBetSpl1; the 2022 domestication paper's Table S1 gives fBetSpl1 as SplPhe0, a male wild-caught at Phetchaburi, Thailand, in 2017, under another BioSample (SAMEA5858258). The record's provider, R. Kyller, is thanked in the paper for samples. | BioSample; paper: Science Advances 2022, [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950), Table S1 |
| wild | 1 | PRJEB19273 | SplPhe2 (fBetSpl4): a juvenile bred in captivity from parents wild-caught at Phetchaburi, Thailand, in 2017, per the 2022 domestication paper's Table S1. The paper finds about 22 percent ornamental ancestry in it and leaves it out of its diversity and demographic analyses. | Sanger sample ID; paper: Science Advances 2022, [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950), Table S1 |
| wild (possible) | 8 | PRJDB7253 | Recorded as "Wild betta N" in the Temasek Life Sciences Laboratory project. The 2021 fin-shape paper describes six wild fish with ancestral phenotypes, four from Thailand and two from Cambodia, without saying whether they were caught in the field or bought; the project holds eight such records and no per-sample origin. "Wild" bettas in the trade can be farm-bred (see PRJNA809835). | BioSample; paper: Molecular Biology and Evolution 2021, [doi:10.1093/molbev/msab110](https://doi.org/10.1093/molbev/msab110) |
| ornamental/pet trade | 44 | PRJNA689926 | Project: domesticated Siamese fighting fish; breeds recorded as HMPK, Fighter, Halfmoon, Veiltail, Crowntail. | project + record |
| ornamental/pet trade | 30 | PRJNA778896 | Project: ornamental Betta splendens for a domestication study; strain recorded as "ornamental". | project + record |
| ornamental/pet trade | 29 | PRJDB7253 | Named ornamental forms (PK, big ear, giant, double tail, crowntail, albino, solid colours, XX/YY sex lines); the same project labels its wild fish "Wild betta N", and these are not. | record |
| ornamental/pet trade | 10 | PRJNA809835 | Fish of wild-type appearance bought from fish farms in Bangkok, Thailand, through commercial exporters; the 2022 paper says they had been kept and bred in the farms. | paper: Science Advances 2022, [doi:10.1126/sciadv.abm4955](https://doi.org/10.1126/sciadv.abm4955) |
| ornamental/pet trade | 2 | PRJNA416843 | Titled with ornamental forms ("GIANT", "HalfMoon"). | record |
| ornamental/pet trade | 1 | PRJNA629633 | Breed HMPK; note says "inbred line, solid red". | record |
| ornamental/pet trade | 1 | PRJNA629633 | A second fish of the HMPK breed line used for the 2020 chromosome-level assembly (an F2 of an inbred solid-red line, born in Guangzhou in 2018), used for its Bionano and Hi-C data. | BioSample |
| ornamental/pet trade (possible) | 2 | PRJNA416843 | Same project as the GIANT and HalfMoon fish (a genome chosen for male aggression); no form recorded. | record + project |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA689926 | 44 | none (44) | none (44) | – |
| PRJDB7253 | 37 | none (37) | geo_loc_name (11); none (26) | Singapore (11) |
| PRJNA778896 | 30 | none (30) | none (30) | – |
| PRJEB25124 | 16 | none (16) | project (16) | Thailand: Kanchanaburi (16) |
| PRJNA809835 | 10 | none (10) | none (10) | – |
| PRJEB19273 | 7 | none (7) | project (7) | Thailand: Chiang Mai (3); Thailand: Phetchaburi (2); Thailand: Bang Phlat (2) |
| PRJNA416843 | 4 | none (4) | none (4) | – |
| PRJNA629633 | 2 | none (2) | birth location (2) | Guangzhou (China) (2) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

- **Data use:** 23 samples (PRJEB19273, PRJEB25124) are a pre-publication release; check the project's terms before publishing.

| Sample | QC | Flags |
|---|---|---|
| SAMD00177036 | pass | excess heterozygosity (het_f -0.51) |
| SAMD00177037 | pass | excess heterozygosity (het_f -0.63) |
| SAMD00177038 | pass | excess heterozygosity (het_f -0.55); low mapping rate (96%); PCA outlier |
| SAMD00177039 | pass | excess heterozygosity (het_f -0.24); low mapping rate (97%); PCA outlier |
| SAMD00177042 | pass | excess heterozygosity (het_f -0.15); low mapping rate (98%); PCA outlier |
| SAMD00177043 | pass | excess heterozygosity (het_f -0.50) |
| SAMD00177045 | pass | excess heterozygosity (het_f -0.29) |
| SAMD00177046 | pass | excess heterozygosity (het_f -0.66) |
| SAMD00177047 | pass | excess heterozygosity (het_f -0.59) |
| SAMD00177056 | pass | excess heterozygosity (het_f -0.16) |
| SAMD00177062 | fail | high missingness (f_miss 0.30) |
| SAMD00177066 | pass | excess heterozygosity (het_f -1.35); low mapping rate (99%); PCA outlier |
| SAMD00177070 | pass | low mapping rate (80%); PCA outlier |
| SAMD00407022 | pass | excess heterozygosity (het_f -0.51) |
| SAMD00407024 | pass | low mapping rate (80%) |
| SAMD00407026 | pass | excess heterozygosity (het_f -0.26) |
| SAMD00407027 | pass | excess heterozygosity (het_f -0.54) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-10 (review tool 0.2.0a1); reviewer 2 finished 2026-12-10 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-10 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `7997a1b`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 16 samples (PRJEB25124): typed *wild*. SplKan fish: wild-caught at Kanchanaburi, Thailand, and imported by Aquarium Glaser in 2017, per the 2022 domestication paper's Table S1, which lists each Sanger sample ID. *Evidence:* [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA5858262, SAMEA5858263, SAMEA5858264 (PRJEB19273): typed *wild*. SplChi0–2 (fBetSpl7–9): wild-caught at Chiang Mai, Thailand, in 2017, per the 2022 domestication paper's Table S1; two are recorded as juveniles. *Evidence:* [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA4843593, SAMEA5858261 (PRJEB19273): typed *wild*. SplBan0 (the reference fish fBetSpl5) and SplBan1: wild-caught at Bang Phlat, Thailand, in 2017, per the 2022 domestication paper's Table S1. The paper finds ornamental ancestry in both and leaves them out of its diversity and demographic analyses. *Evidence:* [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA104381745 (PRJEB19273): typed *wild*. The record names the fish fBetSpl1; the 2022 domestication paper's Table S1 gives fBetSpl1 as SplPhe0, a male wild-caught at Phetchaburi, Thailand, in 2017, under another BioSample (SAMEA5858258). The record's provider, R. Kyller, is thanked in the paper for samples. *Evidence:* [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA5858260 (PRJEB19273): typed *wild*. SplPhe2 (fBetSpl4): a juvenile bred in captivity from parents wild-caught at Phetchaburi, Thailand, in 2017, per the 2022 domestication paper's Table S1. The paper finds about 22 percent ornamental ancestry in it and leaves it out of its diversity and demographic analyses. *Evidence:* [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 8 samples (PRJDB7253): typed *wild (possible)*. Recorded as "Wild betta N" in the Temasek Life Sciences Laboratory project. The 2021 fin-shape paper describes six wild fish with ancestral phenotypes, four from Thailand and two from Cambodia, without saying whether they were caught in the field or bought; the project holds eight such records and no per-sample origin. "Wild" bettas in the trade can be farm-bred (see PRJNA809835). *Evidence:* [doi:10.1093/molbev/msab110](https://doi.org/10.1093/molbev/msab110); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 44 samples (PRJNA689926): typed *ornamental/pet trade*. Project: domesticated Siamese fighting fish; breeds recorded as HMPK, Fighter, Halfmoon, Veiltail, Crowntail. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 30 samples (PRJNA778896): typed *ornamental/pet trade*. Project: ornamental Betta splendens for a domestication study; strain recorded as "ornamental". *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 29 samples (PRJDB7253): typed *ornamental/pet trade*. Named ornamental forms (PK, big ear, giant, double tail, crowntail, albino, solid colours, XX/YY sex lines); the same project labels its wild fish "Wild betta N", and these are not. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 10 samples (PRJNA809835): typed *ornamental/pet trade*. Fish of wild-type appearance bought from fish farms in Bangkok, Thailand, through commercial exporters; the 2022 paper says they had been kept and bred in the farms. *Evidence:* [doi:10.1126/sciadv.abm4955](https://doi.org/10.1126/sciadv.abm4955).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN07955939, SAMN07955940 (PRJNA416843): typed *ornamental/pet trade*. Titled with ornamental forms ("GIANT", "HalfMoon"). *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN14784700 (PRJNA629633): typed *ornamental/pet trade*. Breed HMPK; note says "inbred line, solid red". *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN14986802 (PRJNA629633): typed *ornamental/pet trade*. A second fish of the HMPK breed line used for the 2020 chromosome-level assembly (an F2 of an inbred solid-red line, born in Guangzhou in 2018), used for its Bionano and Hi-C data. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN08972859, SAMN08972862 (PRJNA416843): typed *ornamental/pet trade (possible)*. Same project as the GIANT and HalfMoon fish (a genome chosen for male aggression); no form recorded. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
