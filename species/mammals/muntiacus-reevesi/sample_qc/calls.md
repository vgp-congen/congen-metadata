# Judgement calls: Muntiacus reevesi

This is a fresh review under SPEC 0.2 by v2-b33, dated 2026-12-21.

The sheet has 65 samples:

- **PRJNA1033834**: 62 wild muscle samples from seven mountain ranges of central and southern China (source paper P1).
- **PRJNA438286**: SAMN08714475, the Ruminant Genome Project specimen (P2).
- **PRJNA542137**: SAMN11611988, a Cambridge fibroblast cell line (P3).
- **PRJNA640966**: SAMN15339013, a Hefei zoo animal (P4).

The mapped assembly is GCA_963930625.2, from a female of the British introduced population at Wytham Woods. That animal is not on the sheet.

Decision IDs refer to `decisions.tsv`. Measurements come from `kinship/` (primary autosomal panel) unless stated otherwise.

## Source papers

### PRJNA1033834: P1 by sample match (DEC3)

**Question.** Which paper generated the 62 runs?

**Evidence for P1.**

- Chen et al. 2024 (P1) analysed "resequencing data from 62 genomes" of M. reevesi in southern China. Its population codes DB, WL, BA and QL match the sample-name codes DB, WL, Ba and Qin, and WJW plausibly stands for Wannan, Jiulingshan and Wuyishan.
- The authors' institutions match both submitters: the BioSamples were submitted by the State Key Laboratory of Mycology, and the runs by "SCHOOL OF LIFE AND SCIENCES" (Anhui University).
- Timing fits: the BioSamples were made public 2023-10-31, P1 was received 2023-11-06, and the runs were released 2024-05-01.

**Evidence against.** The data availability statement is unread because the full text was not obtained (Wiley Cloudflare). No accession appears in any indexed full text. No other candidate exists: the same group's earlier studies (P6 and Sun et al. 2019) are not genome studies.

**Call.** P1, `sample_match`, high confidence. Reading P1's data statement would likely turn this into `data_availability`.

### PRJNA438286: P2 by sample match (DEC4)

**Question.** Which paper generated the five sheet runs of SAMN08714475?

**Evidence for P2.**

- The BioProject links Chen et al. 2019 (P2, the Ruminant Genome Project), which reports de novo genomes of 44 ruminants.
- This BioSample is the source of that project's M. reevesi assembly GCA_006408525.1 ("CIJ", Northwestern Polytechnical University), released three days after P2.
- The sheet runs are mate-pair libraries designed for "genome assembly".

**Evidence against.**

- The runs were made public only in 2021.
- P2's text and Table S1 were not obtained, so it is unconfirmed that P2 lists this specimen or these libraries.
- A later paper reusing the same specimen cannot be excluded. Europe PMC searches for the run and BioSample accessions found none.

**Call.** P2, `sample_match`, moderate confidence.

PRJNA542137 (P3) and PRJNA640966 (P4) are linked by their data availability statements, and the per-library yields match the sheet runs exactly (`papers_notes.md`).

## Sample type

### The 62 PRJNA1033834 animals: wild, basis paper (DEC2)

**Question.** Were these animals born in the wild?

**Evidence.**

- P1's abstract treats the 62 genomes as samples of natural populations. It describes two Pleistocene lineages, population admixture, "mountain corridors facilitating gene flow" and a genotype-environment association across sampling sites. The sample count and codes tie the abstract to these BioSamples.
- The records fit field sampling: each animal has its own coordinates within its mountain range and its own collection date, spread over 2007-2015 and mostly in November to March. Every sample is muscle.
- The same group's earlier study (P6) sampled the same seven mountain populations "along the Yangtze River".
- No record or source mentions captivity, farming, markets or purchase.

**Competing origin.** A farm or market origin would be purely hypothetical here. Nothing points to it, and per-animal coordinates across seven ranges are what natural-population sampling produces.

**Limitation.** The sampling section of P1 is unread. We do not know whether the animals were hunted, road-killed, confiscated or taken from a tissue collection, but each of these is still a wild-born animal.

