# cerEla · *Cervus elaphus* — sample QC

94 samples in `sample_sheet.csv`; reference assembly mCerEla1.hap1.2.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **91** of 94 |
| Fail: QC problem | 3 |
| QC pass, *wild* | 86 |
| QC pass, *captive, origin unknown* | 2 |
| QC pass, *hatchery/farmed stock* | 1 |
| QC pass, *other species* | 2 |
| Coordinates / place recorded | 91 / 94 |

## QC problems (3)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMEA7523615 | 5fa2ad117b78180001145505 | missingness high for its depth (f_miss 0.26 at 18.1×) | 1 of 2 | 18.1 | 0.255 | 99.6 |
| SAMN44812728 | Serbia1 | low depth (4.6×) | 2 of 2 | 4.6 | 0.165 | 49.7 |
| SAMN44812729 | Serbia2 | high missingness (f_miss 0.26), low proper-pair rate (70%), PCA outlier | 1 of 2 | 6.0 | 0.258 | 87.3 |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`mCerEla1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMEA7523615 | fail | tolid: mCerEla1 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 88 | PRJNA1187868 | Range-wide red deer resequencing, from Iberia and the British Isles to Iran. The 2025 paper says 139 of its 142 sequenced red deer were free-ranging and 3 were zoo animals; the two zoo animals in this set are typed separately, and Table S1 links no other sample here to a zoo, farm or enclosure. No animals were killed for the study. Table S1 gives each sample's locality and coordinates. | BioProject; paper: Molecular Biology and Evolution 2025, [doi:10.1093/molbev/msaf031](https://doi.org/10.1093/molbev/msaf031), Methods and Table S1 |
| captive, origin unknown | 2 | PRJNA1187868 | Barbary deer (C. e. barbarus), NorthAfrica2 and NorthAfrica3: the 2025 paper says hair samples of female Barbary deer were obtained from Tierpark Berlin, and Table S1 lists both as zoo animals from Tierpark Berlin. Neither says where they were born. | paper: Molecular Biology and Evolution 2025, [doi:10.1093/molbev/msaf031](https://doi.org/10.1093/molbev/msaf031), Methods and Table S1 |
| hatchery/farmed stock | 1 | PRJEB45134 | mCerEla1 ("Thistle"), the Darwin Tree of Life reference hind: blood from an adult female at Reediehill Deer Farm, Fife, Scotland, collected in 2020. | BioSample |
| hatchery/farmed stock | 1 | PRJNA324173 | The stag behind the CerEla1.0 genome (Cervus elaphus hippelaphus, Hungary). The paper's methods say its blood was taken at age 7, from a living stag at the Deer Farm of the Game Management and Landscape Center of Kaposvár University, Bőszénfa, Hungary; a capital stag with exceptionally strong antlers. | BioSample; paper: Molecular Genetics and Genomics 2018, [doi:10.1007/s00438-017-1412-3](https://doi.org/10.1007/s00438-017-1412-3), Methods |
| other species | 2 | PRJNA1187868 | Sika deer (Cervus nippon), Sika1 and Sika2: the project says two sika deer were added as an outgroup, though their records give the organism as Cervus elaphus. The 2025 paper says they are Scottish sika deer, chosen as genetically pure using an earlier study of sika and red deer interbreeding in Kintyre; Table S1 places them at Achany (North Highlands) and Kintyre (Argyll). | BioProject; paper: Molecular Biology and Evolution 2025, [doi:10.1093/molbev/msaf031](https://doi.org/10.1093/molbev/msaf031), Table S1 |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1187868 | 92 | paper (decision log) (90); none (2) | paper (decision log) (92) | Spain: Cáceres (6); Spain: Córdoba (5); Italy: Mesola (4); France: La Petite-Pierre (3); +57 more |
| PRJEB45134 | 1 | geographic location (latitude/longitude) (1) | geographic location (country, region) (1) | United Kingdom: Scotland / Fife / Reediehill Deer Farm (1) |
| PRJNA324173 | 1 | none (1) | paper (decision log) (1) | Hungary: Bőszénfa (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA7523615 | fail | high missingness (f_miss 0.26) |
| SAMN44812755 | pass | low mapping rate (72%) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-09 (review tool 0.2.0a1); reviewer 2 finished 2026-12-10 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `bb9b34c`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · The 92 range-wide resequencing records (PRJNA1187868) give no location. Places and coordinates are taken from Table S1 of the 2025 paper, matched by sample name (NorwayCE1-3 and RumaniaCE1 are its Norway1-3 and Rumania1, matched by name and sex). Place text follows Table S1, with underscores and population codes removed and the country added. Table S1 itself marks the names PolandWest1-3 (Knyszyn and Bialowieza forests, eastern Poland) and PolandEast1-2 (Bieszczady Mountains, south-east Poland) as mislabelled; the places here follow the table. Table S1 prints Iran2's longitude as 5467; it is entered as 54.67, the value given for Iran1 at the same site. The two Barbary deer from Tierpark Berlin get the zoo as their place and no coordinates: Table S1 gives them 36.77, 8.7, a point in North Africa that the paper does not explain. The CerEla1.0 stag (SAMN05196248) has no location field; its place is taken from the biomaterial provider's address in its record, at Bőszénfa, Hungary. *Evidence:* de Jong et al. 2025, Molecular Biology and Evolution, [doi:10.1093/molbev/msaf031](https://doi.org/10.1093/molbev/msaf031), supplementary Table S1.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 88 samples (PRJNA1187868): typed *wild*. Range-wide red deer resequencing, from Iberia and the British Isles to Iran. The 2025 paper says 139 of its 142 sequenced red deer were free-ranging and 3 were zoo animals; the two zoo animals in this set are typed separately, and Table S1 links no other sample here to a zoo, farm or enclosure. No animals were killed for the study. Table S1 gives each sample's locality and coordinates. *Evidence:* [doi:10.1093/molbev/msaf031](https://doi.org/10.1093/molbev/msaf031); `sample_qc/bioprojects.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN44812688, SAMN44812689 (PRJNA1187868): typed *captive, origin unknown*. Barbary deer (C. e. barbarus), NorthAfrica2 and NorthAfrica3: the 2025 paper says hair samples of female Barbary deer were obtained from Tierpark Berlin, and Table S1 lists both as zoo animals from Tierpark Berlin. Neither says where they were born. *Evidence:* [doi:10.1093/molbev/msaf031](https://doi.org/10.1093/molbev/msaf031).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA7523615 (PRJEB45134): typed *hatchery/farmed stock*. mCerEla1 ("Thistle"), the Darwin Tree of Life reference hind: blood from an adult female at Reediehill Deer Farm, Fife, Scotland, collected in 2020. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: human* · SAMN05196248 (PRJNA324173): typed *hatchery/farmed stock*. The stag behind the CerEla1.0 genome (Cervus elaphus hippelaphus, Hungary). The paper's methods say its blood was taken at age 7, from a living stag at the Deer Farm of the Game Management and Landscape Center of Kaposvár University, Bőszénfa, Hungary; a capital stag with exceptionally strong antlers. *Evidence:* [doi:10.1007/s00438-017-1412-3](https://doi.org/10.1007/s00438-017-1412-3); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN44812730, SAMN44812731 (PRJNA1187868): typed *other species*. Sika deer (Cervus nippon), Sika1 and Sika2: the project says two sika deer were added as an outgroup, though their records give the organism as Cervus elaphus. The 2025 paper says they are Scottish sika deer, chosen as genetically pure using an earlier study of sika and red deer interbreeding in Kintyre; Table S1 places them at Achany (North Highlands) and Kintyre (Argyll). *Evidence:* [doi:10.1093/molbev/msaf031](https://doi.org/10.1093/molbev/msaf031); `sample_qc/bioprojects.tsv`.
