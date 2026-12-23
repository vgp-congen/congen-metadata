# Phocoena sinus (vaquita): judgement calls

Fresh review under SPEC 0.2 by v2-b66, 2026-12-22. Decision IDs refer to `decisions.tsv`; source keys to
`sources.tsv`. Reading notes and the Table S1 mapping are in `papers_notes.md`.

## Sources and run set

All 20 sheet samples are the 20 genomes of Robinson et al. 2022 (P1). The 19 resequenced animals (SAMN20563460 to
SAMN20563478) match P1 Table S1 by sample ID (BioSample `isolate`) and SRA run, with year, sex and library method
agreeing for every row (DEC1). The reference animal SAMN12325353 (V02F, z0186935, mPhoSin1) contributes a 10x
Chromium run generated for Morin et al. 2021 (P2).

The sample sheet does not use every run. P1 Table S1 and the ENA report (D1) list a second HiSeq X run for ten animals
and four 10x runs for the reference; the sheet takes one run per animal and lists one 10x run twice under two
accessions (SRR15435901 in PRJNA751981 and SRR25743144 in PRJNA1008625: identical 139,993,564 spots and 42,278,056,328
bases). The pipeline's 49% duplicate rate for SAMN12325353 [Q:percent_duplicates=49.21] is what reading the same
reads twice predicts; duplicate marking leaves one copy, so this distorts no genotype but means the sample has about
14x of 10x data rather than the 61x P1 used. Four animals' sheet runs come from the low-yield lanes 1, 4, 5 and 6 of
flow cell HCTTWCCXY (SAMN20563464, SAMN20563475, SAMN20563476, SAMN20563477); their other runs, on HCCLFCCXY, are not
used. This matters for the DNA quality calls below: they describe these calls, not the animals.

### Source of the reference animal's 10x run (PRJNA751981 and PRJNA1008625; sample_match)

Question: which paper generated SRR15435901 (PRJNA751981) and SRR25743144 (PRJNA1008625)?

- For P2: P1 Table S1 says the authors "incorporated previously generated sequence data from a single individual
  (z0186935) (12)", generated "with a 10X Genomics Chromium linked-reads library kit (12)", and lists SRR15435901
  among its runs; reference 12 is P2. P2 describes generating that library ("We used the same unfragmented DNA to
  generate a 10X Genomics Chromium linked-reads library ... sequenced ... on an Illumina Novaseq S4 150 bp PE lane"),
  matching the NovaSeq runs on flow cell HGLW3DSXX. SRR25743144 (library `mPhoSin1_10X_4`, G10K, 2023) has the same
  spots and bases as SRR15435901, so it is the same data under the assembly's own name.
- Against: P2's data statement names GenomeArk and the assembly BioProjects PRJNA557831/PRJNA557832, not these two
  projects; PRJNA1008625 (2023) postdates P2 and carries no publication link (D3).
- Call: P2 is the source of both rows (`sample_match`); P1 reused the run and deposited it in PRJNA751981 and is
  listed as rejected for these rows. Confidence high: the paper that deposited the run names its origin explicitly.
  (DEC2)

## Sample type (DEC3)

All 20 are `wild`. P1: "All samples except one (ID = z0186934) were obtained opportunistically from beach-cast or
bycaught animals"; the exception is the 2017 calf, "captured, biopsied and released". The two fetuses (SAMN20563463,
SAMN20563470) were taken from wild mothers (POLICY 30). The reference female was captured at sea near San Felipe by
VaquitaCPR and died the same day (record description; P2); her DNA comes from fibroblasts cultured afterwards, which
gives the note `flag: DNA from cultured cells` but changes nothing about her origin. No credible competing origin
exists: no source read describes vaquitas held or bred in captivity beyond the two 2017 VaquitaCPR captures (one
released, one died), and every account describes free-living animals of the northern Gulf.

## Data type and cell culture (DEC4, DEC5)

SAMN12325353 is `WGS: 10x` by paper evidence (P1 Table S1, P2 Methods, ENA experiment title). Both sheet runs are the
same 10x run, so POLICY 11's mixed-library rule does not arise. Under the 10x exception the reviewers' accepted
missingness and heterozygosity proposals (REV1 and REV2) are not counted. P2 calls the source "cell lines" but
describes "weeks of tissue culture" of primary cells; no source says immortalised or continuous. Its genotype
distortion is not attributed to the culture: P2 found normal, evenly distributed heterozygosity (0.0105%) in the same
cells' 10x data after trimming the 22-nt barcode region, and the excess calls in our data have an error-like
transition/transversion ratio (0.68). So `other_problem` is `none` and the sample fails on DNA quality instead (DEC7).

