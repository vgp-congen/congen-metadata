# sylAtr · *Sylvia atricapilla* — sample QC

262 samples in `sample_sheet.csv`; reference assembly bSylAtr1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **261** of 262 |
| Fail: duplicate | 1 |
| QC pass, *wild* | 261 |
| Coordinates / place recorded | 2 / 261 |

## Review QC fails overridden (4)

A finished review failed these samples on QC; the decision log passes them, and says why.

| Sample | Name | Review call | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN12253985 | OUT-0013 | three individual projects with 1 sample | 1 of 2 | 80.7 | 0.048 | 98.5 |
| SAMN14083235 | 1EL38952_S2_L001 | only two samples in this project | 1 of 2 | 52.1 | 0.022 | 98.9 |
| SAMN14083236 | 1EV02922_S4_L002 | only two samples in this project | 1 of 2 | 46.3 | 0.035 | 98.8 |
| SAMN14333314 | Sylvia_atricapilla_DM212 | three individual projects with 1 sample | 1 of 2 | 5.3 | 0.134 | 99.4 |

## Duplicates (1)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN12253985 (OUT-0013) | SAMN14488516 (9130) | 0.490 | kinship ≥ 0.49 |

## Data types and genome samples

### Mate-pair (1; source: run library names)

Four runs: 9130-MatePair-2k, -5k and -10k, plus one 9130-Shotgun-180.

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN12253985 | OUT-0013 | 9130-MatePair-5kb, 9130-MatePair-2kb, 9130-Shotgun-180bp-2, 9130-MatePair-10kb | fail |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 110 | PRJNA616371 | Blood from wild blackcaps sampled across the European breeding range and three island groups, mostly in the breeding season (a few UK winterers and autumn migrants). The paper's data statement names this project; records give birth country and migratory ecotype. | BioProject; BioSample; paper: eLife 2020, [doi:10.7554/eLife.54462](https://doi.org/10.7554/eLife.54462) |
| wild | 79 | PRJEB65115 | Wild blackcaps fitted with geolocators in Austria, the United Kingdom and the Netherlands; records give the deployment region and tracked summer and winter positions. The paper's abstract matches the BioProject description. | BioProject; BioSample; paper: Evolution Letters 2023, [doi:10.1093/evlett/qrad040](https://doi.org/10.1093/evlett/qrad040) |
| wild | 69 | PRJEB66075 | Blood from wild blackcaps across the breeding range, including Atlantic and Mediterranean islands (records: collection dates and localities). The 2025 Genetics paper analyses this project's resequencing data and attributes it to the Ishigohoka et al. study (Evolution 2024). | BioProject; BioSample; paper: Evolution 2024, [doi:10.1093/evolut/qpae117](https://doi.org/10.1093/evolut/qpae117); paper: Genetics 2025, [doi:10.1093/genetics/iyaf004](https://doi.org/10.1093/genetics/iyaf004) |
| wild | 2 | PRJNA578893, PRJNA579268 | Adult blood samples from Sweden (records), from a Lund University study of sex chromosomes across Sylvioidea; the paper's main text does not say how the birds were sampled. Typed wild on review. | BioProject; BioSample; paper: Biology Letters 2020, [doi:10.1098/rsbl.2020.0082](https://doi.org/10.1098/rsbl.2020.0082) |
| wild | 1 | PRJNA545868 | B10K reference genome bird (bird 9130): blood from a male of the Mooswald breeding population, Freiburg im Breisgau, Germany (eLife 2020); the record gives 48.02 N 7.82 E. | BioProject; BioSample; paper: eLife 2020, [doi:10.7554/eLife.54462](https://doi.org/10.7554/eLife.54462) |
| wild | 1 | PRJNA607895 | Danish tissue sample collected in 2008, with coordinates and collector in the record, deposited by the University of Copenhagen for mitogenome references; no paper. Typed wild on review. | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA616371 | 110 | none (110) | birth location (110) | Spain (30); Germany (24); Austria (11); Belgium (9); +8 more |
| PRJEB65115 | 79 | none (79) | geographic location (country, region) (79) | Austria (45); United Kingdom (18); Netherlands (16) |
| PRJEB66075 | 69 | none (69) | geographic location (country, region) (69) | Portugal: Madeira (13); Georgia (12); Spain: Mallorca (10); Greece: Crete (9); +11 more |
| PRJNA578893, PRJNA579268 | 2 | none (2) | geo_loc_name (2) | Sweden (2) |
| PRJNA545868 | 1 | lat_lon (1) | geo_loc_name (1) | Germany (1) |
| PRJNA607895 | 1 | lat_lon (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA114268080 | pass | excess heterozygosity (het_f -0.12) |
| SAMEA114268082 | pass | excess heterozygosity (het_f -0.37) |
| SAMEA114268083 | pass | excess heterozygosity (het_f -0.15) |
| SAMEA114268084 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA114268085 | pass | excess heterozygosity (het_f -0.12) |
| SAMEA114268088 | pass | excess heterozygosity (het_f -0.12); high missingness (f_miss 0.20) |
| SAMEA114268089 | pass | excess heterozygosity (het_f -0.13) |
| SAMEA114268092 | pass | excess heterozygosity (het_f -0.12) |
| SAMEA114268093 | pass | excess heterozygosity (het_f -0.10) |
| SAMEA114268095 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA114268096 | pass | excess heterozygosity (het_f -0.10) |
| SAMEA114268097 | pass | excess heterozygosity (het_f -0.10) |
| SAMEA114268098 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA114268099 | pass | excess heterozygosity (het_f -0.14) |
| SAMEA114268100 | pass | excess heterozygosity (het_f -0.13) |
| SAMEA114268102 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA114268103 | pass | excess heterozygosity (het_f -0.10) |
| SAMEA114268106 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA114268110 | pass | excess heterozygosity (het_f -0.38) |
| SAMEA114268112 | pass | excess heterozygosity (het_f -0.13) |
| SAMEA114268113 | pass | excess heterozygosity (het_f -0.13) |
| SAMEA114268114 | pass | excess heterozygosity (het_f -0.15) |
| SAMEA114268115 | pass | excess heterozygosity (het_f -0.10) |
| SAMEA114268116 | pass | excess heterozygosity (het_f -0.10) |
| SAMEA114268118 | pass | excess heterozygosity (het_f -0.12) |
| SAMEA114268119 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA114268121 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA114268122 | pass | excess heterozygosity (het_f -0.13) |
| SAMEA114268123 | pass | excess heterozygosity (het_f -0.12) |
| SAMEA114268125 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA114268126 | pass | excess heterozygosity (het_f -0.13) |
| SAMEA114268127 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA114268130 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA114268132 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA114268133 | pass | excess heterozygosity (het_f -0.12) |
| SAMEA114268134 | pass | excess heterozygosity (het_f -0.30) |
| SAMEA114268135 | pass | excess heterozygosity (het_f -0.19) |
| SAMEA114268136 | pass | excess heterozygosity (het_f -0.14) |
| SAMEA114268138 | pass | excess heterozygosity (het_f -0.13) |
| SAMEA114268139 | pass | excess heterozygosity (het_f -0.18) |
| SAMEA114268140 | pass | excess heterozygosity (het_f -0.10) |
| SAMEA114268142 | pass | excess heterozygosity (het_f -0.16) |
| SAMEA114268143 | pass | excess heterozygosity (het_f -0.13) |
| SAMEA114268144 | pass | excess heterozygosity (het_f -0.13) |
| SAMEA114268145 | pass | excess heterozygosity (het_f -0.14) |
| SAMEA114268146 | pass | excess heterozygosity (het_f -0.10) |
| SAMEA114268147 | pass | excess heterozygosity (het_f -0.12) |
| SAMEA114268148 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA114268149 | pass | excess heterozygosity (het_f -0.14) |
| SAMEA114268150 | pass | excess heterozygosity (het_f -0.17) |
| SAMEA114268151 | pass | excess heterozygosity (het_f -0.12) |
| SAMEA114268152 | pass | excess heterozygosity (het_f -0.13) |
| SAMEA114268153 | pass | excess heterozygosity (het_f -0.12) |
| SAMEA114268156 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA114268158 | pass | excess heterozygosity (het_f -0.11) |
| SAMEA114383958 | pass | low depth (6.4×) |
| SAMEA114383959 | pass | low depth (6.1×) |
| SAMEA114383960 | pass | high missingness (f_miss 0.21) |
| SAMN14333314 | pass | low depth (5.3×) |
| SAMN14488473 | pass | excess heterozygosity (het_f -0.26) |
| SAMN14488508 | pass | low mapping rate (73%) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-11 (review tool 0.2.0a1); reviewer 2 finished 2026-12-15 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `19e9ff4`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · QC** · *decided by: human* · The two Lund birds (SAMN14083235, SAMN14083236) and the Copenhagen sample (SAMN14333314) pass despite one reviewer's QC fail; the other reviewer passed them. That reviewer failed them for coming from projects with one or two samples, not for a QC problem: missingness 0.02–0.13 and mapping above 98.8%. SAMN14333314 keeps its low-depth flag (5.3×). *Evidence:* `sample_qc/reviews.json`; `sample_qc/genomeark/qc_report.tsv`, `individuals.imiss`.
- **2026-12-18 · duplicates** · *decided by: human* · The B10K genome bird (SAMN12253985, OUT-0013) and SAMN14488516 (KING 0.490) are the same bird, 9130. SAMN14488516 is named 9130 in PRJNA616371, and the B10K runs' library names start 9130. The eLife 2020 paper says the birds used for the reference genome were also among the resequenced birds. One reviewer called them duplicates; the other failed the B10K sample for being a single-sample project; it fails as a duplicate instead. The deeper sample, SAMN14488516 (112×), passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/biosamples.tsv` (name); `sample_qc/runs.tsv` (LibraryName); eLife 2020 ([doi:10.7554/eLife.54462](https://doi.org/10.7554/eLife.54462)).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 110 samples (PRJNA616371): typed *wild*. Blood from wild blackcaps sampled across the European breeding range and three island groups, mostly in the breeding season (a few UK winterers and autumn migrants). The paper's data statement names this project; records give birth country and migratory ecotype. *Evidence:* [doi:10.7554/eLife.54462](https://doi.org/10.7554/eLife.54462); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 79 samples (PRJEB65115): typed *wild*. Wild blackcaps fitted with geolocators in Austria, the United Kingdom and the Netherlands; records give the deployment region and tracked summer and winter positions. The paper's abstract matches the BioProject description. *Evidence:* [doi:10.1093/evlett/qrad040](https://doi.org/10.1093/evlett/qrad040); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 69 samples (PRJEB66075): typed *wild*. Blood from wild blackcaps across the breeding range, including Atlantic and Mediterranean islands (records: collection dates and localities). The 2025 Genetics paper analyses this project's resequencing data and attributes it to the Ishigohoka et al. study (Evolution 2024). *Evidence:* [doi:10.1093/evolut/qpae117](https://doi.org/10.1093/evolut/qpae117); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMN14083235, SAMN14083236 (PRJNA578893, PRJNA579268): typed *wild*. Adult blood samples from Sweden (records), from a Lund University study of sex chromosomes across Sylvioidea; the paper's main text does not say how the birds were sampled. Typed wild on review. *Evidence:* [doi:10.1098/rsbl.2020.0082](https://doi.org/10.1098/rsbl.2020.0082); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12253985 (PRJNA545868): typed *wild*. B10K reference genome bird (bird 9130): blood from a male of the Mooswald breeding population, Freiburg im Breisgau, Germany (eLife 2020); the record gives 48.02 N 7.82 E. *Evidence:* [doi:10.7554/eLife.54462](https://doi.org/10.7554/eLife.54462); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMN14333314 (PRJNA607895): typed *wild*. Danish tissue sample collected in 2008, with coordinates and collector in the record, deposited by the University of Copenhagen for mitogenome references; no paper. Typed wild on review. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
