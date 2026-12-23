# Calls: Archocentrus centrarchus

Fresh review under SPEC 0.2 by v2-b60, 2026-12-22. 24 sheet samples: 3 quaddRAD pools (PRJNA376394, P2),
1 lab-bred assembly female (PRJNA682377, P1) and 20 resequenced lake fish (PRJNA682530, P1).

## Sources and BioProjects

### PRJNA376394: source by sample_match (DEC3)

Question: which paper generated pool_2, pool_4 and pool_5? No data statement exists in the archived published
copy of P2 (text and raw page streams checked) and the BioProject links no publication. For P2: the BioProject
description and ENA experiment titles are P2's title word for word; the project holds exactly six A. citrinellus
pools named A-F (P2's technical subpools A-F) and six A. centrarchus pools 1-6 (P2's six biological pools); HiSeq
2500 with 2 × 151 bp reads (302-base spots) as P2 states; the 12 runs total 501.5 M reads against P2's "502
million (M) paired sequences"; submitted by the University of Konstanz (the authors' institution) in February 2017,
the year of publication. Against: nothing; no other candidate found (Europe PMC accession searches found no paper).
Call: P2, `sample_match`, high confidence. The independent reviewer reached the same reading and added that the
six A. centrarchus pools sum to the 343 M reads P2 reports for the biological set.

## Pooling and data type

### The three quaddRAD samples (DEC2)

SAMN06379698, SAMN06379700, SAMN06379701 are whole outer-barcode pools of P2's ddRAD library, each holding 9 or 12
individually inner-barcoded fish that only the authors separated. The sheet takes each pool as one sample, so the
pipeline genotyped 9-12 genomes together: `pool_seq = yes` (POLICY 31) and `non-WGS: RAD/GBS`. They also fail
both numerical criteria (depth 0.40-0.43×, F_MISS 0.90-0.93). Basis `paper`. Excluded from kinship. Origin: P2's
67 fish were "collected in 2012" in Lake Managua and crater Lake Xiloá, so `wild` by paper; location only
Nicaragua, since each pool's lake make-up is in the unobtained Table S4. Independent reviewer: same reading
(pool_seq yes, non-WGS: RAD/GBS, link convincing but inferential).

### SAMN16988351: WGS: mate pair (DEC4)

The sheet uses one run, SRR13192255, library ArcCen.MP.225, which P1 Table S1 lists with exactly the same raw
read count (70,338,055) as the mate-pair library (insert 8344 ± 844) of the assembly female, made with the Nextera
Mate Pair kit and the iMate protocol; ENA's design text says "mate-pair sequencing library". The same BioSample's
paired-end runs (ArcCen.HiSeq.01-05) are not on the sheet, so there is no mixture of preparations (POLICY 11):
`WGS: mate pair`, basis `paper`, note `mate pair`. Under the library exception the two accepted reviewer flags for
f_miss > 0.2 are not counted; the two accepted het_f < -0.1 flags count but, being flags only, do not meet
criterion 3 (shown as `below bar` in `qc_problems`). Independent reviewer agreed.

## Sample type

### SAMN16988351: captive (DEC5)

P1: "we used ... an F1 individual from wild-caught fish for Ar. centrarchus" for the assembly, a single adult
female; this BioSample is that female (sex female; its mate-pair run matches Table S1). Born in captivity to
wild-caught parents: `captive`, note `parents wild-caught`, basis `paper`. P1 names no facility, so no kind note
beyond that (the paper's mention of generation time "in the lab" suggests a lab stock, which is not stated for this
animal). The parents' capture site is not given: no provenance (`location_basis = none`). It is not the mapped
assembly animal (fArcCen1 is the male SAMN09948522). Independent reviewer: captive, same reasons.

### The 20 PRJNA682530 fish: wild (DEC6)

