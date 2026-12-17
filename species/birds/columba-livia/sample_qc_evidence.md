# colLiv · *Columba livia* — sample QC

227 samples in `sample_sheet.csv`; reference assembly bColLiv1.pat.W.v2.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **222** of 227 |
| Fail: duplicate | 5 |
| QC pass, *cross/hybrid* | 1 |
| QC pass, *domesticated* | 218 |
| QC pass, *introduced/feral* | 2 |
| QC pass, *other species* | 1 |
| Coordinates / place recorded | 2 / 19 |

## Duplicates (5)

KING ≥ 0.49, or KING > 0.354 with name-match evidence. The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN00993252 (BGI_PI-4) | SAMN00993251 (BGI_PI-3) | 0.471 | shared library name "PIGikpDAWDIAAPE"; same name apart from a trailing number (BGI_PI-4 / BGI_PI-3) |
| SAMN00993253 (BGI_PI-5) | SAMN00993251 (BGI_PI-3) | 0.464 | same name apart from a trailing number (BGI_PI-5 / BGI_PI-3) |
| SAMN00993250 (BGI_PI-2) | SAMN00993251 (BGI_PI-3) | 0.463 | same name apart from a trailing number (BGI_PI-3 / BGI_PI-2) |
| SAMN00993249 (BGI_PI-1) | SAMN00993251 (BGI_PI-3) | 0.456 | same name apart from a trailing number (BGI_PI-3 / BGI_PI-1) |
| SAMN00993254 (BGI_PI-6) | SAMN00993251 (BGI_PI-3) | 0.455 | same name apart from a trailing number (BGI_PI-6 / BGI_PI-3) |

## Data types and genome samples

### Genome samples (2)

