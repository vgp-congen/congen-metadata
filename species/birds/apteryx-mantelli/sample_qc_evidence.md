# aptMan · *Apteryx mantelli* — sample QC

19 samples in `sample_sheet.csv`; reference assembly bAptMan1.hap1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **16** of 19 |
| Fail: QC problem | 2 |
| Fail: duplicate | 1 |
| QC pass, *wild* | 16 |
| Coordinates / place recorded | 17 / 19 |

## QC problems (2)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN20169429 | KW04 | high missingness (f_miss 0.11), excess heterozygosity (het_f -0.15), PCA outlier | 2 of 2 | 9.4 | 0.113 | 93.0 |
| SAMN20169430 | KW05 | high missingness (f_miss 0.10), excess heterozygosity (het_f -0.80), PCA outlier | 2 of 2 | 8.5 | 0.101 | 87.8 |

## Duplicates (1)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMEA2554517 (420 bp) | SAMEA2554516 (240 bp) | 0.373 | identical name "Kiwi individual 73" (title) |

## Data types and genome samples

### Genome samples (2)

Records that carry the reference individual's ToLID (`bAptMan1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMEA2554516 | pass | BioSample text: …05-28T11:02:01Z public ERS465003 240 bp used for genome assembly Apteryx australis ma |
| SAMEA2554517 | fail | BioSample text: …05-28T11:02:01Z public ERS465004 420 bp used for genome assembly Apteryx australis ma |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 17 | PRJNA745563 | North Island brown kiwi of the four A. mantelli lineages (Northland, Coromandel, Eastern, Taranaki), collected from 1984 to 2003 by the New Zealand Department of Conservation and held at the Royal Ontario Museum. The supplement says the blood and pin feathers came from radio-tagged wild kiwi and from live captive kiwi, and a few tissue samples from dead birds; its Table S1 gives each bird a field locality but does not say which birds were captive, and nothing marks any of these as captive. Each record gives a field locality with coordinates, and one is titled "kiwi carcass 1". | paper: Proceedings of the Royal Society B 2021, [doi:10.1098/rspb.2021.2362](https://doi.org/10.1098/rspb.2021.2362), supplementary Methods and Table S1 |
| wild | 2 | PRJEB6383 | The reference individual, kiwi code 73: a female from the far north of the North Island, collected in 1986 in Operation Nest Egg by Rainbow and Fairy Springs, Rotorua. Operation Nest Egg takes eggs from wild nests, and the paper extracted the genomic DNA from embryos. The two records are two libraries (240 bp and 420 bp inserts) of this one bird. | paper: Genome Biology 2015, [doi:10.1186/s13059-015-0711-4](https://doi.org/10.1186/s13059-015-0711-4), Additional file 1 (Supplementary Note; Fig. S10) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA745563 | 17 | lat_lon (17) | geo_loc_name (17) | New Zealand: Glenbervie (1); New Zealand: Tangiteroria (1); New Zealand: Waipoua Forest, Lookout Rd (1); New Zealand: Rangitane Scenic Reserve (1); +13 more |
| PRJEB6383 | 2 | none (2) | paper (decision log) (2) | New Zealand: North Island, far north (2) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-02 (review tool 0.2.0a1); reviewer 2 finished 2026-12-07 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `6ffbabc`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · location** · *decided by: human* · The reference bird, kiwi code 73 (both libraries), takes the region the genome paper gives for it: the far north of the North Island. Its BioSample records give no location. *Evidence:* Le Duc et al. 2015, Genome Biology, [doi:10.1186/s13059-015-0711-4](https://doi.org/10.1186/s13059-015-0711-4), Additional file 1, Supplementary Note and Fig. S10.
- **2026-12-17 · sample type** · *decided by: human* · 17 samples (PRJNA745563): typed *wild*. North Island brown kiwi of the four A. mantelli lineages (Northland, Coromandel, Eastern, Taranaki), collected from 1984 to 2003 by the New Zealand Department of Conservation and held at the Royal Ontario Museum. The supplement says the blood and pin feathers came from radio-tagged wild kiwi and from live captive kiwi, and a few tissue samples from dead birds; its Table S1 gives each bird a field locality but does not say which birds were captive, and nothing marks any of these as captive. Each record gives a field locality with coordinates, and one is titled "kiwi carcass 1". *Evidence:* [doi:10.1098/rspb.2021.2362](https://doi.org/10.1098/rspb.2021.2362).
- **2026-12-17 · sample type** · *decided by: human* · SAMEA2554516, SAMEA2554517 (PRJEB6383): typed *wild*. The reference individual, kiwi code 73: a female from the far north of the North Island, collected in 1986 in Operation Nest Egg by Rainbow and Fairy Springs, Rotorua. Operation Nest Egg takes eggs from wild nests, and the paper extracted the genomic DNA from embryos. The two records are two libraries (240 bp and 420 bp inserts) of this one bird. *Evidence:* [doi:10.1186/s13059-015-0711-4](https://doi.org/10.1186/s13059-015-0711-4).