P1 resequenced "20 Ar. centrarchus (10 individuals for each lake)" as samples of the Lake Managua and crater Lake
Xiloá populations to infer when Xiloá was colonised; the BioProject states the same aim, every run is titled
"from Lake Managua" or "from crater Lake Xiloa", and every fish has a collection voucher. A competing captive
origin would have to rest on the lab's keeping of the species, which P1 mentions only for the separately named F1
assembly female; for these fish it is hypothetical. `wild`, basis `paper`. Location: the lake comes from the
BioSample name (ArhcCentr_Managua_nn / ArhcCentr_Xiloa_nn) and agrees with the run title, the country from
geo_loc_name: `Nicaragua: Lake Managua` or `Nicaragua: Lake Xiloá`, basis `record`, no coordinates (no source gives
them; lakes are not geocoded). The genetics agree with the lake labels (clean PC1 split) but were not used to set
type or place. Independent reviewer: wild, paper, high confidence.

## DNA quality

Screen: all 21 WGS samples were compared with the species and the two lake groups (`kinship/comparison_groups.tsv`,
`qc_comparisons.tsv`). The 20 lake fish are ordinary on allele balance (ab_mid_def 0.049-0.084, ab tails
0.025-0.036 / 0.005-0.013), homozygote mixing, Tv/Ti sensitivity (tv_delta_het_rate -0.009 to 0.001) and
substitution spectrum; C>T skew fractions track depth (highest in the 12-16× fish). Xiloá fish have higher F (0.09-
0.14 filtered) and lower heterozygosity than Managua fish, as a founder population scored against both lakes'
frequencies should; SAMN16993269 (Xiloá, 40×) has the highest F (0.145) and lowest median KING, within the Xiloá
spread. Two samples needed a call.

### SAMN16988351: pass with concern (DEC7)

Observation: filtered F -0.5049 (species median -0.006; next lowest -0.03), heterozygote rate 0.357 against
0.228-0.235 in the ten Managua fish; F_MISS 0.28, filtered call rate 0.46, median genotype depth 10, proper pairs
88.5% (others about 97%); the cohort's only mate-pair library and only lab-bred animal.

Tests (predictions first):
- *Mixed DNA* predicts excess low-fraction heterozygotes and other-allele reads at homozygotes that rise with
  population frequency. Contradicted: ab_mid_def 0.045 (cohort lowest), low and high tails 0.027 / 0.008 (cohort
  medians 0.029 / 0.007), hom_mixed at the median, vis_homref 0.0026 and c_hom 0.0005 (cohort lowest). Its allele-
  balance shift is raised against every partner equally (0.031-0.042, gap 0.0006): no donor on the sheet.
- *DNA damage* predicts a transition-driven excess. Contradicted: transversion-only heterozygote rate 0.349 against
  0.357 filtered (tv_F -0.496).
- *One region* predicts concentration. Contradicted: per-chromosome heterozygote rate is 1.17-1.37 times the Managua
  median on 22 chromosomes (0.98 on chr 2, 1.10 on chr 18).
- *Genuine ancestry* (an F1 of parents from different or unsampled populations) predicts balanced heterozygotes
  and changed homozygote composition. Supported: homozygous-ALT calls are 0.046 of filtered calls against
  0.118-0.136 in the lake fish, and 0.072 against 0.155 even among homozygous calls, varying by chromosome from
  0.014 to 0.076 (lake fish uniform near 0.12). If one parental haplotype is close to the reference genome (fArcCen1,
  a Nicaraguan fish collected by the same lab), sites where Managua fish are mostly ALT become heterozygous in this
  animal: that one model predicts both the heterozygote excess and the homozygous-ALT deficit, and the chromosome-
  scale variation suggests long shared haplotypes. A library artefact would not shift homozygotes from ALT to REF.
  Its IBS0 to Managua fish (0.042) is near the within-Managua range and k0 is about 1: Managua-like, not a relative.
  Nothing in the records links it to fArcCen1, and the parents' origin is unrecorded, so this stays a hypothesis.
