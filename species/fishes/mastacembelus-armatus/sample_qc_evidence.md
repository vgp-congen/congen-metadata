# masArm · *Mastacembelus armatus* — sample QC

28 samples in `sample_sheet.csv`; reference assembly fMasArm1.3.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **24** of 28 |
| Fail: non-WGS data | 1 |
| Fail: QC problem | 3 |
| QC pass, *hatchery/farmed stock (possible)* | 24 |
| Coordinates / place recorded | 0 / 0 |

## Non-WGS data (1)

### Hi-C or Chicago (1; source: BioSample text)

BioSample title "blood for HiC"; the run library name (1261_8) does not say.

| Sample | Name | Run library names |
|---|---|---|
| SAMN14858006 | zig-zag eel blood | 1261_8 |

## QC problems (3)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMEA104026378 | fMasArm1 | high missingness (f_miss 0.26) | 1 of 2 | 27.1 | 0.262 | 97.2 |
| SAMN31779409 | ZCF7 | high missingness (f_miss 0.27) | 1 of 2 | 10.2 | 0.274 | 98.1 |
| SAMN31779410 | ZCF6 | high missingness (f_miss 0.24) | 1 of 2 | 7.0 | 0.245 | 98.2 |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`fMasArm1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMEA104026378 | fail | sample name: fMasArm1 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| hatchery/farmed stock (possible) | 20 | PRJNA608290 | Muscle from the ten males and ten females the 2021 paper resequenced to find the sex-linked region; their sex was identified from gonad histology. The records say breed "Fuzhou" and adult, and two of the institutions are Fuzhou fisheries and aquaculture institutes. The paper does not say whether the fish were wild-caught or farmed; they are typed as possible aquaculture stock because the study as a whole reads as aquaculture work. | BioSample; paper: Genome Biol 2021, [doi:10.1186/s13059-021-02430-y](https://doi.org/10.1186/s13059-021-02430-y) |
| hatchery/farmed stock (possible) | 6 | PRJNA902934 | Muscle from three females and three males submitted by Guangzhou University as "genome sequencing of zig-zag eel". The records give isolate "zengcheng", age one year, mature, and strain names "zigzag eel1" to "zigzag eel6". No paper describing them was found. That a known age and numbered strain names point to reared fish is an inference. | BioProject; BioSample |
| hatchery/farmed stock (possible) | 1 | PRJNA608290 | Blood from the male whose HiFi and Hi-C data gave the 2021 haplotype-resolved assembly. The record says breed "Fuzhou" and adult; the paper says only "one male fish" and does not say where it came from. | BioSample; paper: Genome Biol 2021, [doi:10.1186/s13059-021-02430-y](https://doi.org/10.1186/s13059-021-02430-y) |
| unknown | 1 | PRJEB19273 | fMasArm1, the VGP reference individual, provided by Byrappa Venkatesh and received in December 2016. The record gives no origin. | BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA608290 | 21 | none (21) | none (21) | – |
| PRJNA902934 | 6 | none (6) | none (6) | – |
| PRJEB19273 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

- **Data use:** 1 sample (PRJEB19273) is a pre-publication release; check the project's terms before publishing.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-25 (review tool 0.2.0a1); reviewer 2 finished 2026-12-02 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `d2bb3f4`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: human* · 20 samples (PRJNA608290): typed *hatchery/farmed stock (possible)*. Muscle from the ten males and ten females the 2021 paper resequenced to find the sex-linked region; their sex was identified from gonad histology. The records say breed "Fuzhou" and adult, and two of the institutions are Fuzhou fisheries and aquaculture institutes. The paper does not say whether the fish were wild-caught or farmed; they are typed as possible aquaculture stock because the study as a whole reads as aquaculture work. *Evidence:* [doi:10.1186/s13059-021-02430-y](https://doi.org/10.1186/s13059-021-02430-y); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 6 samples (PRJNA902934): typed *hatchery/farmed stock (possible)*. Muscle from three females and three males submitted by Guangzhou University as "genome sequencing of zig-zag eel". The records give isolate "zengcheng", age one year, mature, and strain names "zigzag eel1" to "zigzag eel6". No paper describing them was found. That a known age and numbered strain names point to reared fish is an inference. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMN14858006 (PRJNA608290): typed *hatchery/farmed stock (possible)*. Blood from the male whose HiFi and Hi-C data gave the 2021 haplotype-resolved assembly. The record says breed "Fuzhou" and adult; the paper says only "one male fish" and does not say where it came from. *Evidence:* [doi:10.1186/s13059-021-02430-y](https://doi.org/10.1186/s13059-021-02430-y); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA104026378 (PRJEB19273): typed *unknown*. fMasArm1, the VGP reference individual, provided by Byrappa Venkatesh and received in December 2016. The record gives no origin. *Evidence:* `sample_qc/biosamples.tsv`.