## Kinship calibration (DEC6)

The primary panel (21 autosomes, 93,709 QC SNPs, 89,906 after site filters) is dominated by artefacts: removing the
sites polymorphic only because of five samples with spurious private heterozygotes (SAMN12325353, SAMN20563464,
SAMN20563475, SAMN20563476, SAMN20563477) removes 71,793 of the 102,362 QC SNPs in the diagnostic cohort (whole VCF).
Those five samples' KING values are pushed strongly negative (median KING -0.28 to -0.59 for four of them), so I
calibrated on the 13 samples without DNA-quality problems.

- Background: the 76 unrelated pairs among the 13 clean samples have 898-1136 opposite homozygotes, filtered KING
  -0.047 to 0.032 and IBS0 0.0105-0.0131 (`kinship.html`, `pairs_stats.tsv`).
- Documented parent-offspring: SAMN20563466/SAMN20563470 (mother and fetus, P1 Table S1) has KING 0.228 with 1
  opposite in 86,995 joint sites. SAMN20563463/SAMN20563464 (mother and fetus) has 12 opposites in 57,703 sites; its
  KING is unusable (-0.369) because SAMN20563464 carries spurious heterozygotes.
- The gap between 0-12 and 898+ opposites leaves no ambiguity for first-degree pairs. KING above 0.2 appears only in
  parent-offspring pairs once the affected samples are set aside.
- Whole-row shifts: SAMN20563468 (median KING 0.046, IBS0 0.0061) and SAMN20563462 (0.030, 0.0085) are shifted
  upward against every partner; the five spurious-heterozygote samples are shifted downward. These are DNA-quality
  artefacts (below), not pedigree.
- Sensitivity run (`kinship.py --drop-private-of` the five samples, scratch output, reproducible with
  `investigations/dna_quality_summary.py` docstring): parent-offspring pairs become KING 0.223-0.256 with 0-11
  opposites; the clean background is unchanged; the row shifts of SAMN20563468 and SAMN20563462 persist.
- Primary and whole panels agree on every sample and pair statistic used here (`whole/samples_stats.tsv`).
- Limits: background kinship is low and even (P1 reports mean kinship 7.7e-3 outside the pairs); second-degree
  relatives would sit near KING 0.1 and would be visible, but none is seen among clean samples (highest clean
  unrelated KING 0.032).

## DNA quality (DEC7, DEC8, DEC9, DEC10)

No sample meets a fixed criterion (all F_MISS below 0.5, all depths at least 5, no sample with counted calls from
two reviewers). The judgements below compare each sample with the 13 clean samples (ranges in
`investigations/dna_quality_summary.py`) and with comparison groups by library type, flow cell and collection era
(`kinship/comparison_groups.tsv`, `qc_comparisons.tsv`). Damage screen: the twelve 1985-1993 archival samples look
like the 2004 and 2016-2017 ones (clean samples: C>T skew fraction 0.13-0.20, private C>T heterozygotes 44-152,
Ti fraction among skewed heterozygotes 0.54-0.60), so age shows no damage pattern; the excess in the affected
samples is transversion-rich or spread across classes, not deamination-like.

### Spurious heterozygotes: SAMN12325353, SAMN20563464, SAMN20563475, SAMN20563476 (fail by judgement, DEC7)

Observation (primary panel; clean ranges in brackets):

| sample | het_ratio [0.93-1.03] | filtered F [0.34-0.40] | private sites [149-522] | het Ti/Tv [1.96-2.17] | low AB tail [0.04-0.08] | raw het by autosome |
|---|---|---|---|---|---|---|
| SAMN12325353 (10x, cultured) | 2.67 | -0.74 | 9,449 | 0.68 | 0.24 | 2.17-2.96x |
| SAMN20563464 (HCTTWCCXY lane 1) | 3.20 | -1.20 | 25,281 | 0.47 | 0.19 | 3.08-5.11x |
| SAMN20563475 (HCTTWCCXY lane 4) | 2.15 | -0.49 | 18,222 | 1.59 | 0.39 | 2.10-4.38x |
| SAMN20563476 (HCTTWCCXY lane 5) | 2.60 | -0.68 | 9,294 | 1.87 | 0.18 | 1.50-2.24x |

- Prediction if the animals were genuinely more heterozygous: P1, using all runs with allele-balance filters,
  would show it. It reports "uniformly low heterozygosity" for all 20 (S.D. 2.7% of the mean); P2 reports normal
  heterozygosity for the reference. Contradicted, so the excess is in these calls.
