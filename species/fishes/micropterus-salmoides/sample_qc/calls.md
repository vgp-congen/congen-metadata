# Calls: Micropterus salmoides (largemouth bass)

Fresh review under SPEC 0.2 by v2-b8, 2026-12-21. 150 sheet samples from six BioProjects, all from Chinese aquaculture.
Source keys are in `sources.tsv`; decisions in `decisions.tsv`.

## Overview

No sample is wild. Largemouth bass is native to North America and was introduced to China via Taiwan from 1983
[P1:Introduction]; every sheet sample is a farmed, selected, introduced or hatchery-strain fish held by a Chinese
company, fisheries station or university. The default cohort is therefore empty (DEC16). The review still settles
identity, QC and structure for users of farmed data.

Counts: 150 sequenced; 124 pass QC (1 pool, 24 duplicate copies and 1 judgement failure fail); 0 wild or possibly
wild; 0 candidates; 0 selected.

## Sources

**PRJNA856472 → P1 by sample_match** (DEC18). P1 (Sun et al. 2023, Zoological Research) gives no accession or data
statement anywhere in the text or its supplement. The match rests on independent details that all agree: P1
resequenced 149 fish (WL 29; JDF, YL, TL, TWL 30 each) and D1 has exactly 149 runs with aliases WL_1-29 and
JDF_/YL_/TL_/TWL_1-30; P1 reports "11.2 billion 150 bp paired-end reads (1.68 Tb in total)" and D1's runs hold
5.62 billion read pairs and 1.685 Tb; platform NovaSeq 6000 2×150 bp in both; P1 appeared in January 2023 and the
runs became public in July 2023; P6 says it downloaded the WL, YL, JDF and TL data citing P1, and P2 (same author
group) refers to P1 for the populations. Confidence high.

**PRJNA1012887 → P2, data_availability, but the reads are P1's.** P2's data statement names PRJNA1012887. Its 120 WGS
resequencing runs (58 aliases F1-F58, 62 M1-M62, matching P2's "58 females ... 62 males") each have read and base
counts identical to one PRJNA856472 run (D1, D2): the same sequencing was deposited a second time, now labelled by sex,
for P2's sex-determination study. P7 (a T2T genome paper) lists six of these runs but says its resequencing data were
"downloaded from public databases": reuse, rejected.

**PRJNA748185 is split.** The three LM samples (2022 release) are batch 1 of P3, whose data statement names the project
(688 LM runs = P3's 688 batch-1 fish). P3 says NovaSeq X; the runs say NovaSeq 6000 (noted in `attention`). P10 (He et
al. 2022, abstract only) "re-sequenced" 688 fish from the same group: probably a second account of batch 1, not
obtained, not needed. The 17 LM-D samples are a later submission (BioSamples submitted 2024-01-24, larvae collected
2023-12-04, NovaSeq X Plus, runs public 2025-01); P3 cannot cover them and no paper was found (DEC19).

**PRJNA1086802 → P4 by sample_match** (DEC18). P4 (TRJFAS 2025) has no data statement. Matches: the same three
populations by code (ZL1f4, AL, PL) and design as the BioProject description; ten fish per population in P4 and ten
runs per code in D4; NextSeq 550 300-bp paired-end reads in both; the submitting institute is P4's approving
institute; the grant 2021C02069-2 appears in both the BioProject (D10) and P4's funding statement; age "two years old"
in P4 and the records. Per-fish volumes (P4 Tables S1-S2) were not obtained. Confidence high.

**PRJNA858961 → P5, data_availability.** P5 says MGI-SEQ 2000; the runs say NovaSeq 6000 (noted in `attention`).

**PRJNA785747 → none found** (DEC19). The leading candidate is P8 (Wen et al. 2022, Aquaculture): its abstract (D8)
describes whole-genome sequencing of a male and a female DNA pool, matching the project's two runs (Female pool, Male
pool) and description, and it appeared three months before the runs were released. P8 was not obtained (Elsevier
subscription), so its institution, pool sizes and data statement could not be checked against the record's Hunan
Normal University. One matching design is not enough for sample_match; P8 is listed for a person.

## Sample type

**P1/P2 breeding lines (DEC3).** JDF, YL, TL and TWL: P1 calls them breeding and farmed populations obtained from
aquaculture companies; P2 says they were "cultured for sampling" at two of those companies. `bred line` by paper.

