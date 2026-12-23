# Manis pentadactyla: judgement calls

Fresh review under SPEC 0.2 by v2-b36, 2026-12-21, baseline d429668. Sixty sheet samples from six BioProjects:
PRJNA1144830 (35, Zhai et al. 2025, P2/P3), PRJNA529540 (21, Hu et al. 2020, P1), PRJNA529512 (1, Hu et al.
genome-assembly libraries), PRJNA20331 (1, Choo et al. 2016, P4), PRJNA298142 (1, no paper found) and PRJNA1114675
(1, Lan et al. 2025, P5). Decisions are in `decisions.tsv` (DEC1-DEC14).

A Sonnet helper ran the searches and downloads (archive paths in `sources.tsv`); an independent Fable reviewer read
the evidence and rules for the consequential calls before seeing my calls (section "Independent review").

## Species identity: SAMN11464812 is Manis javanica (DEC2)

**Question.** The BioSample SAMN11464812 is "MP20" (organism Manis pentadactyla), the Chinese pangolin Hu et al.
assembled. Are the sheet runs that animal?

**Evidence.**
- All nine sheet runs (SRR9005030, 9005032, 9005035, 9005038, 9005046, 9005055, 9005062, 9005065, 9005070) are in
  PRJNA529512, "Manis javanica isolate:MJ74", and are named MJ74_17k_3/4/6, MJ74_15k_3/4/6, MJ74_10k_3, MJ74_5k_3 and
  MJ74_500_2. The ENA experiments of SRR9005055 and SRR9005070 are titled "WGS of Manis javanica :adult" (D1).
- Eight of the nine base counts equal Hu et al. Table S1 Malayan pangolin (MJ) library rows to the base (for example
  17 k-4 10,522,982,190; 15 k-6 12,333,647,622). MJ74_500_2 (8,855,639,195) does not match 500 bp-2 (30,165,424,253).
- All 44 runs of PRJNA529512 hang on the MP20 BioSample; the MJ74 BioSample SAMN11464811 (organism Manis javanica)
  has no runs (D1, D2). The genuine MP20 libraries (30 runs named MP20_*, PRJNA529513) are on the same BioSample but
  not on the sheet; their totals equal the MP rows of Table S1 (817,571,781,600 bp qualified data).
- Hu et al. identified the species of each specimen by COI barcoding (P1 Methods, Species identification).
- Genetics, from an exploratory kinship run with SAMN11464812 retained (primary autosomal panel, 95,141 QC SNPs):
  59,225 sites polymorphic only because of this sample (next highest 123); homozygous-ALT rate 0.808 of filtered calls
  against 0.009-0.101 in all other samples; filtered F 0.966 with a heterozygote rate of 0.0025; median IBS0 with
  partners 0.800 against 0.006-0.092; PLINK KING below -111 with every other sample.

**Alternatives.** A hybrid or a mixture would be heterozygous at the fixed differences; this sample is homozygous
for the non-reference allele at most of them. Mislabelled Chinese pangolin libraries cannot be 81% homozygous ALT
against a Chinese pangolin reference. The library-name, experiment-title, project and base-count records agree on
MJ74.

**Call.** `other species: Manis javanica`, route direct identification (records and paper name the individual;
genetics separate it far beyond the focal range). No Malayan pangolin reference specimen is in the cohort, so the
genetics show only "not M. pentadactyla"; the name rests on the records. High confidence. The sample is then
excluded from the diagnostic cohort (`kinship/excluded.tsv`) and the kinship run repeated without it. Its private
sites stay in the QC VCF as monomorphic sites, which dilute IBS0 denominators for every pair; KING and comparisons
within groups are unaffected.