- Regional check: the excess is on every one of the 21 autosomes (table), so no region explains it.
- Depth: SAMN20563476 is shallow (8.3x) and its strict-setting heterozygote rate (0.106 against 0.093-0.102) is near
  peers, but its transversion-only rate is 3x peers and its excess holds on jointly called filtered sites. The others
  are 14-26x with the same pattern at strict settings (0.137-0.179).
- Homozygous calls are sound: the documented mother-fetus pair SAMN20563463/SAMN20563464 has 12 opposite
  homozygotes and SAMN20563472/SAMN20563475 has 5; after removing the affected samples' private sites their
  heterozygote ratios return to 0.84-1.14 and Ti/Tv to about 2.06. So the problem is added false heterozygotes,
  not the wrong animal or a mixture with another vaquita (their other-allele slope at homozygotes is ordinary,
  0.0004-0.0054).
- The error spectra differ: SAMN20563464's private heterozygotes are dominated by C>A (11,258 of about 15,700),
  SAMN20563475's are spread over all classes, SAMN12325353's are transversion-rich. No single cause is asserted.
- Batch: three of the four share flow cell HCTTWCCXY (the lower-yield lanes); no other sheet run is on it, and the
  fourth sample there (SAMN20563477) shows a milder form. SAMN12325353 is a lone 10x run with no protocol-matched
  control; whether the pipeline trimmed the barcode region is unknown.
- Use: standard site and genotype filters (GQ, depth, 20-80% allele balance) leave 2.1-3.2x the peers'
  heterozygotes. Any heterozygosity, site-frequency or kinship analysis from these calls is wrong by that factor.
  The calls can be rescued only by special processing (dropping their private sites, or re-calling from other runs),
  which would need a fresh assessment. That meets the POLICY 23 standard for failure: compelling, genome-wide
  distortion that survives biological, regional and depth checks; POLICY 47 allows the 10x sample to fail on this
  genotype-level evidence.
- Published wording: "widespread spurious heterozygous calls (N x peer heterozygotes, mostly private and
  allele-imbalanced)". Confidence: high for SAMN20563464 and SAMN20563475, moderately high for SAMN12325353 and
  SAMN20563476 (the independent reviewer judged pass with concern defensible for SAMN20563476 because of its depth).

### Allele-balance distortion: SAMN20563468 (fail by judgement, DEC8)

Observation: heterozygotes 1.22x peers on jointly called filtered sites; median directed allele-balance shift 0.144
across all 18 partners, broad rather than tied to one partner (clean 0.02-0.06); a high tail of heterozygotes above
80% ALT (0.093 against 0.001-0.004) as well as a low tail (0.19); other-allele reads at homozygous calls rising with
cohort allele frequency (slope 0.030 against 0.0025-0.0054); filtered homozygous-ALT calls 2,018 against
2,834-3,114; median KING 0.046 and IBS0 0.0061 against every partner (clean -0.03 to 0.00 and 0.0110-0.0123). The raw
heterozygote excess is 1.18-1.73x on every autosome.

- Prediction if the sample contains a second vaquita genome: other-allele reads at homozygotes should scale with
  cohort frequency (seen), homozygous-ALT calls should be lost (seen), both allele-balance tails should rise (seen),
  and KING should rise and IBS0 fall against every partner (seen). An independent test: as a male he is hemizygous
  on X, where a single genome cannot be heterozygous at most sites; his X has 64 homozygous-ALT calls against 96-121
  in the other males. All predictions hold.
- Alternatives: a genuinely less inbred animal would not produce allele-balance tails or frequency-dependent
  other-allele reads, and P1 reports uniform heterozygosity; depth (47x) and library (MK2010) are ordinary; the
  samples on its flow cell HCCLFCCXY (SAMN20563461, SAMN20563469) are ordinary; the pattern survives removal of the
  other affected samples' private sites.
- The reviewers' "relative" calls on this sample (both reviewers accepted king:relative-first with seven partners at
  PLINK KING 0.18-0.21) are this row shift.
- Use: kinship with every partner reads as roughly second-degree, heterozygosity is inflated by about 20% and
  homozygous genotypes are lost; ordinary use is unreliable now. Mixture with another vaquita fits but is not
  demonstrated directly (no read-level check), so the published wording names the distortion, not the cause.
  Confidence moderate. The independent reviewer reached the same call.

### Same pattern, smaller: SAMN20563462 (pass with concern, DEC9)

