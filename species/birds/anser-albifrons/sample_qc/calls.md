# Judgement calls: *Anser albifrons*

Fresh review under SPEC 0.2, 2026-12-22, v2-b87. Eleven sheet samples: ten from P1 (PRJEB35788, AnAl01F01-F05 and
AnAl01M01-M05) and one from P2 (PRJEB20373, AnAl01U02). No sample answer rests on `judgement`; the calls below are the
consequential readings of records, papers and genetics, each with its decision row. An independent reviewer (Fable),
given the rules and evidence but not these answers, read Q1 kinship, Q2 DNA quality and Q3 sample type and location;
its readings are recorded under each topic. It agreed on every call.

## Sources and links (DEC6)

- PRJEB35788: P1's data statement names the project and P1 describes collecting and resequencing ten A. albifrons.
  The ten BioSample names equal the ten P1 Table S1 SampleNames, and P1 Table S2 read counts match the runs row for
  row (2.2-4.3% above 2 x spots throughout, identical rank order apart from two samples 0.2% apart; papers_notes.md).
  P4 created the project (its title is the BioProject title) but sequenced only bean geese, so it is rejected for
  these runs. Link `data_availability`.
- PRJEB20373: the BioProject links P2 and P3 and its description is P2's abstract sentence. P2 first reports
  generating the 19 genomes; P3 (same authors, same genomes) carries the data statement. I kept P2 as source with
  `bioproject_link` and cite P3 as corroboration. Either choice gives the same samples and the same origin evidence.
  P2's read count for A. albifrons (209.5 M) is 15% below 2 x spots of the three sheet runs; all P2 species show a
  shortfall of 7-15% against ENA, so P2 counted on another basis. With one A. albifrons in the project, the match does
  not depend on volume.
- No paper is missing.

## Sample type (DEC1, DEC2)

**Ten P1 birds: `wild`, paper.** P1: "All samples in this study were collected from dead birds or museum samples."
Table S1 gives each A. albifrons a Dutch field locality (Maren-Kessel, Lith, Kollumerland), collector G. Müskens, and
no captive mark, whereas the same table labels its one captive specimen "Captive Bird" (AnEr01U02, A. erythropus). P1
never uses the word "wild" or says how the birds died; SPEC 6.1.1 does not require either. Competing origins: a
captive bird would be expected to carry the same label as AnEr01U02; a bird from a local feral breeding group would
still be `wild` (no source says any of these birds is feral, so no note). P4's statement that its bean geese were
"legally hunted geese during their migration" is about other birds and is not used.

**AnAl01U02: `wild`, paper.** P2 Appendix A: "All samples were collected from captive birds, except for Greater
White-fronted Goose and Barnacle Goose ... the wild samples did not show any signs of hybridization." Its Table S1
gives the provider "Collection Müskens". The same provider supplied captive Lesser White-fronted and bean geese, so the
provider alone would give `unknown` (POLICY 54), but P2 names A. albifrons explicitly as an exception to the captive
samples. One A. albifrons in PRJEB20373 (D3), so the statement applies to this BioSample.

Fable (Q3): `wild`, paper, for both groups, "no credible competing origin"; would not use `(possible)`. Agreed.

## Provenance

P1 birds: `Netherlands: <locality>` from Table S1, basis paper, no coordinates (none given; not geocoded). The note
says the place is where the dead bird was collected and that no date or breeding origin is given. The species is
migratory and the paper gives no date, so these are collection sites, not breeding origins; I did not write
"wintering" because no source says so. Fable suggested a note that these are collection sites of migratory birds;
the note says collection locality without the migration claim.

AnAl01U02: provider only ("Collection Müskens"), so place, country and coordinates stay empty (SPEC 6.5, last row).

## Data type and pooling

All eleven are individual whole-genome libraries (P1 TruSeq Nano, 350 bp inserts, 2 x 150 bp; P2 HiSeq 2500 2 x 100 bp
"nineteen goose genomes"). No pooling anywhere. AnAl01U02's SRA LibraryStrategy is OTHER; P2 decides (attention
records the disagreement). P1 says HiSeqX where ENA says HiSeq 2500; not consequential.

## Panel and sex chromosomes

`kinship/panel.json`: chromosomes 1-40 (OZ320898.1-OZ320937.1) primary, Z (OZ320938.1) sex-linked, MT (OZ320939.1)
organellar, from the NCBI sequence report (D1). Reference male (ZZ), so no W target. All panel IDs have SNPs.

