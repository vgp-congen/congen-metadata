# Judgement calls: Passer domesticus (house sparrow)

Fresh review under SPEC 0.2 by v2-b53, 2026-12-21/22, baseline commit d429668. 27 sheet samples from two
BioProjects: PRJEB27649 (20 birds, Ravinet et al. 2018) and PRJNA255814 (7 birds, Elgvin et al. 2017). The mapped
assembly GCA_036417665.1 (bPasDom1.hap1) is a female from the Faroe Islands (SAMN39255856) that is not on the sheet,
so no sample is a `genome sample`. Reading notes and per-sample tables are in `papers_notes.md`.

## Sources and BioProjects

### PRJEB27649: Ravinet et al. 2018 by `sample_match` (DEC1)

Question: which paper generated the 20 sheet runs of PRJEB27649 (ERR2697464-ERR2697504)?

- For: the BioProject title and description are P1's title and abstract (120 individuals, three Bactrianus
  populations). P3 Table S1 lists all 20 sheet birds under exactly their BioSample names, with population, sex,
  coordinates and Reference "This study"; the per-bird depths in Table S1 track the sheet yields within every batch
  (papers_notes.md). P2 (authors' version) describes mist-netting, TruSeq 180 bp libraries and HiSeq 2000 / HiSeq X
  sequencing at Genome Quebec, matching the runs (TRU_SEQ, HiSeq X Ten and HiSeq 2000), and the submitter is the
  authors' centre (University of Oslo, CEES). Europe PMC text-mines PRJEB27649 from P1 and from no other paper (D4).
- Against / limits: the published text of P1 was not obtained (bot check; PMC holds the abstract only), so its data
  statement could not be read; P2's statement predates deposition and names no accession. P2 is the version
  submitted for review; changes at proof cannot be checked.
- Call: P1 is the source, `sample_match`, high confidence. A human with access to the published PDF could upgrade the
  link to `data_availability`; no decision depends on it.

### PRJNA255814: Elgvin et al. 2017 by data statement (DEC2)

P4's data statement lists SRR5407744-SRR5407749 (reference assembly) and SRR5369936-SRR5369966 (population
resequencing) in PRJNA255814; the 8 sheet runs fall in these ranges. Ravinet et al. 2018 (reuse, Table S1 cites
Elgvin 2017 for these birds) and David et al. 2024 (P5; later structural-variant study of Norwegian and Finnish
sparrows in the same BioProject) are rejected as sources.

## Sample type: all 27 wild (DEC5)

Ravinet et al. caught every bird with mist nets "at each sampling location", blood-sampled and released them (P2);
Elgvin et al. mist-netted male house sparrows from Norwegian populations (P4, table S3 gives place and date for each
bird). 8887266 was a ca. 20-day-old fledgling born on Aldra (BioSample birth location, age, collection date), an
island population monitored in the field since 1998 (P4). No captive or aviary bird is described, and for free-living
sparrows caught in the field no other origin is credible. All `wild`, basis `paper`.

## Data type: SAMN02929199 is `WGS: mate pair` (DEC3)

The sheet gives this bird only SRR5407744 and SRR5407747. Their ENA experiments carry design descriptions "10kb MP"
(SRX2700193) and "3kb MP" (SRX2700196), and their read counts reproduce P4 table S1's Mate Pair 10,000 bp library
(166,477,940 reads = 2 x 83,238,970 spots) and, with SRR5407746, the Mate Pair 3,000 bp library (566,727,504 reads).
All sheet bases are mate pair, so POLICY 11's mixed-library default does not arise. The bird's 180 bp paired-end runs
(SRR5407748/SRR5407749) are not on the sheet. `WGS: mate pair`, note `mate pair`, basis `paper`. Independent reviewer:
same reading. The draft (`draft.py`) proposed plain WGS because it does not read "MP" as mate pair (proposals.md).

## Reviewer comment correction (DEC4)