Heterozygotes 1.09x peers; allele-balance shift 0.081 (clean 0.02-0.06); other-allele slope 0.042, the cohort
maximum; high allele-balance tail 0.053; homozygous-ALT calls 2,481 (clean 2,834-3,114); median KING 0.030 and IBS0
0.0085. Raw heterozygote excess by autosome 0.93-1.26x. Female, so no hemizygous-X test. The signal is credible and
corroborated at read level, but its effect on ordinary statistics is modest and a read-level check could show it is
negligible or confirm mixture. Next check: other-allele read fractions at cohort-common homozygous sites in the BAM
against same-depth controls. The independent reviewer reached the same call (and noted failure is also defensible).

### Milder form on HCTTWCCXY: SAMN20563477 (pass with notes, DEC10)

Raw calls: 1,588 private sites (clean 149-522), 74% of private heterozygotes outside 20-80% allele balance (clean
0.07-0.34), low tail 0.22, ALT reads at reference homozygotes 0.018 (clean 0.0033-0.0057), and an allele-balance
shift of 0.142 driven by those calls. After standard filters: heterozygote ratio 1.02, filtered F 0.33, Ti/Tv 1.93,
median KING -0.010 and IBS0 0.0119 (all in the clean ranges); no frequency-dependent other-allele reads (0.0043); and
the report PCA, which fits only sites with minor allele frequency of at least 0.05, places it among the others. The
pipeline PCA's fifth axis is this sample alone (REV2's "outlier PCA"), driven by its private sites. Removing the
sites private to the five samples takes about 500 filtered heterozygotes from it (6,056 to 5,559), comparable to the
private heterozygotes other samples carry at their own private sites (149-522 sites each).

- Call: pass with notes. The finding matches SPEC 6.6's example of an informational note; the filtered genotypes are
  ordinary.
- Disagreement: the independent reviewer leaned to pass with concern (low-moderate confidence), weighing the
  flow-cell batch, the ~500 residual singleton heterozygotes and REV2's PCA fail, with pass with notes as the
  alternative. I kept pass with notes because every filtered statistic, including kinship and the report PCA, is in
  the clean range; a user analysing singletons should read the note. If the human prefers the stricter reading, the
  change is one decision row and removes one sample from the default cohort (12 to 11).

## Relationships (DEC11-DEC14)

- SAMN20563466/SAMN20563470: documented mother and fetus; KING 0.228, 1 opposite. Close relative, separate. (DEC11)
- SAMN20563469/SAMN20563471: KING 0.227, 3 opposites, identical in pattern to the documented pairs; P1 also
  identified them as first-degree. Near-zero opposites favour parent and offspring. Close relative, separate. (DEC12)
