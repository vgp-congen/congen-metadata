# gruAme · *Grus americana* — sample QC

57 samples in `sample_sheet.csv`; reference assembly bGruAme1.mat.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **55** of 57 |
| Fail: duplicate | 2 |
| QC pass, *wild* | 40 |
| QC pass, *wild (possible)* | 1 |
| QC pass, *captive breeding* | 13 |
| QC pass, *captive breeding (possible)* | 1 |
| Coordinates / place recorded | 20 / 57 |

## Duplicates (2)

KING ≥ 0.49, or KING > 0.354 with name-match evidence or judged a duplicate on review (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMEA116096727 (EB7_S118) | SAMEA116096695 (EB13_S86) | 0.387 | duplicate on review; see the decision log |
| SAMEA116096710 (EB28_S100) | SAMN32775745 (bGruAme3) | 0.410 | duplicate on review; see the decision log |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN32775697 | bGruAme1 | bGruAme1_10X_1 | pass |

### Genome samples (4)

Records that carry the reference individual's ToLID (`bGruAme1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN12253918 | pass | review: called the reference-genome individual |
| SAMN32775697 | pass | library_id: bGruAme1_10X_1; SampleName: Animal sample from Grus americana (whooping crane…; and 4 more |
| SAMN32775744 | pass | SampleName: Maternal sample from Grus americana (whooping cra…; BioSample text: …Denmark, for a trio-based high-quality reference genome of both maternal and paternal; and 1 more |
| SAMN32775745 | pass | SampleName: Paternal sample from Grus americana (whooping cra…; BioSample text: …Denmark, for a trio-based high-quality reference genome of both maternal and paternal; and 1 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 19 | PRJEB80530 | Blood on FTA cards from 19 birds of the Aransas-Wood Buffalo population (2009-2020), sampled at Aransas National Wildlife Refuge (Texas) and Wood Buffalo National Park (Canada). Per the paper, this is the only remnant wild population, which has grown without captive supplementation. | BioSample; paper: Molecular Ecology 2025, [doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088) |
| wild | 16 | PRJEB80530 | Toe-pads of museum specimens from the University of Kansas and the Harvard Museum of Comparative Zoology, collected 1867-1893, before the 20th-century bottleneck. (Four MCZ records give 1700 as the collection date.) | BioSample; paper: Molecular Ecology 2025, [doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088) |
| wild | 6 | PRJEB80530 | Six founders of the International Crane Foundation (ICF) captive flock (EB25, EB28, EB30, EB31, EB32, EB35; studbook 1031, 1138, 1041, 1180, 1189, 1322), born 1968-1994 and sampled at ICF in 2007-2008 and 2019. Table S2 of the 2025 genomic-erosion paper classes them as wild-born founders whose parents were at Wood Buffalo National Park; per the paper, they hatched in captivity from eggs collected from the wild Aransas-Wood Buffalo population. Offspring of wild parents are typed wild. | BioSample; paper: Molecular Ecology 2025, [doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088) (Table S2) |
| wild | 1 | PRJNA1219300 | bGruAme3 ("Woody"), the father of bGruAme1: the same bird as EB28 (studbook 1138), a founder born in 1985 whose parents were at Wood Buffalo National Park. Both records give 1985 as the birth year and 2019-12-03 as the sampling date at ICF. Its record gives ICF as birth location and Wood Buffalo National Park as location. | BioSample; paper: Molecular Ecology 2025, [doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088) (Table S2) |
| wild (possible) | 1 | PRJNA1219299 | bGruAme2 ("Achilles"), the mother of bGruAme1, born in 1996. Her record follows the founders' pattern: ICF as birth location and Wood Buffalo National Park, with coordinates, as location, like Woody's. She is not in the paper, and nothing states she hatched from a wild egg. | BioSample |
| captive breeding | 12 | PRJEB80530 | Twelve captive-born birds of the ICF flock, per Table S2 of the 2025 genomic-erosion paper: six first- or second-generation descendants of the founders (born 1982-1992, parents at Patuxent or ICF) and six born in 2018-2019 after three or more captive generations. Four of the six late birds (EB38-EB41) hatched at ICF from eggs of the reintroduced Eastern Migratory Population at Necedah NWR, Wisconsin. | BioSample; paper: Molecular Ecology 2025, [doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088) (Table S2) |
| captive breeding | 1 | PRJNA1008089 | The VGP reference bird bGruAme1 ("Catchfly"), a male born on 16 May 2012 at the International Crane Foundation, Wisconsin, and sampled there in 2019; the offspring of the trio below. The paper describes it as captive-born. | BioSample; paper: Molecular Ecology 2025, [doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088) |
| captive breeding (possible) | 1 | PRJNA545868 | B10K museum specimen (LSUMZ B49100), a female collected on 2002-03-26 in central Florida (28.27 N, 81.96 W). Per the paper, the only remnant wild population winters on the Texas Gulf Coast, and captive breeding has supplied four reintroductions. A bird in Florida is therefore probably from a reintroduced, captive-reared population; the record does not say. | BioSample; paper: Molecular Ecology 2025, [doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088) |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB80530 | 53 | none (37); paper (decision log) (16) | paper (decision log) (53) | USA: Wisconsin, Baraboo, International Crane Foundation (18); USA: Texas, Aransas National Wildlife Refuge (15); USA: South Dakota, Ipswich (5); Canada: Northwest Territories, Wood Buffalo National Park, Klewi basin (2); +10 more |
| PRJNA545868 | 1 | lat_lon (1) | geo_loc_name (1) | USA (1) |
| PRJNA1008089 | 1 | lat_lon (1) | geo_loc_name (1) | USA: Baraboo, Wisconsin (1) |
| PRJNA1219299 | 1 | lat_lon (1) | geo_loc_name (1) | Canada: Wood Buffalo National Park, Alberta (1) |
| PRJNA1219300 | 1 | lat_lon (1) | geo_loc_name (1) | Canada: Wood Buffalo National Park, Alberta (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMEA116096730 | pass | excess heterozygosity (het_f -2.34) |
| SAMEA116096731 | pass | excess heterozygosity (het_f -2.18) |
| SAMEA116096732 | pass | excess heterozygosity (het_f -1.82) |
| SAMEA116096733 | pass | excess heterozygosity (het_f -1.06); low depth (9.0×) |
| SAMEA116096734 | pass | excess heterozygosity (het_f -1.10) |
| SAMEA116096735 | pass | excess heterozygosity (het_f -1.37) |
| SAMEA116096736 | pass | excess heterozygosity (het_f -0.69) |
| SAMEA116096737 | pass | excess heterozygosity (het_f -0.91) |
| SAMEA116096738 | pass | excess heterozygosity (het_f -0.92) |
| SAMEA116096739 | pass | excess heterozygosity (het_f -0.79) |
| SAMEA116096740 | pass | excess heterozygosity (het_f -1.23) |
| SAMEA116096741 | pass | excess heterozygosity (het_f -0.40) |
| SAMEA116096742 | pass | excess heterozygosity (het_f -0.62); low depth (6.9×) |
| SAMEA116096743 | pass | excess heterozygosity (het_f -1.01); low depth (9.2×) |
| SAMEA116096744 | pass | excess heterozygosity (het_f -0.97) |
| SAMEA116096745 | pass | excess heterozygosity (het_f -3.10); low depth (8.4×) |
| SAMN12253918 | pass | low proper-pair rate (90%) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-11). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-11 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `0f009e0`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · duplicates** · *decided by: human* · EB28 (SAMEA116096710) and bGruAme3 "Woody" (SAMN32775745; KING 0.410) are the same bird. Table S2 of the 2025 genomic-erosion paper lists EB28 as studbook 1138, a founder born in 1985 and sampled at ICF on 2019-12-03; Woody's record gives the same birth year and sampling date. EB28's kinship with Woody's son bGruAme1 (0.224) and mate bGruAme2 (-0.016) matches Woody's own (0.224, -0.021). The deeper sample passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/biosamples.tsv` (birth_date, collection_date); paper Table S2 ([doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088)).
- **2026-12-17 · duplicates** · *decided by: human* · EB13 (SAMEA116096695) and EB7 (SAMEA116096727; KING 0.387) are duplicates. Their kinship is close to the confirmed EB28/bGruAme3 pair (0.410), and no other modern pair lies between 0.26 and 0.354. Table S2 of the paper gives them different band IDs (7C, 8F) and sampling dates at Aransas NWR (2018-01-10, 2020-02-14). The paper's own kinship table (Table S5) does not agree with this KING matrix for any pair, so it was not used. The deeper sample passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/qc_report.tsv`; paper Tables S2 and S5 ([doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088)).
- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · Places for the 53 PRJEB80530 birds, whose records give only USA, are taken from Table S2 of the 2025 genomic-erosion paper: the sampling locality of the 19 wild birds (Aransas NWR, or a named basin of Wood Buffalo National Park for the 4 sampled there), the International Crane Foundation for the 18 captive-flock birds, and the georeferenced coordinates and state for the 16 museum specimens. *Evidence:* Paper Table S2 (Locality, Locations of Parents, Latitude, Longitud, stateProvince) ([doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088)); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 19 samples (PRJEB80530): typed *wild*. Blood on FTA cards from 19 birds of the Aransas-Wood Buffalo population (2009-2020), sampled at Aransas National Wildlife Refuge (Texas) and Wood Buffalo National Park (Canada). Per the paper, this is the only remnant wild population, which has grown without captive supplementation. *Evidence:* [doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 16 samples (PRJEB80530): typed *wild*. Toe-pads of museum specimens from the University of Kansas and the Harvard Museum of Comparative Zoology, collected 1867-1893, before the 20th-century bottleneck. (Four MCZ records give 1700 as the collection date.). *Evidence:* [doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: human* · 6 samples (PRJEB80530): typed *wild*. Six founders of the International Crane Foundation (ICF) captive flock (EB25, EB28, EB30, EB31, EB32, EB35; studbook 1031, 1138, 1041, 1180, 1189, 1322), born 1968-1994 and sampled at ICF in 2007-2008 and 2019. Table S2 of the 2025 genomic-erosion paper classes them as wild-born founders whose parents were at Wood Buffalo National Park; per the paper, they hatched in captivity from eggs collected from the wild Aransas-Wood Buffalo population. Offspring of wild parents are typed wild. *Evidence:* [doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: human* · SAMN32775745 (PRJNA1219300): typed *wild*. bGruAme3 ("Woody"), the father of bGruAme1: the same bird as EB28 (studbook 1138), a founder born in 1985 whose parents were at Wood Buffalo National Park. Both records give 1985 as the birth year and 2019-12-03 as the sampling date at ICF. Its record gives ICF as birth location and Wood Buffalo National Park as location. *Evidence:* [doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: human* · SAMN32775744 (PRJNA1219299): typed *wild (possible)*. bGruAme2 ("Achilles"), the mother of bGruAme1, born in 1996. Her record follows the founders' pattern: ICF as birth location and Wood Buffalo National Park, with coordinates, as location, like Woody's. She is not in the paper, and nothing states she hatched from a wild egg. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 12 samples (PRJEB80530): typed *captive breeding*. Twelve captive-born birds of the ICF flock, per Table S2 of the 2025 genomic-erosion paper: six first- or second-generation descendants of the founders (born 1982-1992, parents at Patuxent or ICF) and six born in 2018-2019 after three or more captive generations. Four of the six late birds (EB38-EB41) hatched at ICF from eggs of the reintroduced Eastern Migratory Population at Necedah NWR, Wisconsin. *Evidence:* [doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN32775697 (PRJNA1008089): typed *captive breeding*. The VGP reference bird bGruAme1 ("Catchfly"), a male born on 16 May 2012 at the International Crane Foundation, Wisconsin, and sampled there in 2019; the offspring of the trio below. The paper describes it as captive-born. *Evidence:* [doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12253918 (PRJNA545868): typed *captive breeding (possible)*. B10K museum specimen (LSUMZ B49100), a female collected on 2002-03-26 in central Florida (28.27 N, 81.96 W). Per the paper, the only remnant wild population winters on the Texas Gulf Coast, and captive breeding has supplied four reintroductions. A bird in Florida is therefore probably from a reintroduced, captive-reared population; the record does not say. *Evidence:* [doi:10.1111/mec.70088](https://doi.org/10.1111/mec.70088); `sample_qc/biosamples.tsv`.