REV1 flagged SAMN02929199: "Abnormally high missingness and abnormally high dplicates". The parser read missingness
only. "dplicates" is a misspelling of duplicates and "abnormally high" duplicates can only mean the duplicate rate
(percent_duplicates 48.55, the cohort maximum; no identity question was raised). Corrected to `miss,dups`
(POLICY 32). On mate-pair data the missingness reasons of REV1 and of REV2's accepted `qc:f_miss>0.2` proposal are
not counted (POLICY 11); REV1's duplicate reason is a counted flag. Two flags never meet criterion 3, so the sample
passes the rules; `qc_problems` reads "below bar: high duplicate rate (49%)".

## Species identity: the Bactrianus sparrows (DEC6)

Ten birds are recorded as *Passer domesticus bactrianus* (BioSample organism and scientific_name). P2 calls it a house
sparrow subspecies, migratory and non-commensal, separate from European house sparrows on PC1/PC2 and in ADMIXTURE,
with limited interbreeding in Kazakhstan and divergence dated about 11 kya. In this cohort PC1 of the report PCA
(11.6%) separates all of them from the house sparrows as one coherent cluster; filtered KING between them (-0.045 to
-0.001, without KAZ14014) is like that within the house sparrow groups. This is within-species population
structure with a published subspecies name, not divergence beyond population structure, so neither
`other species` nor `flag: genetically divergent` applies (POLICY 27, 48). Each gets `recorded subspecies:
bactrianus`. Independent reviewer: same reading. They form their own population (below).

## Locations

- PRJEB27649 birds: one coordinate pair per population from P3 Table S1, matched by individual ID, basis `paper`;
  `location_notes` says the point marks the sampling site. For Bactrianus birds the note also says the source calls
  them migratory and does not say whether they bred at the capture site.
- PRJNA255814 birds: per-bird approximate points from P4 table S3, basis `paper`. 8887266: Aldra, from table S3 and
  the text (66°24'N, 13°6'E), agreeing with the BioSample place.
- Leka birds SAMN06619693 (8L64869) and SAMN06619695 (8M31651) (DEC15): P4 gives per-bird points; P3 gives one Leka
  point (65.0494, 11.6033) for all Leka birds, 6-7 km from P4's points and equal to P4's point for another bird
  (8N05890). Both put the birds on Leka; P4's per-bird points are kept and P3's site point is named in
  `location_notes`. Low stakes: the island is not in doubt.

## Recorded sex against Z/W genotypes (DEC13)

Panel: autosomes 1-37 plus two unlocalized autosomal scaffolds primary; Z (CM071456.1) and W (CM071464.1)
sex-linked (D3). Recorded sexes (kinship/sex.tsv) come from BioSample sex or descriptions and the papers. In
`chromosome_stats.tsv` recorded males show Z relative depth 0.90-1.11, Z heterozygote rate 0.07-0.18 and 86-165 of
412 W sites called; recorded females show Z depth 0.43-0.53, Z het 0.009-0.015 and 294-384 W calls. Four birds
recorded male look female:

| sample | label | Z rel. depth | Z het rate | W calls | W rel. depth |
|---|---|---|---|---|---|
| SAMEA4785111 | PO250 | 0.52 | 0.011 | 386 | 0.52 |
| SAMEA4785113 | Pdomesticus_2_Kardeh_1 | 0.55 | 0.009 | 350 | 0.36 |
| SAMEA4785119 | Pdomesticus_8_Golestan_104 | 0.50 | 0.006 | 351 | 0.40 |
| SAMEA4785120 | Pdomesticus_9_Golestan_105 | 0.45 | 0.009 | 358 | 0.45 |

Every non-French bird in P3 Table S1 reads M, so the sex column may have been filled by default for those
populations, but that is a guess. Each of the four clusters with its own population, so nothing suggests a swap
between populations. Under POLICY 44 and AGENTS the recorded sex stays, the conflict is written in `attention`, and
nothing else changes. Independent reviewer found the same four.

## Kinship calibration (DEC7)

