# serCan · *Serinus canaria* — sample QC

15 samples in `sample_sheet.csv`; reference assembly bSerCaa1.mat.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **6** of 15 |
| Fail: pool-seq | 9 |
| QC pass, *domesticated* | 6 |
| Coordinates / place recorded | 2 / 3 |

## Pool-seq (9)

### PRJNA300534 (5)

- **BioProject:** Compares red siskins, common canaries and red factor canaries; the description does not mention pooling.
- **Paper** (Curr Biol 2016, [PMID 27212400](https://pubmed.ncbi.nlm.nih.gov/27212400/), [PMC5125026](https://pmc.ncbi.nlm.nih.gov/articles/PMC5125026/)): Whole-genome sequencing of pooled DNA from red factor canaries, domestic and wild common canaries and red siskins, about 19× per pool.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN04225734 | BRI | Sex = pooled male and female | 19.0 | -0.68 |
| SAMN04225737 | WR | Sex = pooled male and female | 16.5 | -0.60 |
| SAMN04225733 | WILD | Sex = pooled male and female | 19.0 | -0.84 |
| SAMN04225732 | RED | Sex = pooled male and female | 14.0 | -0.60 |
| SAMN04225736 | GIB | Sex = pooled male and female | 15.2 | -0.15 |

### PRJNA1089087 (1)

- **Paper** (Anim Genet 2024, [PMID 39377483](https://pubmed.ncbi.nlm.nih.gov/39377483/)): Not open access; the abstract does not say whether DNA was pooled.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN40544623 | SerCan_Pearl | LibraryName = PoolPearl; [comment] = Pooled data of 10 Pearl breed canaries | 16.2 | -0.24 |

### PRJNA559291 (1)

- **BioProject:** Urucum canary pool-seq.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN12532845 | Urucum_pool_wgs | LibraryName = Uruc_wgs_pool_seq; SampleName = Urucum_pool_wgs | 21.9 | -0.71 |

### PRJNA591356 (2)

- **BioProject:** Two pools of mosaic canary, yellow and red.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN13380175 | WGS_MosaicRed | – | 12.1 | -0.40 |
| SAMN13380176 | WGS_MosaicYellow | – | 13.2 | -0.48 |

## Data types and genome samples

### Genome samples (2)

Records that carry the reference individual's ToLID (`bSerCaa1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN55378695 | pass | SampleName: Animal sample from mother bSerCaa2 of Serinus can…; [comment]: The canary (Serinus canaria) is a small passerine…; and 1 more |
| SAMN55378694 | pass | SampleName: Animal sample from father bSerCaa3 of Serinus can…; [comment]: The canary (Serinus canaria) is a small passerine…; and 2 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 1 | PRJNA300534 | Pool of wild common canaries: the record gives breed Wild, and the red-coloration paper sequenced pools of red factor canaries, domestic and wild common canaries, and red siskins. | BioProject; BioSample; paper: Current Biology 2016, [doi:10.1016/j.cub.2016.03.076](https://doi.org/10.1016/j.cub.2016.03.076) |
| domesticated | 4 | PRJNA300534 | Pools of domestic canary breeds; the records give breed Black Red Intense, Red, White Recessive and Gibber. Red factor canaries descend from crosses of common canaries with red siskins, backcrossed to canaries over many generations. | BioProject; BioSample; paper: Current Biology 2016, [doi:10.1016/j.cub.2016.03.076](https://doi.org/10.1016/j.cub.2016.03.076) |
| domesticated | 4 | PRJNA602931 | Belgian Waterslager canaries, a song breed (strain field and project). | record + project |
| domesticated | 2 | PRJNA1435549, PRJNA1435550 | Parents of the bSerCaa genome bird; location recorded as Stewarts Bird Farms, Harleysville. | record |
| domesticated | 2 | PRJNA591356 | Two pools of mosaic canaries (red and yellow), a domestic plumage variety, sequenced for the sexual-dichromatism paper whose title the project shares. | BioProject; BioSample; paper: Science 2020, [doi:10.1126/science.aba0803](https://doi.org/10.1126/science.aba0803) |
| domesticated | 1 | PRJNA1089087 | Pool of 10 Pearl canaries, a domestic breed (record comment and project). | BioProject; BioSample; paper: Animal Genetics 2024, [doi:10.1111/age.13481](https://doi.org/10.1111/age.13481) |
| domesticated | 1 | PRJNA559291 | Pool of Urucum canaries, a domestic colour breed (breed field and project). | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA300534 | 5 | none (5) | none (5) | – |
| PRJNA602931 | 4 | none (4) | none (4) | – |
| PRJNA591356 | 2 | none (2) | none (2) | – |
| PRJNA1089087 | 1 | none (1) | geo_loc_name (1) | Portugal: Coimbra (1) |
| PRJNA1435549 | 1 | lat_lon (1) | geo_loc_name (1) | USA: Stewarts Bird Farms, Harleysville, PA. (1) |
| PRJNA1435550 | 1 | lat_lon (1) | geo_loc_name (1) | USA: Stewarts Bird Farms, Harleysville, PA (1) |
| PRJNA559291 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN04225734 | fail | excess heterozygosity (het_f -0.68) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-22 (review tool 0.2.0a1); reviewer 2 finished 2026-12-02 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `a07cc68`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN04225733 (PRJNA300534): typed *wild*. Pool of wild common canaries: the record gives breed Wild, and the red-coloration paper sequenced pools of red factor canaries, domestic and wild common canaries, and red siskins. *Evidence:* [doi:10.1016/j.cub.2016.03.076](https://doi.org/10.1016/j.cub.2016.03.076); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN04225734, SAMN04225737, SAMN04225732, SAMN04225736 (PRJNA300534): typed *domesticated*. Pools of domestic canary breeds; the records give breed Black Red Intense, Red, White Recessive and Gibber. Red factor canaries descend from crosses of common canaries with red siskins, backcrossed to canaries over many generations. *Evidence:* [doi:10.1016/j.cub.2016.03.076](https://doi.org/10.1016/j.cub.2016.03.076); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN13911125, SAMN13911126, SAMN13911128, SAMN13911127 (PRJNA602931): typed *domesticated*. Belgian Waterslager canaries, a song breed (strain field and project). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN55378695, SAMN55378694 (PRJNA1435549, PRJNA1435550): typed *domesticated*. Parents of the bSerCaa genome bird; location recorded as Stewarts Bird Farms, Harleysville. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN13380175, SAMN13380176 (PRJNA591356): typed *domesticated*. Two pools of mosaic canaries (red and yellow), a domestic plumage variety, sequenced for the sexual-dichromatism paper whose title the project shares. *Evidence:* [doi:10.1126/science.aba0803](https://doi.org/10.1126/science.aba0803); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN40544623 (PRJNA1089087): typed *domesticated*. Pool of 10 Pearl canaries, a domestic breed (record comment and project). *Evidence:* [doi:10.1111/age.13481](https://doi.org/10.1111/age.13481); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12532845 (PRJNA559291): typed *domesticated*. Pool of Urucum canaries, a domestic colour breed (breed field and project). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