**Type and provenance.** Both MJ74 (Table S3 seizure location "Yunnan, China", 2014) and MP20 ("confiscated in
Yunnan Province") were seized animals, so the sample is typed `wild` (DEC6) with no provenance.

## Data type

### SAMN11464812: WGS: mate pair (DEC3)

Eight mate-pair libraries (insert labels 5k, 10k, 15k, 17k) carry 80,969,097,885 bases and one short-insert 500 bp
library 8,855,639,195 bases: 90% mate pair. Hu et al. describe "32 mate-paired inserts (3k~18k)" for the Malayan
pangolin. The pipeline values fit mate-pair data (55.77% duplicates, 77.26% proper pairs). Judgement: `WGS: mate pair`
(clear dominance by volume). Under the mate-pair exception REV2's missingness-against-depth flag is not counted; the
accepted het_f proposals still count but do not reach criterion 3. The sample fails as another species regardless.

### Draft "mate pair" readings of MP library names (DEC4)

The draft classified 24 samples as `WGS: mate pair` because their library names start "MP" (MP01-MP23, MP-LG_WGS,
MP95, MP96). MP is the study code for Manis pentadactyla. Hu et al. describe individual 500 bp resequencing
libraries, Zhai et al. resequencing short reads and Lan et al. paired-end HiSeq X Ten WGS. All set to `WGS`; a
proposal for the draft is in `proposals.md`.

## Sample type

### Seized pangolins: wild (DEC6)

Hu et al. sampled 22 Chinese pangolins (1990-2017) through the Animal Branch of the Germplasm Bank of Wild Species
(CAS): "Eleven pangolins were sampled from Yunnan Province, China and one from Kachin, Myanmar. Others were from
seizures of illegal wildlife trade with unknown sampling locations." Table S3 marks the known-origin animals with an
asterisk (MP01-MP06, MP08, MP11); the rest have a seizure location only (Yunnan, or the Sino-Burmese border for
MP16-MP18). The paper presents pangolins as "the most heavily poached and trafficked mammals in the world" and uses
the seized animals to trace source populations. No source describes farmed or captive-bred supply. Applying POLICY
49 to traded animals (capture supply supported, farmed origin implausible), seized animals are `wild` with basis
paper. The uncertainty is geographic, so their provenance is empty and the seizure place is in `location_notes`.
Moderate-to-high confidence. The known-origin Yunnan animals are `wild` with basis paper and location China: Yunnan.

### MPE899, SAMN01943338: wild (possible) (DEC7)

Choo et al. state only that the DNA "was derived from a single female animal (sample ID=MPE899) collected in the
island of Taiwan"; the same paragraph calls the Malayan animal "a female wild Malayan pangolin". No holder or capture
is named. Later papers treat MPE899 as a Taiwan population sample (MP07; MPP34, "Northern"), and genetically it is an
ordinary Taiwan Northern animal, which supports but cannot set a type. A zoo-held animal is a real alternative: the
mapped assembly's own specimen (a different, male animal) came from Taipei Zoo. `wild (possible)`, judgement,
low-to-moderate confidence. Not `captive (possible)`, since no captive holding is recorded, and not `unknown`, since
the stated collection on Taiwan favours a wild-collected animal.

### Taiwan road-accident animals, MP95, MP96, MP-LG, zh01

- Zhai et al.: "Tissue samples in this study were obtained from individuals involved in road accidents" (data
  statement; the Methods are paywalled and unread). All 35 PRJNA1144830 animals, including MP95 (Zhejiang) and MP96
  (Hainan), are `wild` with basis paper.
- Lan et al.: the genome animals "were wild individuals rescued by the Guangdong Wildlife Rescue Center": MP-LG
  (SAMN41491307) `wild`, paper, no provenance (a rescue centre is a holding facility).
- zh01 (SAMN04155648) is the same animal as MP11 (DEC9), so MP11's Table S3 row (Yunnan, known origin) applies:
  `wild`, paper; its own record (ecotype Yunnan, collected 2005-05-03 by Wu Shifang, Kunming Institute of Zoology)
  agrees.

## Provenance

### Taiwan coordinates (DEC8)

Zhai et al. Table S1 gives a sampling area and a point for most Taiwan animals. Three points are shared by
several animals:
- MPP01-MPP03 (SAMN43044508-SAMN43044510): 22.630576 N, 120.306839 E, all of unknown date. The point is on
  Zhongzheng 3rd Road in central Kaohsiung (D5), a street in a municipality that reaches far into the mountains.
  Three animals at one downtown point with no dates looks like a place reference, not three road-kill sites. Kept
  `Taiwan: Kaohsiung` (paper), coordinates omitted, explained in `location_notes`.
- MPP07 and MPP08 (2001, 2002): one point on Baoshan Road at the edge of the Hsinchu City hills; kept with a note.
- MPP11/MPP12 (one animal, 2011) and MPP27 (2009): one point on Minquan East Road, Chiayi City; kept with a note.
Animals with only "north/south/east of Taiwan island" (MPP15, MPP16, MPP19, MPP30, MPP33) get `Taiwan` and a note.
The country is written `Taiwan` (an INSDC country) for all Taiwan animals; the PRJNA1144830 records give
"China: Taiwan", the PRJNA20331 record "Taiwan".

### Mainland

Known-origin Hu et al. animals: China: Yunnan (paper, Table S3 asterisk). Seized animals, MJ74/MP20 and MP-LG: no
provenance (seizure or rescue place only). MP95 and MP96: the record geo_loc_name (China: Zhejiang, China: Hainan),
which Zhai Table S1 confirms.

## Kinship calibration (DEC1)

Panel: chromosomes 1-19 and their unlocalized scaffolds of the male mManPen7.hap1 assembly (D3), X and Y kept apart.
The X label behaves as expected: recorded males have half the relative depth of females on CM057679.1 (0.455 against
0.818) and lower heterozygosity (0.0045 against 0.0091); unrecorded animals split into the same two depth classes.
Females are 95% missing on Y; calls on Y in males are mostly heterozygous artefacts, as expected for gametolog
mapping. Primary and whole-panel results agree: the same four top pairs (whole-panel KING 0.4994, 0.4981, 0.4942, 0.1534) and the same MPP29 pattern (whole-panel ab_mid 0.346, c_hom 0.0103).

The panel is dominated by mainland variation. Within-group filtered KING medians are -0.305 (taiwan_northern, 66
pairs), -0.302 (taiwan_non_northern, 231 pairs), -0.121 (mainland_MPB1) and -0.07 (mainland_MPA), and Taiwan-mainland
pairs sit near -2.2 to -2.7. Relationships are therefore read against the group, using opposite homozygotes relative
to the local background together with heterozygote sharing, checked at filtered, dp6_gq20, dp10_gq20 and tv. No whole
row is shifted except SAMN43044536, whose distorted genotypes lower IBS0 with every partner (DEC12) and make it the
"lowest IBS0" lead for 16 of its partners. The low-call samples MPP01-MPP03 have 7,000-17,000 joint sites with
partners, enough to detect a duplicate or first-degree tie but not to grade weaker ones. No animal has filtered F
at or above 0.90 (maximum 0.8174). No documented relationships exist.

### Same genome (DEC9, DEC10, DEC11)

| Pair | Joint sites | Opposite | Hets a / b / shared | KING filtered / dp6 / dp10 |
|---|---|---|---|---|
| SAMN04155648 (zh01) - SAMN11464727 (MP11) | 89,169 | 0 | 5156 / 5164 / 5156 | 0.4996 / 0.4995 / 0.4997 |
| SAMN11464725 (MP09) - SAMN11464726 (MP10) | 84,614 | 0 | 5148 / 5157 / 5132 | 0.4980 / 0.4976 / 0.4983 |
| SAMN43044518 (MPP11) - SAMN43044519 (MPP12) | 42,447 | 0 | 816 / 816 / 807 | 0.4945 / 0.4936 / 0.4972 |

No opposite homozygotes and near-complete heterozygote sharing at every depth; the best real relative pair in the
cohort has 69 opposite homozygotes and hetconc 0.457, so a close relative cannot produce these values. High
confidence for all three.

Records (all `compatible`, POLICY 51):
- zh01 and MP11: both 2005, Yunnan, submitted by Yunnan University; zh01 was collected by Wu Shifang, a co-author of
  Hu et al. The link is undocumented. SAMN11464727 is kept (33.65x against 21.58x); SAMN04155648 fails as duplicate.
- MP09 and MP10: both 2017 Yunnan seizures from the same provider; Hu et al. counted them as two animals (their
  heterozygous SNP counts are near-identical, 3,178,536 and 3,153,822). SAMN11464725 is kept (34.38x against 32.33x).
- MPP11 and MPP12: same date (2011-05-18), sex, tissue and identical Table S1 point: two IDs for one road-killed
  animal. SAMN43044519 is kept on depth (10.02x against 9.73x; MPP11's lower F_MISS ranks second).

### Relatives

**SAMN43044524 (MPP17) - SAMN43044533 (MPP26)** (DEC13). The only elevated non-duplicate pair: filtered KING 0.1542
(dp6 0.1564, dp10 0.1544, tv 0.1299) against the group median -0.302 and their next partners (SAMN43044521,
SAMN43044525, SAMN43044531) at -0.095 to -0.118; 69 opposite homozygotes on 50,489 joint sites, k0 0.1408 against
0.50-0.55 with those partners (about 0.27 of background); hetconc 0.4565 against 0.33-0.35. Both are Nantou animals
of 2014. The opposite-homozygote ratio excludes parent-offspring (a same-genome pair at this depth shows none) and
fits full siblings, but full siblings also predict hetconc of about 0.58 (IBD2 sites always shared), and the observed
0.457 fits no IBD2 sharing (IBD1 about 0.73, IBD0 about 0.27; kinship about 0.18). Neither first-degree form fits both
statistics; a second-degree tie plus background relatedness in a small population fits both. My first reading was
`close relative` from the IBS0 ratio; the independent reviewer pointed out the heterozygote-sharing deficit, and I
agree it lowers the case below "likely first-degree". Call: `uncertain`, leaning weaker, `record`; low confidence.
Effect: both stay in the default cohort; a stricter analysis can drop one (SAMN43044524 has the lower depth).

**SAMN43044508 (MPP01) - SAMN43044509 (MPP02)**: stands out in both rows (KING -0.040, k0 0.28) but on 7,285 joint
sites with 124/164 heterozygotes and 21 opposite homozygotes, from two samples with the same published point and
unknown dates. `uncertain`, leaning weaker, `record`, low confidence.

Reviewed as ordinary background (`unrelated or distant`): SAMN43044520 (MPP13) - SAMN43044526 (MPP19) (k0 0.339 but
hetconc 0.347, at background, and KING close to MPP13's next partners); SAMN01943338 - SAMN43044538 (MPP31) and
SAMN43044523 (MPP16) - SAMN43044537 (MPP30), the top of a continuous Northern distribution (MPP16-MPP30 also moves
with depth); SAMN43044535 (MPP28) - SAMN43044536 (MPP29) is left `uncertain` with no cohort effect because MPP29's
distorted genotypes explain its low IBS0 (below). Mainland groups have no pair above KING 0.011 besides the
duplicates.

## DNA quality

### SAMN43044536 (MPP29): fail by judgement (DEC12)

MPP29 passes the three criteria (15.75x, F_MISS 0.026, no reviewer calls). Against `taiwan_non_northern` (22 animals,
same project, protocol and depth range; group medians in brackets):
- mid-range heterozygote allele balance ab_mid 0.347 (0.667, cohort minimum), ab_mid_def 0.447 (0.127);
- both tails raised: ab_low_tail 0.144 (0.058), ab_high_tail 0.201 (0.011); shared-heterozygote outliers 0.345 (0.062);
- other-allele reads at homozygous calls rising with cohort allele frequency, c_hom 0.0104 (0.00059, cohort maximum);
- heterozygotes 1.52 times the peers' on jointly called sites (het_ratio; group 1.03); median IBS0 0.0057 (0.0113),
  the cohort minimum.

Checks. Region: the skew fraction is 0.58-0.79 on every primary chromosome against Taiwan medians 0.39-0.52
(`chromosome_stats.tsv`), so no region drives it. Depth: depth-matched peers are ordinary (SAMN43044535 at 14.0x:
ab_mid 0.695, ab_high_tail 0.008, c_hom 0.0005). Damage: skewed heterozygotes are not enriched for transitions (skew
Ti/Tv 2.17 against 2.31 overall; C>T private count 6, cohort median 5). Biology: admixture between Taiwan groups would
add balanced heterozygotes, not both allele-balance tails and frequency-dependent other-allele reads. Prediction for a
mixture of two genomes: partner-specific directional shifts. Observed: +0.251 against SAMN43044511 (MPP04, a
non-Northern animal; gap 0.077) and -0.198 against SAMN43044535 (MPP28, Northern), the lowest of 58, with its lowest
IBS0 (k0 0.1665 against 0.385-0.767 with other Taiwan partners). Under false heterozygote calls a negative shift marks a
partner resembling the minor genome, so the pattern fits a major non-Northern genome plus minor DNA resembling MPP28
(the next isolate number). The donor and cause are not established, so the published wording names the abnormality:
`widespread allele-balance distortion`. The calls are unsuitable for heterozygosity, kinship or allele-frequency work
without special processing, so this is a failure, not a concern. Moderate-to-high confidence; the independent
reviewer reached the same call (it would also accept "mixed DNA" in the wording).

MPP28 itself: its allele-balance measures are ordinary (ab_mid 0.695, c_hom 0.0005); its top shift partner is MPP29
(+0.092, excess 0.065 over its median), within the spread of other samples' top excess. Pass, no note.

### SAMN43044508-SAMN43044510 (MPP01-MPP03): pass with notes (DEC14)

REV2 flagged them for "somewhat aberrant depth vs misssingness relationship" (counted as missingness against depth;
flags only, so criterion 3 is not met). Filtered call rates are 0.218, 0.132 and 0.204 against the group median 0.69;
median genotype depth 6, 5 and 7 at mean depths 10.0, 10.1 and 12.9x: coverage is uneven, so few sites reach DP 8 and
GQ 20. The genotypes that are called have ordinary allele balance (ab_mid 0.69-0.78, ab_high_tail 0-0.015, c_hom
0.0004-0.0011). Their ab_shift medians (0.072 for MPP02 and MPP03) are the highest in the cohort, but rest on about
50-60 informative sites per partner, and the low tail on 23-194 tail heterozygotes; they also appear as top shift
partners of unrelated samples, as sparse partners do. Too little to support a concern; each gets a `DNA quality note`.
MPP02 is closest to concern. The other reviewer-flagged samples SAMN43044520 (MPP13), SAMN43044525 (MPP18) and
SAMN43044533 (MPP26) have F_MISS 0.08-0.13 and ordinary allele balance: pass, with the reviewer flag note only.

### Damage screen and other samples

The 1990-1992 Hu et al. specimens (MP01, MP02, MP04, MP06) match the 2000-2017 ones (C>T skew fraction 0.158 against
0.162; skew Ti/Tv 1.95 against 1.90; transversion-only heterozygosity changes -0.003 against -0.004). Taiwan animals
have higher skew fractions (median 0.35) throughout, consistent with their lower depth, with no sample standing out
apart from MPP29. High pipeline F in Taiwan (0.64-0.84) reflects island diversity against a mainland-dominated panel;
filtered F within the Taiwan groups is tight (median 0.71, MAD 0.04). No other sample departs materially from its
comparison group.

## Default cohort

`derive.py` selects 55 of 55 candidates: every passing wild or wild (possible) animal. Failures: SAMN04155648,
SAMN11464726, SAMN43044518 (duplicates), SAMN11464812 (Manis javanica), SAMN43044536 (allele-balance distortion). No
pair carries a `separate` effect, so no relative is removed; two weaker ties are recorded (MPP17-MPP26, MPP01-MPP02).
The set covers all five populations: Taiwan Northern 12, Taiwan non-Northern 20, mainland MPB1 12, MPA lineage 8,
MPB2 3. It includes SAMN01943338 (wild possible). Limitations: Taiwan pairs have little kinship information on this
mainland-dominated panel; MPP01-MPP03 have sparse genotypes.

## Populations

Report PCA (18,790 sites; PC1 46%, PC2 13%, PC3 2.5%, PC4 1.9% of fitted variance): PC1 separates MP15-MP23 from all
others; PC2 Taiwan from the mainland; PC3 Taiwan Northern from non-Northern (MPP28 and MPP05 intermediate); PC4 MP95,
MP-LG and MP96 from Yunnan, with a gradient within the Yunnan group. Assigned (`populations.tsv`):
- Taiwan Northern and Taiwan non-Northern: Zhai et al.'s direct assignment, with separate demographic histories and
  proposed as separate conservation units; kept apart, though analysts may combine them as one island population.
- Mainland MPB1 (Yunnan): Zhai Table S2 for MP01-MP14; zh01 joins as MP11's duplicate.
- MPA lineage (Hu et al.'s MPB): the highly diverged seized lineage, "very likely" from Myanmar; origin not
  established.
- MPB2 (east and south China): MP95 and MP96 by Zhai et al.; MP-LG added by extrapolation from our PCA and kinship.
SAMN11464812 (M. javanica) is unassigned.

## Sources and gaps

- P2 (Zhai et al. 2025, Sci China Life Sci) is paywalled: only the abstract and data statement were read; the
  supplement (P3) gave the sample tables. The Methods would show how each tissue was obtained.
- PRJNA298142 (zh01): no source paper found (DEC5).
- Hu et al. Table S3 clean data differ from run bases for MP02, MP11 and MP17 (-0.1%, -3.8%, +5.4%); no other sheet run
  matches those values, so the name match stands. Zhai Table S2 differs slightly for MPP12, MPP13, MP95 and MP96.

## Independent review

Fable reviewer (read-only), given the rules and evidence before my calls:
- Q1 species: agreed, other species: Manis javanica by direct identification, high confidence; noted the genuine
  MP20 runs of PRJNA529513 are not on the sheet (added to `attention`).
- Q2 data type: agreed, WGS: mate pair by judgement.
- Q3 duplicates: agreed on all three same-genome calls, `compatible` records and the kept samples.
- Q4 relatives: **disagreed with my first reading** of MPP17-MPP26 (`close relative`): it reads `uncertain` leaning
  weaker (hetconc deficit against full siblings). I adopted its reading (DEC13). It read MPP13-MPP19, MPE899-MPP31 and
  MPP16-MPP30 as unrelated or distant (I had considered MPP13-MPP19 a weaker relative; adopted), and MPP01-MPP02 as
  uncertain leaning weaker (agreed).
- Q5 DNA quality: agreed on MPP29 failure (suggested "mixed DNA: widespread allele-balance distortion"; I kept the
  descriptive wording) and on pass with notes for MPP01-MPP03.
- Q6 type: agreed on wild (paper) for seized, road-accident and rescued animals and wild (possible) for MPE899.

## Sign-off

- Date 2026-12-21; reviewer v2-b36; baseline commit d429668.
- Sources checked: P1 (full text, supplement tables S1-S3), P3 (supplement), P2 (abstract and data statement only;
  paywalled), P4 (full text and supplement), P5 (full text and supplement), P6 (reuse check); ENA run reports and
  experiment XML, NCBI BioProject/BioSample XML, assembly sequence report, Europe PMC searches.
- Remaining gaps: P2 Methods not obtained; no source paper for PRJNA298142.
- Independent check: Fable reviewer on species identity, data type, duplicates, relatives, DNA quality and sample
  type; one disagreement (MPP17-MPP26) resolved in its favour. No outstanding review need.
- Counts: sequenced 60; QC pass 55; passing wild 55 (54 wild, 1 wild possible); candidates 55; selected 55.
- Open decisions: none.
- Validation: `python3 src/validate.py manis-pentadactyla` reports 0 errors, 0 warnings. Material notes: SAMN11464812 is a
  pipeline-input problem (Malayan pangolin runs on a Chinese pangolin BioSample; proposals.md 2); P2 Methods unread.
- Report: `report.html` and `papers.md` rebuilt and inspected (counts 60 > 59 > 55 > 55 > 55 > 55; five failures
  listed by reason; 14 settled decisions, none open; map, PCA, heterozygosity, relatedness and QC figures with
  captions; populations and notes for reanalysis checked).