**Call.** `wild`, `type_basis = paper`, moderate-high confidence. The independent reviewer reached the same call.

### SAMN15339013: captive (possible), basis judgement (DEC6)

**Evidence.**

- P4 says the blood of M. reevesi MRE1 was "collected from Hefei Wild-life Zoo", and its Supplementary Table 1 gives zoo, male, blood. This BioSample's Hi-C and Nanopore totals equal MRE1's, which identifies it as that animal.
- Neither the paper nor the record says whether the animal was born in the zoo. Wild muntjac occur around Hefei, and zoos also take in wild animals, so wild birth is a credible alternative.

**Call.** `captive (possible)` with the notes `zoo animal` and `origin unknown`, moderate confidence. The pipeline PCA places it with the Dabieshan samples. That fits a local wild origin but cannot establish one (SPEC 6.1). The sample fails anyway as Hi-C data.

### SAMN08714475 and SAMN11611988: unknown (DEC11, DEC9)

- **SAMN08714475** records nothing about origin. The Ruminant Genome Project drew on zoos, a cell bank and other providers, and its sample table (P2 Table S1) was not obtained.
- **SAMN11611988** is a fibroblast line held at Cambridge. A collection is a provider and gives no origin (POLICY 54). The donor could have come from a British zoo, the introduced British feral population or elsewhere, and P7, which may say, was not obtained.

Both are typed `unknown` and are therefore not candidates for the default cohort.

## Data types

### SAMN15339013: non-WGS: Hi-C/Chicago (DEC5)

- The three sheet runs are named XJM_Hi-C_L1, L6 and L12.
- P4 generated Hi-C for MRE1, and the summed Hi-C bases of this BioSample equal P4's Hi-C total.
- The pipeline proper-pair rate is 45%, against about 98% for the shotgun samples.
- SRA's "WGS" strategy is wrong. REV2's fail ("Hi-C data") agrees.

The sample fails and is excluded from kinship (`kinship/excluded.tsv`).

### SAMN11611988: WGS: 10x, basis paper (DEC7)

- P3's methods describe a 10x Chromium Genome library. Its Supplementary Table 2 yield equals run SRR9037359 to the base.
- REV1's "probably HiC" is contradicted: the project's Hi-C runs exist but are not on the sheet.

Under the 10x exception the following are not counted:

- REV1's fail, read as missingness against depth;
- both reviewers' accepted `f_miss>0.2` proposals (F_MISS 0.205).

REV2's "Cell line" names no QC problem. The sample therefore passes the fixed criteria. The full DNA quality screen still applies (below).

### SAMN08714475: WGS: mate pair, basis record (DEC10)

The BioSample has 13 runs. ENA titles nine "mate pair reads" and four "pair end reads". The sheet uses five of the mate-pair runs only. Their 98 bases per spot and the 63.6% duplicate rate fit mate-pair libraries.

Insert sizes were not checked. It would not change a call, because no reviewer comment depends on the library type.

## Provenance

### WL-1 (SAMN38047287) and WN-1 (SAMN38047295): country only (DEC17)

**Evidence.**

- WL-1's name, `geo_loc_name` and `ecotype` all say Wulingshan, but its point (33.53 N 107.92 E) lies within 2 km of the Qinling samples, about 400 km away.
- WN-1 is labelled Wannan, but its point (30.21 N 109.56 E) lies within 20 km of Wulingshan samples, about 830 km west of the other Wannan points.
- No specific entry error (sign, axis order, degree-minute notation) explains either point. Both look like a point taken from another population's block.
- Both cluster genetically with their labelled population. REV1 flagged WN-1 for exactly this mismatch. Genetics cannot establish a collection site (POLICY 9).

**Call.** Keep the country, which both accounts share. Leave place and coordinates blank. Describe both accounts in `location_notes` and flag them in `attention`. P1's sample table, if obtained, could settle both.

**Other points.** The Wuyishan points span 24.6-28.0 N across Fujian and Jiangxi, about 390 km. The label evidently denotes a broad region, so these points are kept as recorded.

## Reviewer comments

### REV1 flag on WN-1 corrected to no QC problem (DEC16)

