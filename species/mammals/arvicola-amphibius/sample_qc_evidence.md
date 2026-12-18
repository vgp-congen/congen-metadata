# arvAmp · *Arvicola amphibius* — sample QC

29 samples in `sample_sheet.csv`; reference assembly mArvAmp1.2.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **14** of 29 |
| Fail: QC problem | 1 |
| Fail: duplicate | 14 |
| QC pass, *wild* | 10 |
| QC pass, *wild (possible)* | 2 |
| QC pass, *captive breeding* | 2 |
| Coordinates / place recorded | 1 / 29 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMEA994740 | mArvAmp1 | missingness high for its depth (f_miss 0.16 at 21.5×) | 1 of 2 | 21.5 | 0.160 | 97.2 |

## Duplicates (14)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMEA118840313 (PRJEB94947-WW_M) | SAMEA117818188 (Sample_1-WW_M) | 0.492 | identical name "WW_M" (title) |
| SAMEA118840307 (PRJEB94947-AV1849) | SAMEA117818189 (Sample_2-AV1849) | 0.487 | identical name "AV1849" (title) |
| SAMEA118840312 (PRJEB94947-AV1853) | SAMEA117818190 (Sample_3-AV1853) | 0.486 | identical name "AV1853" (title) |
| SAMEA118840320 (PRJEB94947-AV1846) | SAMEA117818191 (Sample_4-AV1846) | 0.486 | identical name "AV1846" (title) |
| SAMEA118840317 (PRJEB94947-AV1852) | SAMEA117818192 (Sample_5-AV1852) | 0.486 | identical name "AV1852" (title) |
| SAMEA118840314 (PRJEB94947-AV1838) | SAMEA117818193 (Sample_6-AV1838) | 0.485 | identical name "AV1838" (title) |
| SAMEA118840316 (PRJEB94947-AV1830) | SAMEA117818194 (Sample_7-AV1830) | 0.486 | identical name "AV1830" (title) |
| SAMEA118840315 (PRJEB94947-AV1845) | SAMEA117818195 (Sample_8-AV1845) | 0.486 | identical name "AV1845" (title) |
| SAMEA118840308 (PRJEB94947-AV1822) | SAMEA117818196 (Sample_9-AV1822) | 0.485 | identical name "AV1822" (title) |
| SAMEA118840311 (PRJEB94947-WW_F) | SAMEA117818197 (Sample_10-WW_F) | 0.493 | identical name "WW_F" (title) |
| SAMEA118840318 (PRJEB94947-DG_IOG) | SAMEA117818198 (Sample_11-DG_IOG) | 0.492 | identical name "DG_IOG" (title) |
| SAMEA118840319 (PRJEB94947-AV1848) | SAMEA117818199 (Sample_12-AV1848) | 0.485 | identical name "AV1848" (title) |
| SAMEA118840309 (PRJEB94947-AV1844) | SAMEA117818200 (Sample_13-AV1844) | 0.486 | identical name "AV1844" (title) |
| SAMEA118840310 (PRJEB94947-DG_Ash) | SAMEA117818201 (Sample_14-DG_Ash) | 0.489 | identical name "DG_Ash" (title) |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`mArvAmp1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMEA994740 | fail | sample name: mArvAmp1; BioSample text: …stitute’s capabilities and will provide reference genomes for the global scientific co |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 20 | PRJEB86998, PRJEB94947 | Ten water voles (AV1822 to AV1853), each sequenced in both University of Liverpool projects. The PRJEB94947 record of each gives the collection site "Wild caught, Aberdeen Scotland"; the PRJEB86998 record of the same animal, matched by name, gives only "Scotland". | BioSample (collection site on the PRJEB94947 record of the same animal) |
| wild (possible) | 4 | PRJEB86998, PRJEB94947 | Two water voles, DG_Ash and DG_IOG, each sequenced in both projects. The PRJEB94947 records give the collection site as captive at Coombeshead Rewilding, Devon, "originally from" Ashford, Kent (DG_Ash) or the Isle of Grain, Kent (DG_IOG). Coombeshead both holds wild water voles moved from development sites and breeds water voles in captivity, and nothing found says which applies to these two. Typed wild (possible) on review: each may have been caught at its stated origin, but captive birth cannot be ruled out. The location column gives the stated origin. | BioSample (collection site on the PRJEB94947 record of the same animal) |
| captive breeding | 4 | PRJEB86998, PRJEB94947 | Two water voles, WW_M and WW_F, each sequenced in both projects. The PRJEB94947 records give the collection site "Captive - Wildwood captive breeding facility, Kent, England". | BioSample (collection site on the PRJEB94947 record of the same animal) |
| captive breeding | 1 | PRJEB22206 | The reference individual mArvAmp1: blood from a live animal of the captive breeding population of the Wildwood Trust, Herne Common, Kent (genome paper, Methods). The paper describes it as male; its BioSample record gives female. | paper: Wellcome Open Research 2021, [doi:10.12688/wellcomeopenres.16753.1](https://doi.org/10.12688/wellcomeopenres.16753.1) |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB86998 | 14 | none (14) | paper (decision log) (14) | United Kingdom: Scotland, Aberdeen (10); United Kingdom: England, Kent, Wildwood Trust (2); United Kingdom: England, Kent, Isle of Grain (1); United Kingdom: England, Kent, Ashford (1) |
| PRJEB94947 | 14 | none (14) | paper (decision log) (14) | United Kingdom: Scotland, Aberdeen (10); United Kingdom: England, Kent, Wildwood Trust (2); United Kingdom: England, Kent, Ashford (1); United Kingdom: England, Kent, Isle of Grain (1) |
| PRJEB22206 | 1 | paper (decision log) (1) | paper (decision log) (1) | United Kingdom: England, Kent, Herne Common (Wildwood Trust) (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

- **Data use:** 1 sample (PRJEB22206) is a pre-publication release; check the project's terms before publishing.

| Sample | QC | Flags |
|---|---|---|
| SAMEA994740 | fail | excess heterozygosity (het_f -0.23) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-28). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-09 (review tool 0.2.0a1); reviewer 2 finished 2026-12-08 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `774b6da`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · Each of the 14 water voles was sequenced in both University of Liverpool projects. The PRJEB86998 records give only England or Scotland; the PRJEB94947 record of the same animal, matched by name, gives the collection site. Both records of each animal take that site. For DG_Ash and DG_IOG, held at Coombeshead Rewilding, Devon, the location is the stated origin. The reference individual takes the place and coordinates of the Wildwood Trust given in its genome paper. *Evidence:* BioSample collection site (PRJEB94947); Carpenter et al. 2021, Wellcome Open Research, [doi:10.12688/wellcomeopenres.16753.1](https://doi.org/10.12688/wellcomeopenres.16753.1), Methods.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 20 samples (PRJEB86998, PRJEB94947): typed *wild*. Ten water voles (AV1822 to AV1853), each sequenced in both University of Liverpool projects. The PRJEB94947 record of each gives the collection site "Wild caught, Aberdeen Scotland"; the PRJEB86998 record of the same animal, matched by name, gives only "Scotland". *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: human* · SAMEA117818198, SAMEA117818201, SAMEA118840310, SAMEA118840318 (PRJEB86998, PRJEB94947): typed *wild (possible)*. Two water voles, DG_Ash and DG_IOG, each sequenced in both projects. The PRJEB94947 records give the collection site as captive at Coombeshead Rewilding, Devon, "originally from" Ashford, Kent (DG_Ash) or the Isle of Grain, Kent (DG_IOG). Coombeshead both holds wild water voles moved from development sites and breeds water voles in captivity, and nothing found says which applies to these two. Typed wild (possible) on review: each may have been caught at its stated origin, but captive birth cannot be ruled out. The location column gives the stated origin. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA117818188, SAMEA117818197, SAMEA118840311, SAMEA118840313 (PRJEB86998, PRJEB94947): typed *captive breeding*. Two water voles, WW_M and WW_F, each sequenced in both projects. The PRJEB94947 records give the collection site "Captive - Wildwood captive breeding facility, Kent, England". *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA994740 (PRJEB22206): typed *captive breeding*. The reference individual mArvAmp1: blood from a live animal of the captive breeding population of the Wildwood Trust, Herne Common, Kent (genome paper, Methods). The paper describes it as male; its BioSample record gives female. *Evidence:* [doi:10.12688/wellcomeopenres.16753.1](https://doi.org/10.12688/wellcomeopenres.16753.1).