Checks against the cohort (kinship/chromosome_stats.tsv):
- Z depth relative to the primary panel is 0.52-0.56 in AnAl01F01-F05 and AnAl01U02 and 0.89-0.95 in AnAl01M01-M05:
  Z behaves as a hemizygous chromosome in six birds and diploid in five, as expected for ZW females and ZZ males. The
  F/M letters of the P1 names agree with this, but no source defines them and the BioSamples record no sex, so no
  `sex.tsv` was written and recorded sex stays unknown.
- No autosome shows a sex-associated depth ratio beyond chromosome 32 (OZ320929.1, 57 sites, ratio 0.77, small
  numbers). A few unplaced scaffolds with 20-33 sites show female-low depth (possible unplaced Z fragments); they are
  outside both assigned roles.
- Raw Z heterozygosity in the six hemizygous birds (0.18-0.20) is as high as in males. 620 Z sites are heterozygous in
  at least five of six females and in no male; 530 of them lie at 75-85 Mb on Z (574 at 70-85 Mb). This fits reads from W gametologs
  mapping to Z where the assembly has no W, concentrated in one Z region. Z is outside the primary panel, so this
  affects no decision; it is a caution for anyone using Z genotypes of females.

**Publication check.** Grouped by Z depth, six inferred ZW and five inferred ZZ birds show a sharp
change near the end of OZ320938.1. At 75–84 Mb, 408 of 1,167 sites have six heterozygotes in the ZW
group and one shared homozygous genotype across all five ZZ birds. Of these, 306 have DP >= 6 and
GQ >= 20 in all eleven birds. From 84 Mb to the chromosome end, none of 302 SNPs shows this pattern.
Heterozygous calls account for 22.6% and 22.9% of called genotypes respectively in that terminal interval.
This suggests a possible pseudoautosomal region. The thinned panel cannot establish its limits.
The Z plot shows the median within each bin of the site-wise ratio of group median depths after dividing
each bird's depth by its autosomal median. Sex groups are inferred only. No sex metadata or panel changed.

## Kinship calibration (DEC3)

Primary filtered setting, 55 pairs, 64,376-84,027 joint sites each. One pair stands apart (AnAl01F01-AnAl01M01, KING
0.247, IBS0 0.0088). The other 54 form a tight unrelated background: KING -0.031 to -0.001, IBS0 0.0298-0.0330,
hetconc 0.26-0.28, k0 0.92-1.02. There is no intermediate pair, so first and second degree do not overlap here. Depth
settings (dp6_gq20, dp10_gq20), transversions and strict filters leave the picture unchanged; the whole panel gives
the same single outlier (KING 0.229). Whole-row shifts: AnAl01F04's median KING is lower (-0.022 vs -0.010), which
follows its heterozygote-count imbalance (same calls, correlated; see DNA quality); it is still scorable with all ten
partners and its partners show ordinary values. AnAl01F01 and AnAl01M01 have about half the private sites of the
others (2,014 and 1,810 vs 3,658-4,017), as expected for a pair sharing many alleles. Every individual has ten
scorable partners. No documented pedigree to check against.

## Pair AnAl01F01 (SAMEA112262509) and AnAl01M01 (SAMEA112262514) (DEC5)

Question: how are they related, and is either a copy of the other?

- For first degree: KING 0.247 (plink 0.212), k0 0.273, k0n 0.280, hetconc 0.581, against the background above;
  stable across settings (dp6 0.248, dp10 0.247, tv 0.238, strict 0.227) and on the whole panel (0.229). Both are deep
  (26.2x and 23.1x), so dropout cannot create this.
- Which first-degree kind: 660 opposite homozygotes on 74,930 sites is 27% of the unrelated expectation, the full-sib
  value (about 25%); parent and offspring at these depths would leave almost none. Full siblings are most likely;
  SPEC 7.3 does not need the two told apart.
- Not one animal: discordance 0.51, and Z dosage differs (hemizygous vs diploid). Second degree (KING about 0.125, k0
  about 0.5) does not fit.
- Records: codes 255-443 and 255-447, both from Maren-Kessel (P1 Table S1). The collection dates and ages are unknown.
  We cannot tell whether the two birds were collected together.
- Pipeline reviewers both accepted the tool's relative proposal on SAMEA112262514 (REV1 king:relative-first, REV2
  king:relative-second).

Call: `close relative`, high confidence, `separate`, both keep QC. The derived cohort keeps AnAl01F01 (higher depth,
lower missingness) and leaves out AnAl01M01. Fable (Q1): close relative, high confidence, `separate`, most likely full
siblings; parent-offspring fits less well for the same reason. Agreed.

