# balAcu · *Balaenoptera acutorostrata* — sample QC

10 samples in `sample_sheet.csv`; reference assembly mBalAcu1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **8** of 10 |
| Fail: pool-seq | 2 |
| QC pass, *wild* | 8 |
| Coordinates / place recorded | 0 / 9 |

## Pool-seq (2)

### PRJNA335553 (2)

- **BioProject:** Pooled sequencing of 2 × 18 individuals from each minke whale population.
- **Paper** (BMC Genomics 2017, [PMID 28086785](https://pubmed.ncbi.nlm.nih.gov/28086785/), [PMC5237217](https://pmc.ncbi.nlm.nih.gov/articles/PMC5237217/)): 36 whales per population pooled into two replicate pools, one Illumina lane each.
- **Note:** Each BioSample holds both replicate pools (`AT1`/`AT2`, `PA1`/`PA2`).

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN05447714 | AT | – | 26.6 | 0.04 |
| SAMN05447716 | PA | – | 26.0 | -0.73 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 4 | PRJNA274879 | Four common minke whales caught incidentally in fishing nets and donated for research to the Korean National Fisheries Research & Development Institute, with the Cetacean Research Institute and the coast guard overseeing. The paper lists Hupo, Ganggu, Pohang and off the east coast of Korea as the localities, without saying which whale came from where. DNA is from muscle. | paper: BMC Genomics 2015, [doi:10.1186/s12864-015-1213-1](https://doi.org/10.1186/s12864-015-1213-1) |
| wild | 3 | PRJNA72723 | Minke whales accidentally killed near the east coast of Korea, incidents investigated by the Korean maritime police; one is the male whose muscle DNA was used for the genome assembly. The paper identified all its minke whales as North Pacific minke whales (B. a. scammoni) from their mitochondrial genomes. | paper: Nature Genetics 2014, [doi:10.1038/ng.2835](https://doi.org/10.1038/ng.2835) |
| wild | 2 | PRJNA335553 | Two pools of 36 whales each, sequenced as two replicates of 18. Atlantic pool: North Atlantic minke whales (B. a. acutorostrata) caught in the north-east Atlantic, year classes 2007 and 2010, with DNA from the Norwegian Minke whale DNA Register. Pacific pool: North Pacific minke whales (B. a. scammoni) from the Japanese special-permit research survey JARPN II, summer 2006, western North Pacific between the Japanese coast and 170°E. Whales were chosen for DNA quality only. | paper: BMC Genomics 2017, [doi:10.1186/s12864-016-3416-5](https://doi.org/10.1186/s12864-016-3416-5) |
| wild | 1 | PRJNA1018098 | A common minke whale sequenced at the University of California Riverside for a study of baleen genes in baleen whales. The record gives only the isolate "Z 30011"; every other field is "missing", and no paper for the project was found. Typed wild because minke whales are not kept in captivity. | BioProject; BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA274879 | 4 | none (4) | project (4) | South Korea: east coast (4) |
| PRJNA72723 | 3 | none (3) | paper (decision log) (3) | South Korea: east coast (3) |
| PRJNA335553 | 2 | none (2) | paper (decision log) (2) | North-east Atlantic (1); Western North Pacific, Japanese coast to 170°E (1) |
| PRJNA1018098 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN05447716 | fail | excess heterozygosity (het_f -0.73) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-09 (review tool 0.2.0a1); reviewer 2 finished 2026-12-15 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `01e67d4`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · The three genome-project whales record only "South Korea"; the 2014 genome paper says they were killed near the east coast of Korea, so the place is narrowed to that. The two pool-seq samples record only "Atlantic Ocean" and "Pacific Ocean"; the 2017 pool-seq paper gives the north-east Atlantic and the western North Pacific between the Japanese coast and 170°E.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN03339797, SAMN03339798, SAMN03339799, SAMN03339800 (PRJNA274879): typed *wild*. Four common minke whales caught incidentally in fishing nets and donated for research to the Korean National Fisheries Research & Development Institute, with the Cetacean Research Institute and the coast guard overseeing. The paper lists Hupo, Ganggu, Pohang and off the east coast of Korea as the localities, without saying which whale came from where. DNA is from muscle. *Evidence:* [doi:10.1186/s12864-015-1213-1](https://doi.org/10.1186/s12864-015-1213-1).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN02192642, SAMN02192644, SAMN02192670 (PRJNA72723): typed *wild*. Minke whales accidentally killed near the east coast of Korea, incidents investigated by the Korean maritime police; one is the male whose muscle DNA was used for the genome assembly. The paper identified all its minke whales as North Pacific minke whales (B. a. scammoni) from their mitochondrial genomes. *Evidence:* [doi:10.1038/ng.2835](https://doi.org/10.1038/ng.2835).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN05447714, SAMN05447716 (PRJNA335553): typed *wild*. Two pools of 36 whales each, sequenced as two replicates of 18. Atlantic pool: North Atlantic minke whales (B. a. acutorostrata) caught in the north-east Atlantic, year classes 2007 and 2010, with DNA from the Norwegian Minke whale DNA Register. Pacific pool: North Pacific minke whales (B. a. scammoni) from the Japanese special-permit research survey JARPN II, summer 2006, western North Pacific between the Japanese coast and 170°E. Whales were chosen for DNA quality only. *Evidence:* [doi:10.1186/s12864-016-3416-5](https://doi.org/10.1186/s12864-016-3416-5).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN37420689 (PRJNA1018098): typed *wild*. A common minke whale sequenced at the University of California Riverside for a study of baleen genes in baleen whales. The record gives only the isolate "Z 30011"; every other field is "missing", and no paper for the project was found. Typed wild because minke whales are not kept in captivity. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
