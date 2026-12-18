# megNov · *Megaptera novaeangliae* — sample QC

16 samples in `sample_sheet.csv`; reference assembly ASM4183430v1.

Per-sample results: [`sample_qc.tsv`](sample_qc.tsv). Underlying data: [`sample_qc/`](sample_qc/) (reviews, SRA runs, BioSample attributes, BioProjects, GenomeArk QC copies, sources). Rules shared by every species: [`SAMPLE_QC.md`](../../../SAMPLE_QC.md).

## Summary

| | Samples |
|---|---|
| **QC pass** | **3** of 16 |
| Fail: non-WGS data | 1 |
| Fail: QC problem | 12 |
| QC pass, *wild* | 2 |
| QC pass, *lab strain/research colony* | 1 |
| Coordinates / place recorded | 0 / 13 |

## Non-WGS data (1)

### Hi-C or Chicago (1; source: run library names)

Six runs: three megNov_chicago libraries, one megNov_MP10K (a 10-kb mate-pair name), and two short-insert libraries (300 bp, 500 bp).

| Sample | Name | Run library names |
|---|---|---|
| SAMN10585801 | Salt | megNov_MP10K, megNov_chicago1, megNov_300bp_S61, megNov_chicago3, megNov_500bp_S40, megNov_chicago4 |

## QC problems (12)

Genotype missingness above the pipeline limit, a QC fail in a finished review ("Reviews": how many of the finished reviews), or a QC fail in the decision log.

| Sample | Name | Problem | Reviews | Depth | f_miss | Mapped % |
|---|---|---|---|---|---|---|
| SAMN47936822 | SG07 | historical DNA, deamination damage not removed (het C>T+G>A 24× T>C+A>G) | decision log | 9.9 | 0.063 | 91.4 |
| SAMN47936823 | SG15 | historical DNA, deamination damage not removed (het C>T+G>A 34× T>C+A>G) | decision log | 12.2 | 0.064 | 97.3 |
| SAMN47936824 | SG26 | historical DNA, deamination damage not removed (het C>T+G>A 16× T>C+A>G) | decision log | 13.0 | 0.035 | 96.2 |
| SAMN47936825 | SG36 | historical DNA, deamination damage not removed (het C>T+G>A 24× T>C+A>G) | decision log | 7.7 | 0.086 | 91.5 |
| SAMN47936826 | SG37 | historical DNA, deamination damage not removed (het C>T+G>A 21× T>C+A>G) | decision log | 9.1 | 0.097 | 80.3 |
| SAMN47936827 | SG38 | historical DNA, deamination damage not removed (het C>T+G>A 25× T>C+A>G) | decision log | 11.5 | 0.047 | 93.6 |
| SAMN47936828 | SG39 | historical DNA, deamination damage not removed (het C>T+G>A 26× T>C+A>G) | decision log | 13.6 | 0.034 | 99.2 |
| SAMN47936829 | SG42 | historical DNA, deamination damage not removed (het C>T+G>A 28× T>C+A>G) | decision log | 13.4 | 0.048 | 97.5 |
| SAMN47936830 | SG44 | historical DNA, deamination damage not removed (het C>T+G>A 31× T>C+A>G) | decision log | 7.2 | 0.107 | 82.3 |
| SAMN47936831 | SG45 | historical DNA, deamination damage not removed (het C>T+G>A 32× T>C+A>G) | decision log | 8.3 | 0.088 | 98.7 |
| SAMN47936832 | SG51 | historical DNA, deamination damage not removed (het C>T+G>A 23× T>C+A>G) | decision log | 12.6 | 0.058 | 96.7 |
| SAMN47936833 | SG54 | historical DNA, deamination damage not removed (het C>T+G>A 10× T>C+A>G) | decision log | 15.6 | 0.031 | 97.9 |

## Sample type

