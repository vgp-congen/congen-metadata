# Judgement calls: Cyclopterus lumpus

Fresh review under SPEC 0.2 by v2-b30, 2026-12-21. 66 sheet samples: 64 wild spawning females from two Norwegian
spawning grounds (PRJNA1218516, P1), the VGP reference fish fCycLum1 (SAMN12629502, PRJNA1462766) and a second
Canadian genome fish Atl_lmp (SAMN23286145, PRJNA781657).

## Sources

**PRJNA1218516 (DEC1).** Data statement in P1 names the BioProject; all 64 fish match P1 Tables S1 and S2 by name
and by read count (every run within 0.05 M read pairs). `data_availability`.

**PRJNA1462766, sample_match (DEC2).** Question: which paper generated the three 10X runs of SAMN12629502? The
BioProject links Rhie et al. 2021 (P4), but P4 never mentions lumpfish (text and supplementary sample tables
searched), so it cannot be the source. Holborn et al. 2022 (P2, read as accepted manuscript P3) reports sequencing
"A single adult male Lumpfish from the OSC" for the VGP with 10x linked reads, PacBio, Hi-C and Bionano, and reports
the assembly GCA_009769545.1, which NCBI lists as built from SAMN12629502. Independent agreements: VGP isolate
fCycLum1, male, heart muscle flash frozen, 10X libraries. Against a direct link: the paper names no BioProject or run
accession, and these runs were released in 2023 under a newer data project. A different paper generating the same
VGP 10X runs is not credible. Call: P2, `sample_match`; confident in the specimen and method match, moderate in the
attribution of these particular runs.

**PRJNA781657 (DEC3).** No paper found; the assembly record says "Unpublished" but the BioProject does not, so
`none found`. P5 and P6 (same Memorial University group) were read and rejected.

## Sample type

**64 Norwegian fish: `wild`, paper (DEC4).** P1 Methods 2.1: mature females "captured using gillnets" on two
spawning grounds, collection "facilitated by" two cleaner-fish producer companies. The companies hold fishing
permits for broodstock; the fish themselves are wild spawners caught at sea. A farmed or escaped origin is
hypothetical with no concrete evidence, so no `(possible)`. Confidence high.

**SAMN12629502: `bred line (possible)`, judgement (DEC7).** P3: "A single adult male Lumpfish from the OSC". The OSC
runs a lumpfish breeding programme for aquaculture whose fish are "the offspring from broodstock captured at multiple
collection sites in Newfoundland", and the paper treats OSC fish as the domestic group against wild-caught fish.
Preferred: bred in that programme (a bred line under SPEC 6.1: aquaculture stock). Competing: a wild-caught broodstock
male held at the OSC; the paper does not say, and the only documented year class (2017) would be about 1.5 years old
at collection in November 2018. The record adds nothing on birth (provider and coordinates are Dalhousie University).
`unknown` was considered and rejected because the paper's setting favours the domestic stock. Confidence
moderate-low. No effect on the cohort (genome sample).

**SAMN23286145: `bred line (possible)`, judgement (DEC8).** No paper. The provider address is Memorial University's
Ocean Sciences site (JBARB), whose lumpfish the same group uses in other studies (P5, P6) and where the OSC breeding
programme runs (P3); the project is an agricultural cleaner-fish genome with a vaccination grant; the fish was a
healthy mature female sampled for blood. Preferred: a cultured fish of that programme. Competing: wild-caught
broodstock held at the facility, or `unknown` (a provider alone gives no origin, POLICY 54). The aquaculture setting is
the only pointer, which AGENTS treats as `bred line (possible)`. Its likely kinship with SAMN12629502 (DEC12) fits a
shared facility stock. Confidence low. No effect on the cohort (not wild; since POLICY 56 it also carries a DNA quality
concern, DEC18).

## Data type and rule QC

**SAMN12629502: `WGS: 10x`, record (DEC5).** All three sheet runs are ENA experiments titled "Cyclopterus lumpus whole
genome sequencing with 10X linked reads" (D4), library names fCycLum1_10X_5/6/8; BioProject and P3 describe 10x
linked reads. Under the 10x exception REV1's fail ("aberrant correlation between missingness and coverage") and REV2's
accepted qc:f_miss>0.2 proposal are not counted; REV2's fail counts only for PCA. One counted fail: criterion 3 not
met, so the sample passes the rules, with `flag: PCA outlier`. The draft could not read the experiment titles
(proposals.md).

