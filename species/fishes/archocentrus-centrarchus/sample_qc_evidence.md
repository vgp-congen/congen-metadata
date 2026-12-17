# arcCen · *Archocentrus centrarchus* — sample QC

24 samples in `sample_sheet.csv`; reference assembly fArcCen1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **21** of 24 |
| Fail: non-WGS data | 3 |
| Fail: QC problem | 3 |
| QC pass, *wild* | 21 |
| Coordinates / place recorded | 0 / 20 |

Some samples fail for more than one reason.

## Non-WGS data (3)

### Reduced representation (3; source: BioProject)

BioProject PRJNA376394 is titled "quaddRAD protocol". SRA strategy OTHER, selection Restriction Digest.

| Sample | Name | Run library names |
|---|---|---|
| SAMN06379698 | pool_2 | SRR5278303 |
| SAMN06379700 | pool_4 | SRR5278305 |
| SAMN06379701 | pool_5 | SRR5278309 |

## QC problems (3)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN06379698 | pool_2 | genotype missingness above the pipeline limit (f_miss 0.90), low depth (0.4×) | 1 of 2 | 0.4 | 0.904 | 99.5 |
| SAMN06379700 | pool_4 | genotype missingness above the pipeline limit (f_miss 0.91), low depth (0.4×) | 1 of 2 | 0.4 | 0.913 | 99.5 |
| SAMN06379701 | pool_5 | genotype missingness above the pipeline limit (f_miss 0.93), low depth (0.4×) | 1 of 2 | 0.4 | 0.929 | 99.3 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 20 | PRJNA682530 | Population samples of the Flyer cichlid: ten fish from Lake Managua and ten from crater Lake Xiloá, Nicaragua, sequenced to date the colonization of Xiloá from Managua. DNA came from fin or muscle, and each record carries a specimen voucher. The paper does not describe how the fish were caught. | paper: Molecular Ecology 2021, [doi:10.1111/mec.15774](https://doi.org/10.1111/mec.15774) |
| wild | 1 | PRJNA682377 | The reference individual: an adult female bred in the laboratory, the F1 offspring of wild-caught parents (stated in the paper's genome-assembly methods). Typed wild on review, as the offspring of wild parents; the notes column records its source. | paper: Molecular Ecology 2021, [doi:10.1111/mec.15774](https://doi.org/10.1111/mec.15774) |
| unknown | 3 | PRJNA376394 | No project or record information on where the animals came from. | – |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA682530 | 20 | none (20) | paper (decision log) (20) | Nicaragua: Lake Managua (10); Nicaragua: Lake Xiloá (10) |
| PRJNA376394 | 3 | none (3) | none (3) | – |
| PRJNA682377 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN16988351 | pass | high missingness (f_miss 0.28) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-17 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-02 (review tool 0.2.0a1); reviewer 2 finished 2026-12-08 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `ebe3a1d`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · The 20 resequenced fish take their lake from the sample name (ArhcCentr_Managua_01 to _10, ArhcCentr_Xiloa_01 to _10), which matches the paper's ten fish from each lake. Their records give only "Nicaragua". *Evidence:* BioSample names; Xiong et al. 2021, Molecular Ecology, [doi:10.1111/mec.15774](https://doi.org/10.1111/mec.15774), Methods 2.5.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 20 samples (PRJNA682530): typed *wild*. Population samples of the Flyer cichlid: ten fish from Lake Managua and ten from crater Lake Xiloá, Nicaragua, sequenced to date the colonization of Xiloá from Managua. DNA came from fin or muscle, and each record carries a specimen voucher. The paper does not describe how the fish were caught. *Evidence:* [doi:10.1111/mec.15774](https://doi.org/10.1111/mec.15774).
- **2026-12-17 · sample type** · *decided by: human* · SAMN16988351 (PRJNA682377): typed *wild*. The reference individual: an adult female bred in the laboratory, the F1 offspring of wild-caught parents (stated in the paper's genome-assembly methods). Typed wild on review, as the offspring of wild parents; the notes column records its source. *Evidence:* [doi:10.1111/mec.15774](https://doi.org/10.1111/mec.15774).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN06379698, SAMN06379700, SAMN06379701 (PRJNA376394): typed *unknown*. Nothing in the records, project or papers says where these animals came from.
