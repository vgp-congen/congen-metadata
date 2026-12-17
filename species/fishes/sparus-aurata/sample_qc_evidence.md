# spaAur · *Sparus aurata* — sample QC

75 samples in `sample_sheet.csv`; reference assembly fSpaAur1.2.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **7** of 75 |
| Fail: pool-seq | 53 |
| Fail: duplicate | 15 |
| QC pass, *wild (possible)* | 4 |
| QC pass, *hatchery/farmed stock* | 2 |
| QC pass, *unknown* | 1 |
| Coordinates / place recorded | 0 / 71 |

## Pool-seq (53)

### PRJEB33627 (3)

- **BioProject:** Three equal-amount DNA pools, from 30 normal, 30 lack-of-operculum and 21 non-pigmented fish.
- **Note:** A 2023 *Genes* paper (PMC10137967) turns up when searching for this accession, but the pools its methods describe are five other hatchery pools.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMEA6240348 | pool A1 | Submitter Id = pool A1; [comment] = Based of DNA pooling of 21 samples | 40.1 | -0.52 |
| SAMEA6240470 | Pool B1 | Submitter Id = Pool B1; [comment] = DNA-pool based seq of 30 samples | 43.9 | -0.60 |
| SAMEA8065503 | Disop1 | [comment] = DNA Equimolar pool of 30 individuals with lack of operculum | 41.3 | -0.60 |

### PRJEB40423 (50)