## DNA quality (DEC4, updated by DEC8)

Damage screen, all eleven: heterozygote Ti/Tv 2.33-2.51, Ti fraction among skewed heterozygotes 0.686-0.703, C>T
skew fraction 0.14-0.23 (highest in AnAl01U02, the shallowest sample at 16.4x, where binomial skew is expected),
`tv_delta_het_rate` -0.004 to +0.003, private C>T counts 685-1,655 (lowest in the sibling pair). No damage pattern.
Contamination screens ordinary for all: `ab_shift` 0.0017-0.0071, top partner shift at most 0.012 with small excess,
`hom_mixed` at most 0.0003, `c_hom` at most 0.0049.

**AnAl01F04 (SAMEA112262512).** Question: are its genotypes usable for ordinary work?

Observation: on the primary filtered setting it departs from the other ten on correlated measures from the same
calls: filtered calls 55,733 (peers 71,367-83,237), filtered het rate 0.2135 (peers 0.2171-0.2232), filtered F
-0.007 (peers -0.054 to -0.028), het_ratio 0.957 (peers 0.977-1.009), median KING -0.022, ab_mid_def 0.041, ab_low_tail
0.012 (highest). Scaled deviations are large because the other ten are very uniform (scaled MAD of het rate 0.0013).

Checks:
- Region: not one region. The raw heterozygosity ratio to peers is 0.93-0.95 on each of chromosomes 1-6 (3,399-17,287
  sites each), so it is genome-wide.
- Depth: its coverage is uneven across chromosomes. Median genotype depth is 14-19 on chromosomes 1-7 but 31-63 on the
  microchromosomes (63 on OZ320926.1); a typical bird (AnAl01F01) runs 23-37. Genotype-depth IQR is 13-41 (AnAl01F01
  20-34). Of 88,021 raw calls, 21% are below DP 8. AnAl01F02 (SAMEA112262510) shows the same shape, milder (14-17 on
  chromosomes 1-7, up to 50; IQR 12-36). These two also have the lowest properly-paired rates (93.56% and 94.99%;
  others at least 97.15%) and the highest P1 read count relative to ENA spots (papers_notes.md), so a library-level
  property is plausible; the cause is not established.
- Prediction: if the deficit comes from depth (dropout on the shallow large chromosomes and loss under the
  sample-relative depth cap), it should mostly disappear at matched depth without the cap. investigations/het_by_depth.py
  (QC VCF, primary panel, standard site filters, GQ >= 20) gives AnAl01F04 a median paired heterozygote ratio of 0.987
  at DP >= 8 and 0.988 at DP >= 20, the same as AnAl01M04 (0.989, 0.990), which has ordinary coverage. Heterozygote
  allele balance at DP >= 20 is ordinary (mid 0.951, cohort 0.940-0.957). Prediction met. A residual is unexplained:
  the allele-balance filter (0.2-0.8) removes 4.4% of AnAl01F04's raw heterozygotes against 2.0-3.4% in the nine birds with ordinary coverage (AnAl01F02 4.0%), mostly low-depth calls on its shallow chromosomes.
- Other diagnostics: pipeline F 0.051 is not extreme (AnAl01M04 0.061, AnAl01U02 0.064); no damage or contamination
  signal; private sites ordinary.

Call: pass with a `DNA quality note` for AnAl01F04, and a milder note for AnAl01F02 (het_ratio 0.977, matched-depth
ratio 1.015). Not a concern: the departure has a satisfactory explanation that its prediction confirmed, 55,733
filtered genotypes remain, and the residual at matched depth (about 1%) is shared with ordinary birds. Not a failure.
What would change it: a GC or insert-size check showing allele-specific loss, or the matched-depth deficit growing in a
split by chromosome size (not done). Fable (Q2): pass with a DNA quality note, moderate confidence; strongest
alternative pass with concern, rejected because the 6.4 "no satisfactory explanation" test fails; flagged the same
residual. Agreed; the note wording follows its suggestion, shortened.

AnAl01U02 is the shallowest sample (16.4x) with the highest pipeline F (0.064) and C>T skew fraction (0.23); filtered
F (-0.054), het_ratio (1.005) and matched-depth ratios (1.006 at DP >= 8) are ordinary. The initial review assigned a plain pass. Both pipeline
reviewers flagged it only as the single sample of its BioProject; one added "it looks to be of similar quality to
others". Neither names a QC problem.

