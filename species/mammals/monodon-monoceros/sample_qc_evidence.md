# monMon · *Monodon monoceros* — sample QC

65 samples in `sample_sheet.csv`; reference assembly mMonMon2.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **62** of 65 |
| Fail: non-WGS data | 1 |
| Fail: QC problem | 1 |
| Fail: duplicate | 1 |
| QC pass, *wild* | 62 |
| Coordinates / place recorded | 62 / 63 |

## Non-WGS data (1)

### Hi-C or Chicago (1; source: run library names)

Two runs: CP-4190-Chic and CP-6144-HiC.

| Sample | Name | Run library names |
|---|---|---|
| SAMN10872456 | NGI_Narwhal_1 | CP-4190-Chic, CP-6144-HiC |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN10519625 | MVW | genotype missingness above the pipeline limit (f_miss 0.63), low depth (1.6×) | 2 of 2 | 1.6 | 0.631 | 99.6 |

## Duplicates (1)

KING ≥ 0.49, or KING > 0.354 with name-match evidence or judged a duplicate on review (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN37748583 (RA_HM_IQ_121) | SAMN37748525 (94_RAHM_IQ_162) | 0.479 | duplicate on review; see the decision log |

## Data types and genome samples

### Mate-pair (1; source: run library names)

Two runs named "Mate paired 5kbp" and "Mate paired 10kb". No short-insert run.

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN10519625 | MVW | Mate paired 5kbp, Mate paired 10kbp | fail |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 60 | PRJNA1026538 | Tissue from narwhals harvested by Inuit subsistence hunters in 11 Nunavut communities (Grise Fiord, Arctic Bay, Repulse Bay, Resolute and others), 1982 to 2020: the narwhal data of the 2024 Global Change Biology paper. Each record says "harvested tissue sample" and gives the community and its coordinates. 58 of the 60 match the paper's sample table (Table S2) by name; 94_RAHM_IQ_162 and RA_HM_IQ_121 are not in it (see the decision log). | BioProject; BioSample; paper: Global Change Biology 2024, [doi:10.1111/gcb.17528](https://doi.org/10.1111/gcb.17528) |
| wild | 2 | PRJNA520934 | Two males from the Narwhal Genome Initiative: a juvenile from Milne Inlet, Baffin Island (2013, liver) and an adult "white narwhal" from Naujaat (blubber and skin). NGI_Narwhal_1 fails as Hi-C/Chicago data. | BioProject; BioSample |
| wild | 1 | PRJNA399349 | An adult female (isolate BS03) from the Ocean Genome Legacy collection, sequenced by the Broad Institute for a draft assembly; no place or date. Typed wild because narwhals are not kept in captivity. | BioSample |
| wild | 1 | PRJNA508363 | The West Greenland female of the 2019 narwhal genome paper (liver). | BioProject; BioSample; paper: iScience 2019, [doi:10.1016/j.isci.2019.03.023](https://doi.org/10.1016/j.isci.2019.03.023) |
| wild | 1 | PRJNA925093 | An adult male sampled at Repulse Bay in 2001 (skin), sequenced by the Government of Canada with a beluga reference genome. | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1026538 | 60 | lat_lon (60) | geo_loc_name (60) | Canada: Nunavut (60) |
| PRJNA520934 | 2 | lat_lon (2) | geo_loc_name (2) | Canada: Milne Inlet, Baffin Island, Nunavut (1); Canada: Naujaat, Kivalliq Region, Nunavut (1) |
| PRJNA399349 | 1 | none (1) | none (1) | – |
| PRJNA508363 | 1 | none (1) | none (1) | – |
| PRJNA925093 | 1 | none (1) | geo_loc_name (1) | Canada: Repulse Bay (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN10872456 | fail | excess heterozygosity (het_f -1.33) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-18 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-28). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-16 (review tool 0.2.0a1); reviewer 2 finished 2026-12-09 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `6282045`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · duplicates** · *decided by: human* · 94_RAHM_IQ_162 (SAMN37748525; Broughton Island, 1994) and RA_HM_IQ_121 (SAMN37748583; Igloolik, 1994) are duplicates despite their different names and communities: KING 0.479 at about 20x each, against 0.266 for the next-highest pair in the species. The 2024 Global Change Biology paper lists neither in its narwhal sample table (Table S2), although the authors' BAM list includes both. The records cannot show which name and community belong to the animal. The deeper sample passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/qc_report.tsv`; `sample_qc/biosamples.tsv`; [doi:10.1111/gcb.17528](https://doi.org/10.1111/gcb.17528) (Table S2); [narwhal_bams.txt](https://github.com/edegreef/arctic-whales-resequencing/blob/main/snps_prep/narwhal_bams.txt).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 60 samples (PRJNA1026538): typed *wild*. Tissue from narwhals harvested by Inuit subsistence hunters in 11 Nunavut communities (Grise Fiord, Arctic Bay, Repulse Bay, Resolute and others), 1982 to 2020: the narwhal data of the 2024 Global Change Biology paper. Each record says "harvested tissue sample" and gives the community and its coordinates. 58 of the 60 match the paper's sample table (Table S2) by name; 94_RAHM_IQ_162 and RA_HM_IQ_121 are not in it (see the decision log). *Evidence:* [doi:10.1111/gcb.17528](https://doi.org/10.1111/gcb.17528); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN10872456, SAMN29855413 (PRJNA520934): typed *wild*. Two males from the Narwhal Genome Initiative: a juvenile from Milne Inlet, Baffin Island (2013, liver) and an adult "white narwhal" from Naujaat (blubber and skin). NGI_Narwhal_1 fails as Hi-C/Chicago data. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN07678023 (PRJNA399349): typed *wild*. An adult female (isolate BS03) from the Ocean Genome Legacy collection, sequenced by the Broad Institute for a draft assembly; no place or date. Typed wild because narwhals are not kept in captivity. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN10519625 (PRJNA508363): typed *wild*. The West Greenland female of the 2019 narwhal genome paper (liver). *Evidence:* [doi:10.1016/j.isci.2019.03.023](https://doi.org/10.1016/j.isci.2019.03.023); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN33394077 (PRJNA925093): typed *wild*. An adult male sampled at Repulse Bay in 2001 (skin), sequenced by the Government of Canada with a beluga reference genome. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