Inputs: QC VCF of 93,978 SNPs; 88,901 pass the standard site filters (GATK hard filters alone remove 3.3%). No
pools, so ExcessHet stays. All 27 samples are in the diagnostic cohort (`excluded.tsv` empty). Reviewed in
`kinship/kinship.html`, `pairs_stats.tsv`, `samples_stats.tsv` and the whole-panel tables.

- Background, filtered KING: Sales birds -0.017 to 0.018 (median -0.010); Norway pairs -0.107 to 0.033 (median
  -0.036; lower and wider because the island birds are inbred to different degrees); Bactrianus pairs -0.045 to
  -0.001 (median -0.014, without KAZ14014); between house and Bactrianus about -0.15 to -0.26. IBS0 medians 0.026
  (within Sales, within Bactrianus) to 0.030 (Norway).
- One pair stands far outside this: SAMN06619695-SAMN06619700 (DEC8). Next highest is SAMN06619700-SAMN06619701 at
  0.033 (DEC9). Everything else is background.
- Whole-row shifts: SAMEA4785095 (KAZ14014) is raised by about 0.02-0.03 with every partner and is the top partner
  of most Bactrianus birds; this follows its DNA quality signal (DEC11), not kinship. SAMN02929199 (8887266) is
  strongly negative with everyone (filtered KING -0.65 to -0.37) because it is inbred and shallow (30,459 filtered
  calls); KING-robust is uninformative for it, but its opposite-homozygote rate is above the unrelated expectation
  with every partner (k0 1.75-2.48), which excludes a parent-offspring or full-sibling partner in the cohort.
  SAMN06619695 (8M31651) is also more inbred (filtered F 0.176, Z het 0.069) and has a lower row.
- Sensitivity: the leads keep their ranks at dp6_gq20, dp10_gq20, strict and tv; the whole panel gives the same
  pairs (8M31651-8N73248 0.219, 8 opposite of 45,519; 8N73248-8N73604 0.030). PLINK KING orders the top pair the
  same (0.185).
- No documented relatives (no `known_pairs.tsv`); no shared identifiers.
- Limits: 27 birds in two continental groups, 7 Norwegian birds from several islands; the Norwegian background is
  shallow (about 9-10x) and inbred, which widens its KING spread.

## Pairs

### SAMN06619695 (8M31651) - SAMN06619700 (8N73248): close relative, high confidence, `separate` (DEC8)

- Genetics: filtered KING 0.226 (dp6 0.232, dp10 0.228, tv 0.226, whole panel 0.219); 8 opposite homozygotes in
  43,241 joint sites (IBS0 0.0002, k0 0.007) against 1,062-2,159 for every other Norwegian pair; hetconc 0.504
  against 0.24-0.38 for all other pairs; discordance 0.537. On Z, 0 opposite homozygotes in 2,204 filtered joint
  sites (other Norwegian male pairs 54-122 in about 2,100-2,400).
- Reading: first degree; almost no opposite homozygotes favours parent-offspring over full siblings (which would show
  about a quarter of the background count). Not the same animal (discordance 0.54, KING far below 0.5, different
  rings). An artifact is unlikely: both birds have ordinary allele balance and ordinary rows otherwise; 8M31651's
  inbreeding would lower, not raise, KING.
- Records: 8M31651 was caught on Leka on 2/14/10 and 8N73248 on Lauvøya on 3/6/13 (P4 table S3);
  no source documents a relationship. The distance (about 150 km between the published points) is unusual for a sedentary species but does not weaken the
  genetic evidence; noted in both birds' `attention`.
- Effect: `separate`. `derive.py` keeps SAMN06619695 (higher depth) and leaves SAMN06619700 out of the default set.
  Independent reviewer: same call.

### SAMN06619700 (8N73248) - SAMN06619701 (8N73604): more distant relative, low confidence, `record` (DEC9)

Both caught on Lauvøya a day apart (3/6/13, 3/7/13). Filtered KING 0.033 against a Norwegian median of -0.036, IBS0
0.0227 against about 0.030, k0 0.86; similar at dp6 (0.041) and dp10 (0.035). Consistent with a third-degree or
weaker tie in a small island population; nothing suggests first degree. `record` costs no sample. The independent
reviewer proposed the same.