- *Library artefact* predicts filter sensitivity and error-like private variants. Weakly supported: the
  allele-balance filter alone raises its F about as much as everyone else's (-0.27 to -0.18; others +0.07 to +0.08),
  so imbalanced heterozygotes are not the cause; but GQ ≥ 20 alone moves it from -0.27 to -0.70, against -0.04 to
  -0.17 for the 12× Managua fish SAMN16993263, a stronger dependence on genotype quality than its slightly lower
  depth explains. Private sites are doubled (3,054 vs about 1,500), as divergent ancestry would also predict, with
  private Ti/Tv 1.13 (Managua 1.27-1.63, Xiloá 0.83-1.56 on few sites); proper pairs are lower, as expected of a
  mate-pair library. There is no protocol-matched control.

Conclusion: the excess is genome-wide and not mixture or damage, and a plausible ancestry model explains much of
it, but that model is untested (parents' origin unrecorded) and the strong genotype-quality dependence on the only
mate-pair library in the cohort leaves a library contribution open. A user
estimating diversity or inbreeding from this animal would need to check first, and the check could change use:
`pass with concern`, note `flag: DNA quality concern (genome-wide excess heterozygosity on a mate-pair library,
filtered F -0.50). Check heterozygosity in the same female's paired-end runs SRR13192256-SRR13192260 against these
calls`. Not a judgement failure: no evidence establishes that the calls are unreliable, and the leading
explanations do not include mixture. The adjacent outcome, pass with notes, would fit if the ancestry account were
established; it is not, because the parents' origin is unrecorded. The call removes nothing from the default cohort
(the animal is captive) and leaves it out of the report PCA fit.

Independent reviewer (Fable, given evidence and rules first): pass with concern, moderate confidence, could not
exclude pass with notes; it pointed out the private Ti/Tv, the cohort-high private allele-balance outliers (302
heterozygotes only), the call rate and the filter sensitivity (raw -0.27, filtered -0.50). It also judged that
reference-relatedness does not explain the heterozygote excess at shared sites; I think the model above does, but
that does not settle it. I had first leaned to pass with notes on the strength of the homozygous-ALT pattern.
Checking its points, the allele-balance part of the filter sensitivity turned out ordinary while the GQ part did
not; with an untested explanation and no control, I adopt pass with concern, the adjacent outcome being pass with
notes.

### SAMN16993261: pass with notes (DEC8)

Raised in the independent review. Other-allele reads at homozygous calls rise with the other allele's cohort
frequency three times as steeply as in other lake fish (c_hom 0.0083 vs 0.0015-0.0035; the excess is steady across
all frequency bins in `hom_bins.tsv`, not one bin), and vis_homref is 0.016 against 0.004-0.010. A trace of another
fish's DNA would predict this. A mixture large enough to matter would also predict low-fraction heterozygotes, a
raised allele-balance shift towards a partner and a raised heterozygote rate: none is seen (ab_mid_def 0.063 at the
median, ab_shift 0.027 with a 0.003 gap, filtered F -0.018, hom_mixed 0.0007, KING row ordinary). The homozygote
slope is supporting evidence only and cannot be converted into a mixture fraction. Pass with the note
`DNA quality note: ...`; it stays in the default cohort.

## Kinship calibration (DEC1)

Panel: nuclear (24 numbered chromosomes; no sex chromosome known or labelled; sex recorded only for the F1 female,
so no sex-based check of linkage was possible). 21 samples, 87,408 QC SNPs, 70,884 after site filters; pools are
12.5% of the joint VCF, so ExcessHet was not applied and site depth used summed FORMAT/DP (POLICY 45, 55); GATK hard
filters alone remove 12.1% of sites; under the `gatkonly` and `site` settings and on the whole panel the top pairs
are the same and every within-lake pair stays below KING 0.04.

`kinship.html` and `pairs_stats.tsv`: within Managua (45 pairs) filtered KING -0.011 to 0.007, IBS0 0.038-0.041;
within Xiloá (45) KING -0.028 to 0.024, IBS0 0.033-0.039 (higher background, as a founder population predicts);
between lakes (100) KING -0.155 to -0.097, IBS0 0.048-0.054. These distributions are continuous; none of the 25
leads leaves them, and ranks are stable at dp6_gq20, dp10_gq20, tv and on the whole panel. Top pair
SAMN16993273-SAMN16993276: KING 0.024, IBS0 0.033, k0 0.84 (first degree would be near 0.25 with k0 near 0 for
parent-offspring or 0.25 for full sibs; second degree near 0.125 and 0.5). All leads are `unrelated or distant`;
the three highest Xiloá pairs are `moderate` because a distant tie in a small founder population cannot be excluded.
No same genome: no shared identifiers and no pair near identity. Whole-row shift: SAMN16988351, whose KING is
depressed (-0.07 to Managua, -0.20 to Xiloá) by its heterozygote excess; its IBS0 still rules out a close relative,
so its kinship is assessable for that purpose and no insufficient-kinship flag is needed. No other whole-row shift.
Independent reviewer: no same-genome, first- or second-degree pair, high confidence.

## Default cohort (DEC9)

Candidates: the 20 passing wild lake fish. No `separate` links, so `unrelated.tsv` keeps all 20 (10 Managua, 10
Xiloá). Out: the three pools (fail) and SAMN16988351 (captive; also a DNA quality concern). Limitation: ten fish
per lake from one study; background kinship in Xiloá is slightly higher than in Managua.

## Populations (DEC10) and PCA

Two populations, Lake Managua and Lake Xiloá: P2 reports allopatric interlake divergence and no within-lake
clusters, P1 models Xiloá as colonised from Managua with a bottleneck and later admixture, and the report PCA puts
the lakes at opposite ends of PC1 (11.4% of variance, 47,988 sites, 20 fitted fish). PC2 (5.8%) splits the Managua
fish five against five (SAMN16993257, -58, -59, -62, -63 against -60, -61, -64, -65, -66), but its eigenvalue
(1.14) is barely above PC3 and PC4 (1.11, 1.09); the split loosely tracks read depth and the share of reads passing
filters, and P1 sequenced "five individuals per lane", so a sequencing batch is a plausible cause that the records
cannot confirm (no lane assignments). It does not justify splitting Lake Managua. The F1 female and the pools are
unassigned.

## Sign-off

- Date: 2026-12-22. Reviewer: v2-b60. Baseline commit: d429668 (fresh review under SPEC 0.2, POLICY rulings 1-55).
- Sources checked: P1 Xiong et al. 2021 (full text, Table S1-S15 workbook, data statement), P2 Franchini et al.
  2017 (KOPS published copy; no data statement found; supporting tables not obtained and not needed for any call),
  P3 Kautt et al. 2020 (rejected as source); ENA run reports and experiment records for all three BioProjects
  (D1-D3, D6), NCBI BioProject records (D4), the assembly sequence report (D5), BioSample records, pipeline QC files
  and reviews.json. Remaining gaps: P2 Table S4 (lake make-up of each pool; cannot change a call); the parental
  origin of the F1 female (unrecorded); lane assignments behind the weak Managua PC2 split.
- Independent check: Fable reviewer, given evidence and rules first, on pools and data type, the F1 female's data
  and sample type, the 20 lake fish's type, the F1's DNA quality and kinship. Agreed on all but DNA quality, where
  it read pass with concern (moderate) and I had leaned pass with notes; I adopted pass with concern after
  checking its points (calls.md, DNA quality). It also raised SAMN16993261's homozygote signal (DEC8, pass with
  notes). No outstanding review need beyond the concern's named check.
- Counts: sequenced 24; QC pass 21; passing wild 20; candidates 20; selected 20 (10 Lake Managua, 10 Lake Xiloá).
- Open decisions: none.
- Validation: 0 errors, 0 warnings. Material notes: three pools fail (pool-seq, RAD, depth, missingness);
  SAMN16988351 is captive with a DNA quality concern; SAMN16993261 has a DNA quality note.
- Report: built and inspected (usable-count funnel 24 → 21 → 20 → 20, collections by source paper, decisions,
  QC failures and flags, PCA, heterozygosity, relatedness and QC figures, notes for reanalysis, papers.md).
