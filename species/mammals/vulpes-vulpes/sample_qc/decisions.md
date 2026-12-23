# *Vulpes vulpes* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**18 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC15](#dec15) | Data type | Is Reef usable given REV2's manual flag on its library metrics (proper pairs)? | settled |
| [DEC3](#dec3) | Sample type | What sample type do the eight Rennes foxes have? | settled |
| [DEC4](#dec4) | Sample type | What sample type do the four Colossal colour-morph foxes have? | settled |
| [DEC5](#dec5) | Sample type | What sample type is Reef, the F1 of a tame x aggressive cross? | settled |
| [DEC11](#dec11) | QC or identity | Is LAS_F01 affected by the Lassen DNA quality problem? | settled |
| [DEC1](#dec1) | Other | Where were the 29 PRJNA1158265 foxes born? | settled |
| [DEC2](#dec2) | Other | Where was fox 1092 born? | settled |
| [DEC6](#dec6) | Other | Is Reef ordinary WGS or mate-pair WGS? | settled |
| [DEC8](#dec8) | Relatedness | How do kinship statistics calibrate to relationship classes in this cohort? | settled |
| [DEC9](#dec9) | Other | Are the current genotypes of LAS_F02, LAS_F03 and LAS_F05 usable for ordinary work? | settled |
| [DEC10](#dec10) | Other | Are the current genotypes of LAS_M01 usable for ordinary work? | settled |
| [DEC12](#dec12) | Relatedness | How are the three WAC foxes related? | settled |
| [DEC13](#dec13) | Relatedness | How are ORC_S18-2062 and ORC_S18-2069 related? | settled |
| [DEC14](#dec14) | Relatedness | How are the Lassen foxes related? | settled |
| [DEC16](#dec16) | Other | Do the recorded sexes agree with X-chromosome dosage, and is OZ067323.1 X? | settled |
| [DEC17](#dec17) | Other | Which biological populations can be assigned? | settled |
| [DEC18](#dec18) | Other | Where was ECAN_S14-0358 collected, given P1 counts its group as Newfoundland? | settled |
| [DEC7](#dec7) | Metadata | Which paper generated the eight red fox runs of PRJNA648123? | settled |

## DEC15

**Is Reef usable given REV2's manual flag on its library metrics (proper pairs)?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN06553695

pass with notes: rule pass (one counted flag, below the bar) and a DNA quality note that its long-insert mate-pair libraries explain the flag, the missingness and a modest allele-balance shift

**Rationale**  
Long-insert mate-pair reads map as improper pairs and inflate read-level redundancy; shift 0.026 modest

**Evidence**  
reviews.json REV2; qc_report.tsv; kinship/samples_stats.tsv; D1  
Policy 23, 32, 11

## DEC3

**What sample type do the eight Rennes foxes have?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA648123

unknown (type_basis record): no source documents their origin; not candidates for the default cohort

**Rationale**  
Biobank provider only; no paper, locality or context (POLICY 54); genetics argues against fur-farm stock but cannot set a type

**Evidence**  
biosamples.tsv; P6:Table S1; Europe PMC searches (bioprojects.tsv); plink.eigenvec; pairs_stats.tsv; independent review calls.md  
Policy 19, 54

## DEC4

**What sample type do the four Colossal colour-morph foxes have?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA1222369

bred line (type_basis record)

**Rationale**  
Named ranch colour morphs in the breed field and P5 "captive fox (... color morph)"

**Evidence**  
biosamples.tsv breed and title; P5:Table S8; P5:Key resources table; independent review calls.md  
Policy 19

## DEC5

**What sample type is Reef, the F1 of a tame x aggressive cross?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN06553695

bred line (type_basis paper) with flag: deliberate cross

**Rationale**  
Both parent strains were selected from conventional farm-bred foxes at the ICG experimental farm; SPEC 6.1.2 rule 1

**Evidence**  
P3:Methods; P3:Supplementary Figure 1; biosamples.tsv strain; independent review calls.md  
Policy 19

## DEC11

**Is LAS_F01 affected by the Lassen DNA quality problem?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN43533628

pass with notes: DNA quality note (missingness high for depth; most of its few private heterozygotes skewed); stays eligible

**Rationale**  
Shift 0.019 and tails within the non-Lassen range; F_MISS 0.055 at 27.8x and 40 of 50 private heterozygotes skewed

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; qc_report.tsv; calls.md Lassen DNA quality  
Policy 23, 39

## DEC1

**Where were the 29 PRJNA1158265 foxes born?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA1158265

wild (type_basis paper) for all 29

**Rationale**  
P1 sampled only live-trapped, road-killed and fur-trapped foxes; isolate codes match P1 populations

**Evidence**  
P1:Methods; P1:Data Availability; biosamples.tsv isolate; P2 not obtained  
Policy 19

## DEC2

**Where was fox 1092 born?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN34035552

wild (type_basis paper); location Morocco with record coordinates

**Rationale**  
P4 row ID 1092 road-kill, Morocco, matching record ID, date and coordinates

**Evidence**  
P4:Supplementary Data Genomics_METADATA; P4:Supplementary Table 1; biosamples.tsv  
Policy 19, 9

## DEC6

**Is Reef ordinary WGS or mate-pair WGS?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN06553695

WGS: mate pair (data_basis judgement), note mate pair

**Rationale**  
Four of five sheet runs are 2-20 kb mate-pair libraries holding 63.34 of 75.10 Gb (84%)

**Evidence**  
D1 ENA experiment designs SRX2627132/33/35/38/43; runs.tsv bases; P3:Methods; independent review calls.md  
Policy 11

## DEC8

**How do kinship statistics calibrate to relationship classes in this cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Parent-offspring: KING about 0.21, IBS0 &lt;= 0.0001 (WAC); first degree non-PO: KING 0.22-0.30 with IBS0 a fifth to a third of the same-population background; second degree or weaker: KING 0.07-0.16 with k0 about half to 0.8 of background; negative KING leads between populations are structure

**Rationale**  
Within-population backgrounds (ORC IBS0 0.016-0.027, LAS 0.011-0.018, Colossal k0 0.59-0.63); stable across dp6/dp10/tv; no same-genome pair (max KING 0.30)

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; P1:Results; independent review calls.md  
Policy 25, 41, 34

## DEC9

**Are the current genotypes of LAS_F02, LAS_F03 and LAS_F05 usable for ordinary work?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43533629; SAMN43533630; SAMN43533631

pass with concern: broad allele-balance shift with excess allele-imbalanced private heterozygotes and missingness high for depth; check contamination and allele balance per library in the BAMs

**Rationale**  
Shift 0.047-0.050 against every partner group (species median 0.008), 90-96% of 210-258 private heterozygotes skewed, F_MISS 0.09 at 15-28x; not explained by low diversity, depth, relatives, library batch or one region

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; kinship/substitutions.tsv; kinship/qc_comparisons.tsv; kinship.py --check-region OZ067313.1; qc_report.tsv; calls.md Lassen DNA quality  
Policy 23, 47

## DEC10

**Are the current genotypes of LAS_M01 usable for ordinary work?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43533632

pass with concern (independent reviewer read fail by judgement; dissent recorded)

**Rationale**  
Strongest form of the Lassen signature: shift 0.100, low tail 6.0%, 360 of 367 private heterozygotes skewed, F_MISS 0.118 at 12.6x, call rate 0.64; filtered F, heterozygosity and KING rows remain coherent, so unreliability of ordinary filtered use is not established

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; kinship/substitutions.tsv; kinship/chromosome_stats.tsv; qc_report.tsv; calls.md Lassen DNA quality  
Policy 23, 47

## DEC12

**How are the three WAC foxes related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN43533653; SAMN43533654; SAMN43533656

close relative (separate) for all three pairs: WAC_S11-0716 parent-offspring with both others, WAC_S10-0511 and WAC_S10-0583 full-sibling-like

**Rationale**  
IBS0 near zero for two pairs and KING 0.30 with IBS0 0.003 for the third ([DEC8](#dec8)); P1 reports a WAC family group

**Evidence**  
kinship/pairs_stats.tsv; P1:Results  
Policy 41, 25

## DEC13

**How are ORC_S18-2062 and ORC_S18-2069 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN43533637; SAMN43533639

close relative (separate), full-sibling-like

**Rationale**  
KING 0.223, IBS0 0.0056 against ORC background 0.016-0.027, stable across depth settings

**Evidence**  
kinship/pairs_stats.tsv  
Policy 41, 25

## DEC14

**How are the Lassen foxes related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN43533628; SAMN43533629; SAMN43533630; SAMN43533631; SAMN43533632

LAS_F03/LAS_F05 close relative (separate); LAS_F01/LAS_F02, LAS_F01/LAS_M01, LAS_F02/LAS_M01 and LAS_F02/LAS_F05 more distant relative (record)

**Rationale**  
Calibration [DEC8](#dec8); LAS_F02 cannot be first degree to LAS_F05 when LAS_F03/LAS_F05 are full-sibling-like, LAS_F02/LAS_F03 unrelated and all three female; artefact heterozygotes ([DEC9](#dec9), [DEC10](#dec10)) limit precision

**Evidence**  
kinship/pairs_stats.tsv; biosamples.tsv sex; kinship/chromosome_stats.tsv  
Policy 41, 25

## DEC16

**Do the recorded sexes agree with X-chromosome dosage, and is OZ067323.1 X?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43533624; SAMN43533640; SAMN47229187; SAMN47229188

OZ067323.1 behaves as X (22 of 26 recorded sexes agree); four discordant records (SAMN43533624, SAMN43533640, SAMN47229187, SAMN47229188) noted in attention, labels unchanged

**Rationale**  
Two clear dosage groups in relative X depth and heterozygosity; a sex anomaly alone cannot change a label or declare a swap

**Evidence**  
kinship/chromosome_stats.tsv; biosamples.tsv sex  
Policy 44

## DEC17

**Which biological populations can be assigned?**

Other · Settled by an agent · 2026-12-21 · Affects species

Western North American montane lineage (23), eastern North American lineage (4), Alaska (1), Eurasia (9), North Africa (1), North American farm-bred stock (5)

**Rationale**  
P1 lineages and its finding that montane substructure is recent drift; P4 North African lineage; QC PCA separates Old World, North African and farm stock

**Evidence**  
P1:Results; P1:Methods; P4:Supplementary Data Genomics_METADATA; P3:Methods; plink.eigenvec; pca/  
Policy 42

## DEC18

**Where was ECAN_S14-0358 collected, given P1 counts its group as Newfoundland?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN43533625

Canada: Quebec, Anticosti Island with record coordinates (record basis)

**Rationale**  
The per-sample record is more specific than the paper group count

**Evidence**  
biosamples.tsv geo loc name and lat lon; P1:Methods  
Policy 9

## DEC7

**Which paper generated the eight red fox runs of PRJNA648123?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA648123

none found; P6 (Dog10K) rejected because its Table S1 omits these foxes

**Rationale**  
Data statement of P6 covers the project but lists its samples; foxes absent; no other paper found

**Evidence**  
P6:Table S1; P6:Availability of data and materials; Europe PMC searches (bioprojects.tsv)  
Policy 2