REV1 wrote: "PC cluster and geographic coordinates don't match for pop call". The parser read "PC cluster" as a PCA-outlier QC problem. The comment actually concerns the mismatch between the sample's genetic cluster and its recorded coordinates when assigning a population, which is provenance and the same conflict handled in DEC17. WN-1 sits inside the Wannan cluster in both the pipeline PCA and the report PCA.

Correction: `review correction REV1 flag = none`. It would not have met criterion 3 in any case (a single flag).

## Kinship calibration (DEC1)

**Panel.** The panel is autosomal: 22 numbered chromosomes plus the unlocalised scaffold of chromosome 11, 96,467 QC SNPs. X is kept separate (OZ005628.2) and there is no Y target. The X behaves as a sex chromosome:

- relative depth is bimodal, 0.50-0.62 in 47 animals (male) and 0.91-1.00 in 17 (female);
- X heterozygosity is about 0.06 in males and 0.14-0.18 in females.

No sex is recorded for the 62 project animals. The cell line is recorded male and has X depth 0.60.

**Structure.** KING-robust is strongly negative between populations, with medians -0.03 (Jiulingshan-Wannan) to -0.15 (Qinling-Wuyishan). So calibration is within population:

- unrelated within-population pairs have filtered KING medians from -0.075 (Wulingshan, which has internal structure) to -0.015 (Wannan);
- maxima are about +0.014, apart from the pairs below;
- k0 is about 0.9-1.1.

Primary and whole-panel statistics agree: same top pairs, KING within 0.005. Pair ranks are stable at dp6, filtered and dp10.

**Pairs.**

| Pair | Filtered KING | k0 | Settings and depth | Call |
|---|---|---|---|---|
| Qin-5/Qin-7 | 0.066 (Qinling median -0.021) | 0.69 against about 0.95-1.0 | dp6 0.069, dp10 0.071, Tv 0.066; both 13-15x | `more distant relative`, `record`, moderate confidence |
| WL-3/WL-6 | 0.038 (sub-cluster pairs -0.057 to -0.007) | 0.83 against 1.02-1.13 | dp6 0.042, dp10 0.045 | `more distant relative`, `record`, low confidence |
| WL-5/WL-7 | 0.018 | 0.88 | within the WL-1, WL-5, WL-7 sub-cluster | `unrelated or distant`, low confidence |

- **Qin-5/Qin-7** is the cohort's highest pair. It sits about 0.09 above its population on KING and about 30% below on k0. That fits a second- or third-degree tie. First degree would need KING near 0.25 and k0 at or below 0.25.
- **WL-3/WL-6** is a likely third-degree tie, but finer structure within Wulingshan could contribute.
- **WL-5/WL-7**: a distant tie is possible but not supported.

No pair approaches first degree and no same-genome pair exists. Different sexes and many opposite homozygotes exclude identity and first degree for the one cross-project lead (SAMN08714475/SAMN11611988).

**Artefacts.**

- **DB-4 (SAMN38047262).** Its kinship row is shifted with every partner: median filtered KING -0.021 against about -0.08 in its group, and IBS0 0.029 against 0.041. It supplies the top KING lead of six Dabieshan samples and lowest-IBS0 leads across populations. These pairs reflect its excess heterozygosity (DEC13), are recorded `unrelated or distant`, and have outcome `not needed` because DB-4 fails.
- **SAMN08714475 and SAMN11611988.** Their extreme KING (about -0.8 to -1.4) and IBS0 (about 0.08) come mostly from long runs of homozygosity (below).

No sample lacks partners: every member has 63 scorable partners.

## DNA quality review

**Cohort screen.** For 64 kinship-cohort members:

- **Filtered F** ranges from -0.06 to 0.17 for the 62 project animals. Within-population differences follow the published lineages: the western populations have higher F (Qinling 0.10-0.16).
- **Ti/Tv** of heterozygotes has a median of 2.39. It is slightly raised (2.53-2.55) only in DB-2, DB-4 and WY-4, plus the low-depth SAMN08714475 (2.71, few heterozygotes).
- **C>T share among skewed heterozygotes** has a median of 0.29, rising to 0.35-0.42 in WN-5, WY-4, WY-5 and DB-4.
- **Private C>T counts** are tiny because of the QC VCF's AF filter.
- **Transversion-only heterozygosity** changes as in peers for everyone (`tv_delta_het_rate` -0.009 to 0).