**WL (DEC4), consequential.** P1 calls WL "a wild population introduced from the US" and the "US-introduced
protospecies", but obtained it from Anhui Zhanglin Fishery Co. and contrasts "farmed" lines with "introduced (WL)".
In an aquaculture study "wild" means unselected stock (POLICY 7). P6, reusing these data, dates the founders' import to
2016, and every WL record gives age 12 months, so the sequenced fish were born at the farm years after the import. P4
describes the same company's stock (AL) as a cultured, naturally reproducing line. The competing reading, that the
fish are imported wild-born animals, is contradicted by the age. Call: `bred line`, type_basis `paper`, confidence
moderate-high. The independent reviewer reached the same call from the evidence and rule alone.

**ZL1f4, AL, PL, NB (DEC5).** ZL1f4 is a selected F4 line; AL and PL are "cultured populations ... established at the
Xiba Base" that "have developed into naturally reproducing inbred lines" [P4], two years old; their record breed
"wild" contrasts with the selected breed in the same submission and means unselected. NB is the selected variety
Youlu No.3 [P5]. All `bred line` by paper. ZL1f4 takes its founders' origin as provenance (Bolongkeng Reservoir,
Quzhou; P4), without coordinates.

**Judgement types (DEC6, DEC7).** `bred line (possible)`, type_basis judgement:
- LM18 SAMN20310102, LM292 SAMN20310227, LM336 SAMN20310276: P3's batch-1 fish "collected from Dongjing
  Biotechnology Co., Ltd." for a growth GWAS aimed at breeding; P3 does not say how the company obtained them, so
  wild-caught feral fish are not excluded by the source, though 1,066 market-size fish from one company make it
  unlikely.
- The 17 Taiwan-strain larvae: LM-D4 SAMN39584286; LM-D5 SAMN39584287; LM-D6 SAMN39584288; LM-D7 SAMN39584289;
  LM-D8 SAMN39584290; LM-D11 SAMN39584293; LM-D13 SAMN39584295; LM-D15 SAMN39584297; LM-D19 SAMN39584301; LM-D20
  SAMN39584302; LM-D21 SAMN39584303; LM-D22 SAMN39584304; LM-D24 SAMN39584306; LM-D25 SAMN39584307; LM-D32
  SAMN39584314; LM-D33 SAMN39584315; LM-D49 SAMN39584321. The record names the cultured Taiwan strain; larvae of a
  named strain point to hatchery production, but without a paper wild-spawned larvae cannot be excluded.
  Genetically they sit with TWL and TL (PCA), which is consistent with but cannot set the type.
- Female pool SAMN23555494: fish of a university fish station (strain code FFK.HUNNU, one year old); the candidate
  paper was not obtained. It fails as a pool regardless (pool_seq yes, DEC7).

## Chromosome panel (DEC1)

Sources give XX/XY with a small sex-differentiated region rather than a differentiated sex chromosome: Wen et al.
place it at the beginning of "chromosome 7" (~1.7 Mb, D8), He et al. find a 260-kb region (D9), P2 a 3.5-Mb region
on Chr10 of its own assembly. Which sequence carries it in GCA_019677235.1 is not documented. Test
(`investigations/sex_region_check.py`, POLICY 44): with recorded sex for 27 males and 28 females in the VCF (51
PRJNA1012887 records, their identical PRJNA856472 copies via `kinship/sex.tsv`, three LM fish; the Female pool also
counted as one female), count SNPs where ≥80% of called males are heterozygous and ≤10% of called females (DP ≥ 6).
Result: 9 such SNPs on CM033766.1 (chromosome 7), all at 2-5 Mb; 0 on 21 other chromosomes and 1 on CM033780.1. This
agrees with Wen et al. Chromosome 7 is analysed as sex-linked in its entirety; the primary panel is the other 22
chromosomes. Whole-chromosome depth and heterozygosity show no sex difference on any chromosome (male/female median
het-rate ratios 0.83-1.08, confounded by population), as expected for a small region. Reference: a male (P9).

## Kinship calibration (DEC2)

Primary panel, filtered setting, 149 fish (pool excluded). All fish are at 7-11× mean depth, so depth does not drive
the comparisons; ranks were stable at dp6_gq20 and dp10_gq20 for the pairs discussed.

- **Identity**: the 24 duplicate pairs (below) give KING 0.5000, 0 opposite homozygotes and discordance 0 over
  ~34,700 joint sites, as expected for the same reads.
- **First-degree level**: KING 0.21-0.28 with IBS0 0.005-0.019: the six pairs among WL_4, WL_5, WL_12 and WL_15 (a
  full-sib family or parent and offspring in the WL stock), LM-D13/LM-D15 and PL-7/PL-10. M22/M24 (0.244) is uncertain
  (DEC15).
