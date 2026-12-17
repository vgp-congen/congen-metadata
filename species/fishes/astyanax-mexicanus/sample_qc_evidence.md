# astMex · *Astyanax mexicanus* — sample QC

149 samples in `sample_sheet.csv`; reference assembly AstMex3_surface.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **145** of 149 |
| Fail: pool-seq | 2 |
| Fail: duplicate | 2 |
| QC pass, *wild* | 123 |
| QC pass, *wild (possible)* | 8 |
| QC pass, *cross/hybrid* | 6 |
| QC pass, *lab strain/research colony (possible)* | 8 |
| Coordinates / place recorded | 0 / 133 |

## Pool-seq (2)

### PRJNA734455 (2)

- **Paper** (Curr Biol 2021, [PMID 34496222](https://pubmed.ncbi.nlm.nih.gov/34496222/), [PMC8578452](https://pmc.ncbi.nlm.nih.gov/articles/PMC8578452/)): A gDNA pool of 91 phenotypic males and one of 81 phenotypic females.
- **Note:** Both pools have het_f around 0.55, close to the species median (0.58).

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN18310658 | Pachon_cave_MPool | LibraryName = Astmex_MPoolSeq; SampleName = Pachon_cave_MPool | 26.3 | 0.55 |
| SAMN18310659 | Pachon_cave_FPool | LibraryName = Astmex_FPoolSeq; SampleName = Pachon_cave_FPool | 23.9 | 0.56 |

## Duplicates (2)

KING ≥ 0.49, or KING > 0.354 with name-match evidence or judged a duplicate on review (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN32912814 (Chica 1) | SAMN05589762 (Chica1_5) | 0.398 | duplicate on review; see the decision log |
| SAMN32912817 (Chica 4) | SAMN05589766 (Chica1_9) | 0.407 | duplicate on review; see the decision log |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 77 | PRJNA558458 | Fish from 8 surface and 18 cave populations across northeastern and central Mexico. The 2023 paper sampled them under Mexican government (SEMARNAT) collection permits, and its Supplementary Data 1 lists each sample with its sequencing centre; the 2022 Chica paper describes its Pachón and Los Sabinos fish in this project as netted in the wild in 2015. The 2023 phylogeography paper lists the Arroyo, Escondido, Gallinas, Jineo and Río Subterráneo fish (names ending POG) as its own samples. Each record gives the population in its ecotype field. The record spelling "Japlin" is taken to be the Jalpan surface population the paper names. | paper: Nature Communications 2023, [doi:10.1038/s41467-023-37909-8](https://doi.org/10.1038/s41467-023-37909-8), Supplementary Data 1; paper: iScience 2022, [doi:10.1016/j.isci.2022.103778](https://doi.org/10.1016/j.isci.2022.103778); paper: Molecular Ecology 2023, [doi:10.1111/mec.17128](https://doi.org/10.1111/mec.17128), Supplementary Tables S1–S2 |
| wild | 17 | PRJNA558458 | Mante and Peroles surface fish and Tigre and Vásquez cave fish whose ecotype field says only surface or cave; the sample name gives the population. Listed in the 2023 paper's sample table (sequenced at the University of Minnesota Genomics Center); see the project entry for how the fish were collected. | paper: Nature Communications 2023, [doi:10.1038/s41467-023-37909-8](https://doi.org/10.1038/s41467-023-37909-8), Supplementary Data 1 |
| wild | 15 | PRJNA260715 | Fin clips from wild fish: Pachón cave, Río Choy and a drainage ditch near Rascón (San Luis Potosí) sampled in spring 2013; Molino cave collected in 2005; Tinaja cave collected in 2002 and 2009; and one Texas surface fish from the Pecos drainage collected in 1994, a population also used in laboratory QTL studies. | paper: Molecular Ecology 2018, [doi:10.1111/mec.14877](https://doi.org/10.1111/mec.14877) |
| wild | 11 | PRJNA339312 | Adults netted in Chica cave during the 2015 dry season and kept in a laboratory in Mexico for eight months for behavioural assays before their fins were clipped. Each record gives the cave pool. | paper: iScience 2022, [doi:10.1016/j.isci.2022.103778](https://doi.org/10.1016/j.isci.2022.103778) |
| wild | 5 | PRJNA899818 | Five adult cave fish from Chica cave, each with a specimen voucher, sequenced by the Universidad Nacional Autónoma de México for a phylogeography of cave and surface populations. The paper's Table S2 lists Chica1–Chica5 as five separate fish sequenced for that study, and Table S1 counts five samples from Cueva de Chica. | BioSample; paper: Molecular Ecology 2023, [doi:10.1111/mec.17128](https://doi.org/10.1111/mec.17128), Supplementary Tables S1–S2 |
| wild (possible) | 8 | PRJNA558458 | Eight fish from Pachón, Tinaja, Molino and Arroyo caves whose names end in "Gross" (4) or "Boro" (4), apparently the cavefish laboratories of J. B. Gross and R. Borowsky that supplied them. The 2023 paper lists them as BGI-sequenced samples but does not say how they were obtained. Both laboratories keep cavefish colonies and have also collected fish in the field (the 2018 paper used Tinaja fish collected by R. Borowsky in 2002 and 2009), so wild-caught and lab-bred are both plausible. | BioSample; paper: Nature Communications 2023, [doi:10.1038/s41467-023-37909-8](https://doi.org/10.1038/s41467-023-37909-8), Supplementary Data 1; paper: Molecular Ecology 2018, [doi:10.1111/mec.14877](https://doi.org/10.1111/mec.14877) |
| cross/hybrid | 5 | PRJNA558458 | Five fish named as F1 offspring of laboratory crosses between surface fish and Molino, Pachón or Tinaja cavefish, submitted with the population-genomics project. They are not in the 2023 paper's sample table. | BioSample; paper: Nature Communications 2023, [doi:10.1038/s41467-023-37909-8](https://doi.org/10.1038/s41467-023-37909-8), Supplementary Data 1 |
| cross/hybrid | 1 | PRJNA89115 | Project title and description: a Rio Sabinas x Rio Valles surface-fish cross. | project |
| lab strain/research colony (possible) | 3 | PRJNA558458 | Three fish named as the F0 parents of those laboratory crosses: a Molino cave male, a Pachón cave male and a surface female. They are not in the 2023 paper's sample table, and the records do not say whether the parents were wild-caught or from laboratory stocks. | BioSample; paper: Nature Communications 2023, [doi:10.1038/s41467-023-37909-8](https://doi.org/10.1038/s41467-023-37909-8), Supplementary Data 1 |
| lab strain/research colony (possible) | 3 | PRJNA606808 | B-chromosome study; males with 0, 1 or 2 B chromosomes, provided by a university department in Botucatu, Brazil. Whether lab-bred or wild-caught is not recorded. | record + project |
| lab strain/research colony (possible) | 2 | PRJNA533584 | Pachón cavefish genome-assembly project; samples named "CF_a" and similar. The genome paper used a lab stock of this model organism; the records do not say where these fish came from. | project + record |
| unknown | 2 | PRJNA734455 | No project or record information on where the animals came from. | – |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA558458 | 110 | none (110) | sample-name site code + paper (17); ecotype field + project (85); none (8) | Mexico: Tigre cave (9); Mexico: Pachón cave (9); Mexico: Escondido cave (8); Mexico: Peroles (surface) (7); +17 more |
| PRJNA260715 | 15 | none (15) | description field + project (15) | Mexico: Tinaja cave (4); Mexico: Molino cave (3); Mexico: San Luis Potosí, near Rascón (3); Mexico: Río Choy (2); +2 more |
| PRJNA339312 | 11 | none (11) | ecotype field + project (11) | Mexico: Chica cave, pool 1 (8); Mexico: Chica cave, pool 5 (3) |
| PRJNA899818 | 5 | none (5) | project (5) | Mexico: Chica cave (5) |
| PRJNA606808 | 3 | none (3) | none (3) | – |
| PRJNA533584 | 2 | none (2) | none (2) | – |
| PRJNA734455 | 2 | none (2) | none (2) | – |
| PRJNA89115 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN03421322 | pass | low mapping rate (67%) |
| SAMN12478792 | pass | high missingness (f_miss 0.32) |
| SAMN12478793 | pass | high missingness (f_miss 0.27) |
| SAMN13339118 | pass | high missingness (f_miss 0.29) |
| SAMN13339119 | pass | high missingness (f_miss 0.32) |
| SAMN13339120 | pass | high missingness (f_miss 0.33) |
| SAMN13339121 | pass | high missingness (f_miss 0.29) |
| SAMN13911671 | pass | missingness high for its depth (f_miss 0.26 at 34.2×) |
| SAMN13911672 | pass | high missingness (f_miss 0.24) |
| SAMN13911673 | pass | high missingness (f_miss 0.25) |
| SAMN13911674 | pass | high missingness (f_miss 0.27) |
| SAMN13911675 | pass | high missingness (f_miss 0.26) |
| SAMN13911677 | pass | high missingness (f_miss 0.27) |
| SAMN13911679 | pass | high missingness (f_miss 0.28) |
| SAMN13911681 | pass | high missingness (f_miss 0.26) |
| SAMN13911682 | pass | high missingness (f_miss 0.24) |
| SAMN13911687 | pass | high missingness (f_miss 0.25) |
| SAMN13911689 | pass | high missingness (f_miss 0.27) |
| SAMN13911691 | pass | high missingness (f_miss 0.25) |
| SAMN13911694 | pass | high missingness (f_miss 0.26) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-15 (review tool 0.2.0a1); reviewer 2 finished 2026-11-23 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `146b935`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · duplicates** · *decided by: human* · Two Chica cave pairs are duplicates despite their different names and projects: Chica1_5 and Chica 1 (SAMN05589762, SAMN32912814; KING 0.398) and Chica1_9 and Chica 4 (SAMN05589766, SAMN32912817; KING 0.407). In each pair one sample is from the 2015 University of Minnesota Chica collection (PRJNA339312) and the other is a UNAM voucher (PRJNA899818). Every other pair among the 16 Chica fish is at most 0.058, and the next-highest pair of passing samples in the species is a pair of laboratory F1 full siblings at 0.321. The deeper sample of each pair passes. *Evidence:* `sample_qc/genomeark/plink.king`; `sample_qc/genomeark/individuals.idepth`; `sample_qc/biosamples.tsv` (name, specimen voucher).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 77 samples (PRJNA558458): typed *wild*. Fish from 8 surface and 18 cave populations across northeastern and central Mexico. The 2023 paper sampled them under Mexican government (SEMARNAT) collection permits, and its Supplementary Data 1 lists each sample with its sequencing centre; the 2022 Chica paper describes its Pachón and Los Sabinos fish in this project as netted in the wild in 2015. The 2023 phylogeography paper lists the Arroyo, Escondido, Gallinas, Jineo and Río Subterráneo fish (names ending POG) as its own samples. Each record gives the population in its ecotype field. The record spelling "Japlin" is taken to be the Jalpan surface population the paper names. *Evidence:* [doi:10.1038/s41467-023-37909-8](https://doi.org/10.1038/s41467-023-37909-8).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 17 samples (PRJNA558458): typed *wild*. Mante and Peroles surface fish and Tigre and Vásquez cave fish whose ecotype field says only surface or cave; the sample name gives the population. Listed in the 2023 paper's sample table (sequenced at the University of Minnesota Genomics Center); see the project entry for how the fish were collected. *Evidence:* [doi:10.1038/s41467-023-37909-8](https://doi.org/10.1038/s41467-023-37909-8).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 15 samples (PRJNA260715): typed *wild*. Fin clips from wild fish: Pachón cave, Río Choy and a drainage ditch near Rascón (San Luis Potosí) sampled in spring 2013; Molino cave collected in 2005; Tinaja cave collected in 2002 and 2009; and one Texas surface fish from the Pecos drainage collected in 1994, a population also used in laboratory QTL studies. *Evidence:* [doi:10.1111/mec.14877](https://doi.org/10.1111/mec.14877).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 11 samples (PRJNA339312): typed *wild*. Adults netted in Chica cave during the 2015 dry season and kept in a laboratory in Mexico for eight months for behavioural assays before their fins were clipped. Each record gives the cave pool. *Evidence:* [doi:10.1016/j.isci.2022.103778](https://doi.org/10.1016/j.isci.2022.103778).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJNA899818): typed *wild*. Five adult cave fish from Chica cave, each with a specimen voucher, sequenced by the Universidad Nacional Autónoma de México for a phylogeography of cave and surface populations. The paper's Table S2 lists Chica1–Chica5 as five separate fish sequenced for that study, and Table S1 counts five samples from Cueva de Chica. *Evidence:* [doi:10.1111/mec.17128](https://doi.org/10.1111/mec.17128); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 8 samples (PRJNA558458): typed *wild (possible)*. Eight fish from Pachón, Tinaja, Molino and Arroyo caves whose names end in "Gross" (4) or "Boro" (4), apparently the cavefish laboratories of J. B. Gross and R. Borowsky that supplied them. The 2023 paper lists them as BGI-sequenced samples but does not say how they were obtained. Both laboratories keep cavefish colonies and have also collected fish in the field (the 2018 paper used Tinaja fish collected by R. Borowsky in 2002 and 2009), so wild-caught and lab-bred are both plausible. *Evidence:* [doi:10.1038/s41467-023-37909-8](https://doi.org/10.1038/s41467-023-37909-8); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJNA558458): typed *cross/hybrid*. Five fish named as F1 offspring of laboratory crosses between surface fish and Molino, Pachón or Tinaja cavefish, submitted with the population-genomics project. They are not in the 2023 paper's sample table. *Evidence:* [doi:10.1038/s41467-023-37909-8](https://doi.org/10.1038/s41467-023-37909-8); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN08200084 (PRJNA89115): typed *cross/hybrid*. Project title and description: a Rio Sabinas x Rio Valles surface-fish cross. *Evidence:* `sample_qc/bioprojects.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN13339077, SAMN13339078, SAMN13339079 (PRJNA558458): typed *lab strain/research colony (possible)*. Three fish named as the F0 parents of those laboratory crosses: a Molino cave male, a Pachón cave male and a surface female. They are not in the 2023 paper's sample table, and the records do not say whether the parents were wild-caught or from laboratory stocks. *Evidence:* [doi:10.1038/s41467-023-37909-8](https://doi.org/10.1038/s41467-023-37909-8); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN14118023, SAMN14118360, SAMN14118361 (PRJNA606808): typed *lab strain/research colony (possible)*. B-chromosome study; males with 0, 1 or 2 B chromosomes, provided by a university department in Botucatu, Brazil. Whether lab-bred or wild-caught is not recorded. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN01780245, SAMN01780250 (PRJNA533584): typed *lab strain/research colony (possible)*. Pachón cavefish genome-assembly project; samples named "CF_a" and similar. The genome paper used a lab stock of this model organism; the records do not say where these fish came from. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN18310658, SAMN18310659 (PRJNA734455): typed *unknown*. Nothing in the records, project or papers says where these animals came from.