## DNA quality

Screen for every cohort member: fixed criteria all pass (F_MISS 0.025-0.212, depth 9.4-26.8). Comparison groups
(`kinship/comparison_groups.tsv`): france_sales, norway, norway_resequencing_180bp, house_europe, bactrianus,
bactrianus_chokpak, bactrianus_iran. Damage screen: blood samples; C>T skew fractions 0.22-0.35 with the highest
(8887266 0.348, KAZ14014 0.343) about 1.5 scaled MAD above the species; Tv-minus-filtered heterozygosity changes
-0.0047 to 0.0022 for all birds; no transition-specific excess. Pipeline F prompts: none above 0.70 or below -0.15.

### SAMN02929199 (8887266): pass with notes (DEC10)

- Observation: mate-pair-only data with 48.55% duplicates and 89% proper pairs; median genotype depth 7 (mean depth
  10.3); 30,459 filtered calls against 57,000-65,000 for the six Norwegian 180 bp birds. Filtered F 0.374;
  heterozygote ratio to its comparison peers 0.680. Allele-balance shift 0.061, the cohort maximum (Norway 180 bp
  birds 0.006-0.014), positive with all 26 partners (0.037-0.074, each on about 230-330 ALT-side and 630-1,070
  REF-side heterozygotes); low and high allele-balance tails 5.8% and 1.8% (Norway 1.5-2.2% and 0.6-0.9%).
- Prediction for mixed DNA: other-allele reads at homozygous calls should rise with the other allele's frequency,
  and a female with foreign DNA should gain Z heterozygotes. Not met: vis_homref 0.0011 and c_hom 0.0008 sit inside
  the Norway 180 bp range (0.0008-0.0013, 0.0003-0.0013); Z heterozygote rate 0.010 (36 of 3,578) as in other
  females (0.009-0.015), though at median Z depth 3 that test has little power. Mean ALT fraction of heterozygotes
  is 0.47-0.51 on the 17 chromosomes with at least 100 heterozygotes, as in the 180 bp Norwegian birds (0.47-0.52).
- Weight of the allele-balance measures: the tails rest on 171 heterozygotes at depth 15 or more (10 in the low
  tail, 3 in the high tail), and the shift uses heterozygotes at depth 10 or more; for a sample of median depth 7
  with heavy duplication these are the upper depth tail, where repeats and duplicate-inflated counts concentrate.
  No protocol-matched mate-pair peer exists in the cohort to calibrate this.
- Heterozygosity: the deficit matches the documented pedigree F of 0.3125 and low SNP-chip heterozygosity (P4);
  1 - F predicts a ratio of about 0.69 against the observed 0.68. Per-chromosome heterozygosity varies as runs of
  homozygosity would make it.
- Region: the excess allele-balance skew is spread over the chromosomes roughly in proportion to their size (largest
  contributors CM071426.1, CM071428.1, CM071427.1), so no one region drives it.
