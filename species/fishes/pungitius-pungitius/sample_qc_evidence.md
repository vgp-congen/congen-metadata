# punPun · *Pungitius pungitius* — sample QC

150 samples in `sample_sheet.csv`; reference assembly fPunPun2.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **149** of 150 |
| Fail: duplicate | 1 |
| QC pass, *wild* | 146 |
| QC pass, *captive breeding* | 3 |
| Coordinates / place recorded | 148 / 150 |

## Duplicates (1)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMEA110411303 (sam_NOR-UGE-20) | SAMN16580081 (NOR-UGE-20) | 0.500 | kinship ≥ 0.49 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 130 | PRJEB39599 | Population samples from the Helsinki group's range-wide collection: the project and every record are titled as whole-genome sequencing of wild nine-spined sticklebacks, with collection site, habitat and coordinates. | BioProject; BioSample |
| wild | 11 | PRJNA672863 | Fin clips from the same Helsinki group, named with the site codes of the wild collection (RUS-KRU, FIN-KEV, NOR-UGE, USA-HLA). NOR-UGE-20 is the same fish as sam_NOR-UGE-20 in that collection (KING 0.500). | BioSample; PRJEB39599 records |
| wild | 3 | PRJEB39736 | Parents of the linkage-map crosses: the project says the map was built from crosses of wild-caught marine fish from Helsinki, and that the parental fish were whole-genome sequenced. | BioProject; BioSample |
| wild | 1 | PRJDB9073 | Collected from the Shiomi River, Akkeshi, Hokkaido, where it lives alongside P. sinensis (BioProject description). | BioProject; BioSample |
| wild | 1 | PRJEB60682 | Sire of the TVA24 pedigree in the de novo mutation study: a lab-reared F1, bred by artificial fertilization from wild-caught parents seined at Tvärminne on the Baltic coast of Finland in 2018. Typed wild as the offspring of wild parents, as for other lab-bred F1s; the notes column records its source. | BioSample; paper: Molecular Biology and Evolution 2023, [doi:10.1093/molbev/msad192](https://doi.org/10.1093/molbev/msad192) |
| wild | 1 | PRJNA913262 | One French fish from a genus-wide introgression study, which names this project; its fish were caught with hand seines or minnow traps at sites across the range. | BioProject; paper: Molecular Biology and Evolution 2023, [doi:10.1093/molbev/msad026](https://doi.org/10.1093/molbev/msad026) |
| captive breeding | 3 | PRJEB60682 | F2 offspring in the TVA24 pedigree of the de novo mutation study: bred in the laboratory from F1 parents, themselves the offspring of wild-caught Tvärminne fish, and preserved two days after hatching. The paper's three-generation pedigrees crossed F1s either within or between families; which kind TVA24 is is not stated. | BioSample; paper: Molecular Biology and Evolution 2023, [doi:10.1093/molbev/msad192](https://doi.org/10.1093/molbev/msad192) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB39599 | 130 | lat_lon (130) | geographic location (country, region) (130) | Finland: Baltic Sea (12); Sweden: Baltic Sea (10); Finland: Ukonjärvi (8); Norway: Ugedalsvatnet (7); +31 more |
| PRJNA672863 | 11 | PRJEB39599 site code (decision log) (11) | PRJEB39599 site code (decision log) (11) | Norway: Ugedalsvatnet (6); Finland: Kevojärvi (2); USA: Hawks Lane (2); Russia: Bolotnoje (1) |
| PRJEB60682 | 4 | paper: source population (decision log) (4) | paper: source population (decision log) (4) | Finland: Tvärminne (4) |
| PRJEB39736 | 3 | lat_lon (3) | geographic location (country, region) (3) | Finland: Vuosaari, Helsinki (3) |
| PRJDB9073 | 1 | none (1) | geo_loc_name (1) | Japan: Hokkaido, Akkeshi, Shiomi River (1) |
| PRJNA913262 | 1 | none (1) | sample name (decision log) (1) | France (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA112785306 | pass | high depth for the species (54.6×) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-09 (review tool 0.2.0a1); reviewer 2 finished 2026-12-10 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `34648b1`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · The 11 PRJNA672863 fish have no location in their records. Each name carries a site code of the PRJEB39599 wild collection, whose records give the site, so each fish gets that site's place and coordinates (the median of the collection's fish at the site). NOR-UGE-20 gets the exact values of its twin record, sam_NOR-UGE-20.
- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · The 4 TVA24 pedigree fish were bred in the laboratory; their records give no location. They get the site their wild-caught grandparents (or, for the F1 sire, parents) came from, Tvärminne on the Baltic coast of Finland, with the coordinates the mutation-rate paper gives for it ([doi:10.1093/molbev/msad192](https://doi.org/10.1093/molbev/msad192)).
- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · PP-FRA-MAR-03 has no location in its record; its name codes the country as France. The site code MAR is not resolved here.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 130 samples (PRJEB39599): typed *wild*. Population samples from the Helsinki group's range-wide collection: the project and every record are titled as whole-genome sequencing of wild nine-spined sticklebacks, with collection site, habitat and coordinates. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 11 samples (PRJNA672863): typed *wild*. Fin clips from the same Helsinki group, named with the site codes of the wild collection (RUS-KRU, FIN-KEV, NOR-UGE, USA-HLA). NOR-UGE-20 is the same fish as sam_NOR-UGE-20 in that collection (KING 0.500). *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA7159511, SAMEA7159512, SAMEA7159516 (PRJEB39736): typed *wild*. Parents of the linkage-map crosses: the project says the map was built from crosses of wild-caught marine fish from Helsinki, and that the parental fish were whole-genome sequenced. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMD00197000 (PRJDB9073): typed *wild*. Collected from the Shiomi River, Akkeshi, Hokkaido, where it lives alongside P. sinensis (BioProject description). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA112785306 (PRJEB60682): typed *wild*. Sire of the TVA24 pedigree in the de novo mutation study: a lab-reared F1, bred by artificial fertilization from wild-caught parents seined at Tvärminne on the Baltic coast of Finland in 2018. Typed wild as the offspring of wild parents, as for other lab-bred F1s; the notes column records its source. *Evidence:* [doi:10.1093/molbev/msad192](https://doi.org/10.1093/molbev/msad192); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN32288783 (PRJNA913262): typed *wild*. One French fish from a genus-wide introgression study, which names this project; its fish were caught with hand seines or minnow traps at sites across the range. *Evidence:* [doi:10.1093/molbev/msad026](https://doi.org/10.1093/molbev/msad026); `sample_qc/bioprojects.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA112785307, SAMEA112785308, SAMEA112785315 (PRJEB60682): typed *captive breeding*. F2 offspring in the TVA24 pedigree of the de novo mutation study: bred in the laboratory from F1 parents, themselves the offspring of wild-caught Tvärminne fish, and preserved two days after hatching. The paper's three-generation pedigrees crossed F1s either within or between families; which kind TVA24 is is not stated. *Evidence:* [doi:10.1093/molbev/msad192](https://doi.org/10.1093/molbev/msad192); `sample_qc/biosamples.tsv`.