- **Background**: within the P1 farmed lines many pairs fall at KING 0.08-0.16 (IBS0 0.013-0.03), consistent with
  second-degree ties in small broodstocks; between lines KING is negative (population structure). Leads in that band
  are `more distant relative` (record); none touches a wild fish.
- **Whole-row shifts**: M22 raised (mixture, DEC9); JDF_3, LM-D6, LM-D11, WL_29 lowered by long homozygous tracts
  (DEC12); the WL, AL and PL fish lowered against the farmed majority (structure).
- No documented pedigree; the family structure cannot be checked against records.

## Duplicates (DEC8)

Each pair below is one fish whose single sequencing run was deposited twice, first for P1 (PRJNA856472, label =
population code) and again for P2 (PRJNA1012887, label = sex and number). Evidence: identical read and base counts
(D1, D2); identical genotypes. Records `compatible`: the labels differ under that documented history; age, tissue
and submitter agree. Note the PRJNA1012887 breed field carries the prefix JDF_ for fish of every population, a
template of that submission (flagged in `attention`).

Representative: mean depth is identical within every pair and F_MISS differs only in the sixth decimal (computed
from the same reads; the PRJNA856472 copy is lower in about half the pairs). I treat that as a tie and keep the more
complete record, the PRJNA1012887 copy (sex and collection date; 2 points against 0), writing the exception in each
pair's evidence. A literal F_MISS reading would keep an arbitrary mix of records. The independent reviewer agreed
(identity high, representative moderate). The PRJNA856472 copy fails as `duplicate of` the kept record:

YL_6 SAMN29572972 = M33 SAMN37286756; TL_19 SAMN29573015 = F37 SAMN37286822; YL_23 SAMN29572989 = F22 SAMN37286807;
YL_2 SAMN29572968 = F11 SAMN37286796; TWL_16 SAMN29573042 = M50 SAMN37286773; TL_7 SAMN29573003 = M41 SAMN37286764;
YL_28 SAMN29572994 = F25 SAMN37286810; JDF_6 SAMN29572942 = M17 SAMN37286740; JDF_24 SAMN29572960 = M12
SAMN37286735; JDF_21 SAMN29572957 = M10 SAMN37286733; JDF_13 SAMN29572949 = M4 SAMN37286727; JDF_18 SAMN29572954 =
F3 SAMN37286788; JDF_1 SAMN29572937 = F1 SAMN37286786; TWL_9 SAMN29573035 = M62 SAMN37286785; TWL_10 SAMN29573036 =
M45 SAMN37286768; TL_9 SAMN29573005 = M43 SAMN37286766; YL_18 SAMN29572984 = F20 SAMN37286805; YL_9 SAMN29572975 =
F15 SAMN37286800; YL_8 SAMN29572974 = M34 SAMN37286757; YL_20 SAMN29572986 = M27 SAMN37286750; TL_5 SAMN29573001 =
M40 SAMN37286763; YL_29 SAMN29572995 = F26 SAMN37286811; YL_22 SAMN29572988 = F21 SAMN37286806; YL_16 SAMN29572982 =
F18 SAMN37286803.

The other 27 PRJNA1012887 sheet samples are also copies of PRJNA856472 fish, but those copies are not on the sheet, so
no duplicate arises; their population comes from the matched P1 record.

## DNA quality

Every sample passes the fixed criteria (individual fish: F_MISS 0.10-0.15, mean depth 8.5-11×; the pool 0.05 and 34×);
no reviewer made a counted call (REV2's calls are kinship tool proposals). The genotype-level screen (POLICY 47) found a group of fish in the one P1
sequencing batch (all 149 P1 libraries on flow cell BHVFTNDSXY) with raised allele-balance shift, allele-balance tails
and other-allele reads at homozygous sites (`c_hom`). These indicators respond to the same excess calls and are
correlated; the partner-specific shift and the homozygote reads are the most independent lines. Comparisons are
against each fish's population (comparison groups from P1/P4/P5 codes; duplicate copies counted once in the robust
scales below) and the whole cohort; cohort medians: ab_shift 0.040, ab_high_tail 0.020, ab_low_tail 0.053, c_hom
0.0010, top_excess 0.025.