- **BioProject:** Population pools made by combining the DNA of 25 fish; most populations were pooled twice as technical replicates.
- **Paper** (Genomics 2021, MedFish SNP-array paper, [PMID 33933591](https://pubmed.ncbi.nlm.nih.gov/33933591/), [PMC8276775](https://pmc.ncbi.nlm.nih.gov/articles/PMC8276775/)): Fin clips from 11–30 fish per population; DNA combined in equal amounts into pools of 11–25 fish; most populations pooled twice.
- **Note:** The technical-replicate pools are why pairs of these samples look like KING duplicates.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMEA7325142 | Sbr_farm_1_pool1 | Submitter Id = Sbr_farm_1_pool1; [comment] = DNA pool of 25 individuals | 66.8 | -0.63 |
| SAMEA7325143 | Sbr_farm_1_pool2 | Submitter Id = Sbr_farm_1_pool2; [comment] = DNA pool of 25 individuals | 66.8 | -0.62 |
| SAMEA7325144 | Sbr_farm_2_pool1 | Submitter Id = Sbr_farm_2_pool1; [comment] = DNA pool of 25 individuals | 62.4 | -0.63 |
| SAMEA7325145 | Sbr_farm_2_pool2 | Submitter Id = Sbr_farm_2_pool2; [comment] = DNA pool of 25 individuals | 61.3 | -0.60 |
| SAMEA7325146 | Sbr_farm_3_pool1 | Submitter Id = Sbr_farm_3_pool1; [comment] = DNA pool of 25 individuals | 61.8 | -0.62 |
| SAMEA7325147 | Sbr_farm_3_pool2 | Submitter Id = Sbr_farm_3_pool2; [comment] = DNA pool of 25 individuals | 64.6 | -0.63 |
| SAMEA7325149 | Sbr_farm_4_pool2 | Submitter Id = Sbr_farm_4_pool2; [comment] = DNA pool of 25 individuals | 62.5 | -0.61 |
| SAMEA7325150 | Sbr_farm_5_pool1 | Submitter Id = Sbr_farm_5_pool1; [comment] = DNA pool of 25 individuals | 68.2 | -0.64 |
| SAMEA7325151 | Sbr_farm_5_pool2 | Submitter Id = Sbr_farm_5_pool2; [comment] = DNA pool of 25 individuals | 62.2 | -0.63 |
| SAMEA7325152 | Sbr_farm_6_pool1 | Submitter Id = Sbr_farm_6_pool1; [comment] = DNA pool of 14 individuals | 64.0 | -0.63 |
| SAMEA7325153 | Sbr_farm_7_pool1 | Submitter Id = Sbr_farm_7_pool1; [comment] = DNA pool of 13 individuals | 58.9 | -0.65 |
| SAMEA7325154 | Sbr_farm_8_pool1 | Submitter Id = Sbr_farm_8_pool1; [comment] = DNA pool of 25 individuals | 60.0 | -0.64 |
| SAMEA7325155 | Sbr_farm_8_pool2 | Submitter Id = Sbr_farm_8_pool2; [comment] = DNA pool of 25 individuals | 64.7 | -0.64 |
| SAMEA7325156 | Sbr_farm_9_pool1 | Submitter Id = Sbr_farm_9_pool1; [comment] = DNA pool of 25 individuals | 61.6 | -0.61 |
| SAMEA7325157 | Sbr_farm_9_pool2 | Submitter Id = Sbr_farm_9_pool2; [comment] = DNA pool of 25 individuals | 63.0 | -0.60 |
| SAMEA7325158 | Sbr_farm_10_pool1 | Submitter Id = Sbr_farm_10_pool1; [comment] = DNA pool of 25 individuals | 67.2 | -0.61 |
| SAMEA7325159 | Sbr_farm_10_pool2 | Submitter Id = Sbr_farm_10_pool2; [comment] = DNA pool of 25 individuals | 71.3 | -0.61 |
| SAMEA7325160 | Sbr_farm_11_pool1 | Submitter Id = Sbr_farm_11_pool1; [comment] = DNA pool of 25 individuals | 67.5 | -0.57 |
| SAMEA7325161 | Sbr_farm_11_pool2 | Submitter Id = Sbr_farm_11_pool2; [comment] = DNA pool of 25 individuals | 72.0 | -0.58 |
| SAMEA7325162 | Sbr_farm_12_pool1 | Submitter Id = Sbr_farm_12_pool1; [comment] = DNA pool of 15 individuals | 78.3 | -0.83 |
| SAMEA7325180 | Sbr_wild_1_pool1 | Submitter Id = Sbr_wild_1_pool1; [comment] = DNA pool of 25 individuals | 62.9 | -0.62 |
| SAMEA7325181 | Sbr_wild_1_pool2 | Submitter Id = Sbr_wild_1_pool2; [comment] = DNA pool of 25 individuals | 59.7 | -0.59 |
| SAMEA7325182 | Sbr_wild_2_pool1 | Submitter Id = Sbr_wild_2_pool1; [comment] = DNA pool of 25 individuals | 60.2 | -0.65 |
| SAMEA7325183 | Sbr_wild_2_pool2 | Submitter Id = Sbr_wild_2_pool2; [comment] = DNA pool of 25 individuals | 86.1 | -0.66 |
| SAMEA7325184 | Sbr_wild_3_pool1 | Submitter Id = Sbr_wild_3_pool1; [comment] = DNA pool of 25 individuals | 83.2 | -0.67 |
| SAMEA7325185 | Sbr_wild_3_pool2 | Submitter Id = Sbr_wild_3_pool2; [comment] = DNA pool of 25 individuals | 66.1 | -0.65 |
| SAMEA7325186 | Sbr_wild_4_pool1 | Submitter Id = Sbr_wild_4_pool1; [comment] = DNA pool of 25 individuals | 59.7 | -0.65 |
| SAMEA7325187 | Sbr_wild_4_pool2 | Submitter Id = Sbr_wild_4_pool2; [comment] = DNA pool of 25 individuals | 64.5 | -0.64 |
| SAMEA7325188 | Sbr_wild_5_pool1 | Submitter Id = Sbr_wild_5_pool1; [comment] = DNA pool of 25 individuals | 57.4 | -0.65 |
| SAMEA7325189 | Sbr_wild_5_pool2 | Submitter Id = Sbr_wild_5_pool2; [comment] = DNA pool of 25 individuals | 76.3 | -0.65 |
| SAMEA7325190 | Sbr_wild_6_pool1 | Submitter Id = Sbr_wild_6_pool1; [comment] = DNA pool of 25 individuals | 54.4 | -1.42 |
| SAMEA7325191 | Sbr_wild_6_pool2 | Submitter Id = Sbr_wild_6_pool2; [comment] = DNA pool of 25 individuals | 52.7 | -1.42 |
| SAMEA7325192 | Sbr_wild_7_pool1 | Submitter Id = Sbr_wild_7_pool1; [comment] = DNA pool of 25 individuals | 67.5 | -0.66 |
| SAMEA7325193 | Sbr_wild_7_pool2 | Submitter Id = Sbr_wild_7_pool2; [comment] = DNA pool of 25 individuals | 55.7 | -0.64 |
| SAMEA7325194 | Sbr_wild_8_pool1 | Submitter Id = Sbr_wild_8_pool1; [comment] = DNA pool of 25 individuals | 62.0 | -0.64 |
| SAMEA7325195 | Sbr_wild_8_pool2 | Submitter Id = Sbr_wild_8_pool2; [comment] = DNA pool of 25 individuals | 62.7 | -0.64 |
| SAMEA7325196 | Sbr_wild_9_pool1 | Submitter Id = Sbr_wild_9_pool1; [comment] = DNA pool of 25 individuals | 66.7 | -0.64 |
| SAMEA7325197 | Sbr_wild_9_pool2 | Submitter Id = Sbr_wild_9_pool2; [comment] = DNA pool of 25 individuals | 74.8 | -0.65 |
| SAMEA7325198 | Sbr_wild_10_pool1 | Submitter Id = Sbr_wild_10_pool1; [comment] = DNA pool of 25 individuals | 58.7 | -0.65 |
| SAMEA7325199 | Sbr_wild_10_pool2 | Submitter Id = Sbr_wild_10_pool2; [comment] = DNA pool of 25 individuals | 66.2 | -0.65 |
| SAMEA7325200 | Sbr_wild_11_pool1 | Submitter Id = Sbr_wild_11_pool1; [comment] = DNA pool of 25 individuals | 54.8 | -0.64 |
| SAMEA7325201 | Sbr_wild_11_pool2 | Submitter Id = Sbr_wild_11_pool2; [comment] = DNA pool of 25 individuals | 50.0 | -0.63 |
| SAMEA7325202 | Sbr_wild_12_pool1 | Submitter Id = Sbr_wild_12_pool1; [comment] = DNA pool of 25 individuals | 55.9 | -0.65 |
| SAMEA7325203 | Sbr_wild_12_pool2 | Submitter Id = Sbr_wild_12_pool2; [comment] = DNA pool of 25 individuals | 62.7 | -0.65 |
| SAMEA7325204 | Sbr_wild_13_pool1 | Submitter Id = Sbr_wild_13_pool1; [comment] = DNA pool of 25 individuals | 64.2 | -0.65 |
| SAMEA7325205 | Sbr_wild_13_pool2 | Submitter Id = Sbr_wild_13_pool2; [comment] = DNA pool of 25 individuals | 64.5 | -0.65 |
| SAMEA7325206 | Sbr_wild_14_pool1 | Submitter Id = Sbr_wild_14_pool1; [comment] = DNA pool of 25 individuals | 57.1 | -0.65 |
| SAMEA7325207 | Sbr_wild_14_pool2 | Submitter Id = Sbr_wild_14_pool2; [comment] = DNA pool of 25 individuals | 64.9 | -0.65 |
| SAMEA7325208 | Sbr_wild_15_pool1 | Submitter Id = Sbr_wild_15_pool1; [comment] = DNA pool of 25 individuals | 63.4 | -0.63 |
| SAMEA7325209 | Sbr_wild_15_pool2 | Submitter Id = Sbr_wild_15_pool2; [comment] = DNA pool of 25 individuals | 66.3 | -0.64 |

## Duplicates (15)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN12172396 (Dorada-G_3_S2_L003) | SAMN12172397 (Dorada-G_3_S2_L004) | 0.464 | shared ID "dorada" (Dorada-G_3_S2_L004 / Dorada-G_3_S2_L003); same name apart from a trailing number (Dorada-G_3_S2_L004 / Dorada-G_3_S2_L003) |
| SAMN12172395 (Dorada-G_3_S2_L002) | SAMN12172396 (Dorada-G_3_S2_L003) | 0.461 | shared ID "dorada" (Dorada-G_3_S2_L003 / Dorada-G_3_S2_L002); same name apart from a trailing number (Dorada-G_3_S2_L003 / Dorada-G_3_S2_L002) |
| SAMN12172395 (Dorada-G_3_S2_L002) | SAMN12172397 (Dorada-G_3_S2_L004) | 0.460 | shared ID "dorada" (Dorada-G_3_S2_L004 / Dorada-G_3_S2_L002); same name apart from a trailing number (Dorada-G_3_S2_L004 / Dorada-G_3_S2_L002) |
| SAMN12172396 (Dorada-G_3_S2_L003) | SAMN12172400 (Dorada-G_S2_L003) | 0.459 | shared ID "dorada" (Dorada-G_S2_L003 / Dorada-G_3_S2_L003); shared ID "l003" (Dorada-G_S2_L003 / Dorada-G_3_S2_L003) |
| SAMN12172397 (Dorada-G_3_S2_L004) | SAMN12172401 (Dorada-G_S2_L004) | 0.459 | shared ID "dorada" (Dorada-G_S2_L004 / Dorada-G_3_S2_L004); shared ID "l004" (Dorada-G_S2_L004 / Dorada-G_3_S2_L004) |
| SAMN12172397 (Dorada-G_3_S2_L004) | SAMN12172400 (Dorada-G_S2_L003) | 0.458 | shared ID "dorada" (Dorada-G_S2_L003 / Dorada-G_3_S2_L004) |
| SAMN12172411 (Dorada_P_S1_L002) | SAMN12172412 (Dorada_P_S1_L003) | 0.458 | shared ID "dorada" (Dorada_P_S1_L003 / Dorada_P_S1_L002); same name apart from a trailing number (Dorada_P_S1_L003 / Dorada_P_S1_L002) |
| SAMN12172396 (Dorada-G_3_S2_L003) | SAMN12172401 (Dorada-G_S2_L004) | 0.458 | shared ID "dorada" (Dorada-G_S2_L004 / Dorada-G_3_S2_L003) |
| SAMN12172410 (Dorada_P_S1_L001) | SAMN12172412 (Dorada_P_S1_L003) | 0.458 | shared ID "dorada" (Dorada_P_S1_L003 / Dorada_P_S1_L001); same name apart from a trailing number (Dorada_P_S1_L003 / Dorada_P_S1_L001) |
| SAMN12172409 (Dorada_P_3_S1_L004) | SAMN12172412 (Dorada_P_S1_L003) | 0.457 | shared ID "dorada" (Dorada_P_S1_L003 / Dorada_P_3_S1_L004) |
| SAMN12172397 (Dorada-G_3_S2_L004) | SAMN12172399 (Dorada-G_S2_L002) | 0.457 | shared ID "dorada" (Dorada-G_S2_L002 / Dorada-G_3_S2_L004) |
| SAMN12172397 (Dorada-G_3_S2_L004) | SAMN12172398 (Dorada-G_S2_L001) | 0.457 | shared ID "dorada" (Dorada-G_S2_L001 / Dorada-G_3_S2_L004) |
| SAMN12172396 (Dorada-G_3_S2_L003) | SAMN12172399 (Dorada-G_S2_L002) | 0.457 | shared ID "dorada" (Dorada-G_S2_L002 / Dorada-G_3_S2_L003) |
| SAMN12172407 (Dorada_P_3_S1_L002) | SAMN12172412 (Dorada_P_S1_L003) | 0.457 | shared ID "dorada" (Dorada_P_S1_L003 / Dorada_P_3_S1_L002) |
| SAMN12172396 (Dorada-G_3_S2_L003) | SAMN12172398 (Dorada-G_S2_L001) | 0.457 | shared ID "dorada" (Dorada-G_S2_L001 / Dorada-G_3_S2_L003) |
| SAMN12172395 (Dorada-G_3_S2_L002) | SAMN12172401 (Dorada-G_S2_L004) | 0.457 | shared ID "dorada" (Dorada-G_S2_L004 / Dorada-G_3_S2_L002) |
| SAMN12172410 (Dorada_P_S1_L001) | SAMN12172411 (Dorada_P_S1_L002) | 0.457 | shared ID "dorada" (Dorada_P_S1_L002 / Dorada_P_S1_L001); same name apart from a trailing number (Dorada_P_S1_L002 / Dorada_P_S1_L001) |
| SAMN12172395 (Dorada-G_3_S2_L002) | SAMN12172400 (Dorada-G_S2_L003) | 0.457 | shared ID "dorada" (Dorada-G_S2_L003 / Dorada-G_3_S2_L002) |
| SAMN12172408 (Dorada_P_3_S1_L003) | SAMN12172412 (Dorada_P_S1_L003) | 0.457 | shared ID "dorada" (Dorada_P_S1_L003 / Dorada_P_3_S1_L003); shared ID "l003" (Dorada_P_S1_L003 / Dorada_P_3_S1_L003) |
| SAMN12172411 (Dorada_P_S1_L002) | SAMN12172413 (Dorada_P_S1_L004) | 0.457 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada_P_S1_L002); same name apart from a trailing number (Dorada_P_S1_L004 / Dorada_P_S1_L002) |
| SAMN12172407 (Dorada_P_3_S1_L002) | SAMN12172411 (Dorada_P_S1_L002) | 0.456 | shared ID "dorada" (Dorada_P_S1_L002 / Dorada_P_3_S1_L002); shared ID "l002" (Dorada_P_S1_L002 / Dorada_P_3_S1_L002) |
| SAMN12172407 (Dorada_P_3_S1_L002) | SAMN12172409 (Dorada_P_3_S1_L004) | 0.456 | shared ID "dorada" (Dorada_P_3_S1_L004 / Dorada_P_3_S1_L002); same name apart from a trailing number (Dorada_P_3_S1_L004 / Dorada_P_3_S1_L002) |
| SAMN12172413 (Dorada_P_S1_L004) | SAMN12172412 (Dorada_P_S1_L003) | 0.456 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada_P_S1_L003); same name apart from a trailing number (Dorada_P_S1_L004 / Dorada_P_S1_L003) |
| SAMN12172410 (Dorada_P_S1_L001) | SAMN12172413 (Dorada_P_S1_L004) | 0.456 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada_P_S1_L001); same name apart from a trailing number (Dorada_P_S1_L004 / Dorada_P_S1_L001) |
| SAMN12172407 (Dorada_P_3_S1_L002) | SAMN12172410 (Dorada_P_S1_L001) | 0.456 | shared ID "dorada" (Dorada_P_S1_L001 / Dorada_P_3_S1_L002) |
| SAMN12172408 (Dorada_P_3_S1_L003) | SAMN12172410 (Dorada_P_S1_L001) | 0.456 | shared ID "dorada" (Dorada_P_S1_L001 / Dorada_P_3_S1_L003) |
| SAMN12172408 (Dorada_P_3_S1_L003) | SAMN12172411 (Dorada_P_S1_L002) | 0.456 | shared ID "dorada" (Dorada_P_S1_L002 / Dorada_P_3_S1_L003) |
| SAMN12172409 (Dorada_P_3_S1_L004) | SAMN12172411 (Dorada_P_S1_L002) | 0.456 | shared ID "dorada" (Dorada_P_S1_L002 / Dorada_P_3_S1_L004) |
| SAMN12172395 (Dorada-G_3_S2_L002) | SAMN12172399 (Dorada-G_S2_L002) | 0.456 | shared ID "dorada" (Dorada-G_S2_L002 / Dorada-G_3_S2_L002); shared ID "l002" (Dorada-G_S2_L002 / Dorada-G_3_S2_L002) |
| SAMN12172407 (Dorada_P_3_S1_L002) | SAMN12172408 (Dorada_P_3_S1_L003) | 0.456 | shared ID "dorada" (Dorada_P_3_S1_L003 / Dorada_P_3_S1_L002); same name apart from a trailing number (Dorada_P_3_S1_L003 / Dorada_P_3_S1_L002) |
| SAMN12172408 (Dorada_P_3_S1_L003) | SAMN12172409 (Dorada_P_3_S1_L004) | 0.456 | shared ID "dorada" (Dorada_P_3_S1_L004 / Dorada_P_3_S1_L003); same name apart from a trailing number (Dorada_P_3_S1_L004 / Dorada_P_3_S1_L003) |
| SAMN12172409 (Dorada_P_3_S1_L004) | SAMN12172410 (Dorada_P_S1_L001) | 0.456 | shared ID "dorada" (Dorada_P_S1_L001 / Dorada_P_3_S1_L004) |
| SAMN12172409 (Dorada_P_3_S1_L004) | SAMN12172413 (Dorada_P_S1_L004) | 0.455 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada_P_3_S1_L004); shared ID "l004" (Dorada_P_S1_L004 / Dorada_P_3_S1_L004) |
| SAMN12172400 (Dorada-G_S2_L003) | SAMN12172401 (Dorada-G_S2_L004) | 0.455 | shared ID "dorada" (Dorada-G_S2_L004 / Dorada-G_S2_L003); same name apart from a trailing number (Dorada-G_S2_L004 / Dorada-G_S2_L003) |
| SAMN12172407 (Dorada_P_3_S1_L002) | SAMN12172413 (Dorada_P_S1_L004) | 0.455 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada_P_3_S1_L002) |
| SAMN12172395 (Dorada-G_3_S2_L002) | SAMN12172398 (Dorada-G_S2_L001) | 0.455 | shared ID "dorada" (Dorada-G_S2_L001 / Dorada-G_3_S2_L002) |
| SAMN12172408 (Dorada_P_3_S1_L003) | SAMN12172413 (Dorada_P_S1_L004) | 0.455 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada_P_3_S1_L003) |
| SAMN12172399 (Dorada-G_S2_L002) | SAMN12172401 (Dorada-G_S2_L004) | 0.454 | shared ID "dorada" (Dorada-G_S2_L004 / Dorada-G_S2_L002); same name apart from a trailing number (Dorada-G_S2_L004 / Dorada-G_S2_L002) |
| SAMN12172399 (Dorada-G_S2_L002) | SAMN12172400 (Dorada-G_S2_L003) | 0.454 | shared ID "dorada" (Dorada-G_S2_L003 / Dorada-G_S2_L002); same name apart from a trailing number (Dorada-G_S2_L003 / Dorada-G_S2_L002) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172397 (Dorada-G_3_S2_L004) | 0.454 | shared ID "dorada" (Dorada-G_3_S2_L004 / Dorada-G_3_S2_L001); same name apart from a trailing number (Dorada-G_3_S2_L004 / Dorada-G_3_S2_L001) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172396 (Dorada-G_3_S2_L003) | 0.453 | shared ID "dorada" (Dorada-G_3_S2_L003 / Dorada-G_3_S2_L001); same name apart from a trailing number (Dorada-G_3_S2_L003 / Dorada-G_3_S2_L001) |
| SAMN12172398 (Dorada-G_S2_L001) | SAMN12172400 (Dorada-G_S2_L003) | 0.453 | shared ID "dorada" (Dorada-G_S2_L003 / Dorada-G_S2_L001); same name apart from a trailing number (Dorada-G_S2_L003 / Dorada-G_S2_L001) |
| SAMN12172398 (Dorada-G_S2_L001) | SAMN12172399 (Dorada-G_S2_L002) | 0.453 | shared ID "dorada" (Dorada-G_S2_L002 / Dorada-G_S2_L001); same name apart from a trailing number (Dorada-G_S2_L002 / Dorada-G_S2_L001) |
| SAMN12172398 (Dorada-G_S2_L001) | SAMN12172401 (Dorada-G_S2_L004) | 0.453 | shared ID "dorada" (Dorada-G_S2_L004 / Dorada-G_S2_L001); same name apart from a trailing number (Dorada-G_S2_L004 / Dorada-G_S2_L001) |
| SAMN12172396 (Dorada-G_3_S2_L003) | SAMN12172411 (Dorada_P_S1_L002) | 0.453 | shared ID "dorada" (Dorada_P_S1_L002 / Dorada-G_3_S2_L003) |
| SAMN12172396 (Dorada-G_3_S2_L003) | SAMN12172412 (Dorada_P_S1_L003) | 0.453 | shared ID "dorada" (Dorada_P_S1_L003 / Dorada-G_3_S2_L003); shared ID "l003" (Dorada_P_S1_L003 / Dorada-G_3_S2_L003) |
| SAMN12172396 (Dorada-G_3_S2_L003) | SAMN12172408 (Dorada_P_3_S1_L003) | 0.453 | shared ID "dorada" (Dorada_P_3_S1_L003 / Dorada-G_3_S2_L003); shared ID "l003" (Dorada_P_3_S1_L003 / Dorada-G_3_S2_L003) |
| SAMN12172396 (Dorada-G_3_S2_L003) | SAMN12172410 (Dorada_P_S1_L001) | 0.453 | shared ID "dorada" (Dorada_P_S1_L001 / Dorada-G_3_S2_L003) |
| SAMN12172397 (Dorada-G_3_S2_L004) | SAMN12172411 (Dorada_P_S1_L002) | 0.453 | shared ID "dorada" (Dorada_P_S1_L002 / Dorada-G_3_S2_L004) |
| SAMN12172397 (Dorada-G_3_S2_L004) | SAMN12172412 (Dorada_P_S1_L003) | 0.452 | shared ID "dorada" (Dorada_P_S1_L003 / Dorada-G_3_S2_L004) |
| SAMN12172396 (Dorada-G_3_S2_L003) | SAMN12172409 (Dorada_P_3_S1_L004) | 0.452 | shared ID "dorada" (Dorada_P_3_S1_L004 / Dorada-G_3_S2_L003) |
| SAMN12172396 (Dorada-G_3_S2_L003) | SAMN12172413 (Dorada_P_S1_L004) | 0.452 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada-G_3_S2_L003) |
| SAMN12172397 (Dorada-G_3_S2_L004) | SAMN12172408 (Dorada_P_3_S1_L003) | 0.452 | shared ID "dorada" (Dorada_P_3_S1_L003 / Dorada-G_3_S2_L004) |
| SAMN12172396 (Dorada-G_3_S2_L003) | SAMN12172407 (Dorada_P_3_S1_L002) | 0.452 | shared ID "dorada" (Dorada_P_3_S1_L002 / Dorada-G_3_S2_L003) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172395 (Dorada-G_3_S2_L002) | 0.452 | shared ID "dorada" (Dorada-G_3_S2_L002 / Dorada-G_3_S2_L001); same name apart from a trailing number (Dorada-G_3_S2_L002 / Dorada-G_3_S2_L001) |
| SAMN12172397 (Dorada-G_3_S2_L004) | SAMN12172410 (Dorada_P_S1_L001) | 0.452 | shared ID "dorada" (Dorada_P_S1_L001 / Dorada-G_3_S2_L004) |
| SAMN12172395 (Dorada-G_3_S2_L002) | SAMN12172411 (Dorada_P_S1_L002) | 0.452 | shared ID "dorada" (Dorada_P_S1_L002 / Dorada-G_3_S2_L002); shared ID "l002" (Dorada_P_S1_L002 / Dorada-G_3_S2_L002) |
| SAMN12172397 (Dorada-G_3_S2_L004) | SAMN12172407 (Dorada_P_3_S1_L002) | 0.451 | shared ID "dorada" (Dorada_P_3_S1_L002 / Dorada-G_3_S2_L004) |
| SAMN12172397 (Dorada-G_3_S2_L004) | SAMN12172413 (Dorada_P_S1_L004) | 0.451 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada-G_3_S2_L004); shared ID "l004" (Dorada_P_S1_L004 / Dorada-G_3_S2_L004) |
| SAMN12172395 (Dorada-G_3_S2_L002) | SAMN12172408 (Dorada_P_3_S1_L003) | 0.451 | shared ID "dorada" (Dorada_P_3_S1_L003 / Dorada-G_3_S2_L002) |
| SAMN12172397 (Dorada-G_3_S2_L004) | SAMN12172409 (Dorada_P_3_S1_L004) | 0.451 | shared ID "dorada" (Dorada_P_3_S1_L004 / Dorada-G_3_S2_L004); shared ID "l004" (Dorada_P_3_S1_L004 / Dorada-G_3_S2_L004) |
| SAMN12172395 (Dorada-G_3_S2_L002) | SAMN12172410 (Dorada_P_S1_L001) | 0.451 | shared ID "dorada" (Dorada_P_S1_L001 / Dorada-G_3_S2_L002) |
| SAMN12172395 (Dorada-G_3_S2_L002) | SAMN12172412 (Dorada_P_S1_L003) | 0.451 | shared ID "dorada" (Dorada_P_S1_L003 / Dorada-G_3_S2_L002) |
| SAMN12172395 (Dorada-G_3_S2_L002) | SAMN12172409 (Dorada_P_3_S1_L004) | 0.451 | shared ID "dorada" (Dorada_P_3_S1_L004 / Dorada-G_3_S2_L002) |
| SAMN12172395 (Dorada-G_3_S2_L002) | SAMN12172413 (Dorada_P_S1_L004) | 0.450 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada-G_3_S2_L002) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172399 (Dorada-G_S2_L002) | 0.450 | shared ID "dorada" (Dorada-G_S2_L002 / Dorada-G_3_S2_L001) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172401 (Dorada-G_S2_L004) | 0.450 | shared ID "dorada" (Dorada-G_S2_L004 / Dorada-G_3_S2_L001) |
| SAMN12172395 (Dorada-G_3_S2_L002) | SAMN12172407 (Dorada_P_3_S1_L002) | 0.450 | shared ID "dorada" (Dorada_P_3_S1_L002 / Dorada-G_3_S2_L002); shared ID "l002" (Dorada_P_3_S1_L002 / Dorada-G_3_S2_L002) |
| SAMN12172400 (Dorada-G_S2_L003) | SAMN12172412 (Dorada_P_S1_L003) | 0.450 | shared ID "dorada" (Dorada_P_S1_L003 / Dorada-G_S2_L003); shared ID "l003" (Dorada_P_S1_L003 / Dorada-G_S2_L003) |
| SAMN12172400 (Dorada-G_S2_L003) | SAMN12172411 (Dorada_P_S1_L002) | 0.449 | shared ID "dorada" (Dorada_P_S1_L002 / Dorada-G_S2_L003) |
| SAMN12172400 (Dorada-G_S2_L003) | SAMN12172408 (Dorada_P_3_S1_L003) | 0.449 | shared ID "dorada" (Dorada_P_3_S1_L003 / Dorada-G_S2_L003); shared ID "l003" (Dorada_P_3_S1_L003 / Dorada-G_S2_L003) |
| SAMN12172400 (Dorada-G_S2_L003) | SAMN12172410 (Dorada_P_S1_L001) | 0.449 | shared ID "dorada" (Dorada_P_S1_L001 / Dorada-G_S2_L003) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172400 (Dorada-G_S2_L003) | 0.449 | shared ID "dorada" (Dorada-G_S2_L003 / Dorada-G_3_S2_L001) |
| SAMN12172401 (Dorada-G_S2_L004) | SAMN12172412 (Dorada_P_S1_L003) | 0.448 | shared ID "dorada" (Dorada_P_S1_L003 / Dorada-G_S2_L004) |
| SAMN12172401 (Dorada-G_S2_L004) | SAMN12172408 (Dorada_P_3_S1_L003) | 0.448 | shared ID "dorada" (Dorada_P_3_S1_L003 / Dorada-G_S2_L004) |
| SAMN12172401 (Dorada-G_S2_L004) | SAMN12172409 (Dorada_P_3_S1_L004) | 0.448 | shared ID "dorada" (Dorada_P_3_S1_L004 / Dorada-G_S2_L004); shared ID "l004" (Dorada_P_3_S1_L004 / Dorada-G_S2_L004) |
| SAMN12172400 (Dorada-G_S2_L003) | SAMN12172409 (Dorada_P_3_S1_L004) | 0.448 | shared ID "dorada" (Dorada_P_3_S1_L004 / Dorada-G_S2_L003) |
| SAMN12172401 (Dorada-G_S2_L004) | SAMN12172410 (Dorada_P_S1_L001) | 0.448 | shared ID "dorada" (Dorada_P_S1_L001 / Dorada-G_S2_L004) |
| SAMN12172400 (Dorada-G_S2_L003) | SAMN12172407 (Dorada_P_3_S1_L002) | 0.448 | shared ID "dorada" (Dorada_P_3_S1_L002 / Dorada-G_S2_L003) |
| SAMN12172401 (Dorada-G_S2_L004) | SAMN12172407 (Dorada_P_3_S1_L002) | 0.448 | shared ID "dorada" (Dorada_P_3_S1_L002 / Dorada-G_S2_L004) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172398 (Dorada-G_S2_L001) | 0.448 | shared ID "dorada" (Dorada-G_S2_L001 / Dorada-G_3_S2_L001); shared ID "l001" (Dorada-G_S2_L001 / Dorada-G_3_S2_L001) |
| SAMN12172399 (Dorada-G_S2_L002) | SAMN12172411 (Dorada_P_S1_L002) | 0.448 | shared ID "dorada" (Dorada_P_S1_L002 / Dorada-G_S2_L002); shared ID "l002" (Dorada_P_S1_L002 / Dorada-G_S2_L002) |
| SAMN12172401 (Dorada-G_S2_L004) | SAMN12172411 (Dorada_P_S1_L002) | 0.448 | shared ID "dorada" (Dorada_P_S1_L002 / Dorada-G_S2_L004) |
| SAMN12172399 (Dorada-G_S2_L002) | SAMN12172412 (Dorada_P_S1_L003) | 0.448 | shared ID "dorada" (Dorada_P_S1_L003 / Dorada-G_S2_L002) |
| SAMN12172399 (Dorada-G_S2_L002) | SAMN12172409 (Dorada_P_3_S1_L004) | 0.447 | shared ID "dorada" (Dorada_P_3_S1_L004 / Dorada-G_S2_L002) |
| SAMN12172399 (Dorada-G_S2_L002) | SAMN12172408 (Dorada_P_3_S1_L003) | 0.447 | shared ID "dorada" (Dorada_P_3_S1_L003 / Dorada-G_S2_L002) |
| SAMN12172398 (Dorada-G_S2_L001) | SAMN12172408 (Dorada_P_3_S1_L003) | 0.447 | shared ID "dorada" (Dorada_P_3_S1_L003 / Dorada-G_S2_L001) |
| SAMN12172400 (Dorada-G_S2_L003) | SAMN12172413 (Dorada_P_S1_L004) | 0.447 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada-G_S2_L003) |
| SAMN12172401 (Dorada-G_S2_L004) | SAMN12172413 (Dorada_P_S1_L004) | 0.447 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada-G_S2_L004); shared ID "l004" (Dorada_P_S1_L004 / Dorada-G_S2_L004) |
| SAMN12172399 (Dorada-G_S2_L002) | SAMN12172413 (Dorada_P_S1_L004) | 0.447 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada-G_S2_L002) |
| SAMN12172399 (Dorada-G_S2_L002) | SAMN12172410 (Dorada_P_S1_L001) | 0.446 | shared ID "dorada" (Dorada_P_S1_L001 / Dorada-G_S2_L002) |
| SAMN12172398 (Dorada-G_S2_L001) | SAMN12172411 (Dorada_P_S1_L002) | 0.446 | shared ID "dorada" (Dorada_P_S1_L002 / Dorada-G_S2_L001) |
| SAMN12172398 (Dorada-G_S2_L001) | SAMN12172412 (Dorada_P_S1_L003) | 0.446 | shared ID "dorada" (Dorada_P_S1_L003 / Dorada-G_S2_L001) |
| SAMN12172398 (Dorada-G_S2_L001) | SAMN12172410 (Dorada_P_S1_L001) | 0.446 | shared ID "dorada" (Dorada_P_S1_L001 / Dorada-G_S2_L001); shared ID "l001" (Dorada_P_S1_L001 / Dorada-G_S2_L001) |
| SAMN12172399 (Dorada-G_S2_L002) | SAMN12172407 (Dorada_P_3_S1_L002) | 0.446 | shared ID "dorada" (Dorada_P_3_S1_L002 / Dorada-G_S2_L002); shared ID "l002" (Dorada_P_3_S1_L002 / Dorada-G_S2_L002) |
| SAMN12172398 (Dorada-G_S2_L001) | SAMN12172413 (Dorada_P_S1_L004) | 0.446 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada-G_S2_L001) |
| SAMN12172398 (Dorada-G_S2_L001) | SAMN12172409 (Dorada_P_3_S1_L004) | 0.446 | shared ID "dorada" (Dorada_P_3_S1_L004 / Dorada-G_S2_L001) |
| SAMN12172398 (Dorada-G_S2_L001) | SAMN12172407 (Dorada_P_3_S1_L002) | 0.446 | shared ID "dorada" (Dorada_P_3_S1_L002 / Dorada-G_S2_L001) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172412 (Dorada_P_S1_L003) | 0.445 | shared ID "dorada" (Dorada_P_S1_L003 / Dorada-G_3_S2_L001) |
| SAMN12172406 (Dorada_P_3_S1_L001) | SAMN12172410 (Dorada_P_S1_L001) | 0.445 | shared ID "dorada" (Dorada_P_S1_L001 / Dorada_P_3_S1_L001); shared ID "l001" (Dorada_P_S1_L001 / Dorada_P_3_S1_L001) |
| SAMN12172406 (Dorada_P_3_S1_L001) | SAMN12172412 (Dorada_P_S1_L003) | 0.445 | shared ID "dorada" (Dorada_P_S1_L003 / Dorada_P_3_S1_L001) |
| SAMN12172406 (Dorada_P_3_S1_L001) | SAMN12172411 (Dorada_P_S1_L002) | 0.445 | shared ID "dorada" (Dorada_P_S1_L002 / Dorada_P_3_S1_L001) |
| SAMN12172406 (Dorada_P_3_S1_L001) | SAMN12172408 (Dorada_P_3_S1_L003) | 0.445 | shared ID "dorada" (Dorada_P_3_S1_L003 / Dorada_P_3_S1_L001); same name apart from a trailing number (Dorada_P_3_S1_L003 / Dorada_P_3_S1_L001) |
| SAMN12172406 (Dorada_P_3_S1_L001) | SAMN12172409 (Dorada_P_3_S1_L004) | 0.444 | shared ID "dorada" (Dorada_P_3_S1_L004 / Dorada_P_3_S1_L001); same name apart from a trailing number (Dorada_P_3_S1_L004 / Dorada_P_3_S1_L001) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172408 (Dorada_P_3_S1_L003) | 0.444 | shared ID "dorada" (Dorada_P_3_S1_L003 / Dorada-G_3_S2_L001) |
| SAMN12172406 (Dorada_P_3_S1_L001) | SAMN12172407 (Dorada_P_3_S1_L002) | 0.444 | shared ID "dorada" (Dorada_P_3_S1_L002 / Dorada_P_3_S1_L001); same name apart from a trailing number (Dorada_P_3_S1_L002 / Dorada_P_3_S1_L001) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172409 (Dorada_P_3_S1_L004) | 0.444 | shared ID "dorada" (Dorada_P_3_S1_L004 / Dorada-G_3_S2_L001) |
| SAMN12172406 (Dorada_P_3_S1_L001) | SAMN12172413 (Dorada_P_S1_L004) | 0.444 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada_P_3_S1_L001) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172413 (Dorada_P_S1_L004) | 0.444 | shared ID "dorada" (Dorada_P_S1_L004 / Dorada-G_3_S2_L001) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172411 (Dorada_P_S1_L002) | 0.444 | shared ID "dorada" (Dorada_P_S1_L002 / Dorada-G_3_S2_L001) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172410 (Dorada_P_S1_L001) | 0.443 | shared ID "dorada" (Dorada_P_S1_L001 / Dorada-G_3_S2_L001); shared ID "l001" (Dorada_P_S1_L001 / Dorada-G_3_S2_L001) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172407 (Dorada_P_3_S1_L002) | 0.443 | shared ID "dorada" (Dorada_P_3_S1_L002 / Dorada-G_3_S2_L001) |
| SAMN12172396 (Dorada-G_3_S2_L003) | SAMN12172406 (Dorada_P_3_S1_L001) | 0.442 | shared ID "dorada" (Dorada_P_3_S1_L001 / Dorada-G_3_S2_L003) |
| SAMN12172397 (Dorada-G_3_S2_L004) | SAMN12172406 (Dorada_P_3_S1_L001) | 0.441 | shared ID "dorada" (Dorada_P_3_S1_L001 / Dorada-G_3_S2_L004) |
| SAMN12172395 (Dorada-G_3_S2_L002) | SAMN12172406 (Dorada_P_3_S1_L001) | 0.441 | shared ID "dorada" (Dorada_P_3_S1_L001 / Dorada-G_3_S2_L002) |
| SAMN12172400 (Dorada-G_S2_L003) | SAMN12172406 (Dorada_P_3_S1_L001) | 0.438 | shared ID "dorada" (Dorada_P_3_S1_L001 / Dorada-G_S2_L003) |
| SAMN12172401 (Dorada-G_S2_L004) | SAMN12172406 (Dorada_P_3_S1_L001) | 0.438 | shared ID "dorada" (Dorada_P_3_S1_L001 / Dorada-G_S2_L004) |
| SAMN12172398 (Dorada-G_S2_L001) | SAMN12172406 (Dorada_P_3_S1_L001) | 0.436 | shared ID "dorada" (Dorada_P_3_S1_L001 / Dorada-G_S2_L001); shared ID "l001" (Dorada_P_3_S1_L001 / Dorada-G_S2_L001) |
| SAMN12172399 (Dorada-G_S2_L002) | SAMN12172406 (Dorada_P_3_S1_L001) | 0.436 | shared ID "dorada" (Dorada_P_3_S1_L001 / Dorada-G_S2_L002) |
| SAMN12172394 (Dorada-G_3_S2_L001) | SAMN12172406 (Dorada_P_3_S1_L001) | 0.434 | shared ID "dorada" (Dorada_P_3_S1_L001 / Dorada-G_3_S2_L001); shared ID "l001" (Dorada_P_3_S1_L001 / Dorada-G_3_S2_L001) |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`fSpaAur1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMEA104384835 | pass | sample name: fSpaAur1 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 30 | PRJEB40423 | Population pools from farmed and wild Mediterranean stocks; each record's "origin" field says wild or farm. Type from the "origin" field. | BioProject; BioSample |
| wild (possible) | 4 | PRJNA1050571 | Four adults (fin clips, 2020). The paper that uses them describes one fish from France and three from Greece; neither it nor the records say whether they were wild or farmed, and on review they read as wild. | BioSample; paper: BMC Genomics 2026, [doi:10.1186/s12864-026-13338-x](https://doi.org/10.1186/s12864-026-13338-x) |
| hatchery/farmed stock | 20 | PRJEB40423 | Population pools from farmed and wild Mediterranean stocks; each record's "origin" field says wild or farm. Type from the "origin" field. | BioProject; BioSample |
| hatchery/farmed stock | 16 | PRJNA551969 | One male, blood, sequenced for the IATS-CSIC genome assembly (all 16 records are libraries of this fish). The paper says it was reared from early life stages at the experimental facilities of IATS (Castellón, Spain); where the eggs or broodstock came from is not stated. | paper: Front Mar Sci 2019, [doi:10.3389/fmars.2019.00760](https://doi.org/10.3389/fmars.2019.00760) |
| hatchery/farmed stock | 3 | PRJEB33627 | Pools of fry from one broodstock nucleus of a cultivated population. | BioProject |
| hatchery/farmed stock | 1 | PRJNA416845 | A mitogynogenetic doubled-haploid larva, produced in 2013 at the Valle Cà Zuliani hatchery (Monfalcone, Italy) and sequenced for an earlier genome assembly; homozygous by design. | paper: Commun Biol 2018, [doi:10.1038/s42003-018-0122-7](https://doi.org/10.1038/s42003-018-0122-7) |
| unknown | 1 | PRJEB19273 | No project or record information on where the animals came from. | – |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB40423 | 50 | none (50) | country + sea (50) | Greece (Mediterranean Sea) (18); Spain (Mediterranean Sea) (8); Italy (Mediterranean Sea) (5); Spain (Atlantic Ocean) (4); +7 more |
| PRJNA551969 | 16 | none (16) | project (16) | Spain: Castellón (IATS experimental facilities) (16) |
| PRJNA1050571 | 4 | none (4) | geo_loc_name (4) | Greece (3); France (1) |
| PRJEB33627 | 3 | none (3) | none (3) | – |
| PRJEB19273 | 1 | none (1) | none (1) | – |
| PRJNA416845 | 1 | none (1) | project (1) | Italy: Monfalcone (Valle Cà Zuliani hatchery) (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

- **Data use:** 1 sample (PRJEB19273) is a pre-publication release; check the project's terms before publishing.

| Sample | QC | Flags |
|---|---|---|
| SAMN12172394 | fail | low depth (10.8×); PCA outlier |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-16 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-28). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-16 (review tool 0.2.0a1); reviewer 2 finished 2026-12-11 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `af270df`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 30 samples (PRJEB40423): typed *wild*. Population pools from farmed and wild Mediterranean stocks; each record's "origin" field says wild or farm. Type from each record's "origin" field. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: human* · SAMN38739610, SAMN38739612, SAMN38739614, SAMN38739616 (PRJNA1050571): typed *wild (possible)*. Four adults (fin clips, 2020). The paper that uses them describes one fish from France and three from Greece; neither it nor the records say whether they were wild or farmed, and on review they read as wild. *Evidence:* [doi:10.1186/s12864-026-13338-x](https://doi.org/10.1186/s12864-026-13338-x); `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 20 samples (PRJEB40423): typed *hatchery/farmed stock*. Population pools from farmed and wild Mediterranean stocks; each record's "origin" field says wild or farm. Type from each record's "origin" field. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 16 samples (PRJNA551969): typed *hatchery/farmed stock*. One male, blood, sequenced for the IATS-CSIC genome assembly (all 16 records are libraries of this fish). The paper says it was reared from early life stages at the experimental facilities of IATS (Castellón, Spain); where the eggs or broodstock came from is not stated. *Evidence:* [doi:10.3389/fmars.2019.00760](https://doi.org/10.3389/fmars.2019.00760).
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA6240348, SAMEA6240470, SAMEA8065503 (PRJEB33627): typed *hatchery/farmed stock*. Pools of fry from one broodstock nucleus of a cultivated population. *Evidence:* `sample_qc/bioprojects.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN07965931 (PRJNA416845): typed *hatchery/farmed stock*. A mitogynogenetic doubled-haploid larva, produced in 2013 at the Valle Cà Zuliani hatchery (Monfalcone, Italy) and sequenced for an earlier genome assembly; homozygous by design. *Evidence:* [doi:10.1038/s42003-018-0122-7](https://doi.org/10.1038/s42003-018-0122-7).
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA104384835 (PRJEB19273): typed *unknown*. Nothing in the records, project or papers says where these animals came from.
