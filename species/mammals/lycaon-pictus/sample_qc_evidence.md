# lycPic · *Lycaon pictus* — sample QC

28 samples in `sample_sheet.csv`; reference assembly LycPic1.final.hap2.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **23** of 28 |
| Fail: QC problem | 5 |
| QC pass, *wild* | 21 |
| QC pass, *unknown* | 2 |
| Coordinates / place recorded | 0 / 26 |

## QC problems (5)

Genotype missingness above the pipeline limit, or a QC fail in a finished review ("Reviews": how many of the finished reviews).

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN04312208 | South Africa (Ananku) | missingness high for its depth (f_miss 0.17 at 9.0×) | 1 of 2 | 9.0 | 0.169 | 100.0 |
| SAMN04312209 | Kenya (WDF20) | missingness high for its depth (f_miss 0.24 at 10.4×) | 1 of 2 | 10.4 | 0.237 | 100.0 |
| SAMN09917439 | Sister 1 | missingness high for its depth (f_miss 0.16 at 48.6×) | 1 of 2 | 48.6 | 0.163 | 95.1 |
| SAMN09917479 | Sister 2 | missingness high for its depth (f_miss 0.16 at 33.2×) | 1 of 2 | 33.2 | 0.156 | 98.6 |
| SAMN09917480 | Eureka | missingness high for its depth (f_miss 0.18 at 21.0×) | 1 of 2 | 21.0 | 0.179 | 98.0 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 20 | PRJEB93976, PRJNA1313134 | Blood from 20 free-ranging wild dogs in the 2026 study of South Africa's populations. The paper says 10 come from the managed metapopulation, reintroduced into fenced private reserves and sampled during translocations (2015-2023), and 10 from the free-roaming population in Waterberg and Limpopo (South Africa) and the Save Valley Conservancy (Zimbabwe), sampled during de-snaring operations (2010-2015). The paper's Table S1 assigns each animal to a population; it could not be retrieved, and the records (providers EWT and AWCF) do not separate them. | BioProject; BioSample; paper: Mol Ecol 2026, [doi:10.1111/mec.70424](https://doi.org/10.1111/mec.70424) |
| wild | 2 | PRJNA488046, PRJNA488047 | Blood from two females of one pack in Hwange National Park, Zimbabwe, provided by Painted Dog Conservation. The paper presumes they are littermates (born June 2013) from observation at the den. Each was sequenced as 10x linked reads for its own de novo assembly. | BioSample; paper: GigaScience 2019, [doi:10.1093/gigascience/giy124](https://doi.org/10.1093/gigascience/giy124) |
| wild | 1 | PRJNA304992 | A male sampled in October 2007 in Hluhluwe-Imfolozi Park, KwaZulu-Natal, born there to parents translocated from Limpopo in 2003. The paper says the park's wild dogs were reintroduced in 1980 and are managed as part of South Africa's wild dog metapopulation. | BioSample; paper: BMC Genomics 2016, [doi:10.1186/s12864-016-3368-9](https://doi.org/10.1186/s12864-016-3368-9) |
| wild | 1 | PRJNA304992 | A female sampled in July 2003 in Laikipia County, Kenya. The paper says wild dogs recolonized Laikipia around 2000, likely from a small neighbouring population. | BioSample; paper: BMC Genomics 2016, [doi:10.1186/s12864-016-3368-9](https://doi.org/10.1186/s12864-016-3368-9) |
| wild | 1 | PRJNA488093 | A subordinate female of the Skukuza pack in Kruger National Park, South Africa (record and paper). | BioSample; paper: Sci Rep 2019, [doi:10.1038/s41598-019-44772-5](https://doi.org/10.1038/s41598-019-44772-5) |
| captive breeding | 1 | PRJNA488046, PRJNA488048 | A captive-born female from the Endangered Wolf Center, Eureka, Missouri (record ecotype: Captive). The paper says its parents are thought to come from different localities. Sequenced as 10x linked reads for its own de novo assembly. | BioSample; paper: GigaScience 2019, [doi:10.1093/gigascience/giy124](https://doi.org/10.1093/gigascience/giy124) |
| unknown | 2 | PRJNA648123 | Two animals from the Dog10K resequencing project, provided by the Dog Genome Project at the University of Rennes. The records give no origin, and the Dog10K paper (dogs, wolves and coyotes) does not describe them. | BioSample |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJEB93976, PRJNA1313134 | 20 | none (20) | geo_loc_name (20) | South Africa (14); Zimbabwe (6) |
| PRJNA304992 | 2 | none (2) | paper (decision log) (2) | South Africa: KwaZulu-Natal, Hluhluwe-Imfolozi Park (1); Kenya: Laikipia County (1) |
| PRJNA648123 | 2 | none (2) | none (2) | – |
| PRJNA488046 | 1 | none (1) | paper (decision log) (1) | Zimbabwe: Hwange National Park (1) |
| PRJNA488046, PRJNA488047 | 1 | none (1) | paper (decision log) (1) | Zimbabwe: Hwange National Park (1) |
| PRJNA488046, PRJNA488048 | 1 | none (1) | paper (decision log) (1) | USA: Endangered Wolf Center, Eureka, Missouri (1) |
| PRJNA488093 | 1 | none (1) | paper (decision log) (1) | South Africa: Kruger National Park (1) |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN50885750 | pass | low depth (6.1×) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-17 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-09-10). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-07 (review tool 0.2.0a1); reviewer 2 finished 2026-12-09 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-07 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `4423dd4`; congen-qc-review `3123244`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-17 · location** · *decided by: Claude-proposed, human-confirmed* · Six animals from the three older genome projects take the places their papers give. The 2016 BMC Genomics paper gives Hluhluwe-Imfolozi Park (KwaZulu-Natal) and Laikipia County (Kenya) for its two dogs, whose records give only the country. The 2019 GigaScience paper gives Hwange National Park for the two sisters and the Endangered Wolf Center, Eureka, Missouri, for the captive-born female; their records give no place. The Kruger female takes Kruger National Park from its record (breed field) and the 2019 Scientific Reports paper. No coordinates are given. *Evidence:* BMC Genomics 2016, [doi:10.1186/s12864-016-3368-9](https://doi.org/10.1186/s12864-016-3368-9); GigaScience 2019, [doi:10.1093/gigascience/giy124](https://doi.org/10.1093/gigascience/giy124); Sci Rep 2019, [doi:10.1038/s41598-019-44772-5](https://doi.org/10.1038/s41598-019-44772-5).
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · 20 samples (PRJEB93976, PRJNA1313134): typed *wild*. Blood from 20 free-ranging wild dogs in the 2026 study of South Africa's populations. The paper says 10 come from the managed metapopulation, reintroduced into fenced private reserves and sampled during translocations (2015-2023), and 10 from the free-roaming population in Waterberg and Limpopo (South Africa) and the Save Valley Conservancy (Zimbabwe), sampled during de-snaring operations (2010-2015). The paper's Table S1 assigns each animal to a population; it could not be retrieved, and the records (providers EWT and AWCF) do not separate them. *Evidence:* [doi:10.1111/mec.70424](https://doi.org/10.1111/mec.70424); `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN09917439, SAMN09917479 (PRJNA488046, PRJNA488047): typed *wild*. Blood from two females of one pack in Hwange National Park, Zimbabwe, provided by Painted Dog Conservation. The paper presumes they are littermates (born June 2013) from observation at the den. Each was sequenced as 10x linked reads for its own de novo assembly. *Evidence:* [doi:10.1093/gigascience/giy124](https://doi.org/10.1093/gigascience/giy124); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN04312208 (PRJNA304992): typed *wild*. A male sampled in October 2007 in Hluhluwe-Imfolozi Park, KwaZulu-Natal, born there to parents translocated from Limpopo in 2003. The paper says the park's wild dogs were reintroduced in 1980 and are managed as part of South Africa's wild dog metapopulation. *Evidence:* [doi:10.1186/s12864-016-3368-9](https://doi.org/10.1186/s12864-016-3368-9); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN04312209 (PRJNA304992): typed *wild*. A female sampled in July 2003 in Laikipia County, Kenya. The paper says wild dogs recolonized Laikipia around 2000, likely from a small neighbouring population. *Evidence:* [doi:10.1186/s12864-016-3368-9](https://doi.org/10.1186/s12864-016-3368-9); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN09924608 (PRJNA488093): typed *wild*. A subordinate female of the Skukuza pack in Kruger National Park, South Africa (record and paper). *Evidence:* [doi:10.1038/s41598-019-44772-5](https://doi.org/10.1038/s41598-019-44772-5); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN09917480 (PRJNA488046, PRJNA488048): typed *captive breeding*. A captive-born female from the Endangered Wolf Center, Eureka, Missouri (record ecotype: Captive). The paper says its parents are thought to come from different localities. Sequenced as 10x linked reads for its own de novo assembly. *Evidence:* [doi:10.1093/gigascience/giy124](https://doi.org/10.1093/gigascience/giy124); `sample_qc/biosamples.tsv`.
- **2026-12-17 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN19522958, SAMN19522959 (PRJNA648123): typed *unknown*. Two animals from the Dog10K resequencing project, provided by the Dog Genome Project at the University of Rennes. The records give no origin, and the Dog10K paper (dogs, wolves and coyotes) does not describe them. *Evidence:* `sample_qc/biosamples.tsv`.