**Fail by judgement: M22 SAMN37286745 (YL_12)** (DEC9). Partner-specific allele-balance shift toward M24 SAMN37286747
of 0.199, with a gap of 0.074 to its next partner, both cohort maxima (next largest gap 0.027); its median shift over
148 partners 0.075. ab_high_tail 0.076 (YL median 0.022; cohort maximum), ab_low_tail 0.088 (0.054), c_hom 0.0056
(YL 0.0015; cohort maximum), hom_mixed second in the cohort; het_ratio 1.10; filtered F -0.05 (YL 0.05). Excess
skewed heterozygotes on 19 of 22 autosomes (median +0.035 over YL peers): not regional. Material effect: its filtered
KING is raised with almost everyone (median -0.023 against a YL median of -0.113; 30 partners above 0.08 across JDF,
YL, TL, NB and ZL1f4). Alternatives: genuine first-degree relatives do not produce such a shift here (WL_4→WL_5 0.096,
LM-D13→LM-D15 0.109, PL-7/PL-10 0.047/0.038; M24's reciprocal shift 0.084, and M24 is otherwise ordinary); depth,
missingness, library protocol and batch are shared with clean peers. The pattern fits DNA of a second fish closely
matching M24 (M22 and M24 are libraries -46 and -48 of the same series, compatible with carry-over, not proof).
`qc_problems` names the distortion and says "consistent with" a second fish. The independent reviewer judged fail
(about 60%) with pass with concern as the alternative; I take fail because the shift identifies a specific source and
the kinship distortion is demonstrated. A read-level mixture test could confirm.

**Pass with concern** (DEC10): F38 SAMN37286823 (TL_20), F34 SAMN37286819 (TL_16), F3 SAMN37286788 with its copy
JDF_18 SAMN29572954, and YL_1 SAMN29572967. Values (sample; population median): F38 ab_high_tail 0.060 (TL 0.023),
c_hom 0.0037 (0.0017), top shift 0.174 with several Taiwan-lineage fish at 0.14-0.15 and shift 0.11-0.13 toward TL,
TWL, LM and LM-D fish against 0.04-0.05 toward JDF/YL, 21 of 22 autosomes raised; F34 ab_shift 0.068, ab_high_tail
0.053, c_hom 0.0028, top shift 0.144 toward TWL_29, 19 of 22; F3 cohort-highest ab_shift 0.077 and ab_low_tail 0.096,
ab_high_tail 0.064, c_hom 0.0045, het_ratio 1.09, no preferred partner, 20 of 22; YL_1 ab_shift 0.070, ab_low_tail
0.091, ab_high_tail 0.053, c_hom 0.0034, het_ratio 1.12, 16 of 22. Each is a substantial departure with corroboration across
heterozygote and homozygote evidence, spread genome-wide, but without a demonstrated effect on relationships or an
identified source strong enough to settle failure; F38 and F34 have no heterozygote excess (some of the signal may be a
larger artefact share in more homozygous fish). Next check: a read-level mixture test against population peers. TL_15
to TL_21 (F38, F34, M36, F39, TL_19) are adjacent libraries, which suggests a plate-region handling effect. The
independent reviewer gave concern for F38, F3 and F34 and named YL_1 as at least as concerning as F34; I added it.

**Pass with a DNA quality note** (DEC11): M36 SAMN37286759, F39 SAMN37286824, M10 SAMN37286733 and its copy JDF_21
SAMN29572957, M53 SAMN37286776, F37 SAMN37286822 and its copy TL_19 SAMN29573015, F25 SAMN37286810 and its copy
YL_28 SAMN29572994. Moderate elevations (composite of the four indicators 8-11 robust units against 13-29 for the
concerns) in the same batch and mostly in neighbouring libraries; informative, short of a credible risk for the
individual. F37/TL_19 and F25/YL_28 also have heterozygote excess with ordinary allele balance (het_ratio 1.32 and
1.24), which fits genuinely more heterozygous fish as seen in several TL fish. The line between note and concern is a
judgement on a continuum, not a threshold.

**High homozygosity, pass with a note** (DEC12): JDF_3 SAMN29572939 (filtered F 0.37, JDF 0.10), LM-D6 SAMN39584288
(0.44, LM-D 0.30), LM-D11 SAMN39584293 (0.47) and WL_29 SAMN29573085 (0.08, WL -0.20), het_ratio 0.69-0.78. Depth
9-10×; F stable at dp10_gq20; allele balance ordinary. Per-chromosome heterozygosity relative to peers is 0.15-0.5 on
two to eight chromosomes and near 1 elsewhere: long runs of homozygosity, i.e. inbreeding in farmed stock, not
dropout (which would be genome-wide). Their very negative median KING follows from few heterozygotes. The
independent reviewer agreed (note optional).

**Low F prompts** (DEC13): WL, AL and PL fish have filtered F about -0.15 to -0.30 because heterozygosity is measured
against allele frequencies dominated by the farmed Guangdong lines; P1 and P4 report these recent US imports as the
most diverse stocks. Group-wide, with ordinary allele balance: structure, not quality.

## Relatives (DEC14, DEC15)

Close relatives (`separate`): WL_4 SAMN29573060, WL_5 SAMN29573061, WL_12 SAMN29573068, WL_15 SAMN29573071 (all six
pairs, KING 0.21-0.28); LM-D13 SAMN39584295 / LM-D15 SAMN39584297; PL-7 SAMN40411494 / PL-10 SAMN40411497. M22 / M24
is `uncertain` (`none`): first-degree-like values, but M22's extra DNA tracks M24 and would inflate both KING and
IBS0; no cohort effect since M22 fails. Leads involving M22 are `unrelated or distant` because its whole row is raised.
Leads at KING 0.08-0.2 with a concern fish are `uncertain` leaning weaker (`record`), the rest `more distant relative`.
No relationship changes any cohort, because no fish is wild.

## Species identity

All records name Micropterus salmoides. P5 identified NB fish as Northern largemouth bass with microsatellites; the
Florida bass of that project are not on the sheet. No sample is divergent beyond the differences between farmed
lines; no hybrid flag is warranted (P4's "Northern subspecies ... introduced from Florida" is a provenance statement,
not evidence of crossing).

## Default cohort (DEC16)

Empty by design: no fish is wild or possibly wild. `unrelated.tsv` lists every sample as not a candidate.

## Populations (DEC17)

Three groups, the broadest the sources and genetics support (POLICY 42): the Taiwan-route lineage (TWL, TL, and the
Fujian LM and LM-D fish: PC1 positive; P1 found TL and TWL closely related), the Guangdong-Zhejiang selected lineage
(JDF, YL, Youlu No.3, ZL1f4: PC1 negative, PC2 positive; P1 found JDF and YL closely related), and the recent US
imports (WL, AL, PL: both PCs negative; WL and AL share a company and founders imported in 2016). Residual structure:
some YL fish lie toward the Taiwan-route group; PL sits between AL/WL and the farmed lines on PC2; ZL1f4 joins the
Guangdong group on genetics only. The pool is unassigned. The PRJNA1012887 copies take their P1 population.

## Independent review

A Fable reviewer, given the evidence and rules but not my calls, read Q1-Q5. Agreements: WL `bred line` by paper;
AL/PL `bred line`; duplicates same fish, records compatible, keep the PRJNA1012887 copy (treating the F_MISS
difference as noise); JDF_3, LM-D6, LM-D11, WL_29 biological homozygosity. DNA quality: reviewer fail for M22 at
about 60% (alternative concern), concern for F3, F38 and F34 (F34 borderline with a note); it named YL_1 as at least
as concerning as F34 and F39, M36 and TL_19 as close. Disagreement: none on calls; I extended the concern to YL_1 and
gave notes to the next tier. It also pointed out the adjacent-library pattern in TL_15-TL_21.

## Sign-off

- Date: 2026-12-21. Reviewer: v2-b8. Baseline commit: d429668.
- Sources checked: P1-P7, P9 full text (P4 publisher PDF; P2 publisher PDF); P8 and P10 abstracts only (not
  obtained, listed for a person); ENA run reports for all six projects (D1-D6), BioProject XML (D10), BioSample XML
  (D11), assembly sequence report (D7); Europe PMC accession and keyword searches as in `bioprojects.tsv`.
- Gaps: P8 (source of the pool), the source of the 17 LM-D larvae, P4 Tables S1-S2; no read-level mixture test was run
  (the M22 failure and the concerns rest on QC-VCF genotype evidence).
- Independent check: Fable reviewer on WL type, AL/PL type, duplicates and DNA quality (above).
- Counts: sequenced 150; QC pass 124; passing wild 0; candidates 0; selected 0.
- Open decisions: none.
- Validation: `python3 src/validate.py micropterus-salmoides` → 0 errors, 0 warnings.
- Report: `report.html` and `papers.md` built and inspected as extracted text (usable-count steps 150 → 149 → 124 →
  0 wild; collections by source paper with the two none-found rows; 19 decisions, none open; QC failures by reason (24
  duplicates, 1 pool, M22); the five concern flags; PCA, heterozygosity and relatedness sections with captions;
  population table; grouped notes for reanalysis; per-sample rows). Figures were not viewed as images (no browser use
  in this run).
- Proposals for the coordinator: `proposals.md` (run deposited twice as a draft lead; F_MISS tie for same-run copies;
  duplicate copies in comparison groups; fetch.py fallback after a transient error).
