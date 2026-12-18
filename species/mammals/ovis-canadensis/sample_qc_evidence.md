# oviCan · *Ovis canadensis* — sample QC

17 samples in `sample_sheet.csv`; reference assembly ARS-UI_OviCan_v2.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **11** of 17 |
| Fail: pool-seq | 6 |
| QC pass, *wild* | 6 |
| QC pass, *lab strain/research colony* | 1 |
| QC pass, *unknown* | 4 |
| Coordinates / place recorded | 6 / 12 |

## Pool-seq (6)

### PRJNA277231 (6)

- **BioProject:** Bighorn sheep genome sequencing for selective sweeps; the description does not mention pooling.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN03387928 | SRGD | [comment] = Pooled DNA from 8 animals collected at Sun River Gibson Dam Montana U… | 6.9 | -0.15 |
| SAMN03387929 | SRCR | [comment] = Pooled DNA from 10 animals collected at Sun River Castle Rock Montana… | 9.8 | -0.34 |
| SAMN03387930 | NT | [comment] = Pooled DNA from 10 animals collected at Grand Teton National Park Nor… | 21.1 | -0.52 |
| SAMN03387931 | ST | [comment] = Pooled DNA from 9 animals collected at Grand Teton National Park Sout… | 14.0 | -0.30 |
| SAMN03387932 | WBN | [comment] = Pooled DNA from 11 animals collected at Whiskey Basin Wyoming USA | 11.6 | -0.43 |
| SAMN03387933 | WBO | [comment] = Pooled DNA from 10 animals collected at Whiskey Basin Wyoming USA | 12.9 | -0.53 |

## Data types and genome samples

### Genome samples (2)

Records that carry the reference individual's ToLID (``) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN07678102 | pass | review: called the reference-genome individual |
| SAMN37320017 | pass | review: called the reference-genome individual |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 6 | PRJNA277231 | Blood pools of 8-10 bighorn sheep each from six herds: Sun River (Gibson Dam, Castle Rock), Montana; Grand Teton National Park (north, south) and Whiskey Basin, Wyoming. CSIRO sequenced them to look for selective sweeps. | BioProject; BioSample |
| wild | 6 | PRJNA764308 | Six male bighorn sheep (bighorn1-5 and bighorn11), strain recorded as 'Wild sheep'. The 2021 paper's Supplementary Data 1 places all six at one site in western Montana and names David W. Coltman as collector. The project records every sample as 12 months old and blood, so those values say nothing about these animals. | BioSample; paper: Communications Biology 2021, [doi:10.1038/s42003-021-02817-4](https://doi.org/10.1038/s42003-021-02817-4), Supplementary Data 1 |
| lab strain/research colony | 1 | PRJNA512907 | A desert bighorn (Ovis canadensis nelsoni) primary fibroblast cell line from the T.C. Hsu Cryo-Zoo at MD Anderson Cancer Center, collected 1977-03-28 and sequenced by DNA Zoo. Typed as a long-term cell line; nothing records the animal's origin. | BioProject; BioSample |
| unknown | 3 | PRJNA160933 | Three bighorn sheep (blood) in Baylor College of Medicine's sheep diversity study, the International Sheep Genomics Consortium's breed resequencing panel (about three animals from each of 43 domestic breeds, plus three bighorn and two Dall sheep), recorded only as 'Sheep breed Ovis canadensis'. No record or paper found gives a place, date or source. | BioProject; BioSample |
| unknown | 1 | PRJNA399410 | BS48 (KB11339), an adult male Peninsular bighorn (O. c. cremnobates) from the San Diego Zoo Frozen Zoo tissue collection, sequenced by the Broad Institute for a Zoonomia draft assembly. Zoonomia's Supplementary Table 3 gives its population as unknown, and no record says where the animal came from. | BioProject; BioSample; paper: Nature 2020, [doi:10.1038/s41586-020-2876-6](https://doi.org/10.1038/s41586-020-2876-6), Supplementary Tables 1 and 3 |

## Location

Coordinates come from sample records, except where the decision log takes them from a paper. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA277231 | 6 | none (6) | geo_loc_name (6) | USA: Whiskey Basin Wyoming (2); USA: Sun River Gibson Dam Montana (1); USA: Sun River Castle Rock Montana (1); USA: Grand Teton National Park North Wyoming (1); +1 more |
| PRJNA764308 | 6 | paper (decision log) (6) | paper (decision log) (6) | USA: western Montana (6) |
| PRJNA160933 | 3 | none (3) | none (3) | – |
| PRJNA399410 | 1 | none (1) | none (1) | – |
| PRJNA512907 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

- **Data use:** 3 samples (reviewer flag) are a pre-publication release; check the project's terms before publishing.

| Sample | QC | Flags |
|---|---|---|
| SAMN03387930 | fail | excess heterozygosity (het_f -0.52) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-14 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `c095c46`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · The six bighorn sheep of the 2021 mouflon paper have no location in their records. Its Supplementary Data 1 gives all six the same site, 47.37 N, 114.26 W, in western Montana. *Evidence:* paper ([doi:10.1038/s42003-021-02817-4](https://doi.org/10.1038/s42003-021-02817-4)), Supplementary Data 1.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 6 samples (PRJNA277231): typed *wild*. Blood pools of 8-10 bighorn sheep each from six herds: Sun River (Gibson Dam, Castle Rock), Montana; Grand Teton National Park (north, south) and Whiskey Basin, Wyoming. CSIRO sequenced them to look for selective sweeps. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 6 samples (PRJNA764308): typed *wild*. Six male bighorn sheep (bighorn1-5 and bighorn11), strain recorded as 'Wild sheep'. The 2021 paper's Supplementary Data 1 places all six at one site in western Montana and names David W. Coltman as collector. The project records every sample as 12 months old and blood, so those values say nothing about these animals. *Evidence:* [doi:10.1038/s42003-021-02817-4](https://doi.org/10.1038/s42003-021-02817-4); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN37320017 (PRJNA512907): typed *lab strain/research colony*. A desert bighorn (Ovis canadensis nelsoni) primary fibroblast cell line from the T.C. Hsu Cryo-Zoo at MD Anderson Cancer Center, collected 1977-03-28 and sequenced by DNA Zoo. Typed as a long-term cell line; nothing records the animal's origin. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMN01000746, SAMN01000747, SAMN01000748 (PRJNA160933): typed *unknown*. Three bighorn sheep (blood) in Baylor College of Medicine's sheep diversity study, the International Sheep Genomics Consortium's breed resequencing panel (about three animals from each of 43 domestic breeds, plus three bighorn and two Dall sheep), recorded only as 'Sheep breed Ovis canadensis'. No record or paper found gives a place, date or source. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: human* · SAMN07678102 (PRJNA399410): typed *unknown*. BS48 (KB11339), an adult male Peninsular bighorn (O. c. cremnobates) from the San Diego Zoo Frozen Zoo tissue collection, sequenced by the Broad Institute for a Zoonomia draft assembly. Zoonomia's Supplementary Table 3 gives its population as unknown, and no record says where the animal came from. *Evidence:* [doi:10.1038/s41586-020-2876-6](https://doi.org/10.1038/s41586-020-2876-6); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
