# vulVul · *Vulpes vulpes* — sample QC

43 samples in `sample_sheet.csv`; reference assembly mVulVul1.hap1.2.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **43** of 43 |
| QC pass, *wild* | 30 |
| QC pass, *cross/hybrid* | 1 |
| QC pass, *domesticated* | 4 |
| QC pass, *unknown* | 8 |
| Coordinates / place recorded | 30 / 33 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 29 | PRJNA1158265 | Red foxes sampled by the USDA Forest Service for a study of North American red foxes focused on isolated montane populations; records give adult tissue, ecotype (Montane, Eastern, Alaskan, Eurasia), and localities with coordinates in national forests and parks (Lassen, Deschutes, Mt Rainier, Prudhoe Bay and others). The montane red fox genetic rescue paper is the paper for this project (confirmed on review). | BioProject; BioSample; paper: Molecular Biology and Evolution 2024, [doi:10.1093/molbev/msae193](https://doi.org/10.1093/molbev/msae193) |
| wild | 1 | PRJNA951250 | Red fox from Morocco sampled for a study of North African fox genomes; the record gives isolation source "wild", muscle tissue, a 2007 collection date and coordinates. | BioProject; BioSample |
| cross/hybrid | 1 | PRJNA378561 | Genome fox "Reef", strain "TameXAggressive cross", from the Institute of Cytology and Genetics, Novosibirsk: the genome paper says its blood came from an F1 male of an aggressive-strain female and a tame-strain male from the farm-fox selection experiment. | BioProject; BioSample; paper: Nature Ecology & Evolution 2018, [doi:10.1038/s41559-018-0611-6](https://doi.org/10.1038/s41559-018-0611-6) |
| domesticated | 4 | PRJNA1222369 | Four foxes sampled in the USA in January 2024, with colour-morph breed names (pearl cross, silver white mark, gold, marble) and blood tissue. The dire wolf paper lists them as red fox blood samples from Colossal Biosciences (vouchers 23VV001-004); neither the records nor the paper say where the foxes were kept. Typed from the farm colour-morph names. | BioProject; BioSample; paper: Cell Genomics 2026, [doi:10.1016/j.xgen.2026.101306](https://doi.org/10.1016/j.xgen.2026.101306) (key resources table) |
| unknown | 8 | PRJNA648123 | Blood samples labelled breed "fox" or "red fox", provided by the Dog Genome Project, University of Rennes, under the Dog10K phase one project. The Dog10K paper does not list these foxes in its sample table (Table S1) and says outgroups were removed; nothing says where the foxes came from. | BioProject; BioSample; paper: Genome Biology 2023, [doi:10.1186/s13059-023-03023-7](https://doi.org/10.1186/s13059-023-03023-7) (Table S1) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1158265 | 29 | lat_lon (29) | geo_loc_name (29) | USA: Lassen National Park and Lassen Forest, California (5); USA: Deschutes National Forest, Oregon (5); USA: Mt Rainier National Park, Washington (4); USA: Prudhoc Bay,Alaska (1); +14 more |
| PRJNA648123 | 8 | none (8) | none (8) | – |
| PRJNA1222369 | 4 | none (4) | geo_loc_name (4) | USA (4) |
| PRJNA378561 | 1 | none (1) | none (1) | – |
| PRJNA951250 | 1 | lat_lon (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN06553695 | pass | low proper-pair rate (75%) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-23 (review tool 0.2.0a1); reviewer 2 finished 2026-12-11 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `b9bddb6`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 29 samples (PRJNA1158265): typed *wild*. Red foxes sampled by the USDA Forest Service for a study of North American red foxes focused on isolated montane populations; records give adult tissue, ecotype (Montane, Eastern, Alaskan, Eurasia), and localities with coordinates in national forests and parks (Lassen, Deschutes, Mt Rainier, Prudhoe Bay and others). The montane red fox genetic rescue paper is the paper for this project (confirmed on review). *Evidence:* [doi:10.1093/molbev/msae193](https://doi.org/10.1093/molbev/msae193); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN34035552 (PRJNA951250): typed *wild*. Red fox from Morocco sampled for a study of North African fox genomes; the record gives isolation source "wild", muscle tissue, a 2007 collection date and coordinates. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN06553695 (PRJNA378561): typed *cross/hybrid*. Genome fox "Reef", strain "TameXAggressive cross", from the Institute of Cytology and Genetics, Novosibirsk: the genome paper says its blood came from an F1 male of an aggressive-strain female and a tame-strain male from the farm-fox selection experiment. *Evidence:* [doi:10.1038/s41559-018-0611-6](https://doi.org/10.1038/s41559-018-0611-6); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN47229186, SAMN47229187, SAMN47229188, SAMN47229189 (PRJNA1222369): typed *domesticated*. Four foxes sampled in the USA in January 2024, with colour-morph breed names (pearl cross, silver white mark, gold, marble) and blood tissue. The dire wolf paper lists them as red fox blood samples from Colossal Biosciences (vouchers 23VV001-004); neither the records nor the paper say where the foxes were kept. Typed from the farm colour-morph names. *Evidence:* [doi:10.1016/j.xgen.2026.101306](https://doi.org/10.1016/j.xgen.2026.101306); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 8 samples (PRJNA648123): typed *unknown*. Blood samples labelled breed "fox" or "red fox", provided by the Dog Genome Project, University of Rennes, under the Dog10K phase one project. The Dog10K paper does not list these foxes in its sample table (Table S1) and says outgroups were removed; nothing says where the foxes came from. *Evidence:* [doi:10.1186/s13059-023-03023-7](https://doi.org/10.1186/s13059-023-03023-7); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
