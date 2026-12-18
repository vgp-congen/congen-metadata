# gasAcu · *Gasterosteus aculeatus* — sample QC

31 samples in `sample_sheet.csv`; reference assembly fGasAcu3.hap1.1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **28** of 31 |
| Fail: pool-seq | 2 |
| Fail: QC problem | 1 |
| QC pass, *wild* | 22 |
| QC pass, *cross/hybrid* | 6 |
| Coordinates / place recorded | 4 / 27 |

## Pool-seq (2)

### PRJNA204958 (1)

- **Pool-seq on review:** SAMN02169068; see the decision log.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN02169068 | Goluboy | – | 47.4 | -0.19 |

### PRJNA671824 (1)

- **BioProject:** Whole-genome Pool-Seq for 23 stickleback population time points.
- **Paper** (Sci Adv 2021, [PMID 34144992](https://pubmed.ncbi.nlm.nih.gov/34144992/), [PMC8213234](https://pmc.ncbi.nlm.nih.gov/articles/PMC8213234/)): Pools of about 100 fish per sample, mean 223× per pool.

| Sample | Name | Pool wording in the records | Depth | het_f |
|---|---|---|---|---|
| SAMN16552250 | RS-2009 | sample_type = Pool-Seq | 56.1 | -0.95 |

## QC problems (1)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN11077409 | NID, Threespine Stickleback (Atlantic freshwater) | missingness high for its depth (f_miss 0.22 at 12.9×) | 1 of 2 | 12.9 | 0.216 | 91.8 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 7 | PRJNA1062151 | River Tyne (Scotland) recombination study: per the paper, nuclear families were made by in vitro fertilization of marine or freshwater fish collected from the River Tyne, and parents and offspring were sequenced. These are offspring of pure marine x marine or freshwater x freshwater families, plus one parent; the offspring were bred and raised in the laboratory (the records give Germany) from wild-caught parents. The place is the parents' population. | BioSample; paper: Nature Ecology & Evolution 2024, [doi:10.1038/s41559-024-02434-4](https://doi.org/10.1038/s41559-024-02434-4) |
| wild | 7 | PRJNA1327819 | Adults (fin) of the anadromous ecotype from five St. Lawrence Estuary sites, for a study of population structure along the estuary's salinity gradient; each sample name gives the site. | BioProject; BioSample |
| wild | 2 | PRJEB49185 | Two fish sequenced at the Wellcome Sanger Institute for a Swiss project building LD-based recombination maps in 47 vertebrate species; the records give no source or place. | BioProject |
| wild | 1 | PRJDB18694 | Kelsey Creek, Washington (stream ecotype), collected in summer 2007; fin tissue. | BioProject; BioSample |
| wild | 1 | PRJEB15181 | Greenland fish (Qar_L33) from the 2016 study of stickleback demographic history across Pacific North America, Greenland and Northern Europe; the record gives only the project's sample-set title. | BioSample; paper: Molecular Ecology 2016, [doi:10.1111/mec.13827](https://doi.org/10.1111/mec.13827) |
| wild | 1 | PRJNA436966 | Puget Sound marine adult (fin clip) from the study comparing LD-based recombination landscapes of Lake Washington and Puget Sound fish. | BioSample; paper: Genome Biology and Evolution 2019, [doi:10.1093/gbe/evz090](https://doi.org/10.1093/gbe/evz090) |
| wild | 1 | PRJNA525775 | Female from the four-genomes paper (NID, Atlantic freshwater): per the paper, caught with an unbaited minnow trap on its breeding ground in spring 2016. | BioSample; paper: Genes 2019, [doi:10.3390/genes10060426](https://doi.org/10.3390/genes10060426) |
| wild | 1 | PRJNA671824 | Rabbit Slough, Alaska (anadromous), 2009: a pool of two fish from a time series of Alaskan populations. | BioProject; BioSample |
| wild | 1 | PRJNA935671 | Adult male from the St. Lawrence River (anadromous), from a study of sex differences in 50 males and 50 females; the record gives coordinates. | BioProject; BioSample |
| wild | 1 | PRJNA1218656 | Adult male from the Misty Lake inlet stream (Vancouver Island), from a study of lake-stream dispersal across the contact zone. | BioProject; BioSample |
| wild | 1 | PRJNA1329683 | North Lake, British Columbia (freshwater), 2016, from a study of marine and lake populations with and without prickly sculpin; the record gives coordinates. | BioProject; BioSample |
| cross/hybrid | 6 | PRJNA1062151 | River Tyne recombination study: F2 recombinant offspring of laboratory families whose parents were marine x freshwater F1 hybrids. | BioSample; paper: Nature Ecology & Evolution 2024, [doi:10.1038/s41559-024-02434-4](https://doi.org/10.1038/s41559-024-02434-4) |
| introduced/feral | 1 | PRJNA204958, PRJNA204960 | Quarry Goluboy, Karelia: per the paper, an artificial population established in 1978 by seeding a fishless flooded quarry with 20 anadromous and 20 freshwater sticklebacks, sampled in 2011. | BioSample; paper: PLoS Genetics 2014, [doi:10.1371/journal.pgen.1004696](https://doi.org/10.1371/journal.pgen.1004696) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1062151 | 13 | none (13) | project (13) | United Kingdom: Scotland, River Tyne (East Lothian) (13) |
| PRJNA1327819 | 7 | none (7) | sample-name site (decision log) (7) | Canada: Quebec, Cap-Rouge (2); Canada: Quebec, Lévis (2); Canada: Quebec, Betsiamites (1); Canada: Quebec, Isle-Verte (1); +1 more |
| PRJEB49185 | 2 | none (2) | none (2) | – |
| PRJDB18694 | 1 | none (1) | geo_loc_name (1) | USA (1) |
| PRJEB15181 | 1 | none (1) | project (1) | Greenland (1) |
| PRJNA204958, PRJNA204960 | 1 | none (1) | geo_loc_name (1) | Russia: Quarry Goluboy, Karelia (1) |
| PRJNA436966 | 1 | none (1) | geo_loc_name (1) | USA: Puget Sound, Washington (1) |
| PRJNA525775 | 1 | lat_lon (1) | none (1) | – |
| PRJNA671824 | 1 | lat_lon (1) | geo_loc_name (1) | USA: Rabbit Slough, Alaska (1) |
| PRJNA935671 | 1 | lat_lon (1) | none (1) | – |
| PRJNA1218656 | 1 | none (1) | geo_loc_name (1) | Canada: Vancouver Island, Misty Lake watershed (1) |
| PRJNA1329683 | 1 | lat_lon (1) | geo_loc_name (1) | Canada: British Columbia (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN02169068 | fail | excess heterozygosity (het_f -0.19) |
| SAMN11077409 | fail | high missingness (f_miss 0.22) |
| SAMN16552250 | fail | excess heterozygosity (het_f -0.95) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-11-13 (review tool 0.2.0a1); reviewer 2 finished 2026-11-26 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-15 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `6204ab6`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · pool-seq** · *decided by: human* · SAMN02169068 (Goluboy) fails as pool-seq. Per its paper, DNA from 20 Quarry Goluboy fish was pooled in equal proportions before library preparation. Its het_f is -0.19, while most individual fish in this species are between +0.30 and +0.55. *Evidence:* paper: PLoS Genetics 2014, [doi:10.1371/journal.pgen.1004696](https://doi.org/10.1371/journal.pgen.1004696) (methods; Table 1); `sample_qc/genomeark/individuals.het`.
- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · The seven PRJNA1327819 records give "Canada: Quebec, Laval University", the processing laboratory, as their place. Each sample name begins with its St. Lawrence Estuary site code, which the record's sex_pop_id spells out (BET Betsiamites, CR Cap-Rouge, IV Isle-Verte, LEV Lévis, PNF Portneuf); the place is set to that site. *Evidence:* `sample_qc/biosamples.tsv` (geo loc name, sample name, sex_pop_id).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 7 samples (PRJNA1062151): typed *wild*. River Tyne (Scotland) recombination study: per the paper, nuclear families were made by in vitro fertilization of marine or freshwater fish collected from the River Tyne, and parents and offspring were sequenced. These are offspring of pure marine x marine or freshwater x freshwater families, plus one parent; the offspring were bred and raised in the laboratory (the records give Germany) from wild-caught parents. The place is the parents' population. *Evidence:* [doi:10.1038/s41559-024-02434-4](https://doi.org/10.1038/s41559-024-02434-4); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 7 samples (PRJNA1327819): typed *wild*. Adults (fin) of the anadromous ecotype from five St. Lawrence Estuary sites, for a study of population structure along the estuary's salinity gradient; each sample name gives the site. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA110143466, SAMEA110143491 (PRJEB49185): typed *wild*. Two fish sequenced at the Wellcome Sanger Institute for a Swiss project building LD-based recombination maps in 47 vertebrate species; the records give no source or place. *Evidence:* `sample_qc/bioprojects.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMD00813974 (PRJDB18694): typed *wild*. Kelsey Creek, Washington (stream ecotype), collected in summer 2007; fin tissue. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMEA4385625 (PRJEB15181): typed *wild*. Greenland fish (Qar_L33) from the 2016 study of stickleback demographic history across Pacific North America, Greenland and Northern Europe; the record gives only the project's sample-set title. *Evidence:* [doi:10.1111/mec.13827](https://doi.org/10.1111/mec.13827); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN08636013 (PRJNA436966): typed *wild*. Puget Sound marine adult (fin clip) from the study comparing LD-based recombination landscapes of Lake Washington and Puget Sound fish. *Evidence:* [doi:10.1093/gbe/evz090](https://doi.org/10.1093/gbe/evz090); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN11077409 (PRJNA525775): typed *wild*. Female from the four-genomes paper (NID, Atlantic freshwater): per the paper, caught with an unbaited minnow trap on its breeding ground in spring 2016. *Evidence:* [doi:10.3390/genes10060426](https://doi.org/10.3390/genes10060426); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN16552250 (PRJNA671824): typed *wild*. Rabbit Slough, Alaska (anadromous), 2009: a pool of two fish from a time series of Alaskan populations. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN33323026 (PRJNA935671): typed *wild*. Adult male from the St. Lawrence River (anadromous), from a study of sex differences in 50 males and 50 females; the record gives coordinates. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN46527619 (PRJNA1218656): typed *wild*. Adult male from the Misty Lake inlet stream (Vancouver Island), from a study of lake-stream dispersal across the contact zone. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN51430865 (PRJNA1329683): typed *wild*. North Lake, British Columbia (freshwater), 2016, from a study of marine and lake populations with and without prickly sculpin; the record gives coordinates. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 6 samples (PRJNA1062151): typed *cross/hybrid*. River Tyne recombination study: F2 recombinant offspring of laboratory families whose parents were marine x freshwater F1 hybrids. *Evidence:* [doi:10.1038/s41559-024-02434-4](https://doi.org/10.1038/s41559-024-02434-4); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN02169068 (PRJNA204958, PRJNA204960): typed *introduced/feral*. Quarry Goluboy, Karelia: per the paper, an artificial population established in 1978 by seeding a fishless flooded quarry with 20 anadromous and 20 freshwater sticklebacks, sampled in 2011. *Evidence:* [doi:10.1371/journal.pgen.1004696](https://doi.org/10.1371/journal.pgen.1004696); `sample_qc/biosamples.tsv`.
