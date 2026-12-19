# podMur · *Podarcis muralis* — sample QC

312 samples in `sample_sheet.csv`; reference assembly rPodMur119.hap1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **304** of 312 |
| Fail: duplicate | 8 |
| QC pass, *wild* | 304 |
| Coordinates / place recorded | 193 / 312 |

## Duplicates (8)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN18354891 (M151) | SAMN36866724 (GRC) | 0.500 | kinship ≥ 0.49 |
| SAMN18354892 (AS18) | SAMN37118866 (AS18) | 0.500 | identical name "AS18" (isolate, sample name, title of one, sample name of the other) |
| SAMN36866732 (RO) | SAMN37118866 (AS18) | 0.500 | shared library name "AS18" |
| SAMN18354893 (DB13473) | SAMN36866730 (PEN) | 0.500 | kinship ≥ 0.49 |
| SAMN18354894 (NL24) | SAMN37118889 (NL24) | 0.500 | identical name "NL24" (isolate, sample name, title of one, sample name of the other) |
| SAMN36866727 (NL) | SAMN37118889 (NL24) | 0.500 | shared library name "NL24" |
| SAMN36866726 (LE) | SAMN37118886 (LE42) | 0.500 | shared library name "LE42" |
| SAMN36866736 (TU) | SAMN37118920 (PE54) | 0.500 | shared library name "PE54" |

## Data types and genome samples

### Genome samples (2)