No sample shows a damage pattern with matching genotype abnormalities beyond what is described below. Comparison groups are the seven sampling populations (`kinship/comparison_groups.tsv`, `kinship/qc_comparisons.tsv`).

### DB-4 (SAMN38047262): fail by judgement (DEC13)

DB-4 passes the fixed criteria (F_MISS 0.098, depth 13.0x, no reviewer calls). Against the species and its Dabieshan group (n = 9):

| Measure | DB-4 | Comparison |
|---|---|---|
| Low allele-balance tail | 0.088 | species median 0.017 |
| High allele-balance tail | 0.062 | species median 0.008 |
| `ab_mid_def` | 0.189 | 0.042 |
| `shared_ab_out` | 0.149 | 0.025 |
| `ab_shift` | 0.076 | 0.010 |
| `c_hom` (other-allele reads at homozygotes rising with frequency) | 0.0208 | species 0.0006; next highest sample 0.0061 |
| `het_ratio` (after standard filters) | 1.16 | Dabieshan 0.96-1.01 |
| Filtered F | -0.062 | 0.07-0.11 |
| Median IBS0 | 0.029 | 0.041 |
| Median KING | -0.021 | about -0.08 |

- **Homozygotes.** The `c_hom` rise is smooth across all 20 bins of `hom_bins.tsv`, from 0.0007 to about 0.02, with 13-208 supporting sites per bin. `hom_mixed` and `vis_homref` are about ten times the medians.
- **Heterozygote excess survives filtering.** The raised `het_ratio` and the negative filtered F are both after standard filters.
- **Kinship shifted with every partner**, as the median IBS0 and KING show.

**Region check (POLICY 23).** Every one of the 23 primary sequences has heterozygote share 0.17-0.21 and about half of heterozygotes skewed (`chromosome_stats.tsv`), against about 0.3 skewed in clean samples. The signal is genome-wide, not regional.

**Alternatives.**

- Admixture between lineages would raise heterozygosity and lower IBS0, but it would not skew allele balance or put frequency-dependent other-allele reads at homozygotes. DB-4 also sits inside the Dabieshan cluster in both PCAs.
- The technical signature of the five samples below is frequency-independent and an order of magnitude weaker.
- What remains fits DNA from another muntjac in the library, but no partner stands out as a donor (shift gap 0.004), and mixing cannot be told from index misassignment.

**Prediction checked.** Mixture predicts other-allele reads at homozygotes that grow with population frequency, and that was observed. A cause is not named in `qc_problems`.

**Call.** Fail by judgement: "widespread allele-balance distortion with excess heterozygosity". Confidence moderate-high for failure, low for the cause.

**Adjacent outcome.** Pass with concern fits less well. The distortion is already shown to be genome-wide, it survives filters, and it biases every heterozygosity and kinship estimate, so no further check is needed to decide against ordinary use.

**What would change it.** A read-level check for a second mitochondrial haplotype could identify mixture. It would not change the failure.

### DB-10, DB-2, WN-5, WY-4, WY-5: pass with notes (DEC14)

These five share a technical signature:

- **Missingness and pairing:** F_MISS 0.086-0.100 against 0.038, and 83-92% proper pairs.
- **Allele balance:** both tails and `ab_mid_def` 2-3 times the medians, `vis_homref` 2-3 times, and a raised C>T share among skewed heterozygotes.
- **Males:** WN-5, WY-4, WY-5 and DB-2 have extra X heterozygosity (0.086-0.100 against 0.06).

But `c_hom` is ordinary, so the stray reads do not track population allele frequency: frequency-independent error, not the DB-4 pattern. After standard filters the effect is small:

- `het_ratio` 0.90-1.08, with the excess about 4% over its population for WN-5 and WY-4 (J-5, an ordinary sample, has 1.06);
- filtered F at the low edge of each group;
- ordinary median KING and IBS0;
- the report PCA places all five inside their populations.

