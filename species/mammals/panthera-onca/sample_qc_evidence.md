# panOnc · *Panthera onca* — sample QC

35 samples in `sample_sheet.csv`; reference assembly mPanOnc1 haplotype 2.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **32** of 35 |
| Fail: QC problem | 3 |
| QC pass, *wild* | 23 |
| QC pass, *captive breeding* | 9 |
| Coordinates / place recorded | 22 / 34 |

## QC problems (3)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN41100036 | PO05 | PCA outlier | 1 of 2 | 7.9 | 0.212 | 98.9 |
| SAMN41100040 | PO09 | PCA outlier | 1 of 2 | 6.9 | 0.239 | 62.8 |
| SAMN41100041 | PO15 | PCA outlier | 1 of 2 | 8.0 | 0.230 | 92.5 |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`mPanOnc1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMEA117749119 | pass | tolid: mPanOnc1; review: called the reference-genome individual |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 11 | PRJNA348348 | Records give a field location (Pantanal, Amazon, Rio Doce State Park, Corumbá, ranches in Paraguay, El Impenetrable National Park). The project's population paper studies free-ranging jaguars. | BioSample; paper: J Genet Genomics 2022, [doi:10.1016/j.jgg.2021.10.006](https://doi.org/10.1016/j.jgg.2021.10.006) |
| wild | 10 | PRJNA348348 | Ten of the 13 free-ranging jaguars in the project's population study, sampled 1998–2014 in the Atlantic Forest, Pantanal, Amazon, Cerrado and Caatinga. The preprint's IDs (AF017 … PA462) carry the numbers of the records' sample names (bPon017 … bPon462), and the Genome Biology supplement lists the same SRA runs. | BioSample; paper: J Genet Genomics 2022, [doi:10.1016/j.jgg.2021.10.006](https://doi.org/10.1016/j.jgg.2021.10.006); preprint: Authorea 2021, [doi:10.22541/au.161553131.19371997/v1](https://doi.org/10.22541/au.161553131.19371997/v1); paper: Genome Biology 2025, [doi:10.1186/s13059-025-03868-0](https://doi.org/10.1186/s13059-025-03868-0), Table S2 |
| wild | 3 | PRJNA1105330 | Dried skins of museum specimens (Senckenberg, Stuttgart, Berlin), collected 1900 and 1953 in Honduras, Suriname and Costa Rica. | BioProject; BioSample |
| wild | 1 | PRJNA399411 | The Madrean jaguar (MDAZ) of the population study: sampled in the wild in 2009 on the Arizona/Mexico border and sequenced for Zoonomia. The record names the San Diego Zoo Institute for Conservation Research as biomaterial provider. | BioSample; preprint: Authorea 2021, [doi:10.22541/au.161553131.19371997/v1](https://doi.org/10.22541/au.161553131.19371997/v1); paper: Genome Biology 2025, [doi:10.1186/s13059-025-03868-0](https://doi.org/10.1186/s13059-025-03868-0), Table S2 |
| wild | 1 | PRJNA348348 | Born in 2022 in Iberá National Park, in the reintroduced population. | BioSample |
| captive breeding | 7 | PRJNA348348 | Captive-born, per the SNP-panel paper's list of these animals; one (bPon257) has Amazonian grandparents. Their records give birth at zoos (Villa Dolores, Batán, San Pedro de Colalao), the Criadouro Onça Pintada, or the Iberá reintroduction centre. | BioSample; paper: Ecology and Evolution 2025, [doi:10.1002/ece3.71465](https://doi.org/10.1002/ece3.71465), Table S2 |
| captive breeding | 1 | PRJEB86104 | The reference individual mPanOnc1 ("Tango"): cultured fibroblasts from an adult male, its habitat recorded as the Reserva Fitozoológica Carlos Pellegrini zoo in Tucumán, Argentina. Reported as captive-born on review. | BioSample |
| captive breeding | 1 | PRJNA512907 | A DNA Zoo sample from Houston Zoo: a female born 1995-12-06 and sampled there in 2015. Reported as captive-born on review. | BioSample |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA348348 | 29 | paper (decision log) (18); none (11) | geo_loc_name (12); paper (decision log) (10); birth location (7) | Paraguay: Fazenda Faro Moro (3); Argentina: Centro de Reintroduccion de Yaguarete Ibera (3); Brazil: São Paulo, PE Morro do Diabo (2); Brazil: Amazon (2); +19 more |
| PRJNA1105330 | 3 | paper (decision log) (3) | geo_loc_name (3) | Honduras (1); Suriname (1); Costa Rica (1) |
| PRJEB86104 | 1 | none (1) | geographic location (country, region) (1) | Argentina: Tucuman (1) |
| PRJNA399411 | 1 | paper (decision log) (1) | paper (decision log) (1) | USA/Mexico border, Arizona (Madrean ecoregion) (1) |
| PRJNA512907 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN05907657 | pass | high missingness (f_miss 0.24) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-16 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-23 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `5e4a9ed`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-16 · QC** · *decided by: human* · The museum skins PO05, PO09 and PO15 (SAMN41100036, SAMN41100040, SAMN41100041) fail on reviewer 1's call: PCA outliers. Details added on review, as notes on each sample: they are dried skins of museum specimens, collected in 1953, 1853 and before 1900 (Genome Biology Table S2). In a PCA of all 35 samples, computed as the review tool does from GenomeArk's PLINK genotypes (100,215 SNPs), each skin takes an axis of its own (PO05 PC1, PO15 PC2, PO09 PC3), grouping neither with the others nor with any modern sample. Their genotype missingness is 0.21–0.24 (modern samples: median 0.03), and PO05 and PO15 have het_f −0.31 and −0.23, below every modern sample (−0.07 to 0.54). Reviewer 2 also failed them, as "zoo samples"; the records and the paper describe museum specimens of wild-collected animals, so that reason is not used. They are the only samples from Central America and the Guianas. *Evidence:* `sample_qc/reviews.json`; `sample_qc/genomeark/individuals.imiss`, `individuals.het`; GenomeArk `plink.bed` for the PCA; Meißner et al. 2025, Genome Biology, [doi:10.1186/s13059-025-03868-0](https://doi.org/10.1186/s13059-025-03868-0), Additional file 2, Table S2.
- **2026-12-16 · location** · *decided by: human* · Coordinates for MDAZ (SAMN07678103) and the museum skins PO05, PO09 and PO15, whose records give none, are taken from Table S2 of the Genome Biology paper, matched by SRA run. The table prints coordinates without their decimal point (31354 for 31.354); they are written with three decimals restored. For MDAZ the table's country is Guatemala, but its coordinates, the paper's text (a sample from Mexico) and the preprint (the Madrean ecoregion on the Arizona/Mexico border) place it at the border, which `location` follows; the sample's notes record the disagreement. *Evidence:* Meißner et al. 2025, Genome Biology, [doi:10.1186/s13059-025-03868-0](https://doi.org/10.1186/s13059-025-03868-0), Additional file 2, Table S2; preprint, [doi:10.22541/au.161553131.19371997/v1](https://doi.org/10.22541/au.161553131.19371997/v1); `sample_qc/runs.tsv`.
- **2026-12-16 · location** · *decided by: human* · Coordinates for 18 PRJNA348348 jaguars whose records give none are taken from the Supporting Information of the SNP-panel paper, from the lab that sampled them; the paper's IDs are the numbers in the records' sample names (017 is bPon017), and every animal's sex matches its record. The 11 animals of the 2021 preprint (017 … 462, including PA309) take Table S1's locality and coordinates, and a note gives the table's coordinate precision when it is not exact. Table S1 is used rather than the Genome Biology Table S2, whose values for these animals lie 5–426 km away and in two cases name a different country or state (395: Paraguay rather than Iguaçu National Park, Brazil; 309: Mato Grosso do Sul rather than Mato Grosso). Seven wild-born animals of the later submission (249, 250, 251, 252, 254, 256, 258) take Table S12's site coordinates, one point per site of origin; their records already give the place. Where a record has a place, `location` keeps it. *Evidence:* Lazzari et al. 2025, Ecology and Evolution, [doi:10.1002/ece3.71465](https://doi.org/10.1002/ece3.71465), Supporting Information, Tables S1, S2 and S12; Meißner et al. 2025, Genome Biology, [doi:10.1186/s13059-025-03868-0](https://doi.org/10.1186/s13059-025-03868-0), Additional file 2, Table S2 (for comparison); `sample_qc/biosamples.tsv` (sample name, sex).
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 11 samples (PRJNA348348): typed *wild*. Records give a field location (Pantanal, Amazon, Rio Doce State Park, Corumbá, ranches in Paraguay, El Impenetrable National Park). The project's population paper studies free-ranging jaguars. *Evidence:* [doi:10.1016/j.jgg.2021.10.006](https://doi.org/10.1016/j.jgg.2021.10.006); `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 10 samples (PRJNA348348): typed *wild*. Ten of the 13 free-ranging jaguars in the project's population study, sampled 1998–2014 in the Atlantic Forest, Pantanal, Amazon, Cerrado and Caatinga. The preprint's IDs (AF017 … PA462) carry the numbers of the records' sample names (bPon017 … bPon462), and the Genome Biology supplement lists the same SRA runs. *Evidence:* [doi:10.1016/j.jgg.2021.10.006](https://doi.org/10.1016/j.jgg.2021.10.006); `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN41100036, SAMN41100040, SAMN41100041 (PRJNA1105330): typed *wild*. Dried skins of museum specimens (Senckenberg, Stuttgart, Berlin), collected 1900 and 1953 in Honduras, Suriname and Costa Rica. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN07678103 (PRJNA399411): typed *wild*. The Madrean jaguar (MDAZ) of the population study: sampled in the wild in 2009 on the Arizona/Mexico border and sequenced for Zoonomia. The record names the San Diego Zoo Institute for Conservation Research as biomaterial provider. *Evidence:* [doi:10.22541/au.161553131.19371997/v1](https://doi.org/10.22541/au.161553131.19371997/v1); `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN45989871 (PRJNA348348): typed *wild*. Born in 2022 in Iberá National Park, in the reintroduced population. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: Claude-proposed, human-confirmed* · 7 samples (PRJNA348348): typed *captive breeding*. Captive-born, per the SNP-panel paper's list of these animals; one (bPon257) has Amazonian grandparents. Their records give birth at zoos (Villa Dolores, Batán, San Pedro de Colalao), the Criadouro Onça Pintada, or the Iberá reintroduction centre. *Evidence:* [doi:10.1002/ece3.71465](https://doi.org/10.1002/ece3.71465); `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: human* · SAMEA117749119 (PRJEB86104): typed *captive breeding*. The reference individual mPanOnc1 ("Tango"): cultured fibroblasts from an adult male, its habitat recorded as the Reserva Fitozoológica Carlos Pellegrini zoo in Tucumán, Argentina. Reported as captive-born on review. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-16 · sample type** · *decided by: human* · SAMN14122073 (PRJNA512907): typed *captive breeding*. A DNA Zoo sample from Houston Zoo: a female born 1995-12-06 and sampled there in 2015. Reported as captive-born on review. *Evidence:* `sample_qc/biosamples.tsv`.
