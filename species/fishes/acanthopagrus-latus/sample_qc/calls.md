# Acanthopagrus latus: judgement calls

Fresh review under SPEC 0.2 by v2-b16, 2026-12-21. Decision IDs refer to `decisions.tsv`; source keys to
`sources.tsv`. 142 sequenced samples in five BioProjects; every sheet run has an identified source paper.

## Data origin

### PRJNA647536 and the genome individual (DEC3, DEC4)

Question: which paper generated SAMN15589920's run, and is it the animal of the mapped assembly GCA_904848185.1?

- P4's data statement names PRJEB40702, an ENA umbrella whose children are the assembly projects PRJEB40700/1 and whose
  run report is empty; PRJNA647536 is not under it (both PRJNA647536 and PRJEB40700 have parent PRJNA422151). So the
  link is `sample_match`, not `data_availability`.
- Match: P4/P5 sequenced one wild female with an Illumina survey library (350 bp insert, 2 × 150, 38.44 Gbp raw /
  37.55 Gbp clean), PacBio (180.74 Gbp) and Hi-C (67.99 Gbp raw). PRJNA647536 holds `survey_R1` (37.78 Gb) of
  BioSample SAMN15589920, isolate XLZ-2019, functional female, and a Hi-C run (SAMN15615934, also isolate XLZ-2019) of
  exactly 67,992,344,400 bases. The 2025 resubmission of the fAcaLat1 raw data (SAMN52067609, PRJNA1336403, P4's
  Xiangzhou Bay locality) holds a Hi-C run of the same base count, the 180.74 Gbp Sequel run, and RNA-seq runs equal
  in bases to those of PRJNA665308, the project of the reference BioSample SAMN16236878 (A.latus_PacBio_data).
- Genetic prediction: the assembled individual should carry almost no homozygous-ALT genotypes. SAMN15589920 has 0
  among about 90,700 filtered calls (peers about 2%), 0 also in the ZJ_-private-sites sensitivity run.
- Against: isolate names differ (XLZ-2019 vs v.2019), no `sample derived from` link.
- Call: genome sample, type wild, location Xiangzhou Bay (P4 coordinates). High confidence. Fable agreed.

## Hu et al. 2026 fish (PRJNA1380438)

### ZH, CZ and QZ fish: wild (DEC5)

Question: are the 62 P1 fish from Zhuhai, Chaozhou and Quanzhou (SAMN53911131-SAMN53911192) wild?

- For: P1 calls all 80 "wild individuals" "sampled from four coastal sites". The same laboratory's P8/P9 lists ZH, CZ
  and QZ as wild sampling regions of three bays each; P7 cites P8 for its 92 wild fish, of which 61 eastern (WE)
  were retained, matching P1's 62 ZH+CZ+QZ fish minus one (an inference, not a documented link). Genetically the 62
  fish are ordinary: within-site median KING about -0.01, heterozygosity like the wild P2/P3 fish, no family clusters
  beyond two second-degree ties and one duplicate, no own PCA cluster.
- Against: P1 says the fish "were sourced from fishery production" and all were "2-year-old"; P1 also calls the ZJ_ fish
  wild (below), so its label is loose. P7 had 10 hatchery fish from Zhuhai, but those formed their own clade, which
  P1's 21 Zhuhai fish do not.
- Call: `wild`, basis paper. Moderate-high confidence. Fable agreed (fallback `wild (possible)` if the P8 match is
  judged unproven).

### ZJ_ group (PRJNA1380438) (DEC6, DEC7)

Samples: SAMN53911193, SAMN53911194, SAMN53911195, SAMN53911196, SAMN53911197, SAMN53911198, SAMN53911199,
SAMN53911200, SAMN53911201, SAMN53911202, SAMN53911203, SAMN53911204, SAMN53911205, SAMN53911206, SAMN53911207,
SAMN53911208, SAMN53911209, SAMN53911210 (ZJ_01-ZJ_18). They pass QC since the POLICY 56 reassessment (DEC22, DEC23;
formerly failed under the obsolete reviewer rule); the divergent flag keeps all 18 out of the default cohort, so
neither call changes the usable count.