WY-5 is the shallowest sample (10.7x). Its F of 0.17 comes from real runs of homozygosity, not the artefact.

**Call.** Pass with the note "raw calls show excess allele-imbalanced heterozygotes and stray reads at homozygous calls, with raised missingness and fewer proper pairs, and standard filters remove most". Confidence moderate; low-moderate for WN-5 and WY-5.

**Adjacent outcome.** Pass with concern. It would be warranted if a PCA or kinship analysis on filtered genotypes still isolated WN-5 or WY-5. The report PCA, at sites with 90% call rate, does not.

WN-7 and Ba-3 show milder versions within the ordinary range and get no note.

### WN-1 (SAMN38047295): pass with notes (DEC15)

WN-1 shows the DB-4 signature at about 30% strength:

- `c_hom` 0.0061 rising smoothly across bins (24-57 supporting sites per bin);
- `ab_shift` 0.029;
- high tail 0.017.

Its genotype consequences are within its group: `het_ratio` 1.05 against 1.04, filtered F 0.029, median KING -0.063. Missingness and proper pairs are ordinary.

**Call.** Note only, low-moderate confidence. Concern is the adjacent call. A second mitochondrial or male-X haplotype at read level would move it to concern.

### SAMN11611988 (cell line) and SAMN08714475: pass with notes; not long-term cell line; not divergent (DEC8, DEC12)

**Observation.** Both have filtered F of 0.62 (cell line, 20x) and 0.53 (6x). The windowed check (`investigations/het_windows.py`, 20 Mb windows, DP ≥ 10, controls Qin-8, WL-7, WY-9, Ba-9 and J-6) shows a mosaic in both:

- windows with almost no heterozygotes, including four whole chromosomes of the cell line (OZ005632.2, OZ005636.2, OZ005637.2, OZ005638.2, heterozygote share 0.011-0.020);
- beside windows at 0.10-0.20, against controls near 0.19.

**Long-term cell line?** No (POLICY 29).

- No source calls the M. reevesi line immortalised or continuous. P3 cites immortalisation only for its M. muntjak line, and its remark about changes "during cell culture" concerns M. muntjak.
- Whole-chromosome loss of heterozygosity is a known culture artefact. However, the same mosaic appears in SAMN08714475, which is not known to be cultured, so inbreeding explains both and culture damage is not demonstrated.
- The cell line gets `flag: DNA from cultured cells`.

**Divergent flag?** No.

- Both lie apart from all mainland samples on PC1 of the pipeline PCA and PC2 of the report PCA, and have extreme KING and IBS0 with every partner.
- The independent reviewer split windows by the target's own heterozygosity. In heterozygous windows, IBS0 with eight mainland controls is about 0.058-0.059 against 0.042 between controls. That matches what the remaining homozygosity predicts for the cell line, and is slightly above it for SAMN08714475. In homozygous windows it is about 0.10-0.11.
- Both have few private sites (144 and 106 of 96,467), incompatible with another species.
- What remains is the PCA axis and their nearness to each other (IBS0 0.070). That fits a drifted, inbred source population, such as a captive stock, the British introduced population or an unsampled region, rather than divergence beyond population structure.

**Calls.**

- DNA quality notes on both: long homozygous segments for the cell line; shallow mate-pair data and homozygous segments for SAMN08714475.
- No concern for the cell line. Its raised allele-balance tails (high tail 0.041, `c_hom` 0.0034) have no protocol-matched 10x peer for calibration, and F alone cannot fail a 10x sample (POLICY 47).
- Confidence moderate.
- Being `unknown` in type, neither is a candidate for the default cohort. Both are fitted in the report PCA, where they define PC2.

## Default cohort (DEC18)

- 63 samples pass QC. The failures are SAMN15339013 (Hi-C) and DB-4 (judgement).
- 61 of the passing samples are wild. The other two passing samples, SAMN08714475 and SAMN11611988, are of unknown type.
- None of the 61 is excluded: there are no concerns, haploid-like animals, insufficient-kinship flags or `separate` links. The two more-distant pairs are recorded at no cost.

