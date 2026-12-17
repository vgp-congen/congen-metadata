# ansFab · *Anser fabalis* — sample QC

10 samples in `sample_sheet.csv`; reference assembly bAnsFab1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **10** of 10 |
| QC pass, *wild* | 10 |
| Coordinates / place recorded | 0 / 9 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 7 | PRJEB35788 | AnFa01U03 to AnFa01U09 in the table: Taiga Bean Geese legally shot during migration in Finland, provided by J. Honka (University of Oulu). The paper collected its samples in 2010 to 2013 and confirmed the taxon of the Finnish birds by mitochondrial DNA. Their BioSample records carry no BioProject link; their runs are in PRJEB35788. | paper: Heredity 2020, [doi:10.1038/s41437-020-0322-z](https://doi.org/10.1038/s41437-020-0322-z), Table S1 |
| wild | 1 | PRJEB20373 | AnFa01U01, the Taiga Bean Goose of the 19-goose phylogeny, whose Table S1 gives its source as "Collection Müskens", G. J. D. M. Müskens' field collection of wild geese. The 2020 Heredity paper's Table S1 gives the name AnFa01U01 to a Swedish Museum of Natural History specimen from Kristianstad, Sweden; it is not clear whether that is this bird. Either source describes a wild-sampled goose; the location follows the 2020 paper (see the decision log). Its BioSample record carries no BioProject link; its runs are in PRJEB20373. | paper: BMC Evolutionary Biology 2017, [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2), Table S1; paper: Heredity 2020, [doi:10.1038/s41437-020-0322-z](https://doi.org/10.1038/s41437-020-0322-z), Table S1 |
| wild | 1 | PRJEB20373 | AnSe01U01, the Tundra Bean Goose (A. serrirostris) of the 19-goose phylogeny, from "Collection Müskens", G. J. D. M. Müskens' field collection of wild geese. Its BioSample record names the organism Anser fabalis. The 2020 Heredity paper argues that the Taiga and Tundra Bean Goose should be treated as subspecies. Its BioSample record carries no BioProject link; its runs are in PRJEB20373. | paper: BMC Evolutionary Biology 2017, [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2), Table S1; paper: Heredity 2020, [doi:10.1038/s41437-020-0322-z](https://doi.org/10.1038/s41437-020-0322-z), Table S1 |
| wild | 1 | PRJEB35788 | The table's AnFa01U02: Swedish Museum of Natural History specimen NRM 20006268, a Taiga Bean Goose from Sweden, locality not given. Its BioSample record carries no BioProject link; its runs are in PRJEB35788. | paper: Heredity 2020, [doi:10.1038/s41437-020-0322-z](https://doi.org/10.1038/s41437-020-0322-z), Table S1 |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB35788 | 8 | none (8) | project (1); name field + project (7) | Sweden (1); Finland: Lokka Tekoallas (1); Finland: Liminka (1); Finland: Selänpää (1); +4 more |
| PRJEB20373 | 2 | none (2) | paper (decision log) (1); none (1) | Sweden: Kristianstad, Trolle-Ljungby (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-12-03). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-23 (review tool 0.2.0a1); reviewer 2 finished 2026-12-11 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `6a8a166`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · location** · *decided by: human* · AnFa01U01 (SAMEA104378308) takes the locality the 2020 Heredity paper's Table S1 gives under that name: Swedish Museum of Natural History specimen NRM 20006276, from Trolle-Ljungby, Kristianstad, Sweden. The 2017 phylogeny that published this genome gives its source only as "Collection Müskens", with no locality. *Evidence:* Ottenburghs et al. 2020, Heredity, [doi:10.1038/s41437-020-0322-z](https://doi.org/10.1038/s41437-020-0322-z), Table S1; Ottenburghs et al. 2017, BMC Evolutionary Biology, [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2), Table S1.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 7 samples (PRJEB35788): typed *wild*. AnFa01U03 to AnFa01U09 in the table: Taiga Bean Geese legally shot during migration in Finland, provided by J. Honka (University of Oulu). The paper collected its samples in 2010 to 2013 and confirmed the taxon of the Finnish birds by mitochondrial DNA. Their BioSample records carry no BioProject link; their runs are in PRJEB35788. *Evidence:* [doi:10.1038/s41437-020-0322-z](https://doi.org/10.1038/s41437-020-0322-z).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA104378308 (PRJEB20373): typed *wild*. AnFa01U01, the Taiga Bean Goose of the 19-goose phylogeny, whose Table S1 gives its source as "Collection Müskens", G. J. D. M. Müskens' field collection of wild geese. The 2020 Heredity paper's Table S1 gives the name AnFa01U01 to a Swedish Museum of Natural History specimen from Kristianstad, Sweden; it is not clear whether that is this bird. Either source describes a wild-sampled goose; the location follows the 2020 paper (see the decision log). Its BioSample record carries no BioProject link; its runs are in PRJEB20373. *Evidence:* [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA104378310 (PRJEB20373): typed *wild*. AnSe01U01, the Tundra Bean Goose (A. serrirostris) of the 19-goose phylogeny, from "Collection Müskens", G. J. D. M. Müskens' field collection of wild geese. Its BioSample record names the organism Anser fabalis. The 2020 Heredity paper argues that the Taiga and Tundra Bean Goose should be treated as subspecies. Its BioSample record carries no BioProject link; its runs are in PRJEB20373. *Evidence:* [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA6505024 (PRJEB35788): typed *wild*. The table's AnFa01U02: Swedish Museum of Natural History specimen NRM 20006268, a Taiga Bean Goose from Sweden, locality not given. Its BioSample record carries no BioProject link; its runs are in PRJEB35788. *Evidence:* [doi:10.1038/s41437-020-0322-z](https://doi.org/10.1038/s41437-020-0322-z).
