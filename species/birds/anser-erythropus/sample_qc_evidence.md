# ansEry · *Anser erythropus* — sample QC

24 samples in `sample_sheet.csv`; reference assembly bAnsEry1.hap1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **24** of 24 |
| QC pass, *wild* | 21 |
| QC pass, *wild (possible)* | 2 |
| QC pass, *captive, origin unknown* | 1 |
| Coordinates / place recorded | 0 / 22 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 12 | PRJEB40857 | SWE01 to SWE12 in the paper's Table 1 (P7752_101 to P7752_112): blood from live birds of the wild Swedish population, caught at known stopover sites in 2010 (ten birds), 2015 and 2016. The Swedish population was reinforced with 341 captive-bred birds released from 1981 to 1999; the paper states that none of these birds descends from the Russian-origin birds released in Sweden since about 2010. The paper finds most of the Swedish birds to be close relatives of one another. | paper: Scientific Reports 2020, [doi:10.1038/s41598-020-75315-y](https://doi.org/10.1038/s41598-020-75315-y), Table 1 |
| wild | 5 | PRJEB40857 | RUS13 to RUS17 in the paper's Table 1 (P7752_113 to P7752_117): blood from birds at Russian breeding grounds in the Nenets Autonomous Okrug, sampled from 2007 to 2010. | paper: Scientific Reports 2020, [doi:10.1038/s41598-020-75315-y](https://doi.org/10.1038/s41598-020-75315-y), Table 1 |
| wild | 3 | PRJEB40857 | NOR19 to NOR21 in the paper's Table 1 (P7752_119 to P7752_121): blood from local nesting birds in Norway, sampled in 2000 and held in BirdLife Norway's collection. The paper's fourth Norwegian bird, NOR22, is not in this project's records. | paper: Scientific Reports 2020, [doi:10.1038/s41598-020-75315-y](https://doi.org/10.1038/s41598-020-75315-y), Table 1 |
| wild | 1 | PRJEB35788 | The table's AnEr01U03: Swedish Museum of Natural History specimen NRM 20106538, from Hälsingland, Sweden. It is related to several of the Swedish PRJEB40857 birds (KING 0.12 with SWE07, 0.11 with SWE10). Its BioSample record carries no BioProject link; its runs are in PRJEB35788. | paper: BMC Ecology and Evolution 2023, [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3), Table S1 |
| wild (possible) | 1 | PRJEB35788 | The table's AnEr01U01 (record name AnEr01U01b): Swedish Museum of Natural History specimen NRM 20036732, from Sweden, locality not given. The same table marks another Swedish specimen as a captive bird, and Sweden kept a captive breeding stock from 1977 to 2000, so without a locality a captive origin cannot be ruled out. Its KING with the PRJEB20373 bird AnEr01U01 is 0.002, so they are different birds. Its BioSample record carries no BioProject link; its runs are in PRJEB35788. | paper: BMC Ecology and Evolution 2023, [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3), Table S1 |
| wild (possible) | 1 | PRJEB20373 | AnEr01U01, from the 19-goose phylogeny. The 2017 paper's Table S1 gives its source as "Collection Müskens", the field collection that supplied wild white-fronted geese to the same study; the 2020 Scientific Reports paper, which reanalysed this genome, labels it "Park Bird". Neither source is conclusive; on review it is taken to be more likely wild. Its BioSample record carries no BioProject link; its runs are in PRJEB20373. | paper: BMC Evolutionary Biology 2017, [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2), Table S1; paper: Scientific Reports 2020, [doi:10.1038/s41598-020-75315-y](https://doi.org/10.1038/s41598-020-75315-y), Table 1 |
| captive, origin unknown | 1 | PRJEB35788 | The table's AnEr01U02: Swedish Museum of Natural History specimen NRM 996391, recorded as a captive bird. Its BioSample record carries no BioProject link; its runs are in PRJEB35788. | paper: BMC Ecology and Evolution 2023, [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3), Table S1 |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB40857 | 20 | none (20) | project (20) | Sweden (12); Russia: Nenets Autonomous Okrug (5); Norway (3) |
| PRJEB35788 | 3 | none (3) | project (2); none (1) | Sweden (1); Sweden: Hälsingland (1) |
| PRJEB20373 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA7456493 | pass | excess heterozygosity (het_f -0.46) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-16 (review tool 0.2.0a1); reviewer 2 finished 2026-12-11 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `e341d08`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 12 samples (PRJEB40857): typed *wild*. SWE01 to SWE12 in the paper's Table 1 (P7752_101 to P7752_112): blood from live birds of the wild Swedish population, caught at known stopover sites in 2010 (ten birds), 2015 and 2016. The Swedish population was reinforced with 341 captive-bred birds released from 1981 to 1999; the paper states that none of these birds descends from the Russian-origin birds released in Sweden since about 2010. The paper finds most of the Swedish birds to be close relatives of one another. *Evidence:* [doi:10.1038/s41598-020-75315-y](https://doi.org/10.1038/s41598-020-75315-y).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJEB40857): typed *wild*. RUS13 to RUS17 in the paper's Table 1 (P7752_113 to P7752_117): blood from birds at Russian breeding grounds in the Nenets Autonomous Okrug, sampled from 2007 to 2010. *Evidence:* [doi:10.1038/s41598-020-75315-y](https://doi.org/10.1038/s41598-020-75315-y).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA7456501, SAMEA7456502, SAMEA7456503 (PRJEB40857): typed *wild*. NOR19 to NOR21 in the paper's Table 1 (P7752_119 to P7752_121): blood from local nesting birds in Norway, sampled in 2000 and held in BirdLife Norway's collection. The paper's fourth Norwegian bird, NOR22, is not in this project's records. *Evidence:* [doi:10.1038/s41598-020-75315-y](https://doi.org/10.1038/s41598-020-75315-y).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA112262534 (PRJEB35788): typed *wild*. The table's AnEr01U03: Swedish Museum of Natural History specimen NRM 20106538, from Hälsingland, Sweden. It is related to several of the Swedish PRJEB40857 birds (KING 0.12 with SWE07, 0.11 with SWE10). Its BioSample record carries no BioProject link; its runs are in PRJEB35788. *Evidence:* [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA112262532 (PRJEB35788): typed *wild (possible)*. The table's AnEr01U01 (record name AnEr01U01b): Swedish Museum of Natural History specimen NRM 20036732, from Sweden, locality not given. The same table marks another Swedish specimen as a captive bird, and Sweden kept a captive breeding stock from 1977 to 2000, so without a locality a captive origin cannot be ruled out. Its KING with the PRJEB20373 bird AnEr01U01 is 0.002, so they are different birds. Its BioSample record carries no BioProject link; its runs are in PRJEB35788. *Evidence:* [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3).
- **2026-12-17 · sample type** · *decided by: human* · SAMEA104378304 (PRJEB20373): typed *wild (possible)*. AnEr01U01, from the 19-goose phylogeny. The 2017 paper's Table S1 gives its source as "Collection Müskens", the field collection that supplied wild white-fronted geese to the same study; the 2020 Scientific Reports paper, which reanalysed this genome, labels it "Park Bird". Neither source is conclusive; on review it is taken to be more likely wild. Its BioSample record carries no BioProject link; its runs are in PRJEB20373. *Evidence:* [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA112262533 (PRJEB35788): typed *captive, origin unknown*. The table's AnEr01U02: Swedish Museum of Natural History specimen NRM 996391, recorded as a captive bird. Its BioSample record carries no BioProject link; its runs are in PRJEB35788. *Evidence:* [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3).