- Call: pass with notes. The note records the mate-pair-only data, the depth, and the skew at the few deeper
  heterozygotes with the failed mixture predictions. My initial lean was pass with concern (next check: compare
  allele balance in the bird's 180 bp paired-end runs SRR5407748/SRR5407749, not on the sheet); the independent
  reviewer read pass with notes with moderate confidence and judged concern the weaker alternative because nothing
  outside the allele-balance measures corroborates a problem. I agree: under SPEC 6.4 a concern needs a substantial
  departure plus corroboration, and the corroborating predictions failed. Re-calling from the paired-end runs
  remains the obvious check if anyone needs this bird's genotypes at their best.
- Effect: stays a candidate and is in the default set (wild, Norway).

### SAMEA4785095 (KAZ14014): pass with concern (DEC11)

- Comparison: the three other Chokpak birds have the same depth (9.7-10.1), instrument (HiSeq X Ten) and duplicate
  rate (about 1%).
- Observation: allele-balance shift 0.041 (peers -0.001 to 0.016; Iranian birds 0.000-0.007), positive with all 26
  partners (0.030-0.051) on 666-1,345 ALT-side and 2,193-6,036 REF-side heterozygotes. Other-allele reads at
  homozygous reference calls 0.0055 (peers 0.0011-0.0016) and slope c_hom 0.0043 (peers 0.0006-0.0012), the cohort
  maximum. Both allele-balance tails raised (3.4% and 2.2% of 1,884 heterozygotes; peers 1.5-2.4% and 0.6-0.8%),
  shared-heterozygote out-of-range share 6.1% (peers 2.1-3.5%). Lowest filtered F in the cohort (-0.104; peers
  -0.089 to -0.051), raw heterozygote rate above the Chokpak peer median on 30 of 31 autosomes with at least 200
  calls and on Z (0.180 against 0.155-0.163 in the
  other Chokpak males), and a KING row raised by 0.02-0.03 with every partner.
- Prediction: if extra reads of cohort-segregating alleles are present (mixed DNA or contamination), other-allele
  reads at homozygous calls should scale with the other allele's frequency (c_hom up), allele-balance tails should
  rise and IBS0 should fall against everyone. All three hold. An admixed bird (Bactrianus x house) would raise
  heterozygosity and KING but not the read-level measures, and its PC1 position (0.222 in the pipeline PCA) is with
  the other Chokpak birds.
- Region: `kinship.py --check-region CM071428.1 --focus SAMEA4785095` (the largest contributor to its excess skew):
  shift 0.0407 -> 0.0394 over the same 26 partners, tails 0.034/0.022 -> 0.032/0.024; genome-wide.
- Against: filtered heterozygosity and the heterozygote ratio (1.052 against Chokpak 1.002-1.033) are close to
  KAZ14005, so the standard genotype filters remove most of the effect; the cause is not demonstrated and nothing
  shows the calls are unusable.
- Call: pass with concern, `flag: DNA quality concern (allele-balance shift and excess other-allele reads at
  homozygous calls). Check read-level allele counts in the BAM against the other Chokpak birds`. A read-level count
  at homozygous sites where the other allele is common (GenomeArk `bams/SAMEA4785095.bam` against the other three
  Chokpak BAMs) could clear the bird or show a mixture. Not run here: the concern already keeps the bird out of the
  default set and a fail would need more than a small check. Independent reviewer: pass with concern, about 60/40
  over pass with notes; suggested the same kind of read-level check (an mtDNA minor-haplotype test is not possible on
  this assembly, which has no mitochondrial sequence).
- Effect: out of the default set and out of the PCA fit.

### SAMEA4785089 (FR064): pass with notes (DEC12)

Other-allele reads at homozygous reference calls 0.0058 and c_hom 0.0030, above the other Sales birds (0.0030-0.0037,
0.0013-0.0019); its read-processing profile also differs (fastp pass 0.818 against 0.983-0.987; duplicates 1.2%
against 6.6-16.9%). Heterozygosity (filtered F 0.092, heterozygote ratio 1.00), allele-balance tails (1.8%, 1.1%),
shift (0.012, slightly above 0.004-0.009) and the kinship row (median KING -0.054) are ordinary. An informational
read-level difference without a genotype consequence: `DNA quality note`. The independent reviewer read a plain pass
with an optional note; the note is kept so users can see the difference.

### Others

Every other bird is a plain pass. 8M31651 (SAMN06619695) is less heterozygous than other Norwegian birds (filtered F
0.176) with ordinary allele balance: island inbreeding. Negative F in the Bactrianus birds reflects the
house-dominated allele frequencies of the cohort.

## Default cohort (pruned for close relatives)

Candidates: 26 (27 wild passing birds minus the KAZ14014 concern). Selected: 25. The only `separate` link removes
SAMN06619700 (8N73248), keeping SAMN06619695 (8M31651, higher depth). The `record` tie (8N73248-8N73604) costs
nothing. No genome sample, trio parent, hybrid, divergent or haploid-like bird (maximum filtered F 0.374). No
`selection.tsv` changes: no extended family is over-sampled (one first-degree pair and one weak tie in 27 birds).
The set holds 16 European house sparrows (9 Sales, 1 Oslo, 6 Norwegian islands including the inbred 8887266) and 9
Bactrianus sparrows (3 Chokpak, 6 Iran). Limits: the Norwegian island birds are inbred and shallow; 8887266 is
mate-pair data with a third of the filtered calls of its peers; populations are small.

## Populations (DEC14)

Two: European house sparrow (17: France, Oslo, Norwegian islands) and Bactrianus sparrow (10: Chokpak and Iran).
The Bactrianus split follows the source (separate PCA and ADMIXTURE cluster, limited interbreeding, about 11 kya) and
PC1 here. France and Norway are kept together: the source treats them as European house populations differing
slightly in Spanish ancestry, and in the report PCA PC2 (5.3%) spreads the Norwegian island birds from the French
birds with the Oslo bird in between, which looks like a gradient with island drift rather than a separate history.
That residual structure, and among-island differences, matter for analyses. Chokpak and Iran are one Bactrianus
cluster. The independent reviewer agreed on both points.

## Independent review

A Fable reviewer read the rules and the evidence (inputs, kinship tables, papers, ENA records) without being told my
views, and answered nine questions. Agreement: mate-pair data type; KAZ14014 pass with concern (60/40); 8M31651-
8N73248 close relative, high confidence, separate; 8N73248-8N73604 more distant relative, record; Bactrianus within
species, separate population, France and Norway together; the same four sex conflicts, recorded without change.
Disagreement: 8887266, where I leaned pass with concern and the reviewer read pass with notes (moderate confidence);
I adopted pass with notes for the reasons above. FR064: reviewer plain pass with optional note; I kept the note. The
reviewer did not open `kinship.html` or run region or background checks (read-only brief).

## Sign-off

- Date 2026-12-22; reviewer v2-b53; fresh review under SPEC 0.2 from baseline commit d429668 (POLICY rulings up to 55).
- Sources checked: P1 Ravinet et al. 2018 (published text not obtained: Royal Society bot check, PMC abstract only),
  read through its authors' version P2 (NVA, hdl 10852/73681) and its supplementary tables P3 (Table S1); P4 Elgvin
  et al. 2017 with Supplementary Materials; P5 David et al. 2024 (rejected, later reanalysis); ENA run reports and
  experiment XML (D1, D2); assembly sequence report (D3); Europe PMC accession searches (D4); BioProject XML (D5).
  Not obtained: P1 published text (would let PRJEB27649 move from `sample_match` to `data_availability`) and the
  Dryad per-individual file D6 (expected to repeat Table S1). No decision depends on either.
- Remaining gaps: no read-level check of KAZ14014 (the concern's next check); 8887266 is represented on the sheet by
  mate-pair runs only, so its genotypes are sparse; recorded sex of four birds conflicts with their Z/W genotypes
  (recorded, not changed).
- Independent check: a Fable reviewer read the rules and evidence for nine questions (calls.md "Independent
  review"). It agreed on all calls except 8887266, where it read pass with notes and I had leaned pass with concern; I
  adopted pass with notes. No outstanding review need.
- Counts: sequenced 27; QC pass 27; passing wild 27; candidates 26 (KAZ14014 withheld, DNA quality concern);
  selected 25 (8N73248 left out as the close relative of 8M31651). Populations: European house sparrow 17 (16 in
  the set), Bactrianus sparrow 10 (9 in the set).
- Open decisions: none.
- Validation: `python3 src/validate.py passer-domesticus` 0 errors, 0 warnings. Material warnings: none.
- Report: `report.html` and `papers.md` generated and inspected (counts 27 -> 25, six collection groups, 15
  decisions, QC flags, map with all 27 located, PCA 25 fitted / 1 projected / 1 omitted, relatedness, heterozygosity,
  populations, reanalysis notes).