By population, the default cohort is:

| Population | In default cohort |
|---|---|
| Dabieshan | 8 (DB-4 fails) |
| WJW | 27 |
| Wulingshan | 8 |
| Dabashan | 9 |
| Qinling | 9 |

Family structure checked: no population shows a cluster of linked samples. Qinling and Wulingshan each have one recorded distant pair.

The set is pruned for close relatives only. Users wanting strict independence can drop one of Qin-5/Qin-7 and one of WL-3/WL-6.

## Populations

`populations.tsv` uses P1's five populations: DB, WJW, WL, BA and QL, within an eastern and a western lineage. In the report PCA they are five clusters:

- PC1 separates east from west;
- PC3 separates Wulingshan from Qinling;
- PC4 separates Dabieshan from WJW.

Reading WJW as Wannan, Jiulingshan and Wuyishan is our inference from the acronym. The genetics support it: one cluster, and between-site KING as high as within-site.

Dabashan and Qinling are kept apart as P1 names them, though P1 also analyses them jointly ("QL-BA") and they are the closest pair.

The broader two-lineage split is not used. Dabieshan versus WJW is as distinct as Dabashan versus Qinling, and P1 treats the five as its populations.

The three non-project samples are unassigned. The pipeline PCA places the Hi-C zoo animal near Dabieshan, but that is Hi-C data and not a basis for assignment.

## Independent review

A Fable reviewer read the evidence and rules for four questions, without being told this review's answers. Its readings:

1. **The 62 animals:** `wild`, basis paper, moderate-high confidence. It saw no plausible competing origin and noted the sloppy coordinates.
2. **DB-4:** fail by judgement, moderate-high confidence. It proposed the wording adopted here and advised against naming mixed DNA.
3. **The five:** pass with notes. A uniform category is justified, with lower confidence for WN-5 and WY-5. It pointed out that WN-5 and WY-5 dominate pipeline PCs 5-6 from raw calls. The report PCA (90% call rate) does not isolate them, which addresses its suggested check. **WN-1:** pass with notes, low-moderate confidence, concern the adjacent call.
4. **The cell line:** not a long-term cell line; pass with notes. **Divergent flag:** not supported for either inbred sample. Its window-split IBS0 analysis, quoted above, led this review to drop a divergent flag it had been considering for both samples.

There are no remaining disagreements.

## Gaps

These papers were not obtained:

- **P1:** sampling methods, data statement, per-sample table, WL-1 and WN-1 coordinates.
- **P2:** origin of SAMN08714475.
- **P7:** donor of the cell line.

Mate-pair insert sizes and read-level mixture checks were not run, because neither would change a call.

## Sign-off

- **Date and reviewer:** 2026-12-21, v2-b33. Baseline commit `d429668`.
- **Sources checked:** BioSamples, runs and ENA experiment records for all sheet runs; BioProject records; P3, P4, P5 and P6 in full; P1 and P2 abstracts only; P7 PubMed record.
- **Not obtained:** P1 full text (Wiley Cloudflare), P2 (Science bot check), P7 (Springer).
- **Independent check:** a Fable reviewer on four questions (sample type of the 62, DB-4, the five plus WN-1, and the cell line with the divergent flag). It agreed on all calls. There is no outstanding need for review.
- **Counts:**

  | Stage | Count |
  |---|---|
  | Sequenced | 65 |
  | QC pass | 63 |
  | Passing wild | 61 |
  | Candidates | 61 |
  | Selected | 61 |

- **Open decisions:** none.
- **Validation:** `python3 src/validate.py muntiacus-reevesi` reports 0 errors and 0 warnings. No material warnings.
- **Report:** `report.html` and `papers.md` were generated and inspected (as extracted text; no browser use). Checked: the usable-count funnel 65 > 64 > 63 > 61 > 61 > 61; the two failures and their reasons; 18 settled decisions and 0 open; the map (5 samples without coordinates); the PCA (PC1-PC4) and heterozygosity figures (64 of 65 samples with filtered estimates); the five populations; the source rows, with P1 and P2 shown as unavailable.
