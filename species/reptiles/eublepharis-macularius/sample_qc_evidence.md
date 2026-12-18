# eubMac · *Eublepharis macularius* — sample QC

26 samples in `sample_sheet.csv`; reference assembly MPM_Emac_v1.0.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **11** of 26 |
| Fail: pool-seq | 12 |
| Fail: non-WGS data | 3 |
| Fail: QC problem | 3 |
| QC pass, *lab strain/research colony* | 1 |
| QC pass, *ornamental/pet trade* | 10 |
| Coordinates / place recorded | 0 / 15 |

Some samples fail for more than one reason.

## Pool-seq (12)

### PRJNA730084 (3)

- **Paper** (PLoS Genet 2021, [PMID 34166378](https://pubmed.ncbi.nlm.nih.gov/34166378/), [PMC8224956](https://pmc.ncbi.nlm.nih.gov/articles/PMC8224956/)): DNA pooled from 25 super Lemon Frost, 63 Lemon Frost and 71 wild-type geckos, each pool about 30×.
- **Note:** The other samples in this project are an individual genome (MrFrosty), a RAD-seq library and two skin transcriptomes.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN19217405 | LemonFrost_pool_wgs | LibraryName = LemonFrost_pool_wgs; SampleName = LemonFrost_pool_wgs | 33.0 | -0.94 |
| SAMN19217406 | SuperLemonFrost_pool_wgs | LibraryName = SuperLemonFrost_pool_wgs; SampleName = SuperLemonFrost_pool_wgs | 43.6 | -0.76 |
| SAMN19217407 | Normal_pool_wgs | LibraryName = Normal_pool_wgs; SampleName = Normal_pool_wgs | 34.0 | -0.86 |

### PRJNA983248 (3)

- **BioProject:** Parental DNA with the females pooled, plus two pools of homozygous and heterozygous offspring.
- **Paper** (PNAS 2024, [PMID 38976731](https://pubmed.ncbi.nlm.nih.gov/38976731/), [PMC11260152](https://pmc.ncbi.nlm.nih.gov/articles/PMC11260152/)): Pools of 12 mss/mss offspring, 14 mss/+ offspring and the two parental females; the male was sequenced alone.
- **Note:** `Mack Snow Females` is a pool of two.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN35723122 | MackSnow_Females | – | 22.1 | -0.36 |
| SAMN35723123 | Mss_Offspring | [title] = Pooled Mack Super Snow offpsring; Sex = pooled male and female | 22.3 | -0.55 |
| SAMN35723124 | MackSnow_offspring | [title] = Pooled Mack Snow mss/+ offspring; Sex = pooled male and female | 22.0 | -0.56 |

### PRJNA1225496 (6)

- **BioProject:** For each of three morphs: the two parents, a pool of homozygous offspring, a pool of heterozygous offspring, and (two morphs) one homozygous offspring sequenced alone.
- **Paper** (Genetics 2026, [PMID 41183498](https://pubmed.ncbi.nlm.nih.gov/41183498/), [PMC12774848](https://pmc.ncbi.nlm.nih.gov/articles/PMC12774848/)): Libraries from one homozygous and one heterozygous parent and two offspring pools.
- **Note:** Only the six samples named `Pool-Hom`/`Pool-Het` are pools. Five samples named as single animals (parents or one offspring) also have het_f −0.37 to −0.52; this is a lab-cross design.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN46889287 | Tremp_offspring_Pool-Hom | LibraryName = Tremp_offspring_Pool-Hom; SampleName = Tremp_offspring_Pool-Hom | 24.5 | -0.46 |
| SAMN46889288 | Tremp_offspring_Pool-Het | LibraryName = Tremp_offspring_Pool-Het; SampleName = Tremp_offspring_Pool-Het | 22.3 | -0.43 |
| SAMN46889292 | Rain_offspring_Pool-Hom | LibraryName = Rain_offspring_Pool-Hom; SampleName = Rain_offspring_Pool-Hom | 21.2 | -0.39 |
| SAMN46889293 | Rain_offspring_Pool-Het | LibraryName = Rain_offspring_Pool-Het; SampleName = Rain_offspring_Pool-Het | 16.9 | -0.37 |
| SAMN46889296 | Bell_offspring_Pool-Hom | LibraryName = Bell_offspring_Pool-Hom; SampleName = Bell_offspring_Pool-Hom | 20.2 | -0.37 |
| SAMN46889297 | Bell_offspring_Pool-Het | LibraryName = Bell_offspring_Pool-Het; SampleName = Bell_offspring_Pool-Het | 17.3 | -0.37 |

## Non-WGS data (3)

### RNA (2; source: run library names)

Two runs in PRJNA730084 are named Skin_transcriptome_wildtype and Skin_transcriptome_mutant. They are labelled WGS in SRA.

| Sample | Name | Run library names |
|---|---|---|
| SAMN19217409 | Skin_transcriptome_wildtype | Skin_transcriptome_wildtype |
| SAMN19217410 | Skin_transcriptome_mutant | Skin_transcriptome_mutant |

### Reduced representation (1; source: run library name)

Run named BreedingPedigree_RADseq, labelled WGS in SRA.

| Sample | Name | Run library names |
|---|---|---|
| SAMN19217408 | BreedingPedigree_RADseq | BreedingPedigree_RADseq |

## QC problems (3)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN19217408 | BreedingPedigree_RADseq | genotype missingness above the pipeline limit (f_miss 0.94), low depth (0.7×) | 2 of 2 | 0.7 | 0.937 | 99.7 |
| SAMN19217409 | Skin_transcriptome_wildtype | genotype missingness above the pipeline limit (f_miss 0.80) | 2 of 2 | 11.1 | 0.802 | 99.6 |
| SAMN19217410 | Skin_transcriptome_mutant | genotype missingness above the pipeline limit (f_miss 0.82) | 2 of 2 | 11.1 | 0.823 | 99.6 |

## Duplicates (0)

### Not duplicates, on review (2 pairs)

KING above 0.354, judged not to be duplicates on review; see the decision log. Both samples pass.

| Pair | KING | Names |
|---|---|---|
| SAMN46889286 – SAMN46889289 | 0.415 | Tremp_parent_Het / Tremp_offspring_Hom |
| SAMN46889294 – SAMN46889298 | 0.412 | Bell_parent_Hom / Bell_offspring_Hom |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| lab strain/research colony | 1 | PRJNA339626 | The reference-genome gecko TG1477: per the genome paper, a male captive-born after more than 30 generations of inbreeding in a University of Minnesota colony, from a strain founded on zoo animals of Indian origin (Woodland Park Zoo) and Pakistani imports (National Zoo). The record's 'Pakistan' is the founders' origin, not where this animal lived. | BioSample; paper: GigaScience 2016, [doi:10.1186/s13742-016-0151-4](https://doi.org/10.1186/s13742-016-0151-4) |
| ornamental/pet trade | 14 | PRJNA1225496 | Pet-trade colour morphs bred at the University of Geneva: adult parents and embryo offspring of Tremper, Bell and Rainwater albino crosses (homozygous and heterozygous), including pooled offspring. | BioProject; BioSample |
| ornamental/pet trade | 7 | PRJNA730084 | Lemon Frost mapping in pet-trade geckos (UCLA): the founding male 'Mr. Frosty', pools of 63 heterozygous, 25 homozygous and 71 wild-type animals, a 188-animal breeding-pedigree RAD-seq library, and two skin transcriptomes. The Lemon Frost morph arose in captive breeding. | BioProject; BioSample; review: Physiological Genomics 2023, [doi:10.1152/physiolgenomics.00015.2023](https://doi.org/10.1152/physiolgenomics.00015.2023) |
| ornamental/pet trade | 4 | PRJNA983248 | Mack Super Snow mapping cross in pet-trade morphs: a Mack Super Snow male, Mack Snow females, and pooled hatchling offspring. | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1225496 | 14 | none (14) | geo_loc_name (14) | Switzerland: Geneva (14) |
| PRJNA730084 | 7 | none (7) | none (7) | – |
| PRJNA983248 | 4 | none (4) | none (4) | – |
| PRJNA339626 | 1 | none (1) | geo_loc_name (1) | Pakistan (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN19217406 | fail | excess heterozygosity (het_f -0.76) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-17 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-07 (review tool 0.2.0a1); reviewer 2 finished 2026-12-11 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-07 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `7c4e45e`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · duplicates** · *decided by: human* · Tremp_parent_Het and Tremp_offspring_Hom (SAMN46889286, SAMN46889289; KING 0.415) are not duplicates. Their records describe a parent and its offspring: a heterozygous Tremper albino adult collected in 2017 and a homozygous Tremper albino embryo collected in 2024. *Evidence:* `sample_qc/biosamples.tsv` (sample name, breed, dev_stage, collection_date); `sample_qc/genomeark/plink.king`.
- **2026-12-17 · duplicates** · *decided by: human* · Bell_parent_Hom and Bell_offspring_Hom (SAMN46889294, SAMN46889298; KING 0.412) are not duplicates. Their records describe a parent and its offspring: a homozygous Bell albino adult collected in 2021 and a homozygous Bell albino embryo collected in 2024. *Evidence:* `sample_qc/biosamples.tsv` (sample name, breed, dev_stage, collection_date); `sample_qc/genomeark/plink.king`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN05601430 (PRJNA339626): typed *lab strain/research colony*. The reference-genome gecko TG1477: per the genome paper, a male captive-born after more than 30 generations of inbreeding in a University of Minnesota colony, from a strain founded on zoo animals of Indian origin (Woodland Park Zoo) and Pakistani imports (National Zoo). The record's 'Pakistan' is the founders' origin, not where this animal lived. *Evidence:* [doi:10.1186/s13742-016-0151-4](https://doi.org/10.1186/s13742-016-0151-4); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 14 samples (PRJNA1225496): typed *ornamental/pet trade*. Pet-trade colour morphs bred at the University of Geneva: adult parents and embryo offspring of Tremper, Bell and Rainwater albino crosses (homozygous and heterozygous), including pooled offspring. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 7 samples (PRJNA730084): typed *ornamental/pet trade*. Lemon Frost mapping in pet-trade geckos (UCLA): the founding male 'Mr. Frosty', pools of 63 heterozygous, 25 homozygous and 71 wild-type animals, a 188-animal breeding-pedigree RAD-seq library, and two skin transcriptomes. The Lemon Frost morph arose in captive breeding. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN35723121, SAMN35723122, SAMN35723123, SAMN35723124 (PRJNA983248): typed *ornamental/pet trade*. Mack Super Snow mapping cross in pet-trade morphs: a Mack Super Snow male, Mack Snow females, and pooled hatchling offspring. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
