# chlMac · *Chlamydotis macqueenii* — sample QC

33 samples in `sample_sheet.csv`; reference assembly bChlMac1.mat.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **33** of 33 |
| QC pass, *wild* | 31 |
| QC pass, *captive breeding* | 2 |
| Coordinates / place recorded | 32 / 32 |

## Review QC fails overridden (3)

A finished review failed these samples on QC; the decision log passes them, and says why.

| Sample | Name | Review call | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN02324157 | BGI_N324 | trios for genome assembly; unique PCA patterns and parents each have higher depth than the rest of the samples | 1 of 2 | 25.5 | 0.073 | 99.9 |
| SAMN39296384 | bChlMac2 | trios for genome assembly; unique PCA patterns and parents each have higher depth than the rest of the samples | 1 of 2 | 67.5 | 0.010 | 99.6 |
| SAMN39296385 | bChlMac3 | trios for genome assembly; unique PCA patterns and parents each have higher depth than the rest of the samples | 1 of 2 | 45.9 | 0.028 | 99.6 |

## Data types and genome samples

### Genome samples (3)

Records that carry the reference individual's ToLID (`bChlMac1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN02324157 | pass | review: called the reference-genome individual |
| SAMN39296384 | pass | [comment]: MacQueen's bustard (Chlamydotis macqueenii) is a…; BioSample text: …by Olivier Fedrigo and Erich D. Jarvis. Genome assembly was conducted at Sidra Medici; and 1 more |
| SAMN39296385 | pass | [comment]: MacQueen's bustard (Chlamydotis macqueenii) is a…; BioSample text: …by Olivier Fedrigo and Erich D. Jarvis. Genome assembly was conducted at Sidra Medici; and 1 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 30 | PRJNA1338100 | Asian houbara from Mongolia (Omnogovi), eastern Kazakhstan (Ayagoz) and Israel (Be'er Sheva), recorded as free-living birds of wild origin sampled by blood draw, with coordinates. The 2026 paper says its birds were trapped under permit on field expeditions in the breeding season, at every site before any known release of captive-bred birds; after sampling, some became founders of conservation breeding programmes and the rest were released. Its Table S1 lists these birds individually. | BioProject; BioSample; paper: Scientific Reports 2026, [doi:10.1038/s41598-025-33691-3](https://doi.org/10.1038/s41598-025-33691-3), Methods and Table S1 |
| wild | 1 | PRJNA212891 | The male behind the 2014 Avian Phylogenomics Project genome (BGI_N324). The project's GigaDB data release says its blood came from a male at the Dubai Falcon Hospital that was originally wild-caught. Where it was caught is not recorded. | BioSample; GigaDB dataset [doi:10.5524/101022](https://doi.org/10.5524/101022) |
| captive breeding | 2 | PRJNA1140157, PRJNA1140158 | bChlMac2 (father) and bChlMac3 (mother), parents of the VGP trio genome bChlMac1: their records give their birth location as the Rawdat Al Faras Houbara Breeding Center, Qatar, where they were sampled at four years old in 2022. | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1338100 | 30 | lat_lon (30) | geo_loc_name (30) | Mongolia: Omnogovi Province (14); Kazakhstan: Ayagoz District (11); Israel: Be'er Sheva (5) |
| PRJNA212891 | 1 | none (1) | none (1) | – |
| PRJNA1140157 | 1 | lat_lon (1) | geo_loc_name (1) | Qatar: Rawdat Al Faras Houbara Breeding Center (1) |
| PRJNA1140158 | 1 | lat_lon (1) | geo_loc_name (1) | Qatar: Rawdat Al Faras Houbara Breeding Center (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-15 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `e48e65e`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · QC** · *decided by: human* · The three genome birds pass despite one reviewer's QC fail; the other reviewer passed them. That reviewer failed all three with one reason (trios for genome assembly, distinct PCA pattern, parents deeper than the other samples). None has a QC problem: missingness 0.01–0.07, mapping above 99.5%, proper pairing above 96.8%. BGI_N324 (SAMN02324157), the 2014 Avian Phylogenomics Project bird, is not part of the trio. Its depth (25.5×) is below seven of the wild birds' (28–36×), and its het_f (0.03) and kinship (median KING −0.06) are in the range of the wild birds. In GenomeArk's published PCA it sits between the Kazakhstan and Israel birds on PC1–PC2 and stands apart only on PC7 and PC9, as a lone bird from an unsampled population would. bChlMac2 and bChlMac3, the VGP trio parents, are deeper (67.5× and 45.9×) and stand apart together on PC2. They are typed *captive breeding*, which keeps them out of a wild sample set without a QC fail. *Evidence:* `sample_qc/reviews.json`; `sample_qc/genomeark/qc_report.tsv`, `individuals.imiss`, `individuals.het`, `plink.king`; GenomeArk `plink.eigenvec`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 30 samples (PRJNA1338100): typed *wild*. Asian houbara from Mongolia (Omnogovi), eastern Kazakhstan (Ayagoz) and Israel (Be'er Sheva), recorded as free-living birds of wild origin sampled by blood draw, with coordinates. The 2026 paper says its birds were trapped under permit on field expeditions in the breeding season, at every site before any known release of captive-bred birds; after sampling, some became founders of conservation breeding programmes and the rest were released. Its Table S1 lists these birds individually. *Evidence:* [doi:10.1038/s41598-025-33691-3](https://doi.org/10.1038/s41598-025-33691-3); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN02324157 (PRJNA212891): typed *wild*. The male behind the 2014 Avian Phylogenomics Project genome (BGI_N324). The project's GigaDB data release says its blood came from a male at the Dubai Falcon Hospital that was originally wild-caught. Where it was caught is not recorded. *Evidence:* [doi:10.5524/101022](https://doi.org/10.5524/101022); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN39296384, SAMN39296385 (PRJNA1140157, PRJNA1140158): typed *captive breeding*. bChlMac2 (father) and bChlMac3 (mother), parents of the VGP trio genome bChlMac1: their records give their birth location as the Rawdat Al Faras Houbara Breeding Center, Qatar, where they were sampled at four years old in 2022. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
