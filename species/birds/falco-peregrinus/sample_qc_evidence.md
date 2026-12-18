# falPer · *Falco peregrinus* — sample QC

91 samples in `sample_sheet.csv`; reference assembly bFalPer1.pri.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **83** of 91 |
| Fail: QC problem | 8 |
| QC pass, *wild* | 83 |
| Coordinates / place recorded | 7 / 89 |

## QC problems (8)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN17120983 | Yamal3 | low depth (4.5×) | 2 of 2 | 4.5 | 0.227 | 99.8 |
| SAMN17125938 | Yamal4 | low depth (4.5×) | 2 of 2 | 4.5 | 0.230 | 99.8 |
| SAMN17141518 | Kolyma-2 | low depth (3.7×) | 2 of 2 | 3.7 | 0.236 | 99.8 |
| SAMN17141580 | Kolyma-3 | low depth (4.6×) | 2 of 2 | 4.6 | 0.214 | 99.8 |
| SAMN35674410 | Fp_macropus_Australia_PEFAVIC206 | low depth (2.4×) | 2 of 2 | 2.4 | 0.418 | 98.2 |
| SAMN35674430 | Fp_peregrinator_India_JJ-011 | low depth (4.7×) | 2 of 2 | 4.7 | 0.215 | 99.7 |
| SAMN36403199 | Fpj-4 | low depth (4.4×) | 2 of 2 | 4.4 | 0.306 | 99.9 |
| SAMN36403200 | Fpj-5 | low depth (4.5×) | 2 of 2 | 4.5 | 0.302 | 99.9 |

## Data types and genome samples

### Genome samples (1)