| Type | Samples | Projects | Evidence | Source |
|---|---|---|---|---|
| wild | 12 | PRJNA1250286 | Historical bone from humpback whale skulls collected around the former whaling station at Grytviken, South Georgia. The 2025 paper says these whales were caught in the first phase of mechanized Southern Ocean whaling (early 20th century), identified the bones to species by collagen fingerprinting, and extracted DNA under ancient-DNA protocols. Its own pipeline trimmed read ends for deamination damage, and it left SG36, SG37, SG44 and SG45 (mean depth below 4x in its data) out of its heterozygosity, inbreeding and load estimates. | BioSample; paper: Science Advances 2025, [doi:10.1126/sciadv.ady7091](https://doi.org/10.1126/sciadv.ady7091) |
| wild | 1 | PRJNA509641 | "Salt", the reference-genome whale of the 2019 humpback genome paper: an adult female with a 35-year sighting history, biopsied in the Gulf of Maine under a NOAA research permit. | BioSample; paper: Molecular Biology and Evolution 2019, [doi:10.1093/molbev/msz099](https://doi.org/10.1093/molbev/msz099) |
| wild | 1 | PRJNA512907 | DNA Zoo whale: skin from a female, provided by The Marine Mammal Center. The record and the DNA Zoo README give no place or date. | BioSample; DNA Zoo [README.json](https://dnazoo.s3.wasabisys.com/Megaptera_novaeangliae/README.json) |
| wild | 1 | PRJNA1018098 | A humpback whale sequenced at the University of California Riverside for the study of hair-keratin genes repurposed as baleen genes. The record gives only the isolate "Z 145207"; every other field is "missing". Typed wild because humpback whales are not kept in captivity. | BioProject; BioSample |
| lab strain/research colony | 1 | PRJNA389516 | A humpback whale cell culture (Mno_8087) sequenced for the 2018 rorqual genome paper; the paper says its whale cell cultures were established by the first author in 1969-1974 but does not say where or how this whale was sampled. Typed lab strain/research colony as for the blue, fin and right whale cell lines from the same paper: a cell line held in laboratory culture for some 50 years is a risky basis for conservation genetics, and is better kept out of the default sample set. | paper: Science Advances 2018, [doi:10.1126/sciadv.aap9873](https://doi.org/10.1126/sciadv.aap9873) |

## Location

Coordinates come from sample records only. A place comes from the record when it has one, otherwise from the project or paper.

| Project | Samples | Coordinates from | Place from | Places |
|---|---|---|---|---|
| PRJNA1250286 | 12 | none (12) | project (12) | South Georgia and the South Sandwich Islands: Grytviken (12) |
| PRJNA389516 | 1 | none (1) | none (1) | – |
| PRJNA509641 | 1 | none (1) | project (1) | Atlantic Ocean: Gulf of Maine (1) |
| PRJNA512907 | 1 | none (1) | none (1) | – |
| PRJNA1018098 | 1 | none (1) | none (1) | – |

**Location conflicts.** None: no sample carries two coordinate or place values that disagree.

## Notes: QC flags and data use

| Sample | QC | Flags |
|---|---|---|
| SAMN47936822 | fail | low depth (9.9×) |
| SAMN47936825 | fail | low depth (7.7×) |
| SAMN47936826 | fail | low mapping rate (80%) |
| SAMN47936830 | fail | low mapping rate (82%) |
| SAMN47936831 | fail | low depth (8.3×) |

## Sources

- **GenomeArk QC files** (7), copied 2026-12-18 into `sample_qc/genomeark/`: 7 of 7 are byte-identical to GenomeArk (md5 equals the ETag congen-metadata recorded, harvested 2026-11-12). Checksums in [`sources.json`](sample_qc/sources.json).
- **Reviews** (2 finished): reviewer 1 finished 2026-12-02 (review tool 0.2.0a1); reviewer 2 finished 2026-12-08 (review tool 0.2.0a1). Reviewers are relabelled within this species; calls, reasons and settings are unchanged ([`reviews.json`](sample_qc/reviews.json)).
- **SRA runinfo** fetched 2026-12-02 ([`runs.tsv`](sample_qc/runs.tsv)); **BioSample records** fetched 2026-12-15, 2026-12-16 ([`biosamples.tsv`](sample_qc/biosamples.tsv)); **BioProject records** ([`bioprojects.tsv`](sample_qc/bioprojects.tsv)).
- **Commits:** congen-metadata `0e44ad6`; congen-qc-review `edf6d93`.

## Decision log

Judgment calls for this species, and who made them: *Claude* (Claude Opus 5.5), *human*, or *Claude-proposed, human-confirmed*. See [Judgment calls](../../../SAMPLE_QC.md#judgment-calls) in `SAMPLE_QC.md`.

- **2026-12-18 · QC** · *decided by: human* · The 12 Grytviken whaling-station bones (SAMN47936822–SAMN47936833, SG07–SG54) fail QC. They are early-20th-century bone, sequenced with ancient-DNA protocols, and snpArcher processed them as modern DNA, with no damage trimming, rescaling or filtering. Their genotypes carry the deamination signature. Among heterozygous calls, C>T and G>A outnumber T>C and A>G 10 to 34 times over (modern humpbacks 1.2–1.3); 94–99% of their heterozygous calls are transitions (modern 71–73%); and 6–24% of their called sites are heterozygous (modern 1.3–2.2%). Their transversion heterozygotes (241–374) are at the modern level (380–550). 44,672 of the 100,947 SNPs are heterozygous in one bone and no other sample. No reviewer failed them; five were flagged for low depth or mapping rate. *Evidence:* GenomeArk `qc/plink_input.vcf.gz` (100,947 SNPs), heterozygous calls counted per sample; Science Advances 2025, [doi:10.1126/sciadv.ady7091](https://doi.org/10.1126/sciadv.ady7091) (methods: ancient-DNA extraction, damage trimming and rescaling).
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · 12 samples (PRJNA1250286): typed *wild*. Historical bone from humpback whale skulls collected around the former whaling station at Grytviken, South Georgia. The 2025 paper says these whales were caught in the first phase of mechanized Southern Ocean whaling (early 20th century), identified the bones to species by collagen fingerprinting, and extracted DNA under ancient-DNA protocols. Its own pipeline trimmed read ends for deamination damage, and it left SG36, SG37, SG44 and SG45 (mean depth below 4x in its data) out of its heterozygosity, inbreeding and load estimates. *Evidence:* [doi:10.1126/sciadv.ady7091](https://doi.org/10.1126/sciadv.ady7091); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN10585801 (PRJNA509641): typed *wild*. "Salt", the reference-genome whale of the 2019 humpback genome paper: an adult female with a 35-year sighting history, biopsied in the Gulf of Maine under a NOAA research permit. *Evidence:* [doi:10.1093/molbev/msz099](https://doi.org/10.1093/molbev/msz099); `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN25565065 (PRJNA512907): typed *wild*. DNA Zoo whale: skin from a female, provided by The Marine Mammal Center. The record and the DNA Zoo README give no place or date. *Evidence:* `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN37420686 (PRJNA1018098): typed *wild*. A humpback whale sequenced at the University of California Riverside for the study of hair-keratin genes repurposed as baleen genes. The record gives only the isolate "Z 145207"; every other field is "missing". Typed wild because humpback whales are not kept in captivity. *Evidence:* `sample_qc/bioprojects.tsv`; `sample_qc/biosamples.tsv`.
- **2026-12-18 · sample type** · *decided by: Claude-proposed, human-confirmed* · SAMN07201759 (PRJNA389516): typed *lab strain/research colony*. A humpback whale cell culture (Mno_8087) sequenced for the 2018 rorqual genome paper; the paper says its whale cell cultures were established by the first author in 1969-1974 but does not say where or how this whale was sampled. Typed lab strain/research colony as for the blue, fin and right whale cell lines from the same paper: a cell line held in laboratory culture for some 50 years is a risky basis for conservation genetics, and is better kept out of the default sample set. *Evidence:* [doi:10.1126/sciadv.aap9873](https://doi.org/10.1126/sciadv.aap9873).
