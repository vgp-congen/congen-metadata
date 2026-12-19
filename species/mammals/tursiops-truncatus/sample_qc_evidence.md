# turTru · *Tursiops truncatus* — sample QC

65 samples in `sample_sheet.csv`; reference assembly mTurTru1.mat.Y.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **62** of 65 |
| Fail: non-WGS data | 1 |
| Fail: QC problem | 1 |
| Fail: duplicate | 1 |
| QC pass, *wild* | 57 |
| QC pass, *captive, origin unknown* | 1 |
| QC pass, *unknown* | 4 |
| Coordinates / place recorded | 1 / 60 |

## Non-WGS data (1)

### Hi-C or Chicago (1; source: run library names)

Three runs: two "shotgun" libraries and one chicagoLibrary.

| Sample | Name | Run library names |
|---|---|---|
| SAMN06114300 | ACU285439A | shotgun_CP-3086, shotgun_CP-2659, chicagoLibrary |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN12326775 | mTurTru1 | high missingness (f_miss 0.26) | 1 of 2 | 22.5 | 0.260 | 99.4 |

## Duplicates (1)

KING ≥ 0.49, or KING > 0.354 with name-match evidence or judged a duplicate on review (see the decision log). The deepest sample of each set passes.

| Fails | Passes | KING | Evidence |
|---|---|---|---|
| SAMN18839486 (115669) | SAMN18839494 (92200) | 0.388 | duplicate on review; see the decision log |

## Data types and genome samples

### 10x linked reads (1; source: run library names)

| Sample | Name | Run library names | QC |
|---|---|---|---|
| SAMN12326775 | mTurTru1 | mTurTru1_10X_3 | fail |

### Genome samples (1)

Records that carry the reference individual's ToLID (`mTurTru1`) or say the sample was used for the genome.