Genetics. Mapping about 92% (other P1 fish 99.3%), proper pairs about 78% (97%), covered bases about 560 Mb (679 Mb),
F_MISS about 0.25 (0.03). They are homozygous ALT at about 78% of filtered panel sites (others about 2%); 55,607 of the
100,118 QC SNPs are polymorphic only because of them; GenomeArk PC1 (eigenvalue 208 against 2.7 for PC2) separates
them from all 124 other samples. Heterozygosity is low (0.0076 against 0.097 on the sensitivity panel), so they are
not F1 hybrids of A. latus. Divergence is far beyond population structure: the ten P2 fish caught near Zhanjiang in
2022 are ordinary A. latus. No independently identified reference specimen is in the cohort (P1 Table S4 lists public
A. schlegelii runs, not compared), so no species is named (POLICY 27): `flag: genetically divergent`. Their mutual
filtered KING is 0.17-0.32 over the 153 pairs (row medians 0.24-0.28; corrected 2026-12-23 from "0.26-0.32 for every
pair" against `kinship/pairs_stats.tsv`), on 146-217 heterozygotes each: one hatchery cohort and
shared mapping artifacts of a divergent genome both fit, so no relationship is called and each gets
`flag: insufficient kinship information` (pairs `uncertain`, cohort effect none).

Origin. P1 lists them as wild Zhanjiang fish. P7, same laboratory and tissue protocol, had "18 from Zhanjiang (ZJ)"
cultured fish from a hatchery and, after removing individuals with > 5% SNP missingness, kept none of them (121 = 61
WE + 30 WW + 10 ZH + 10 YJ + 10 ZZ). Predictions if these are the P7 hatchery fish: the same count (18, yes), high
missingness (yes: 0.25 here, removed there), a different collection event (yes: 2020-12 against 2020-11 for the other
P1 fish), a stock unlike local wild fish (yes). The alternative, wild-caught fish of a divergent taxon misidentified as
A. latus, explains the genetics but not the count and missingness coincidence with P7. Call: `bred line (possible)`,
basis judgement; location empty (only a hatchery is known), Zhanjiang label kept in `location_notes`. Moderate
confidence. Fable independently reached the same type and flag.

### ZJ_ group: DNA quality under POLICY 56 (DEC22, DEC23)

Reassessed 2026-12-23 (v2-p56-1). Samples, all named: SAMN53911193 (ZJ_01), SAMN53911194 (ZJ_02), SAMN53911195
(ZJ_03), SAMN53911196 (ZJ_04), SAMN53911197 (ZJ_05), SAMN53911198 (ZJ_06), SAMN53911199 (ZJ_07), SAMN53911200 (ZJ_08),
SAMN53911201 (ZJ_09), SAMN53911202 (ZJ_10), SAMN53911203 (ZJ_11), SAMN53911204 (ZJ_12), SAMN53911205 (ZJ_13),
SAMN53911206 (ZJ_14), SAMN53911207 (ZJ_15), SAMN53911208 (ZJ_16), SAMN53911209 (ZJ_17), SAMN53911210 (ZJ_18). These are
P1's Zhanjiang-labelled fish, not P2's ordinary A. latus ZJ1-ZJ10 (SAMN43268710-SAMN43268719, PRJNA1149977), which are
untouched (ZJ3 and ZJ4 keep their DEC9 concern).

Question. Both numerical criteria pass (depth 5.51-6.24x, F_MISS 0.242-0.250). Both pipeline reviewers failed every
fish (REV1 "low depth, drives pca and admixture separation", REV2 "high missingness and clustering on PCA") and both
accepted the qc:f_miss>0.2 flag. Are the current genotypes usable, and is the loss of calls a shared effect of
mapping a divergent genome to the A. latus reference or an individual DNA problem?

Predictions. Shared reference incompatibility: the same sites are lost in every fish, the remaining deficit is equal
across fish, no fish departs from the group on any chromosome, and heterozygotes are allele-imbalanced in every fish
(paralogous or collapsed sequence). Individual distortion: one or more fish depart from the other 17; contamination
with A. latus DNA (62 A. latus fish were processed in the same study) would put REF-allele reads and heterozygous calls
at sites where the other 17 are homozygous ALT and A. latus fish homozygous REF.

Check, reproducible in `investigations/zj_shared_vs_individual.py` (stdlib; rerun from the sample-evidence-v2 root with
`python3 -I species/acanthopagrus-latus/investigations/zj_shared_vs_individual.py`, about a minute; QC VCF, panel.json
and samples_stats.tsv only). Part A reproduces the optional local Zhanjiang diagnostic (Git-ignored
`review/reviewer-qc/shared.py`) with identical results: common sites from 60 other P1 fish; controls are the ten
non-ZJ_ samples below 7x (median 6.0x, as the ZJ_ fish, but from other projects); leave-one-out over the other 17. The
panel was ascertained jointly; the test establishes neither species identity nor genotype accuracy. No site mask is
made. The local reviewer's reading was taken as advisory only and was not given to the independent reviewer.

Results.
- Shared loss. Raw missingness on the 99,921 primary-panel sites 0.194-0.202 in every fish (controls 0.026). 4,985 sites
  lack calls in all 18; all ten controls are called at 3,153 of them. After dropping sites missing in at least 9 of the
  other 17 (82.5% retained), residual missingness is 0.067-0.076 in every fish against 0.0195 in controls on the same
  sites (common sites: 0.296 to 0.075, controls 0.032 to 0.028). The residual is itself shared: at a fish's residual
  missing calls, the number of the other 17 also missing is spread evenly over 0-8 (only 12.8% private). Missingness
  where all of 9 other group members are called, comparing equal group sizes, is 0.011-0.014 (controls 0.008-0.016), so the
  individual component is no larger than depth-matched A. latus dropout. Every one of the 24 chromosomes loses
  0.18-0.26 in every fish; no fish departs from the ZJ_ median by more than 0.018 on any chromosome.
- Shared genotype character. Raw heterozygous fraction 0.020 (controls 0.034); 11% of heterozygotes at DP >= 15 against
  1.3% of all calls (controls 1.0% and 0.37%); about 29% of DP >= 10 heterozygotes have ALT fraction below 0.2 or above
  0.8 (controls 12%); ab_mid_def 0.38-0.46 (species 0.10). This fits paralogous or collapsed sequence of a divergent
  genome and is common to all 18. Homozygous calls are clean (REF-read fraction in 1/1 calls 0.0002-0.0004). Residual
  data are ample: 21-29k filtered calls (controls about 19k), within-group filtered KING row medians 0.24-0.28.
- Individual departures. At leave-one-out lineage-diagnostic sites (other 17 all 1/1, other P1 fish all 0/0; 48,250-48,946
  sites) heterozygous calls carry minority REF (A. latus) reads, ALT fraction 0.78-0.86. Counts are 84-104 in the
  cleanest fish. ZJ_13 has 736, with an A. latus-allele read share of 0.0031 against a ZJ_ median of about 0.0010. ZJ_01,
  ZJ_11 and ZJ_05 have 373, 355 and 281 (0.0019, 0.0017, 0.0016). ZJ_07, ZJ_09, ZJ_10 and ZJ_12 have 171-189, close to
  the median. Depth does not explain the ranking: ZJ_02 (5.69x) and ZJ_17 (5.64x) are at the floor. Each fish has them on
  all 24 chromosomes (largest share 5.8% for ZJ_13), so no region drives them. An ALT fraction of 0.86 rules out genuine
  A. latus ancestry, which would be balanced (compare ZH_01, 0.53). The cause, physical contamination or read
  misassignment, is not identified.
- ZJ_13 in detail. Raw heterozygosity 0.0286 against a ZJ_ median of 0.0202 (robust z 10). About a third of its raw
  heterozygous calls are at these sites (782 of 2,291 where all other ZJ_ fish are 1/1; Fable's count). The excess survives GQ20 (1.41 times),
  DP8 (1.54) and site filters (1.54). Allele-balance filtering removes it: 1.12 times, filtered 1.03, transversions
  1.01, strict 1.04, dp6_gq20 1.08. Its raw KING row median with the other ZJ_ fish is -0.233 (others -0.09 to -0.15)
  but its filtered KING row is ordinary (0.250). ZJ_01, ZJ_11 and ZJ_05 show raw heterozygosity +15%, +16% and +8%,
  with filtered values 1.06, 0.95 and 1.02 times the group.

Calls.
- 14 fish, pass with notes (shared group note): SAMN53911194, SAMN53911195, SAMN53911196, SAMN53911198, SAMN53911199,
  SAMN53911200, SAMN53911201, SAMN53911202, SAMN53911204, SAMN53911206, SAMN53911207, SAMN53911208, SAMN53911209,
  SAMN53911210. Everything unusual is common to the group and explained by reference incompatibility. Nearest
  alternative, pass with concern (the local reviewer's advisory reading: large shared loss and a residual deficit):
  the residual is shared and uniform, not individual, and no check on an individual would change its use. Remapping
  to a reference of the fish's own lineage would be special processing that produces new calls. The divergent flag
  already withholds them. Fail would rest on a group property with no individual abnormality.
- 3 fish, pass with notes with an added clause: SAMN53911193 (ZJ_01), SAMN53911197 (ZJ_05), SAMN53911203 (ZJ_11). A small
  excess of A. latus-allele heterozygotes, removed by standard filters. This matches DEC10 (WA2 and WA9 received notes at
  read shares of 0.0010 and 0.0007). Nearest alternative, concern: the excess is half that of ZJ_13 and filtered results
  are ordinary.
- SAMN53911205 (ZJ_13), pass with concern. Its raw distortion matches WA3's (DEC8: raw heterozygosity +36%, read share
  0.0037) and survives the depth and GQ filters a user might apply. Filtered heterozygosity rests on about 377
  heterozygotes in 23k calls, which limits the reassurance it gives. Not fail: WA3, WA4 and WA6 keep 10-23% excess
  filtered and transversion heterozygosity with ab_shift 0.19-0.27, while ZJ_13 keeps none. Not a note alone: use
  without an allele-balance filter would be materially wrong. Next check: a read-level contamination estimate against
  the other ZJ_ fish. My first reading was a note; I adopted the independent reviewer's concern (below).
- Reviewer disagreement (POLICY 56). The reviewers' depth concern does not hold: 5.5-6.2x passes the rule and equals the
  controls, whose calls are ordinary. Their missingness concern is real but is a shared reference effect, recorded in
  the note. Their PCA and admixture separation reflects the divergence already flagged (DEC7). Neither observation
  shows individual genotype distortion.
- Downstream. Default membership is unchanged: all 18 remain non-candidates as `bred line (possible)` and divergent.
  The kinship panel is unchanged, since a QC failure never removed them from it. In the 28 reviewed ZJ_ pairs, relationship and cohort effect are unchanged (`uncertain`, cohort effect none). The
  identity outcome changes from `not needed` to `keep both` because both fish now pass (SPEC 7.4), and their evidence
  takes the corrected KING range, as are duplicates (none in the group) and populations (unassigned, DEC19). The report PCA cohort
  reasons are refreshed.

### ZH_01 (DEC11)

SAMN53911172 (ZH_01, 9.1×, F_MISS 0.047) passes the QC rules; one reviewer flagged "pca outlier". Primary filtered F
0.958 (haploid-like prompt). On every chromosome its heterozygosity is 0.2-0.6 of its ZH peers and its homozygous-ALT
rate 3.8-5.1 times theirs; median IBS0 with partners is about 12 times the species median; 90 private QC sites (others
1-2); proper pairs 94.1% and covered bases 664 Mb against 97.4% and 679 Mb for ZH peers; it alone defines GenomeArk PC2
and lies about 8% of the way to the ZJ_ cluster on PC1. At the 48,613 sites that separate the ZJ_ group from other P1
fish (investigations/zj_diagnostic_sites.py) it is homozygous for the ZJ_-lineage allele at 2,785 and heterozygous at
295 with balanced reads (ALT fraction 0.53), spread over all 24 chromosomes.

Predictions: a fully homozygous (gynogenetic or inbred) A. latus would map like its peers and have a homozygous-ALT rate
of about 0.10 on the sensitivity panel, not 0.22; contamination would raise heterozygosity and skew allele balance;
recent introgression would cluster in blocks (Fable checked: no clustering). The observations fit a divergent
individual (another species or a distinct lineage) mapped to A. latus. Call: `flag: genetically divergent`, type
`wild` from P1 unchanged, DNA quality pass; the haploid-like prompt is reviewed and the fish is not admitted. F 0.958
is partly ascertainment: a lone divergent fish loses its private heterozygotes to the AF ≥ 0.01 site filter. Fable
agreed.

### Quanzhou location (DEC17)

P1 Table S1 has "Quanzhou, Guangdong, China" and the 80 BioSamples "China: Guangdong"; Quanzhou is a Fujian city, and
P9 places the laboratory's Quanzhou-area bays in Fujian. Only "China" is kept for SAMN53911151-SAMN53911171, with the
conflict in `location_notes`.

## Weizhou Island specimen (DEC16)

SAMN17188822 (P6): "collected from Weizhou island (21.027201 N, 109.133285E)", whole-body voucher #BH201905310002
deposited at an aquatic genetic breeding and aquaculture laboratory. No capture statement. For wild: a field locality,
a voucher number of field-collection form, genetically ordinary among wild fish. Against: a locality alone does not
establish origin and the laboratory breeds this species. Call: `wild (possible)`, judgement; location kept as the
collection site. My first reading was `wild` by paper; Fable read `wild (possible)` and I adopted it (eligibility
unchanged). Data type WGS by P6's TruSeq Nano shotgun library; SRA OTHER/PCR and NovaSeq disagree with P6's "HiSeq"
(attention).

## DNA quality (DEC8, DEC9, DEC10)

Method. Full screen on the primary panel for every cohort member; comparisons in `kinship/qc_comparisons.tsv` (species
and groups by study/site). Because the panel is dominated by ZJ_-private sites, pipeline and filtered F are about 0.77
for every A. latus sample: an ascertainment effect, not a sample problem, so the draft's high-F prompts are dropped.
Allele-balance metrics were rechecked in the ZJ_-private-sites sensitivity run (unchanged). Species medians: ab_shift
0.022 (q90 0.045), ab_low_tail 0.04, vis_homref 0.0012, c_hom 0.0003.

Fail by judgement: SAMN42898521 (WA6), SAMN42898519 (WA4), SAMN42898518 (WA3), all of P3's ten-fish batch.
- ab_shift 0.266, 0.187, 0.207 over 127-135 partners (broad, top partner only 0.04-0.06 above the median); raw
  heterozygosity 1.29-1.77, 1.22-1.60 and 1.21-1.52 times peers on every one of 24 chromosomes; ab_low_tail 0.37,
  0.25, 0.27 (37%, 25%, 27% of DP ≥ 15 heterozygotes below 20% ALT); vis_homref 4.3, 3.7 and 2.4 times the median.
- Direct evidence: at the 48,613 ZJ_-diagnostic sites they are heterozygous at 1,384, 1,078 and 952 sites with 0.146,
  0.142 and 0.151 of reads carrying the divergent-lineage allele and almost no homozygous calls for it; other P2/P3
  fish median 30 (WA2 262, WA9 174 the next). These alleles cannot come from A. latus ancestry at that frequency
  pattern: DNA of a divergent lineage is in the libraries (P3 processed ten R. sarba of the same batch; a candidate
  only). Skewed heterozygotes show no transition excess (not damage). Regional check: every chromosome.
- Why fail rather than concern: about a quarter of their heterozygous panel calls are foreign-allele artifacts and
  heterozygosity is inflated 30-70% genome-wide, so diversity, kinship and PCA from the current calls are unreliable;
  a read-level estimate would quantify, not change, that.
- Fable read WA6 as fail and WA3, WA4 as pass with concern, noting that failing all three is also defensible. I kept
  fail for all three: their direct foreign-allele counts are 3-4 times the next sample and 30-45 times the batch
  median, and their heterozygosity excess is genome-wide.

Pass with concern: SAMN43268713 (P2 ZJ4) and SAMN43268712 (P2 ZJ3).
- ab_shift 0.140 and 0.124 (P2 Zhanjiang group median 0.022), raw heterozygosity 1.09-1.51 and about 1.1-1.3 times
  peers on every chromosome, c_hom 0.0038 and 0.0023 (median 0.0003), median KING with all partners 0.022 and 0.011
  (species -0.014). Few ZJ_-diagnostic heterozygotes (normal), so any foreign DNA would be same-species; unproven.
- Next check: a read-level contamination estimate against other P2 fish. Fable read ZJ4 concern and ZJ3 a borderline
  note; I kept ZJ3 as concern because three correlated measures sit 5-9 times the group median, with corroboration
  from c_hom.

DNA quality notes: SAMN42898517 (WA2) and SAMN42898524 (WA9), 262 and 174 ZJ_-diagnostic heterozygotes at 0.15-0.17
ALT fraction with heterozygosity and allele balance near peers; SAMN43268677 (DS8), ab_shift 0.10 and the lowest
A. latus mapping rate (93.5%), other measures near peers. Fable agreed on DS8.

## Kinship calibration (DEC2, DEC14, DEC15)

`kinship/kinship.html` and the tables were read with and without the ZJ_-private sites. KING-robust is the same in
both; IBS0 and k0 are diluted in the primary run by the many sites where all A. latus are homozygous REF. Among 6,786
A. latus pairs (suspect samples excluded) in the sensitivity run: KING median -0.011, 99.9th percentile 0.053; k0 median
0.65, 0.1% quantile 0.39. Row shifts: ZJ4, ZJ3 and DS8 have raised KING with everyone (DNA quality), ZH_01 KING below
-1 with everyone (divergence), the ZJ_ group unscorable as a family (above). No recorded pedigrees exist.

- Same genomes: ZH_03/ZH_19 and WA10/XM3, KING about 0.495 with no opposite homozygote over 25,207 and 18,250 sites.
- SAMN43268712/SAMN43268713 (ZJ3/ZJ4): KING 0.18-0.20 under every setting, 24 opposite homozygotes over 27,596 sites
  (k0 0.05-0.12, a quarter or less of background): leans first-degree. Both carry DNA quality concerns that can raise
  KING; the directed allele-balance shift between them is no larger than with other partners. `uncertain`, separate,
  low confidence. Both are withheld anyway. Fable agreed.
- Second-degree: QZ_17/QZ_19 (KING 0.11-0.14, k0 0.30), CZ_16/QZ_09 (0.11-0.15, k0 0.39). Third degree at most:
  XM1/QZ_11 (0.04-0.07, k0 0.45). WA1/DS24: the two shallowest samples, about 2,000 joint sites, KING 0.11-0.31 on
  100-800 sites at stricter settings and strongly negative in PLINK: `uncertain`, leaning weaker. All `record`.
- Every other lead (184) is background; most leads come from ZJ4's and DS8's shifted rows.

### Recurrent heterozygotes and Zhanjiang kinship

Does the high KING estimate for nearly every pair of ZJ_ fish reflect close relatives, or could a few sites
inflate it? Shared mapping of duplicated sequence to one reference locus predicts both recurrent heterozygous
calls and elevated depth. A small number of such sites could dominate the limited shared heterozygote counts.

Among ZJ_01 through ZJ_18 (DEC7), 370 of 99,921 primary-panel sites had at least 10 raw calls with at least 75%
heterozygotes. These sites accounted for 2,678 of 7,262 filtered heterozygous calls (36.9%). Median genotype
depth across the fish was 12× at these sites and 6× elsewhere. This descriptive count uses all 18 fish.

For each of the 153 pairs, we repeated site selection using only the other 16 fish. The median number of
sites meeting the threshold was 382. Recomputing KING on the pair's remaining filtered genotypes removed
a median of 94 jointly called SNPs out of a median of 10,350. The median shared heterozygote count fell from
124 to 41, while the median opposite homozygote count stayed at 15. KING decreased for every pair.

Median pairwise KING under each filter in ZJ_ and the CZ_ comparison group:

- Standard filters alone gave 0.256 in ZJ_ and −0.0032 in CZ_.
- Omitting only recurrent sites with median depth at least 10× in the other 16 fish gave 0.114 and −0.0038.
- Omitting all recurrent sites identified in the other 16 fish gave 0.044 and −0.0028.

The comparison uses the first 18 other P1 fish by accession after excluding ZH_01 (CZ_01 through CZ_18).
It matches group size and study. Ancestry, depth and sequencing batch could differ. The result is consistent
with collapsed or duplicated sequence affecting mapped genotypes. Genuine shared variants can also meet the
threshold, and the thinned SNPs were ascertained jointly. Neither the initial nor the reduced estimate
establishes a pedigree. Retain the insufficient kinship information flags and existing pair decisions.
This sensitivity check changes no production measurements or site filters.

Reproduce from the repository root with
`python3 -I species/acanthopagrus-latus/investigations/zj_recurrent_hets.py` (POLICY 50).
The script uses the archived QC VCF, primary chromosome panel and per-sample statistics. It checks filtered
counts and prints pair values. Add `--plot` with matplotlib available to rebuild the publication figure.

## Same-genome pairs (DEC13, DEC24, DEC25)

- SAMN53911174 (ZH_03) / SAMN53911190 (ZH_19): same genome; every field used in review agrees (P1 Zhuhai row,
  collection 2020-11, age, tissue, submitter), only the fish number differs, run volumes differ (two libraries);
  POLICY 51 compatible, keep SAMN53911190 (8.54× against 8.18×). High confidence.
- SAMN42898525 (WA10, PRJNA1141615) and SAMN43268702 (XM3, PRJNA1149977) represent one genome
  (KING 0.4951, zero opposite homozygotes at 18,250 joint sites, pairs.tsv). P2 counts Wuyu Island and
  the waters near Xiamen as separate ten-fish sites about 12 km apart [P2:2.1, Table 1]. A label mix-up
  is plausible. P3 describes the Wuyu batch, which P2 reused [P3:2.2, P2:Data Availability Statement].
  That history cannot independently establish which label belongs to this fish.
  Both BioSamples report October 2022, with no collection day, and both origins support a wild fish
  from the same part of the Fujian coast [P2:2.1]. Tim accepted this shared provenance for this pair
  alone (DEC24, DEC25). Keep WA10 for higher depth (8.10× versus 7.41×) and exclude XM3 as its duplicate.
  Neither site can be used for site-level comparisons. Both records retain the competing labels in
  `location_notes` and omit coordinates (DEC26). This resolves DEC21 and replaces the original DEC12
  decision to drop both under SPEC 7.4. The general rule stands.

## Panel (DEC1)

Chromosomes 1-24 (LR884460.1-LR884483.1) form an autosomal primary panel: A. latus is a protandrous sequential
hermaphrodite (P5; P1 fish "at the functional hermaphroditic stage"), so no sex-limited chromosome is expected, and
the assembly labels none. Recorded sexes (140 hermaphrodite, one female, one male) give no power for a sex test.
Across chromosomes the A. latus medians of relative depth are all 1.0; chromosome 10 (LR884469.1) has higher
heterozygosity (0.049 against 0.033-0.044) and missingness (0.049 against 0.017-0.027) for the whole cohort, a
cohort-wide property of that chromosome, not a sex-associated one; it stays in the panel. The 41 unplaced
scaffolds are unassigned (whole panel only). Limitation: no published sex-determination study was read.

## Populations (DEC19)

One population, South China coast, for the 123 genetically ordinary A. latus samples (all except the ZJ_ group and
ZH_01), including QC failures (membership is independent of QC). P2 found no differentiation across Beihai to
Quanzhou; the report PCA (116 fitted) has a leading axis explaining about 1.1% of variance and sites intermix, with small study offsets
and axes driven by relative pairs. P8 reports weak east-west structure "despite high gene flow"; its site membership
is in the unobtained full text and the split is not visible here.

## Default cohort (DEC27)

All 115 candidates are selected. Of 142 samples, five fail QC (three WA fish by judgement and two
duplicates, ZH_03 and XM3). Of the 137 passing samples, 119 are wild or wild (possible) and 18 are
divergent ZJ_ fish classified as `bred line (possible)` (DEC22). Four of the 119 are outside the
default cohort. These are the genome individual, ZH_01
(divergent and haploid-like), ZJ3 and ZJ4 (DNA quality concerns). The only `separate` link among passing fish (ZJ3/ZJ4)
joins two non-candidates; second- and third-degree ties are recorded and cost nothing; no extended family is
over-sampled (no sample has more than one recorded tie). Pruned for close relatives; four recorded ties remain.

## Independent review

A Fable reviewer read the evidence and rules without my answers (read-only, 2026-12-21) and ran its own pass over the
QC VCF (the ZJ_-diagnostic-site test, which I reproduced in `investigations/zj_diagnostic_sites.py`: 48,613 sites by my
definition, 46,876 by its). Agreement: genome individual; ZJ_ type `bred line (possible)` and divergent flag; ZH, CZ, QZ
wild; ZH_01 divergent; WA6 fail; ZJ4 concern; DS8 note; ZJ3/ZJ4 uncertain leaning first-degree; ZH_03/ZH_19 keep
ZH_19; SAMN17188822 `wild (possible)` (adopted). Disagreements: WA3 and WA4 (Fable concern, mine fail), ZJ3 (Fable
borderline note, mine concern), WA10/XM3 (Fable compatible keep WA10, mine conflict drop both; Tim subsequently retained WA10 under DEC24 and DEC25).

POLICY 56 (2026-12-23, v2-p56-1). A Fable reviewer, read-only, received the SPEC 6.4 and POLICY 23/56 standard and the
evidence for ZJ_01-ZJ_18 without my outcomes or the local reviewer's reading. It reran
`investigations/zj_shared_vs_individual.py` (identical output) and recomputed from the kinship tables and its own pass
over the QC VCF. Its reading was pass with notes for 17 fish, with the added clause for ZJ_01, ZJ_05 and ZJ_11, and pass
with concern for ZJ_13. It called the ZJ_13 choice between concern and note close. My first reading of ZJ_13 was a note,
because filtered heterozygosity and KING are ordinary. I adopted concern because the excess survives GQ and depth
filters and matches WA3's raw distortion. There is no remaining disagreement. It corrected two numbers: the strict
figures I had quoted were dp6_gq20, and the within-group KING range in the "ZJ_ group" section, corrected above.

## Human review

2026-12-23. Tim requested the Zhanjiang kinship sensitivity finding above and a correction to the shared
DNA quality note in DEC22. About 20% of sites lack a raw call **per fish**. Only 4,985 of 99,921 (5.0%)
lack calls **in all 18 fish**. The correction preserves the individual qualifications for ZJ_01, ZJ_05
and ZJ_11 and the separate concern for ZJ_13. The kinship analysis adds evidence for the existing flags.
The Zhanjiang correction left classifications, pair decisions and default cohort membership unchanged.

2026-12-23. Tim resolved DEC21 for this pair only. Retain WA10 at regional resolution and exclude XM3
as a duplicate (DEC24–DEC25). The locality and default cohort updates follow in DEC26–DEC27.
This adds one passing fish and one selected fish. Future cases remain subject to individual review.

## Sign-off

Historical review and reassessment counts below refer to the corresponding runs.

- Date 2026-12-21; reviewer v2-b16; fresh review under SPEC 0.2 against baseline commit d429668.
- Sources checked: P1 (with Document S1), P2, P3, P4 (PDF supplied by a person), P5, P6, P7 (with supplement), P9
  (abstract and supplement of P8); BioSample, BioProject and ENA run records D1, D2, D4; assembly sequence report D3;
  GenomeArk QC files, QC VCF and diagnostic PCA; reviews.json.
- Gaps: P8 full text not obtained (paywalled; would show how its 92 wild fish were obtained and whether P1's ZH, CZ, QZ
  and ZJ fish are among them); P7 has no per-sample table and its BioProject PRJNA997474 has no public runs, so the ZJ_
  hatchery match (DEC6) stays inferred; no read-level contamination estimate for ZJ3/ZJ4 (the concern's next check).
- Independent check: a Fable reviewer read the evidence and rules without my answers; agreements and three
  disagreements are recorded under "Independent review". No further review need beyond the open DEC21.
- Counts: sequenced 142; QC pass 118; passing wild (wild or wild (possible)) 118; candidates 114; selected 114.
- Open decisions: DEC21 (WA10/XM3 records: interim drop both).
- Validation: 0 errors, 0 warnings (`python3 src/validate.py acanthopagrus-latus`). Report built with
  `src/report.py` and inspected (usable-count trace 142 → 118 → 118 → 114 → 114, collections, open question, QC
  groups, notes for reanalysis, map, QC, PCA and relatedness figures).
- Reassessed: POLICY 56 (judgement), 2026-12-23, v2-p56-1: ZJ_01-ZJ_18 (SAMN53911193-SAMN53911210) former reviewer-dependent failures not upheld; their loss of calls is shared reference incompatibility of the divergent group (investigations/zj_shared_vs_individual.py); 17 pass with notes (DEC22; ZJ_01, ZJ_05 and ZJ_11 notes add a small filter-removable excess of A. latus-allele heterozygotes); SAMN53911205 (ZJ_13) pass with concern (DEC23); no decision superseded; 28 ZJ_ pair outcomes not needed -> keep both; PCA cohort reasons and caption refreshed; independent check by Fable (agreed on 17, its concern for ZJ_13 adopted over my first reading of a note); validation 0 errors, 0 warnings; report rebuilt and inspected; counts sequenced 142, QC pass 118 -> 136, passing wild 118, candidates 114, selected 114 (default membership unchanged).
- 2026-12-23. Targeted update after Tim’s WA10 decision. 142 sequenced, 137 pass QC, 119 passing wild or wild (possible), 115 candidates, 115 selected. No open decisions. The PCA fit includes WA10 and excludes XM3 (116 fitted, 10,944 SNPs).