### Coverage update (DEC8, supersedes DEC4)

Tim approved DNA quality notes for AnAl01U02, AnAl01F02 and AnAl01F04. All three remain eligible.
On the 5,492 QC SNPs passing the site filters on autosomes with at least 50% GC (D1, whole chromosomes),
retention was 65.1%, 74.7% and 64.4% respectively, compared with a mean of 95.8% for the other eight birds.
At 32.4% of these sites U02 had depth below eight. For each comparison bird we modelled random read
retention with probability 16.42 divided by its mean depth. Averaging the binomial probability of fewer
than eight retained reads over these sites gave 3.8–6.5% across the eight birds. This comparison controls
only for mean depth. It does not establish a library mechanism. In F02 and F04, respectively, 20.6%
and 29.6% of sites exceeded the upper cutoff of three times the sample median. On the 42,118 sites on
autosomes with at most 41% GC, U02 retained 92.0%, F02 86.5% and F04 65.4%. F04 also loses many shallow calls.

Reproduce both figures with
`python3 species/anser-albifrons/investigations/goose_diagnostics.py OUTPUT_DIRECTORY`
from the repository root using a new output directory. See `publication/notes.md` for interpretation.

## Default cohort

Candidates: all eleven (QC pass, `wild`, no genome sample, no concern, none haploid-like, all with ten scorable
partners). The only `separate` link is AnAl01F01-AnAl01M01; derive.py keeps AnAl01F01 (depth 26.2x vs 23.1x).
Selected 10. No extended family: no other pair is above the background. Population coverage: nine of the ten
selected are Dutch collection sites (Maren-Kessel 5 after removing AnAl01M01, Lith 2, Kollumerland 2; plus the
bird of unknown locality from P2). The nine birds with a recorded locality were all collected in the Netherlands.

## Populations (DEC7)

One group of all eleven. No structure: the report PCA's first four axes explain 11.3, 11.3, 11.2 and 11.2% of
variance, each driven by one or two birds (e.g. AnAl01F02 on PC1-2, AnAl01U02 on PC3), the signature of no shared
structure; kinship background uniform. AnAl01U02 has no locality, but P2 places it in A. a. albifrons and it is
genetically indistinguishable. Limitation: one sampling country and unknown breeding origins; this says nothing about
range-wide structure.

## Report PCA

73,537 sites (MAF >= 0.05, call >= 90%, 5 kb thinning) on chromosomes 1-40. Ten fitted; AnAl01F01 projected because
the PCA rule moves the lower accession of the sibling pair (the default cohort keeps it). Positions are individual
noise; see Populations.

## Sign-off

- Date 2026-12-22; reviewer v2-b87; baseline commit d429668.
- Sources checked: P1 with Additional file 1 (Tables S1-S5); P2 with Appendix A; P3 with Additional files 1-2; P4
  with supplement (rejected for these runs); Jax et al. 2022 (reuse); ENA run reports and project and experiment
  XML (D2-D4); NCBI sequence and dataset reports for GCA_976913865.1 (D1, fetched this session); congen-metadata
  inputs; pipeline QC VCF via kinship.py, pca.py and investigations/het_by_depth.py. No GenomeArk BAM or full-VCF
  check was needed.
- Remaining gaps: no collection dates, ages, sexes or coordinates for any bird; AnAl01U02 has no locality; the cause of
  the uneven coverage in AnAl01F04, AnAl01F02 and AnAl01U02 is not established; P1's HiSeqX vs ENA HiSeq 2500.
- Independent check: Fable reviewer on the first-degree pair, DNA quality of AnAl01F04 and sample type and location
  of both groups; agreed on all three. No outstanding review need.
- Counts: sequenced 11; QC pass 11; passing wild 11; candidates 11; selected 10.
- Open decisions: none.
- Validation: `python3 src/validate.py anser-albifrons` 0 errors, 0 warnings. No material warnings.
- Report: `report.html` and `papers.md` rebuilt and inspected (counts 11 sequenced to 10 selected, the one kinship
  exclusion, both source rows and their links, seven settled decisions, DNA quality notes in the QC column, figures:
  relatedness, PCA, heterozygosity, QC; no map because no source gives coordinates).
- Proposals: none.

## Human review, 2026-12-23

Tim approved the three coverage notes, both publication figures and the clarification that F01 and M01 share a locality. All eleven pass QC. The same ten enter the default cohort, seven of them with an unqualified DNA quality pass.