**SAMN23286145: `WGS`, record (DEC9).** The sheet run is an Illumina library from high-molecular-weight DNA ("whole
blood" design), used with PacBio in a MaSuRCA hybrid assembly (D6). No linked-read or mate-pair wording anywhere.
Both reviewers failed it with counted reasons (missingness against depth; high missingness and PCA): fails criterion
3. Its low proper-pair rate (76%), low share of reads passing filtering (0.67) and low genotype depth (median 10 at
57x) suggest an atypical library; that cannot establish 10x (POLICY 11) and is in `attention`.
*POLICY 56 update (DEC18 supersedes DEC9 for QC; data type unchanged):* criterion 3 no longer exists; the sample passes
both numerical criteria and its reviewer fails were reassessed as DNA quality evidence (below).

## DNA quality

**Norwegian fish (DEC16).** All 64 pass with no DNA quality notes. Allele-balance tails, heterozygote ratio,
homozygote mixing and the damage screen are tightly grouped (ab_low_tail 0.012-0.033, shared_ab_out 0.017-0.038,
het_ratio 0.96-1.03; no C>T excess among skewed or private heterozygotes). The 13 low-input libraries are deeper
(15-27x) and have somewhat higher filtered F (median 0.109 versus 0.070) and ab_mid_def; normal-protocol fish of
similar depth (S21F12 at 19x: 0.089; N22S01 at 17x: 0.089) show the same rise, so this follows depth under the
filtered setting rather than library quality. P1 reports the protocol as an MDS axis; recorded as a plain library
note for users. No whole-row kinship shift: the highest median KING among Norwegian fish is 0.0019 (S21F02), with
S21F06 at 0.0008 appearing in several top pairs, all within the background.

**SAMN12629502: pass with notes (DEC6).** Observation: 16.6% of QC sites are no-calls despite 8 or more reads (PL
0,0,x: hom-ref and het equally likely), against 2.9-5.3% in Norwegian fish; raw heterozygotes at DP 15 or more have
ab_low_tail 0.083 (Norwegian at most 0.033), ab_mid_def 0.15; median genotype depth 8 at 21x mean depth. The other
Canadian fish shows the same pattern more strongly with a different, also atypical, library. Checks
(`investigations/nocall_ab.py`, QC VCF only):
- Prediction of a shared population or site effect: the two Canadian fish's no-call sites would overlap strongly.
  They overlap 1.54x random, less than Norwegian pairs (3-4x), so most no-calls are sample-specific. This argues
  against joint calling of a divergent population as the main cause.
- Allele balance by site class: at sites whose ALT is seen in Norwegian fish (n=1049 hets) the low tail is 0.175
  and the 35-65% share 0.557, against 0.10-0.14 and 0.62-0.68 in Norwegian controls; at sites whose ALT is seen
  only in the other Canadian fish (n=84) the low tail is 0.29. A broad modest distortion plus a stronger component at
  Northwest-only sites.
- No damage signal; filtered heterozygosity and filtered F within the Norwegian range; almost no homozygous ALT
  calls, as expected for the reference individual.
Interpretation: a raw-call distortion with unresolved cause (10x linked-read library effects, which the reviewer
exceptions anticipate, are plausible; there is no protocol-matched control). Standard genotype filters remove it,
the case SPEC 6.6 gives as a DNA quality note ("raw calls show excess allele-imbalanced ... heterozygotes; standard
filters remove most"). A need to explain the mechanism alone does not justify the middle category. Call: pass with
notes. Not a fail: no evidence that filtered genotypes are unreliable. The sample is the genome individual and never a
cohort candidate either way; the call affects only `dna_quality` and its place in the report PCA fit.
Independent reviewer: preferred **pass with concern** (moderate-low confidence), citing substantial corroborated
departures with no satisfactory explanation and no comparison group; agreed it is not a failure and that the
practical effect is nil. Disagreement recorded; I keep pass with notes for the reasons above. A human may prefer the
concern; changing it would only remove this fish from the report PCA fit.

**SAMN23286145: pass with concern (DEC18, POLICY 56 reassessment, 2026-12-23).** This fish formerly failed by rule
under criterion 3 (two reviewer fails). It passes both remaining numerical criteria (F_MISS 0.268, mean depth 57.25),
so the question is whether its current genotypes support ordinary use. Reviewer concerns: REV1 "aberrant correlation
between missingness and coverage", REV2 "High missingness, and extremely different on PCA" (identical comments for
SAMN12629502). Checks (`investigations/atl_lmp_quality.py`, `investigations/nocall_ab.py`, QC VCF only) compare it with
six Norwegian fish of the same median genotype depth 10-11 (SAMN46524665, SAMN46524696, SAMN46524680, SAMN46524691,
SAMN46524705, SAMN46524724) and with SAMN12629502, the only population-matched fish, whose library is 10x.
- *Nominal versus genotype depth.* The 68.3 Gb run gives the nominal 57x, but a third of reads fail read filtering
  (fraction passed 0.67) and 76% are properly paired (Norwegian about 0.98 and 97%). At the QC sites 68% of its summed
  genotype depth lies in 3,915 sites (3.8%) with DP above 100 (p99 951). At those sites the Norwegian per-site median
  depth is 5 and SAMN12629502's is 30 (3x its usual); they are spread evenly over all chromosomes (3.4-5.1% of each).
  Elsewhere its depth is that of a 15x fish: median 11, IQR 5-21 (`median_gt_dp` 10). So the library spends most reads
  on a small set of high-copy sequences, more strongly than the reference fish. The cause (library bias, a population
  copy-number difference or both) cannot be resolved from the QC VCF. Effective depth still passes the depth rule, but
  comparisons must use depth-matched peers, not deep ones.
- *Missingness.* 17.3% of QC sites are no-calls despite 8 or more reads (GQ 0, PL 0,0,x), as in SAMN12629502 (16.6%;
  Norwegian 2.9-5.3%); the two fish's no-call sets overlap only 1.54x random. This is the source of REV1's
  missingness-against-coverage observation. It is shared with the other Northwest Atlantic fish and removes calls
  rather than distorting them, so it is not counted against this sample specifically.
- *Allele balance at ordinary depth.* At clean sites (standard site filters) with AD 15-30, 13% of its heterozygotes
  have ALT fraction below 0.2 and 5.2% above 0.8 (depth-matched peers 1.7-3.0% and 0.8-1.3%; SAMN12629502 8.8% and
  0.9%); only 57% lie in 0.35-0.65 (peers 74-78%, SAMN12629502 64%). The low tail at Northwest-specific sites
  (Norwegian ALT frequency below 0.1) is about 0.24 in both Canadian fish and is discounted as a shared population or
  reference effect. At sites common in Norway the focal fish keeps low tails of 0.075-0.092 and high tails of 0.049
  (peers 0.005-0.027 and 0.006-0.014; SAMN12629502 0.013-0.053 and 0.005-0.009). `ab_low_tail` 0.132, `ab_high_tail`
  0.048, `ab_mid_def` and `shared_ab_out` restate this one observation.
- *Regional check.* The low tail is raised on all 25 chromosomes (0.08-0.48; pooled peers 0.012-0.035 per chromosome)
  and the high tail on 19; missingness is 0.23-0.28 on every chromosome. Not one region.
- *Prediction: if the imbalance were only a library amplification effect on true genotypes, homozygous calls would
  carry no extra other-allele reads, as in the 10x reference fish.* Contradicted. At homozygous calls (DP 10 or more)
  the share with any other-allele read rises from 2.1% to 3.8% to 10.0% as the Norwegian frequency of the other allele
  rises (below 0.1, 0.1-0.5, 0.5 or more), with pooled other-read fractions 0.0011, 0.0026 and 0.0058 (depth-matched
  peers at 0.5 or more: 1.7-3.1%, 0.0012-0.0021; SAMN12629502 0.4%, 0.0003). `c_hom` is 0.0071 (Norwegian at most
  0.0039; SAMN12629502 -0.0011). This is supporting evidence only (SPEC 7.1), with modest counts (1,462 homozygotes in
  the top class).
- *Prediction: if foreign lumpfish DNA at a level able to create the heterozygote tails were present, many homozygotes
  would carry several other-allele reads.* Not borne out: 94.4% of homozygotes at AD 15-40 have none and 0.8% have two
  or more (peers 97.9-98.8% and 0.1-0.2%). The heterozygote tails are too large for the low-level foreign signal at
  homozygotes, so a simple mixture does not explain the whole pattern; mixed DNA is not established.
- *Residual effect after filters.* Heterozygosity stays raised: `het_ratio` 1.175 (Norwegian 0.96-1.03, SAMN12629502
  1.095); filtered F -0.018 and strict F -0.076 (AB 0.25-0.75, GQ 30; depth-matched peers 0.045-0.113, SAMN12629502
  0.040); strict heterozygosity 0.170 against peers 0.142-0.156. A more outbred aquaculture fish could explain part of
  a difference from its relative, not the homozygote reads or the imbalance. KING with SAMN12629502 is stable
  (filtered 0.231, strict 0.234, transversions 0.242).
- *Damage.* None: allele imbalance is raised equally in all six substitution classes (skew fraction 0.47-0.55; C>T 0.467).
- *PCA.* REV2's PCA observation reflects the Northwest Atlantic origin (DEC10). It is kept as `flag: PCA outlier`, as
  for SAMN12629502.

Call: **pass with concern**. The fish departs substantially from depth-matched and population-matched peers on two
partly independent observations: two-sided heterozygote imbalance on every chromosome, and frequency-dependent
other-allele reads at homozygotes. Heterozygosity stays raised after strict filters, and the undocumented library is
highly uneven. No satisfactory explanation was found. A read-level contamination estimate and a check of library
structure (insert sizes, read-filter failures) against SAMN12629502 and Norwegian controls could settle use.
Nearest alternatives:
- *Pass with notes* (as for SAMN12629502, DEC6) fits less well. This fish exceeds the reference fish on every
  imbalance measure, shows the high tail and homozygote reads that the reference fish lacks, and the distortion
  persists inside the filter window.
- *Fail by judgement* fits less well. No documented or molecular problem exists, mixture is not established, and the
  filtered summaries are displaced only modestly (heterozygosity about 10% above peers).

No GenomeArk read-level check was run: no BAM tools are available in this session, and SPEC 3.1 allows a concern to
stand without it. Practical effect: the fish is `bred line (possible)` and never a default candidate. The concern
changes its published DNA quality from a QC failure to pass with concern and keeps it out of the report PCA fit.

Independent reviewer (Fable, given the standard and evidence without my answer) chose **pass with concern**, with
moderate confidence (alternatives: notes about 30%, fail about 10%). It judged the cause unnameable: a simple mixture
fits poorly, a library artefact is plausible but unrecorded, and a shared population/reference component is real. It
noted that the AB statistics are one correlated observation, and that at AD 8-14 only the high tail separates the fish
from peers. It re-tabulated tails at sites of ordinary Norwegian depth (13-16) and found them unchanged (low 0.121,
high 0.041; peers 0.013-0.018 and 0.005-0.008). It suggested re-deriving heterozygosity, F and KING under strict
filters first. The existing strict setting already shows heterozygosity still raised (strict F -0.076) and KING
stable, so the remaining check is read-level. No disagreement.

## Species identity (DEC10)

The two Canadian fish separate strongly from all Norwegian fish (filtered KING -0.30 to -0.15; far out together on
PC1 of the pipeline PCA) and group with each other. Both are recorded Cyclopterus lumpus and SAMN12629502 is the
species' own reference individual; there is no independent identification of another taxon, so POLICY 27 is not met.
Their filtered heterozygosity at the panel sites is in the Norwegian range, and SAMN23286145 has fewer homozygous ALT
calls than Norwegian fish (0.046 versus about 0.10), as expected for a fish from the reference's own population. Read
as Northwest versus Northeast Atlantic population structure (recorded origins Canada and Norway); no divergent flag.
The independent reviewer agreed. Neither fish is a candidate, so the call has no cohort effect.

## Location

**SAMN12629502 (DEC13).** Record lat lon 44.63694 N 63.59167 W equals Dalhousie University's coordinates (D10), the
recorded biomaterial provider; P3 places the fish at the OSC in St. John's. The coordinates mark the provider and are
dropped (flagged in `attention`). Place kept at Canada (Atlantic Ocean) from geo_loc_name, which every plausible
account shares (OSC stock from Newfoundland broodstock, or a Newfoundland broodstock fish).

**Norwegian fish (DEC14).** Place from the record (Sørøya written with the paper's spelling); coordinates are the
paper's single site point per spawning ground (Table 1), basis paper, with a location note that they are site points.

## Kinship

**Calibration (DEC11; kinship.html).** Primary panel: 24 autosomes; chromosome 13 (CM020126.1) held out as the
proto-XY sex chromosome (P3); MT separate. The GATK hard filters remove 28.6% of sites; KING on the `gatkonly` and
`site` settings (raw genotypes) is lower than `filtered` for every pair but ranks agree, and the Norwegian background
is one cloud on every setting. The 2016 Norwegian pairs span filtered KING -0.0455 to 0.0261 and IBS0 0.0225 to
0.0318 (whole panel -0.0491 to 0.0238, 0.0224 to 0.0329) with no outlying pair: no first- or second-degree relatives
among these 64 wild spawners, as expected for a large marine population. All 102 draft leads among them are recorded
as `unrelated or distant`. Canadian-Norwegian pairs sit at -0.30 to -0.15 (population structure). No population
background exists for the Canadian pair.

**SAMN12629502 and SAMN23286145: uncertain, leaning first-degree (DEC12).** Filtered KING 0.2310 on 10,093 sites,
stable at dp6 (0.2421), dp10 (0.2218) and on transversions (0.2418); heterozygote concordance 0.61; 147 opposite
homozygotes (IBS0 0.0146, about half the Norwegian unrelated level). KING within one population is unbiased by site
ascertainment, so a value near 0.23 points to a first-degree relationship; IBS0 is nearer a second-degree level,
though dropout in these two distorted genotype sets can create false opposite homozygotes and no Northwest Atlantic
baseline exists. Raw settings give 0.10-0.15. The independent reviewer recomputed KING on 15,015 sites with three or
more Norwegian ALT copies and got 0.231, so the signal does not come from Northwest-only sites entering the panel.
Both fish come from the same Memorial University facility, where siblings or parent and offspring are plausible.
Different recorded sexes and KING far below a duplicate rule out the same animal. Call: `uncertain`, cohort_effect
`separate` (leans first-degree), confidence low; outcome `not needed` because SAMN23286145 fails QC. No effect on QC
or the cohort. The independent reviewer reached the same call.
*POLICY 56 update (DEC19 supersedes DEC12):* SAMN23286145 now passes QC (with a DNA quality concern, DEC18), so both
members pass and the outcome becomes `keep both`; relationship, cohort effect and confidence are unchanged. KING is
also stable at the strict setting (0.234 on 1,610 sites). Neither fish is a default candidate, so there is still no
cohort effect. In the report PCA the `separate` link has no effect because SAMN23286145 is excluded for its concern.

## Default cohort (DEC17, updated by DEC20)

Candidates: the 64 passing wild Norwegian fish. Excluded: SAMN12629502 (genome sample, also not wild) and
SAMN23286145 (fails QC; since POLICY 56, DEC20: bred line (possible), not wild, and a DNA quality concern). No `separate` links among candidates, no haploid-like animals (filtered F at most 0.151), no
concerns, hybrids or divergent flags: all 64 selected. Coverage: Namdal 28 (18 autumn, 10 spring), Sørøya 36 (18
autumn, 18 spring). Limitation: two grounds on the Norwegian coast only, females only; spawning season is a real axis
of differentiation in genomic islands (P1).

## Populations (DEC15)

Broadest defensible grouping: one Norwegian coast population (64) and a descriptive Northwest Atlantic group (2).
P1 finds no significant locality differentiation (AMOVA p 0.58) and spring-autumn divergence concentrated in genomic
islands with little genome-wide or mitochondrial differentiation and likely gene flow. Spawning season is kept as
internal structure in the evidence rather than a population split. In the report PCA, PC2 partly separates spring
from autumn spawners, consistent with P1; PC1 is pulled by the single fitted Canadian fish.

## Report PCA

Fit: the 64 Norwegian fish and SAMN12629502 (passes with notes; the genome sample is not a projection category);
SAMN23286145 excluded (QC failure; since POLICY 56, a DNA quality concern, DEC18). 21,062 sites. The lone Canadian genome dominates PC1 (about 2% of variance each
for PC1-PC4), so `1-2` and `2-3` are shown. See proposals.md for projecting a lone genome sample from another
population.

## Independent review

A Fable reviewer read the evidence and rules (not my answers) and answered six questions. Agreed: wild (paper) for the
64; `bred line (possible)` for both Canadian fish (it named `unknown` and `captive (possible)` as alternatives); `WGS:
10x` for SAMN12629502 passing criterion 3; `WGS` and rule failure for SAMN23286145; no other-species or divergent
call; the Canadian pair `uncertain`, leaning first-degree, `separate`, not the same animal. Disagreed: DNA quality of
SAMN12629502 (pass with concern versus my pass with notes), discussed above.

POLICY 56 reassessment (2026-12-23): a separate Fable reviewer, given SPEC 6.4, POLICY 23/47/56 and the evidence for
SAMN23286145 without my answer, chose pass with concern (moderate confidence); no disagreement (see "DNA quality").

## Sign-off

- Date 2026-12-21; reviewer v2-b30; baseline commit d429668 (fresh review under SPEC 0.2, POLICY rulings 1-55).
- Sources checked: P1 full text and Data S2 (Tables S1-S5), with all 64 runs matched to Table S2 read counts; P3
  (accepted manuscript of P2) Methods, Results and Data accessibility; P4 text and supplementary tables; P5, P6;
  ENA run reports D1-D3 and experiment XML D4-D5; GenBank WGS master D6; NCBI Assembly D7 and sequence report D8;
  BioProject XML D9; reviews.json; GenomeArk QC files and QC VCF (checksums validated).
- Gaps: P2 published version not obtained (Cloudflare bot check; the accepted manuscript P3 was read instead). No
  paper for PRJNA781657. Whether the reference fish fCycLum1 was bred at the OSC or wild-caught broodstock is not
  documented. No BAM-level check of the no-call and allele-balance pattern of SAMN12629502 (it could not change the
  sample's use: genome individual, never a candidate).
- Independent check: Fable reviewer on sample types, data types, rule QC, DNA quality, species identity and the
  Canadian pair. Agreed on all but the DNA quality outcome of SAMN12629502 (it preferred pass with concern; kept as
  pass with notes, see "DNA quality"). A human may wish to settle that point; it affects only the report PCA fit.
- Counts: sequenced 66; QC pass 65 (SAMN23286145 fails by rule); passing wild 64; candidates 64; selected 64.
- Open decisions: none.
- Validation: `validate.py` 0 errors, 0 warnings. Report built and inspected (usable funnel 66 > 65 > 64 > 64 > 64,
  collections by paper, 17 decisions, QC failure and flags, map, PCA, QC and relatedness figures, notes for
  reanalysis); papers.md read.
- Reassessed: POLICY 56 (judgement), 2026-12-23, v2-p56-12: SAMN23286145 (Atl_lmp), a former reviewer-dependent rule failure (REV1 missingness against coverage, REV2 missingness and PCA), is pass with concern (DEC18 supersedes DEC9 for QC; data type WGS unchanged): nominal 57x is dominated by 3.8% of QC sites holding 68% of its genotype depth, so typical genotype depth is that of a 15x fish (median 11); its missingness is GQ-0 no-calls shared with SAMN12629502; against depth-matched Norwegian fish and SAMN12629502 it has two-sided heterozygote allele imbalance on every chromosome, frequency-dependent other-allele reads at homozygotes and heterozygosity raised after strict filters, cause undetermined (undocumented, very uneven library; mixture not established); next check read-level contamination and library structure (investigations/atl_lmp_quality.py); pair with SAMN12629502 `not needed` -> `keep both` (DEC19 supersedes DEC12, relationship unchanged); cohort reason updated (DEC20 supersedes DEC17); PCA cohort reason refreshed, fit unchanged (65 fitted, 21,062 sites); independent Fable reviewer agreed (pass with concern, moderate confidence); validation 0 errors, 0 warnings; report rebuilt and inspected; counts sequenced 66, QC pass 65 -> 66, passing wild 64, candidates 64, selected 64 (default membership unchanged); DNA quality 64 pass, 1 pass with notes, 1 fail -> 1 pass with concern; open decisions none.
