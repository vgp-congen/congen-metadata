# angAng · *Anguilla anguilla* — sample QC

58 samples in `sample_sheet.csv`; reference assembly fAngAng1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **57** of 58 |
| Fail: non-WGS data | 1 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 57 |
| Coordinates / place recorded | 6 / 58 |

Some samples fail for more than one reason.

## Non-WGS data (1)

### Hi-C or Chicago (1; source: run library name)

Run library hic_A_anguilla; the BioSample storage note says the blood was used for Hi-C library construction.

| Sample | Name | Run library names |
|---|---|---|
| SAMN17394405 | YG-23Dec2018 | hic_A_anguilla |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN17394405 | YG-23Dec2018 | genotype missingness above the pipeline limit (f_miss 0.99), low depth (0.4×), missingness high for its depth (f_miss 0.99 at 0.4×) | 2 of 2 | 0.4 | 0.993 | 13.8 |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN12623627 | European eel sample for G10K-VGP reference genome | fAngAng1_10x_2, fAngAng1_10x_1 | pass |

### Genome samples (1)

Records that carry the reference individual's ToLID (`fAngAng1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN12623627 | pass | LibraryName: fAngAng1_10x_2; LibraryName: fAngAng1_10x_1; and 2 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 50 | PRJNA812038 | 39 glass eels and 11 adults from seven localities across Europe and North Africa (Burrishoole, Ellidaar, Stokkseyri, Gironde, Ringhals, Sebou, Valencia), collected 2001–2016, for a study of genetic and methylation variation across the range. European eels cannot be bred in captivity, so every eel is wild-born. | BioSample; paper: Molecular Ecology 2022, [doi:10.1111/mec.16586](https://doi.org/10.1111/mec.16586) (abstract); paper: PLoS ONE 2012, [doi:10.1371/journal.pone.0032231](https://doi.org/10.1371/journal.pone.0032231) |
| wild | 3 | PRJNA668259 | Young eels from the River Severn (2002) and Ringhals on the Swedish west coast (2019), from an existing range-wide eel collection plus new west-coast samples, collected by the Swedish University of Agricultural Sciences; most samples in the study are glass eels. | BioSample; paper: PNAS 2021, [doi:10.1073/pnas.2022620118](https://doi.org/10.1073/pnas.2022620118) |
| wild | 2 | PRJNA554219 | Two European eels for a speciation study of the Atlantic eels: EU_1 from Ringhals, Sweden (2001), and EU_2 (2014), whose record gives coordinates but no place. | BioSample; paper: Molecular Ecology 2020, [doi:10.1111/mec.15342](https://doi.org/10.1111/mec.15342) (abstract) |
| wild | 1 | PRJNA73577 | The first genome-assembly individual: a female juvenile (yellow) eel caught in brackish Lake Veere, the Netherlands, in December 2009. | BioSample; paper: PLoS ONE 2012, [doi:10.1371/journal.pone.0032231](https://doi.org/10.1371/journal.pone.0032231) |
| wild | 1 | PRJNA1007610 | The reference individual fAngAng1: an adult collected from the Elbe River, Czech Republic, on 29 November 2018, with coordinates. European eels cannot be bred in captivity, so it is wild-born. | BioSample; paper: PLoS ONE 2012, [doi:10.1371/journal.pone.0032231](https://doi.org/10.1371/journal.pone.0032231) |
| wild | 1 | PRJNA693699 | The Hi-C individual: an adult whose blood was collected at Grand-Lieu lake, France, on 23 December 2018. | BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA812038 | 50 | none (50) | geo_loc_name (50) | Ireland: Burrishoole (12); Spain: Valencia (10); Morocco: Oved Sebou (7); Iceland: Stokkseyri (6); +3 more |
| PRJNA668259 | 3 | lat_lon (3) | geo_loc_name (3) | United Kingdom: Severn river (2); Sweden: Ringhals (1) |
| PRJNA554219 | 2 | lat_lon (1); decision log (corrected) (1) | geo_loc_name (1); decision log (corrected) (1) | Sweden: Ringhals (1); Sargasso Sea (1) |
| PRJNA73577 | 1 | none (1) | country (1) | Netherlands: Lake Veere (1) |
| PRJNA1007610 | 1 | lat_lon (1) | geo_loc_name (1) | Czech Republic: Elbe River (1) |
| PRJNA693699 | 1 | none (1) | geo_loc_name (1) | France: Grand-Lieu lake (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN26366609 | pass | excess heterozygosity (het_f -0.12) |

## Sources

- **GenomeArk QC files** (9), copied 2026-12-17 into `sample_qc/genomeark/`: 9 of 9 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-10 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-10 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `8f07533`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · location** · *decided by: human* · SAMN12257744 (EU_2) records coordinates 24.67 N 62.50 E and no place. That point lies in the Arabian Sea, outside the species' range. European eels spawn in the Sargasso Sea, and 24.67 N 62.50 W lies within it, so the longitude's hemisphere is taken to be a recording error and corrected to 62.50 W, with the place Sargasso Sea. The project's paper is not open access, so no published coordinate confirms the correction. *Evidence:* `sample_qc/biosamples.tsv` (lat_lon); Nikolic et al. 2020, Molecular Ecology, [doi:10.1111/mec.15342](https://doi.org/10.1111/mec.15342).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 50 samples (PRJNA812038): typed *wild*. 39 glass eels and 11 adults from seven localities across Europe and North Africa (Burrishoole, Ellidaar, Stokkseyri, Gironde, Ringhals, Sebou, Valencia), collected 2001–2016, for a study of genetic and methylation variation across the range. European eels cannot be bred in captivity, so every eel is wild-born. *Evidence:* [doi:10.1111/mec.16586](https://doi.org/10.1111/mec.16586); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN16492506, SAMN16492519, SAMN16492742 (PRJNA668259): typed *wild*. Young eels from the River Severn (2002) and Ringhals on the Swedish west coast (2019), from an existing range-wide eel collection plus new west-coast samples, collected by the Swedish University of Agricultural Sciences; most samples in the study are glass eels. *Evidence:* [doi:10.1073/pnas.2022620118](https://doi.org/10.1073/pnas.2022620118); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12257743, SAMN12257744 (PRJNA554219): typed *wild*. Two European eels for a speciation study of the Atlantic eels: EU_1 from Ringhals, Sweden (2001), and EU_2 (2014), whose record gives coordinates but no place. *Evidence:* [doi:10.1111/mec.15342](https://doi.org/10.1111/mec.15342); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN02777865 (PRJNA73577): typed *wild*. The first genome-assembly individual: a female juvenile (yellow) eel caught in brackish Lake Veere, the Netherlands, in December 2009. *Evidence:* [doi:10.1371/journal.pone.0032231](https://doi.org/10.1371/journal.pone.0032231); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12623627 (PRJNA1007610): typed *wild*. The reference individual fAngAng1: an adult collected from the Elbe River, Czech Republic, on 29 November 2018, with coordinates. European eels cannot be bred in captivity, so it is wild-born. *Evidence:* [doi:10.1371/journal.pone.0032231](https://doi.org/10.1371/journal.pone.0032231); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN17394405 (PRJNA693699): typed *wild*. The Hi-C individual: an adult whose blood was collected at Grand-Lieu lake, France, on 23 December 2018. *Evidence:* `sample_qc/biosamples.tsv`.