- SAMN20563463/SAMN20563464 (documented mother and fetus) and SAMN20563472/SAMN20563475 (P1's first-degree pair):
  12 and 5 opposites against 742-1,136 for each member's clean partners; strict KING 0.157 and 0.176; drop-private
  KING 0.223 and 0.256. Close relatives; the failed members (SAMN20563464, SAMN20563475) need no outcome, and the
  passing members stay eligible. (DEC13)

### Kinship leads (DEC14)

- The leads involving SAMN20563468 (twelve pairs) come from its whole-row shift: its opposite counts with clean
  partners are 485-547 except SAMN20563466 (391). Unrelated or distant.
- SAMN20563466/SAMN20563468: P1 reports kinship 0.079, "a potential third-degree relationship". Here KING 0.069 lies
  inside SAMN20563468's shifted row, but 391 opposites is the lowest of its clean partners, which fits a weak
  relationship. The alternative is that the second genotype in SAMN20563468 resembles SAMN20563466 (adjacent lab
  numbers z0004380 and z0004382; its directed shift is highest against SAMN20563466, 0.173 against 0.137-0.162).
  Both readings predict the same value for SAMN20563468/SAMN20563470, so the data cannot separate them, and P1's
  estimate used the same library. Uncertain, leaning weaker; cohort effect `record`. SAMN20563468 fails, so no
  outcome. Confidence low.
- SAMN20563462/SAMN20563468 (highest KING for both, 0.115, 344 opposites): each sample's own opposite-count
  deflation, multiplied, predicts about 375 opposites and their row shifts predict KING about 0.10, so the two
  artefacts explain the pair. Uncertain, leaning artefact; cohort effect `none`.
- SAMN20563462/SAMN20563465 and SAMN20563462/SAMN20563477: leads from SAMN20563462's shift; 686-687 opposites,
  within its clean-partner range (675-778). Unrelated or distant.
- SAMN12325353/SAMN20563464 and SAMN12325353/SAMN20563476: leads because both members carry spurious
  heterozygotes; IBS0 in the background range; drop-private KING -0.031 and -0.070. Unrelated or distant.

## Location (DEC15)

SAMN20563460's record coordinates (34.4167 N, 120.5 W) are in the Pacific near Point Conception, California, about
650 km from the species' only range in the far northern Gulf of California; the same record gives "Mexico: Gulf of
California". No sign, axis or degree-minute error turns the point into a Gulf location, so I left the coordinates
blank and kept the recorded place (record basis). The coordinates of SAMN20563465-SAMN20563471 (31.75 N, 114.5 W)
and SAMN20563463/SAMN20563464 (31.75 N, 114.5833 W) are rounded to a few minutes and mark an approximate northern Gulf
locality; they are kept as recorded. The reference animal's point is at sea east of San Felipe, matching P2.

## Default cohort, PCA and populations (DEC16, DEC17)

- Sequenced 20; QC pass 15 (five fail by judgement: SAMN12325353, SAMN20563464, SAMN20563468, SAMN20563475,
  SAMN20563476); passing wild 15; candidates 14 (SAMN20563462 withheld for its DNA quality concern; the genome sample
  already fails); selected 12.
- The derived set needs no override: SAMN20563470 (47.2x) is kept over its mother SAMN20563466 (44.1x) and
  SAMN20563469 (48.5x) over SAMN20563471 (46.4x) by depth. SAMN20563463 and SAMN20563472 stay because their
  first-degree relatives fail. No extended family: the only weaker link is the uncertain SAMN20563466/SAMN20563468.
  No animal has filtered F at or above 0.90.
- The 12 cover all three sampling periods (1985-1993: 7; 2004: 2; 2016-2017: 3).
- Report PCA: 12 fitted, 2 projected (SAMN20563466, SAMN20563469 as members of separate pairs), 17,016 sites; the
  first four axes explain 10.2%, 9.8%, 9.5% and 9.4%, a flat spectrum with no separated group.
- Populations: one, the northern Gulf of California population, covering all 20 (DEC17). The species exists as one
  small isolated population (BioProject description, P1), P1 found a single demographic history, and the PCA shows no
  structure.

## Independent review

A Fable reviewer, given the rules and evidence before my conclusions and working read-only, answered the DNA quality
and relationship questions independently:

- DEC7: fail for all four (high for SAMN20563464 and SAMN20563475, moderate-high for SAMN12325353 and SAMN20563476;
  pass with concern defensible for SAMN20563476 because of depth). Agrees.
- DEC8: fail SAMN20563468 (moderate); it supplied the hemizygous-X homozygous-ALT comparison used above. Agrees.
- DEC9: pass with concern for SAMN20563462 (failure also defensible). Agrees.
- DEC10: leaned pass with concern for SAMN20563477 (low-moderate). Disagrees; see that section.
- DEC11-DEC13: close relative and separate for all four first-degree pairs. Agrees.
- DEC14: SAMN20563462/SAMN20563468 uncertain leaning artefact; SAMN20563466/SAMN20563468 uncertain, `record` at
  most. Agrees.
- It also pointed out that the failed samples' other runs exist (recorded in `attention`) and that the HCTTWCCXY
  sheet lanes are the low-yield ones.

## Sign-off

- Date 2026-12-22; reviewer v2-b66; baseline commit d429668; fresh review under SPEC 0.2 with POLICY rulings up to 55.
- Sources checked: P1 (main text from the PMC author manuscript; Supplementary Materials from the NOAA repository
  copy, including Table S1), P2 (PMC full text), ENA run reports and experiment XML (D1, D2), BioProject records
  (D3), the assembly sequence report (D4), Europe PMC accession searches. Remaining gaps: none affecting a decision;
  the science.org copy of P1's supplement was not used (bot check), the NOAA copy was read instead.
- Independent check: Fable reviewer on DEC7-DEC14 (above); one disagreement (SAMN20563477) recorded.
- Counts: sequenced 20; QC pass 15; passing wild 15; candidates 14; selected 12.
- Open decisions: none.
- Validation: `python3 src/validate.py phocoena-sinus` reports 0 errors and 0 warnings. Material caveats: five QC
  failures are DNA-quality judgements on the sheet runs (other runs of those animals exist); SAMN20563477's outcome
  is a recorded disagreement with the independent reviewer.
- I inspected the generated report (`report.html`) and `papers.md`: counts, collection rows, decisions, QC
  groupings, figures and per-sample notes.