Records that carry the reference individual's ToLID (`bFalPer1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN24625194 | pass | review: called the reference-genome individual |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 53 | PRJNA979930 | Peregrines of all subspecies from the 2023 subspecies survey: per the paper, blood from wild-caught falcons and toe-pads from museum specimens (seven, collected 1884-1959). The paper says it took no samples from the midwestern and eastern United States or Germany, where captive-reared birds of mixed subspecies ancestry were released. Two birds (Falco54, FALCO8) have no recorded place; the paper's Table S1 may give it, but its supplement could not be downloaded. | BioSample; paper: Ecology and Evolution 2023, [doi:10.1002/ece3.10347](https://doi.org/10.1002/ece3.10347) |
| wild | 11 | PRJNA686418 | Blood from juvenile peregrines of the Yamal breeding population in the Eurasian Arctic, sequenced for the 2021 study of migration routes that also satellite-tracked birds from these populations. The place is the population named in each sample name. | BioSample; paper: Nature 2021, [doi:10.1038/s41586-021-03265-0](https://doi.org/10.1038/s41586-021-03265-0) |
| wild | 10 | PRJNA686418 | Blood from juvenile peregrines of the Kola breeding population in the Eurasian Arctic, sequenced for the 2021 study of migration routes that also satellite-tracked birds from these populations. The place is the population named in each sample name. | BioSample; paper: Nature 2021, [doi:10.1038/s41586-021-03265-0](https://doi.org/10.1038/s41586-021-03265-0) |
| wild | 9 | PRJNA686418 | Blood from juvenile peregrines of the Kolyma breeding population in the Eurasian Arctic, sequenced for the 2021 study of migration routes that also satellite-tracked birds from these populations. The place is the population named in each sample name. | BioSample; paper: Nature 2021, [doi:10.1038/s41586-021-03265-0](https://doi.org/10.1038/s41586-021-03265-0) |
| wild | 5 | PRJNA686418 | Blood from juvenile peregrines of the Kolguev breeding population in the Eurasian Arctic, sequenced for the 2021 study of migration routes that also satellite-tracked birds from these populations. The place is the population named in each sample name. | BioSample; paper: Nature 2021, [doi:10.1038/s41586-021-03265-0](https://doi.org/10.1038/s41586-021-03265-0) |
| wild | 1 | PRJDB7811 | NIES endangered-species genome project: DNA from cells cultured from the skin of a free-living peregrine accidentally killed in Gifu, Japan (2006). | BioProject; BioSample |
| wild | 1 | PRJNA794321 | Female F. p. peregrinus seen at Al Aseefa Falcon Hospital, Dubai; the 10x genome paper's sample table lists it as wild, originating from Mongolia (blood taken during routine veterinary care). | BioSample; paper: Genome Biology and Evolution 2022, [doi:10.1093/gbe/evac090](https://doi.org/10.1093/gbe/evac090) |
| wild | 1 | PRJNA794321 | Female black shaheen (F. p. peregrinator) seen at Dubai Falcon Center; the 10x genome paper's sample table lists it as wild, originating from Pakistan (blood taken during routine veterinary care). | BioSample; paper: Genome Biology and Evolution 2022, [doi:10.1093/gbe/evac090](https://doi.org/10.1093/gbe/evac090) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA979930 | 53 | none (46); lat_lon (7) | geo_loc_name (51); none (2) | Chile: Straits of Magellen (3); Australia: near Perth (3); Falkland Islands (Islas Malvinas): East Falkland Island (2); Japan: Iwoto (2); +35 more |
| PRJNA686418 | 35 | none (35) | project (35) | Russia: Yamal Peninsula (11); Russia: Kola Peninsula (10); Russia: Kolyma (9); Russia: Kolguev Island (5) |
| PRJNA794321 | 2 | none (2) | project (2) | Mongolia (1); Pakistan (1) |
| PRJDB7811 | 1 | none (1) | geo_loc_name (1) | Japan: Gifu (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN17117209 | pass | excess heterozygosity (het_f -0.46) |
| SAMN24625190 | pass | high missingness (f_miss 0.25) |
| SAMN35616034 | pass | excess heterozygosity (het_f -0.44) |
| SAMN35616037 | pass | excess heterozygosity (het_f -0.18) |
| SAMN35674429 | pass | excess heterozygosity (het_f -0.39) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-14 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `1443075`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 53 samples (PRJNA979930): typed *wild*. Peregrines of all subspecies from the 2023 subspecies survey: per the paper, blood from wild-caught falcons and toe-pads from museum specimens (seven, collected 1884-1959). The paper says it took no samples from the midwestern and eastern United States or Germany, where captive-reared birds of mixed subspecies ancestry were released. Two birds (Falco54, FALCO8) have no recorded place; the paper's Table S1 may give it, but its supplement could not be downloaded. *Evidence:* [doi:10.1002/ece3.10347](https://doi.org/10.1002/ece3.10347); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 11 samples (PRJNA686418): typed *wild*. Blood from juvenile peregrines of the Yamal breeding population in the Eurasian Arctic, sequenced for the 2021 study of migration routes that also satellite-tracked birds from these populations. The place is the population named in each sample name. *Evidence:* [doi:10.1038/s41586-021-03265-0](https://doi.org/10.1038/s41586-021-03265-0); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 10 samples (PRJNA686418): typed *wild*. Blood from juvenile peregrines of the Kola breeding population in the Eurasian Arctic, sequenced for the 2021 study of migration routes that also satellite-tracked birds from these populations. The place is the population named in each sample name. *Evidence:* [doi:10.1038/s41586-021-03265-0](https://doi.org/10.1038/s41586-021-03265-0); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 9 samples (PRJNA686418): typed *wild*. Blood from juvenile peregrines of the Kolyma breeding population in the Eurasian Arctic, sequenced for the 2021 study of migration routes that also satellite-tracked birds from these populations. The place is the population named in each sample name. *Evidence:* [doi:10.1038/s41586-021-03265-0](https://doi.org/10.1038/s41586-021-03265-0); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJNA686418): typed *wild*. Blood from juvenile peregrines of the Kolguev breeding population in the Eurasian Arctic, sequenced for the 2021 study of migration routes that also satellite-tracked birds from these populations. The place is the population named in each sample name. *Evidence:* [doi:10.1038/s41586-021-03265-0](https://doi.org/10.1038/s41586-021-03265-0); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMD00156794 (PRJDB7811): typed *wild*. NIES endangered-species genome project: DNA from cells cultured from the skin of a free-living peregrine accidentally killed in Gifu, Japan (2006). *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN24625190 (PRJNA794321): typed *wild*. Female F. p. peregrinus seen at Al Aseefa Falcon Hospital, Dubai; the 10x genome paper's sample table lists it as wild, originating from Mongolia (blood taken during routine veterinary care). *Evidence:* [doi:10.1093/gbe/evac090](https://doi.org/10.1093/gbe/evac090); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN24625194 (PRJNA794321): typed *wild*. Female black shaheen (F. p. peregrinator) seen at Dubai Falcon Center; the 10x genome paper's sample table lists it as wild, originating from Pakistan (blood taken during routine veterinary care). *Evidence:* [doi:10.1093/gbe/evac090](https://doi.org/10.1093/gbe/evac090); `sample_qc/biosamples.tsv`.