Records that carry the reference individual's ToLID (`bColLiv1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN43039852 | pass | SampleName: Animal sample from mother bColLiv2 of Columba liv…; [comment]: The rock pigeon is a member of the bird family Co…; and 1 more |
| SAMN43039853 | pass | SampleName: Animal sample from father bColLiv3 of Columba liv…; [comment]: The rock pigeon is a member of the bird family Co…; and 1 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| cross/hybrid | 1 | PRJNA428271 | Recorded as a parlor roller x racing homer F2 (band MDS349), in the Shapiro lab's wing-pattern project. | BioSample; paper: eLife 2018, [doi:10.7554/eLife.34803](https://doi.org/10.7554/eLife.34803) |
| domesticated | 81 | PRJNA682513 | Breed recorded as racing pigeon, in a project on eye color in domestic pigeons. | BioProject; BioSample |
| domesticated | 54 | PRJNA680754 | Named domestic breeds (racing homer, owls, tumblers, frills and others), in a project on craniofacial variation in domestic pigeons. | BioProject; BioSample |
| domesticated | 29 | PRJNA167554 | Named domestic breed in the breed field. The genome project's paper resequenced 38 birds from 36 domestic breeds, plus two feral pigeons and a hill pigeon. | BioSample; paper: Science 2013, [doi:10.1126/science.1230422](https://doi.org/10.1126/science.1230422) |
| domesticated | 18 | PRJNA513877 | Named domestic breeds (trumpeters, tumblers, owls, pouters and others), in a rock pigeon resequencing project. | BioProject; BioSample |
| domesticated | 13 | PRJNA986561 | Named domestic breeds (rollers, tumblers and others), in a project on piebald patterning in domestic pigeons. | BioProject; BioSample |
| domesticated | 8 | PRJNA428271 | Named domestic breeds (ice pigeon, Modena, racing homer, archangel, Chinese owl, Birmingham roller, Old Dutch capuchine) in the Shapiro lab's wing-pattern project. | BioSample; paper: eLife 2018, [doi:10.7554/eLife.34803](https://doi.org/10.7554/eLife.34803) |
| domesticated | 6 | PRJNA167554 | BGI_PI-1 to BGI_PI-6 are one bird: six runs from three short-insert libraries that share one library-name prefix (insert sizes about 160, 480 and 750 bp), with KING 0.44-0.47 between them. Their records hold no breed ('Generic sample'). The genome project's paper sequenced its reference from a male Danish tumbler, and the reference assembly's BioSample (SAMN02981415) is a Danish tumbler bred in Vordingborg, Denmark; this library set is probably that bird, but the records do not say so. | BioSample; paper: Science 2013, [doi:10.1126/science.1230422](https://doi.org/10.1126/science.1230422) |
| domesticated | 6 | PRJNA427400 | Breed recorded as racing, in a racing-pigeon genome and transcriptome project. | BioProject; BioSample |
| domesticated | 4 | PRJNA532675 | Breeds recorded as Shiraz tumbler and homing pigeon. | BioSample |
| domesticated | 1 | PRJNA837397 | The project's paper sequenced one rock pigeon, which it names Columba livia var. domestica, alongside Korean hill pigeons and oriental turtle doves. | BioProject; paper: Genes & Genomics 2022, [doi:10.1007/s13258-022-01288-z](https://doi.org/10.1007/s13258-022-01288-z) |
| domesticated | 1 | PRJNA1003477 | A homer from Utah (isolate 18282X1_RAH_MDS_004_M), sequenced for a genome assembly. | BioProject; BioSample |
| domesticated | 1 | PRJNA1145953 | A racing homer from Davis, California (bColLiv2), the mother of the VGP reference bird bColLiv1. | BioProject; BioSample |
| domesticated | 1 | PRJNA1145944 | A racing homer from Davis, California (bColLiv3), the father of the VGP reference bird bColLiv1. | BioProject; BioSample |
| introduced/feral | 1 | PRJNA167554 | Breed recorded as 'Feral (Salt Lake City, Utah, USA)'. The genome project's paper resequenced two feral pigeons, which it describes as free-living birds descended from escaped domestics. | BioSample; paper: Science 2013, [doi:10.1126/science.1230422](https://doi.org/10.1126/science.1230422) |
| introduced/feral | 1 | PRJNA167554 | Breed recorded as 'Feral (Lake Anna, Virginia, USA)'. The genome project's paper resequenced two feral pigeons, which it describes as free-living birds descended from escaped domestics. | BioSample; paper: Science 2013, [doi:10.1126/science.1230422](https://doi.org/10.1126/science.1230422) |
| other species | 1 | PRJNA167554 | Titled Columba rupestris and described as an Eastern Rock Pigeon (hill pigeon), a Burke Museum specimen (UWBM 59803) collected in Mongolia in 1998; the organism field says C. livia. The genome project's paper used C. rupestris as the outgroup. | BioSample; paper: Science 2013, [doi:10.1126/science.1230422](https://doi.org/10.1126/science.1230422) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA682513 | 81 | none (81) | none (81) | – |
| PRJNA680754 | 54 | none (54) | none (54) | – |
| PRJNA167554 | 38 | none (38) | none (35); project (3) | Mongolia (1); USA: Utah, Salt Lake City (1); USA: Virginia, Lake Anna (1) |
| PRJNA513877 | 18 | none (18) | none (18) | – |
| PRJNA986561 | 13 | none (13) | geo_loc_name (13) | USA: Utah (13) |
| PRJNA428271 | 9 | none (9) | none (9) | – |
| PRJNA427400 | 6 | none (6) | none (6) | – |
| PRJNA532675 | 4 | none (4) | none (4) | – |
| PRJNA837397 | 1 | none (1) | none (1) | – |
| PRJNA1003477 | 1 | none (1) | geo_loc_name (1) | USA: Utah (1) |
| PRJNA1145953 | 1 | lat_lon (1) | geo_loc_name (1) | USA: Davis, California (1) |
| PRJNA1145944 | 1 | lat_lon (1) | geo_loc_name (1) | USA: Davis, California (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN00993251 | pass | high missingness (f_miss 0.20) |
| SAMN01057534 | pass | high missingness (f_miss 0.23) |
| SAMN01057539 | pass | high missingness (f_miss 0.26) |
| SAMN01057540 | pass | high missingness (f_miss 0.20) |
| SAMN01057541 | pass | high missingness (f_miss 0.23) |
| SAMN01057542 | pass | high missingness (f_miss 0.22) |
| SAMN01057543 | pass | high missingness (f_miss 0.22) |
| SAMN01057544 | pass | high missingness (f_miss 0.21) |
| SAMN01057546 | pass | high missingness (f_miss 0.21) |
| SAMN01057548 | pass | high missingness (f_miss 0.21) |
| SAMN01057550 | pass | high missingness (f_miss 0.20) |
| SAMN01057552 | pass | high missingness (f_miss 0.20) |
| SAMN01057554 | pass | high missingness (f_miss 0.20) |
| SAMN01057555 | pass | high missingness (f_miss 0.22) |
| SAMN01057557 | pass | high missingness (f_miss 0.20) |
| SAMN01057558 | pass | high missingness (f_miss 0.22) |
| SAMN01057559 | pass | high missingness (f_miss 0.20) |
| SAMN01057560 | pass | high missingness (f_miss 0.20) |
| SAMN01057561 | pass | high missingness (f_miss 0.23) |
| SAMN01057562 | pass | high missingness (f_miss 0.21) |
| SAMN01057563 | pass | high missingness (f_miss 0.21) |
| SAMN01057564 | pass | high missingness (f_miss 0.20) |
| SAMN01057565 | pass | high missingness (f_miss 0.21) |
| SAMN01057566 | pass | high missingness (f_miss 0.21) |
| SAMN01057569 | pass | high missingness (f_miss 0.23) |
| SAMN01057570 | pass | high missingness (f_miss 0.22) |
| SAMN01057572 | pass | high missingness (f_miss 0.23) |
| SAMN10715652 | pass | high missingness (f_miss 0.21) |
| SAMN17005599 | pass | high missingness (f_miss 0.24) |
| SAMN17005601 | pass | high missingness (f_miss 0.22) |
| SAMN17005602 | pass | high missingness (f_miss 0.23) |
| SAMN17005603 | pass | high missingness (f_miss 0.20) |
| SAMN17005604 | pass | high missingness (f_miss 0.17) |
| SAMN17005605 | pass | high missingness (f_miss 0.21) |
| SAMN17005606 | pass | high missingness (f_miss 0.22) |
| SAMN17005608 | pass | high missingness (f_miss 0.23) |
| SAMN17005609 | pass | high missingness (f_miss 0.21) |
| SAMN17005611 | pass | high missingness (f_miss 0.21) |
| SAMN17005612 | pass | high missingness (f_miss 0.21) |
| SAMN17005613 | pass | high missingness (f_miss 0.20) |
| SAMN17005614 | pass | high missingness (f_miss 0.21) |
| SAMN17005615 | pass | high missingness (f_miss 0.19) |
| SAMN17005616 | pass | high missingness (f_miss 0.21) |
| SAMN17005617 | pass | high missingness (f_miss 0.20) |
| SAMN17005618 | pass | high missingness (f_miss 0.18); excess heterozygosity (het_f -0.41) |
| SAMN17005619 | pass | high missingness (f_miss 0.20) |
| SAMN17005620 | pass | high missingness (f_miss 0.20) |
| SAMN17005621 | pass | high missingness (f_miss 0.20) |
| SAMN17005622 | pass | high missingness (f_miss 0.23) |
| SAMN17005623 | pass | high missingness (f_miss 0.22) |
| SAMN17005624 | pass | high missingness (f_miss 0.21) |
| SAMN17005625 | pass | high missingness (f_miss 0.22) |
| SAMN17005626 | pass | high missingness (f_miss 0.22) |
| SAMN17005627 | pass | high missingness (f_miss 0.21) |
| SAMN17005629 | pass | high missingness (f_miss 0.18) |
| SAMN17005630 | pass | high missingness (f_miss 0.19) |
| SAMN17005631 | pass | high missingness (f_miss 0.24) |
| SAMN17005632 | pass | high missingness (f_miss 0.24) |
| SAMN17005633 | pass | high missingness (f_miss 0.20) |
| SAMN17005634 | pass | high missingness (f_miss 0.20) |
| SAMN17005635 | pass | high missingness (f_miss 0.19) |
| SAMN17005636 | pass | high missingness (f_miss 0.26) |
| SAMN17005637 | pass | high missingness (f_miss 0.20) |
| SAMN17005638 | pass | high missingness (f_miss 0.22) |
| SAMN17005639 | pass | high missingness (f_miss 0.24) |
| SAMN17005640 | pass | high missingness (f_miss 0.23) |
| SAMN17005641 | pass | high missingness (f_miss 0.25) |
| SAMN17005642 | pass | high missingness (f_miss 0.21) |
| SAMN17005643 | pass | high missingness (f_miss 0.24) |
| SAMN17005644 | pass | high missingness (f_miss 0.18) |
| SAMN17005645 | pass | high missingness (f_miss 0.17) |
| SAMN17005646 | pass | high missingness (f_miss 0.21) |
| SAMN17005647 | pass | high missingness (f_miss 0.18) |
| SAMN17005648 | pass | high missingness (f_miss 0.21) |
| SAMN17005649 | pass | high missingness (f_miss 0.24) |
| SAMN17005650 | pass | high missingness (f_miss 0.28) |
| SAMN17005651 | pass | high missingness (f_miss 0.20) |
| SAMN17005652 | pass | high missingness (f_miss 0.20) |
| SAMN17005653 | pass | high missingness (f_miss 0.23) |
| SAMN17005655 | pass | high missingness (f_miss 0.17) |
| SAMN17005656 | pass | high missingness (f_miss 0.25) |
| SAMN17005657 | pass | high missingness (f_miss 0.22) |
| SAMN17005659 | pass | high missingness (f_miss 0.23) |
| SAMN17005660 | pass | high missingness (f_miss 0.21) |
| SAMN17005661 | pass | high missingness (f_miss 0.18) |
| SAMN17005663 | pass | high missingness (f_miss 0.24) |
| SAMN17005664 | pass | high missingness (f_miss 0.21) |
| SAMN17005666 | pass | high missingness (f_miss 0.25) |
| SAMN17005667 | pass | high missingness (f_miss 0.25) |
| SAMN17005668 | pass | high missingness (f_miss 0.26) |
| SAMN17005669 | pass | high missingness (f_miss 0.23) |
| SAMN17005670 | pass | high missingness (f_miss 0.22) |
| SAMN17005671 | pass | high missingness (f_miss 0.21) |
| SAMN17005673 | pass | high missingness (f_miss 0.25) |
| SAMN17005674 | pass | high missingness (f_miss 0.22) |
| SAMN17005675 | pass | high missingness (f_miss 0.27) |
| SAMN17005676 | pass | high missingness (f_miss 0.28) |
| SAMN17005677 | pass | high missingness (f_miss 0.22) |
| SAMN17005679 | pass | high missingness (f_miss 0.25) |
| SAMN17005680 | pass | high missingness (f_miss 0.19) |
| SAMN17005682 | pass | high missingness (f_miss 0.22) |
| SAMN17005683 | pass | high missingness (f_miss 0.23) |
| SAMN17005684 | pass | high missingness (f_miss 0.24) |
| SAMN17005685 | pass | high missingness (f_miss 0.22) |
| SAMN17005686 | pass | high missingness (f_miss 0.21) |
| SAMN17005687 | pass | high missingness (f_miss 0.22) |
| SAMN17005688 | pass | high missingness (f_miss 0.24) |
| SAMN17005689 | pass | high missingness (f_miss 0.24) |
| SAMN17005690 | pass | high missingness (f_miss 0.23) |
| SAMN35842927 | pass | high duplicate rate (34%) |
| SAMN35842928 | pass | high duplicate rate (30%) |
| SAMN35842929 | pass | high duplicate rate (29%) |
| SAMN35842930 | pass | high duplicate rate (34%) |
| SAMN35842931 | pass | high duplicate rate (30%) |
| SAMN35842932 | pass | high duplicate rate (30%) |
| SAMN35842933 | pass | high duplicate rate (28%) |
| SAMN35842934 | pass | high duplicate rate (30%) |
| SAMN35842935 | pass | high duplicate rate (31%) |
| SAMN35842936 | pass | high duplicate rate (32%) |
| SAMN35842937 | pass | high duplicate rate (30%) |
| SAMN35842938 | pass | high duplicate rate (31%) |
| SAMN35842939 | pass | high duplicate rate (32%) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-28). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-08 (review tool 0.2.0a1); reviewer 2 finished 2026-12-08 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `89645fb`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN08286836 (PRJNA428271): typed *cross/hybrid*. Recorded as a parlor roller x racing homer F2 (band MDS349), in the Shapiro lab's wing-pattern project. *Evidence:* [doi:10.7554/eLife.34803](https://doi.org/10.7554/eLife.34803); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 81 samples (PRJNA682513): typed *domesticated*. Breed recorded as racing pigeon, in a project on eye color in domestic pigeons. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 54 samples (PRJNA680754): typed *domesticated*. Named domestic breeds (racing homer, owls, tumblers, frills and others), in a project on craniofacial variation in domestic pigeons. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 29 samples (PRJNA167554): typed *domesticated*. Named domestic breed in the breed field. The genome project's paper resequenced 38 birds from 36 domestic breeds, plus two feral pigeons and a hill pigeon. *Evidence:* [doi:10.1126/science.1230422](https://doi.org/10.1126/science.1230422); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 18 samples (PRJNA513877): typed *domesticated*. Named domestic breeds (trumpeters, tumblers, owls, pouters and others), in a rock pigeon resequencing project. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 13 samples (PRJNA986561): typed *domesticated*. Named domestic breeds (rollers, tumblers and others), in a project on piebald patterning in domestic pigeons. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 8 samples (PRJNA428271): typed *domesticated*. Named domestic breeds (ice pigeon, Modena, racing homer, archangel, Chinese owl, Birmingham roller, Old Dutch capuchine) in the Shapiro lab's wing-pattern project. *Evidence:* [doi:10.7554/eLife.34803](https://doi.org/10.7554/eLife.34803); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 6 samples (PRJNA167554): typed *domesticated*. BGI_PI-1 to BGI_PI-6 are one bird: six runs from three short-insert libraries that share one library-name prefix (insert sizes about 160, 480 and 750 bp), with KING 0.44-0.47 between them. Their records hold no breed ('Generic sample'). The genome project's paper sequenced its reference from a male Danish tumbler, and the reference assembly's BioSample (SAMN02981415) is a Danish tumbler bred in Vordingborg, Denmark; this library set is probably that bird, but the records do not say so. *Evidence:* [doi:10.1126/science.1230422](https://doi.org/10.1126/science.1230422); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 6 samples (PRJNA427400): typed *domesticated*. Breed recorded as racing, in a racing-pigeon genome and transcriptome project. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12697399, SAMN12697424, SAMN12697476, SAMN12697536 (PRJNA532675): typed *domesticated*. Breeds recorded as Shiraz tumbler and homing pigeon. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN28200689 (PRJNA837397): typed *domesticated*. The project's paper sequenced one rock pigeon, which it names Columba livia var. domestica, alongside Korean hill pigeons and oriental turtle doves. *Evidence:* [doi:10.1007/s13258-022-01288-z](https://doi.org/10.1007/s13258-022-01288-z); `sample_qc/bioprojects.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN36892106 (PRJNA1003477): typed *domesticated*. A homer from Utah (isolate 18282X1_RAH_MDS_004_M), sequenced for a genome assembly. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN43039852 (PRJNA1145953): typed *domesticated*. A racing homer from Davis, California (bColLiv2), the mother of the VGP reference bird bColLiv1. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN43039853 (PRJNA1145944): typed *domesticated*. A racing homer from Davis, California (bColLiv3), the father of the VGP reference bird bColLiv1. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN01057539 (PRJNA167554): typed *introduced/feral*. Breed recorded as 'Feral (Salt Lake City, Utah, USA)'. The genome project's paper resequenced two feral pigeons, which it describes as free-living birds descended from escaped domestics. *Evidence:* [doi:10.1126/science.1230422](https://doi.org/10.1126/science.1230422); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN01057572 (PRJNA167554): typed *introduced/feral*. Breed recorded as 'Feral (Lake Anna, Virginia, USA)'. The genome project's paper resequenced two feral pigeons, which it describes as free-living birds descended from escaped domestics. *Evidence:* [doi:10.1126/science.1230422](https://doi.org/10.1126/science.1230422); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN01057534 (PRJNA167554): typed *other species*. Titled Columba rupestris and described as an Eastern Rock Pigeon (hill pigeon), a Burke Museum specimen (UWBM 59803) collected in Mongolia in 1998; the organism field says C. livia. The genome project's paper used C. rupestris as the outgroup. *Evidence:* [doi:10.1126/science.1230422](https://doi.org/10.1126/science.1230422); `sample_qc/biosamples.tsv`.