Records that carry the reference individual's ToLID (`rPodMur119`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN10786390 | pass | review: called the reference-genome individual |
| SAMN16078633 | pass | review: called the reference-genome individual |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 147 | PRJNA1008404 | Adult males (tail tips) from 20 Italian localities; the paper names this project as its WGS data and says lizards were caught by noosing in the breeding season, 2012 to 2019; every record says ecotype wild. The paper analyses 60 of the project's 147 males. | BioProject; BioSample; paper: Science Advances 2024, [doi:10.1126/sciadv.adk9315](https://doi.org/10.1126/sciadv.adk9315) |
| wild | 114 | PRJEB63068 | Unpublished Sanger Tree of Life population study (pre-publication release): adults sexed and dated across spring 2023 in Switzerland. Nothing says where or how they were collected. | BioProject; BioSample |
| wild | 22 | PRJNA1284928 | Free-living lizards caught by hand or noose in Cincinnati (2007, 2022) and Columbus (2021), Ohio: an introduced population founded in the 1950s from about ten lizards taken from the Lake Garda region of Italy. | BioSample; paper: Molecular Ecology 2026, [doi:10.1111/mec.70288](https://doi.org/10.1111/mec.70288) |
| wild | 20 | PRJNA715201 | Lund wall-lizard genomes: 16 whole genomes from field sampling across the species range, plus four earlier P. muralis genomes (Greece, central Italy, Spain, southern Alps); every record says ecotype wild. | BioSample; paper: Molecular Biology and Evolution 2022, [doi:10.1093/molbev/msab311](https://doi.org/10.1093/molbev/msab311) |
| wild | 6 | PRJNA1284928 | Lizards caught by hand or noose south of Lake Garda, Italy (2009), the native source of the Ohio introduction. | BioSample; paper: Molecular Ecology 2026, [doi:10.1111/mec.70288](https://doi.org/10.1111/mec.70288) |
| wild | 1 | PRJNA515813 | Reference-genome individual: a yellow male from the Pyrenees; the record says wild-caught. | BioSample; paper: PNAS 2019, [doi:10.1073/pnas.1820320116](https://doi.org/10.1073/pnas.1820320116) |
| wild | 1 | PRJNA662234 | Blood sample from SMA-M2-Green, the nigriventris male used for the Lund reference genome; the paper says it was caught at Santa Marinella (SMA) and taken to Lund University. | BioProject; BioSample; paper: Science Advances 2024, [doi:10.1126/sciadv.adk9315](https://doi.org/10.1126/sciadv.adk9315) |
| wild | 1 | PRJNA1268171 | Outgroup (ELT12115, an adult female, tail tip) in a Glasgow study of Zootoca; the paper names this project as its WGS data and says all its animal samples came from wild populations. The record gives a June 2019 collection date and coordinates in the Italian Alps. | BioProject; BioSample; paper: Current Biology 2026, [doi:10.1016/j.cub.2026.07.055](https://doi.org/10.1016/j.cub.2026.07.055) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1008404 | 147 | paper supplementary table (decision log) (147) | birth location (147) | Levanto (32); Poggio Moiano (30); Pietrapiana (12); Saltino (12); +16 more |
| PRJEB63068 | 114 | none (114) | geographic location (country, region) (114) | Switzerland (114) |
| PRJNA1284928 | 28 | paper site table (decision log) (28) | geo_loc_name (28) | USA: Torrence Court, Cincinnati, Ohio (19); Italy: South of L. Guarda, Porta Brescia (6); USA: Downtown Columbus, Ohio (3) |
| PRJNA715201 | 20 | none (4); paper supplementary table (decision log) (16) | birth location (20) | Greece (1); Central Italy (1); Spain (1); Southern Alps (1); +16 more |
| PRJNA515813 | 1 | none (1) | project (1) | Pyrenees (1) |
| PRJNA662234 | 1 | paper supplementary table (decision log) (1) | project (1) | Santa Marinella (1) |
| PRJNA1268171 | 1 | lat_lon (1) | geo_loc_name (1) | Italy: Bagni di Salmone (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

- **Data use:** 114 samples (PRJEB63068) are a pre-publication release; check the project's terms before publishing.

| Sample | QC | Flags |
|---|---|---|
| SAMN16078633 | pass | high depth for the species (81.6×) |
| SAMN36866721 | pass | low depth (9.9×) |
| SAMN36866722 | pass | low depth (9.2×) |
| SAMN36866728 | pass | low depth (9.7×) |
| SAMN36866735 | pass | low depth (9.6×) |
| SAMN37118777 | pass | low depth (9.2×) |
| SAMN37118785 | pass | low depth (9.8×) |
| SAMN37118787 | pass | low depth (9.9×) |
| SAMN37118803 | pass | low depth (9.6×) |
| SAMN37118854 | pass | low depth (9.8×) |
| SAMN37118858 | pass | low depth (10.0×) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-02). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (3 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-11 (review tool 0.2.0a1); reviewer 3 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `2ae9ef5`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · Coordinates for the Ohio study's three sites (Torrence Court, Cincinnati; downtown Columbus; south of Lake Garda) from the paper's site table, matched by the records' place names.
- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · Coordinates for 15 of the 16 Yang et al. 2022 genomes (PRJNA715201) from the MBE supplement, Table S2 (WGS sampling sites), matched by the site code in each record's birth_location. KOP (SAMN36866725) is left out: Table S2 gives 42.5488 N, 13.724 E, while Table S1 gives 45.5488 N, 13.727 E for the same code.
- **2026-12-18 · location** · *decided by: human* · KOP (SAMN36866725) takes the MBE supplement Table S1 coordinates (45.5488 N, 13.727 E; Koper, Slovenia), not Table S2 (42.5488 N, 13.724 E; Abruzzo, Italy). The paper places KOP on the Balkan Peninsula.
- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · Coordinates for the 147 PRJNA1008404 males and the SMA-M2-Green genome male (SAMN16078633) from the same group's population table in Uller et al. 2026, Science, Data S1 (Data S2 for VO, Vaggio) ([doi:10.1126/science.adx3708](https://doi.org/10.1126/science.adx3708)), matched by the population code that starts each isolate name (LE61 is LE, Levanto). Each code carries one birth-location name in the records.
- **2026-12-18 · genome sample** · *decided by: human* · SAMN53186228 (ELT12115) is not a genome sample. A reviewer called it the reference-genome individual, but the Current Biology 2026 paper lists it only as a resequenced outgroup; it is recorded as a female, while the reference (SAMN16078633) is a male; and their KING kinship is -2.72.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 147 samples (PRJNA1008404): typed *wild*. Adult males (tail tips) from 20 Italian localities; the paper names this project as its WGS data and says lizards were caught by noosing in the breeding season, 2012 to 2019; every record says ecotype wild. The paper analyses 60 of the project's 147 males. *Evidence:* [doi:10.1126/sciadv.adk9315](https://doi.org/10.1126/sciadv.adk9315); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · 114 samples (PRJEB63068): typed *wild*. Unpublished Sanger Tree of Life population study (pre-publication release): adults sexed and dated across spring 2023 in Switzerland. Nothing says where or how they were collected. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 22 samples (PRJNA1284928): typed *wild*. Free-living lizards caught by hand or noose in Cincinnati (2007, 2022) and Columbus (2021), Ohio: an introduced population founded in the 1950s from about ten lizards taken from the Lake Garda region of Italy. *Evidence:* [doi:10.1111/mec.70288](https://doi.org/10.1111/mec.70288); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 20 samples (PRJNA715201): typed *wild*. Lund wall-lizard genomes: 16 whole genomes from field sampling across the species range, plus four earlier P. muralis genomes (Greece, central Italy, Spain, southern Alps); every record says ecotype wild. *Evidence:* [doi:10.1093/molbev/msab311](https://doi.org/10.1093/molbev/msab311); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 6 samples (PRJNA1284928): typed *wild*. Lizards caught by hand or noose south of Lake Garda, Italy (2009), the native source of the Ohio introduction. *Evidence:* [doi:10.1111/mec.70288](https://doi.org/10.1111/mec.70288); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN10786390 (PRJNA515813): typed *wild*. Reference-genome individual: a yellow male from the Pyrenees; the record says wild-caught. *Evidence:* [doi:10.1073/pnas.1820320116](https://doi.org/10.1073/pnas.1820320116); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN16078633 (PRJNA662234): typed *wild*. Blood sample from SMA-M2-Green, the nigriventris male used for the Lund reference genome; the paper says it was caught at Santa Marinella (SMA) and taken to Lund University. *Evidence:* [doi:10.1126/sciadv.adk9315](https://doi.org/10.1126/sciadv.adk9315); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN53186228 (PRJNA1268171): typed *wild*. Outgroup (ELT12115, an adult female, tail tip) in a Glasgow study of Zootoca; the paper names this project as its WGS data and says all its animal samples came from wild populations. The record gives a June 2019 collection date and coordinates in the Italian Alps. *Evidence:* [doi:10.1016/j.cub.2026.07.055](https://doi.org/10.1016/j.cub.2026.07.055); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