| Sample | QC | Evidence |
|---|---|---|
| SAMN12326775 | fail | LibraryName: mTurTru1_10X_3; isolate: mTurTru1; and 1 more |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 57 | PRJNA724031 | Skin samples of coastal and pelagic/offshore ecotype dolphins provided by NOAA SWFSC and SEFSC and by SRUC (Scottish strandings, voucher SW...), collected under US marine mammal permits for the western North Atlantic and eastern North Pacific; the paper's data statement names this project. | BioProject; BioSample; paper: Science Advances 2021, [doi:10.1126/sciadv.abg1245](https://doi.org/10.1126/sciadv.abg1245) |
| wild | 1 | PRJNA476133 | Genome dolphin (sample 04329): the paper says she was born in captivity at SeaWorld Orlando to wild male and female parents, and was 36 years old when blood was taken. The record gives SeaWorld San Diego as the location. | BioSample; paper: GigaScience 2019, [doi:10.1093/gigascience/giy168](https://doi.org/10.1093/gigascience/giy168) |
| captive breeding | 1 | PRJNA1008618 | VGP trio child (mTurTru1): a calf at the National Aquarium, Baltimore, sampled as the child of a trio for the reference genome. The parents' origin is not recorded. | BioSample |
| captive, origin unknown | 1 | PRJNA72723 | Dolphin-01: the minke whale genome paper says its bottlenose dolphin sample came from a marine park on Jeju Island, Korea. Where the dolphin came from is not given. | BioSample; paper: Nature Genetics 2014, [doi:10.1038/ng.2835](https://doi.org/10.1038/ng.2835) |
| unknown | 5 | PRJNA20367, PRJNA356464 | No project or record information on where the animals came from. | – |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA724031 | 57 | none (57) | paper (decision log) (57) | USA: California (20); Atlantic Ocean: western North Atlantic (17); United Kingdom: Scotland (14); Ireland (6) |
| – | 3 | none (3) | none (3) | – |
| PRJNA20367 | 1 | none (1) | none (1) | – |
| PRJNA72723 | 1 | none (1) | geo_loc_name (1) | South Korea (1) |
| PRJNA356464 | 1 | none (1) | none (1) | – |
| PRJNA476133 | 1 | none (1) | geo_loc_name (1) | USA: San Diego, CA, SeaWorld (1) |
| PRJNA1008618 | 1 | lat_lon (1) | geo_loc_name (1) | USA: Baltimore, Maryland (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN00000070 | pass | high depth for the species (24.1×); PCA outlier |
| SAMN02192671 | pass | high depth for the species (44.1×); PCA outlier |
| SAMN06114300 | fail | high depth for the species (20.6×); PCA outlier |
| SAMN09426418 | pass | high depth for the species (52.6×); PCA outlier |
| SAMN12326775 | fail | high depth for the species (22.5×); PCA outlier |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-28). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-04 (review tool 0.2.0a1); reviewer 2 finished 2026-12-15 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `74851e8`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · location** · *decided by: Claude-proposed, human-confirmed* · The 57 PRJNA724031 records give no location. Table S1 of the Science Advances 2021 supplement gives each dolphin's population only (ENA, WNA or ENP, coastal or pelagic); the paper says the ENP dolphins are from California and the ENA samples are stranded animals. Places follow the provider in each record: SRUC (Scottish Marine Animal Stranding Scheme vouchers, SW...) Scotland; IWDG Ireland; SWFSC California; SEFSC western North Atlantic. *Evidence:* `sample_qc/biosamples.tsv` (biomaterial provider); Science Advances 2021 table S1 and methods ([doi:10.1126/sciadv.abg1245](https://doi.org/10.1126/sciadv.abg1245)).
- **2026-12-18 · duplicates** · *decided by: human* · SAMN18839494 (92200, voucher CTTSD091102.01, sampled 2 Nov 2009) and SAMN18839486 (115669, voucher Tt1, sampled 26 Jun 2013) are both coastal males from California (table S1); KING 0.388. In the QC VCF, at sites with depth >=10 in both, they have opposite homozygotes at 0.0001 of sites, the same genotype at 0.973, and when one is het the other is het 0.88-0.89 of the time; the other 35 California coastal pairs range 0.84-0.89 identical and 0.41-0.58 het-het, and the 0.207 pair (SAMN18839472/473) is 0.891 and 0.60. Both reviewers called them duplicates. The deeper sample, SAMN18839494, passes. *Evidence:* `sample_qc/genomeark/plink.king`; GenomeArk `qc/plink_input.vcf.gz`; `sample_qc/reviews.json`; Science Advances 2021 table S1 ([doi:10.1126/sciadv.abg1245](https://doi.org/10.1126/sciadv.abg1245)).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 57 samples (PRJNA724031): typed *wild*. Skin samples of coastal and pelagic/offshore ecotype dolphins provided by NOAA SWFSC and SEFSC and by SRUC (Scottish strandings, voucher SW...), collected under US marine mammal permits for the western North Atlantic and eastern North Pacific; the paper's data statement names this project. *Evidence:* [doi:10.1126/sciadv.abg1245](https://doi.org/10.1126/sciadv.abg1245); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN09426418 (PRJNA476133): typed *wild*. Genome dolphin (sample 04329): the paper says she was born in captivity at SeaWorld Orlando to wild male and female parents, and was 36 years old when blood was taken. The record gives SeaWorld San Diego as the location. *Evidence:* [doi:10.1093/gigascience/giy168](https://doi.org/10.1093/gigascience/giy168); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN12326775 (PRJNA1008618): typed *captive breeding*. VGP trio child (mTurTru1): a calf at the National Aquarium, Baltimore, sampled as the child of a trio for the reference genome. The parents' origin is not recorded. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN02192671 (PRJNA72723): typed *captive, origin unknown*. Dolphin-01: the minke whale genome paper says its bottlenose dolphin sample came from a marine park on Jeju Island, Korea. Where the dolphin came from is not given. *Evidence:* [doi:10.1038/ng.2835](https://doi.org/10.1038/ng.2835); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 5 samples (PRJNA20367, PRJNA356464): typed *unknown*. Nothing in the records, project or papers says where these animals came from.
