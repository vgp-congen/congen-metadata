# *Cervus elaphus* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**18 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC26](#dec26) | Sample type | Which passing wild individuals form the default cohort under POLICY 14, 38, 41 and 43, now that Serbia2 passes QC (POLICY 56, DEC25)? | settled |
| [DEC24](#dec24) | QC or identity | Under POLICY 39, is the reference individual's inflated heterozygosity a DNA quality note? | settled |
| [DEC2](#dec2) | Other | What origin do the de Jong et al. red deer have? | settled |
| [DEC4](#dec4) | Other | Is the Table S1 longitude 5467 for Iran2 usable? | settled |
| [DEC5](#dec5) | Other | Are Sika1 and Sika2 red deer? | settled |
| [DEC7](#dec7) | Other | What origin and provenance does the reference individual (Thistle) have? | settled |
| [DEC8](#dec8) | Other | What origin does the CerEla1.0 stag have? | settled |
| [DEC9](#dec9) | Other | Are Turkey4's current genotypes usable for ordinary population genomics? | settled |
| [DEC12](#dec12) | Other | How should the two failing Serbian samples be flagged? | settled |
| [DEC13](#dec13) | Relatedness | How are Sardinia1 and Sardinia2 related? | settled |
| [DEC15](#dec15) | Other | Do the BioSample sex conflicts indicate swapped samples? | settled |
| [DEC16](#dec16) | Relatedness | With per-sample private-site counts and a run without the sites polymorphic only because of Serbia2, how do filtered KING, IBS0 and F behave, and which relationships can be resolved? | settled |
| [DEC17](#dec17) | Relatedness | Under POLICY 41, which reviewed pairs are likely first-degree relatives, which weaker ties are recorded, and is any extended family over-sampled? | settled |
| [DEC18](#dec18) | Other | Under POLICY 48, which red deer carry evidence of recent crossing with sika and which only scattered introgression? | settled |
| [DEC19](#dec19) | Other | Under POLICY 49, what origin do the two Tierpark Berlin Barbary deer have? | settled |
| [DEC23](#dec23) | Other | Which broadest biologically defensible populations can the red deer be assigned to under POLICY 42? | settled |
| [DEC25](#dec25) | Other | Under POLICY 56, do Serbia2's current genotypes support ordinary population genomics now that its former reviewer-dependent failure no longer applies? | settled |
| [DEC21](#dec21) | Metadata | Under POLICY 52, are the Table S1 points of the six rows whose locality reads unknown usable provenance? | settled |

## DEC26

**Which passing wild individuals form the default cohort under POLICY 14, 38, 41 and 43, now that Serbia2 passes QC (POLICY 56, DEC25)?**

Sample type · Settled by an agent · 2026-12-23 · Affects SAMN44812714; SAMN44812717; SAMN44812718; SAMN44812652; SAMN44812654; SAMN44812659; SAMN44812660; SAMN44812673; SAMN44812674; SAMN44812692; SAMN44812693; SAMN44812729

82 of 83 candidates. Candidates are the 87 passing wild animals minus Serbia2 (genetically divergent, [DEC12](#dec12), [DEC25](#dec25)), the genome individual Thistle (POLICY 38) and the two sika hybrids CzechiaWest and Scotland3; Russia1 is now a candidate ([DEC18](#dec18)). Only Sardinia1 is left out, as the first-degree relative of Sardinia2 (kept on depth). The weaker ties ([DEC17](#dec17)) cost no samples. Serbia2 is the only passing animal with filtered F &gt;= 0.90 (0.977); unrelated.tsv names that POLICY 43 prompt, but its F reflects divergence and panel ascertainment ([DEC25](#dec25)) and its divergent flag excludes it regardless, so no inclusion is reviewed. Among other animals the maximum is 0.754 (a captive Barbary deer), so nothing else is withheld for homozygosity. Limitations: relationships in inbred isolates are resolved only to first degree, so kept Mesola, Norway, Greece and Iran deer may include second-degree relatives; no Anatolian animal passes.

**Rationale**  
derived by the rules with no reviewed selection

**Evidence**  
unrelated.tsv; sample_qc.tsv; [DEC13](#dec13); [DEC16](#dec16); [DEC17](#dec17); [DEC18](#dec18); kinship/samples_stats.tsv; calls.md Reassessment; [DEC25](#dec25)  
Policy 14, 38, 41, 43, 56

<details>
<summary>Earlier decisions · DEC22</summary>

**DEC22** · 2026-12-21 · agent  
82 of 83 candidates. Candidates are the 86 passing wild red deer minus the genome individual Thistle (POLICY 38) and the two sika hybrids CzechiaWest and Scotland3; Russia1 is now a candidate (DEC18). Only Sardinia1 is left out, as the first-degree relative of Sardinia2 (kept on depth). The weaker ties (DEC17) cost no samples. No passing animal has filtered F &gt;= 0.90 (maximum 0.754, a captive Barbary deer; Serbia2 at 0.977 fails QC), so nothing is withheld for homozygosity. Limitations: relationships in inbred isolates are resolved only to first degree, so kept Mesola, Norway, Greece and Iran deer may include second-degree relatives; no Anatolian animal passes.

</details>

## DEC24

**Under POLICY 39, is the reference individual's inflated heterozygosity a DNA quality note?**

QC or identity · Settled by Tim (human) · 2026-12-21 · Affects SAMEA7523615

No: pass, with the ordinary informational note. Her low filtered F and high het_ratio are the expected pattern of the reference individual (almost never called homozygous for a non-reference allele, 10x missing calls on homozygous sites), not a finding of the DNA quality review, so the note carries no DNA quality note: prefix. [DEC10](#dec10)'s analysis stands.

**Rationale**  
Tim, 2026-12-21: "Thistle is not a dna quality concern is it? this is the expected pattern in a reference individual?"; the coordinator confirmed it is the expected reference-individual pattern

**Evidence**  
QC VCF check in calls.md; kinship/samples_stats.tsv; D1  
Policy 38, 39

<details>
<summary>Earlier decisions · DEC20, DEC10</summary>

**DEC20** · 2026-12-21 · agent  
Yes: pass with notes. The finding of the DNA quality review (DEC10) stands: her low filtered F (0.144, cohort lowest) and the cohort's highest het_ratio (1.27) are explained by her being the reference (almost never called homozygous for a non-reference allele) and by 10x missing calls on homozygous sites, not by DNA damage or mixture. Her heterozygosity is not comparable with the cohort's, which users filtering on strict passes should see, so the informational note now carries the DNA quality note: prefix.

**DEC10** · 2026-12-20 · agent  
Pass, no concern: explained by her being the reference (never called homozygous for a non-reference allele; heterozygous at 87% of sites where the cohort ALT frequency is 0.9 or more) and by 10x missing calls falling mostly on homozygous sites. Informational note added. Her kinship values are biased and weaker relationships cannot be resolved.

</details>

## DEC2

**What origin do the de Jong et al. red deer have?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN44812624; SAMN44812625; SAMN44812628; SAMN44812629; SAMN44812634; SAMN44812635; SAMN44812636; SAMN44812639; SAMN44812641; SAMN44812645; SAMN44812646; SAMN44812647; SAMN44812650; SAMN44812652; SAMN44812654; SAMN44812655; SAMN44812656; SAMN44812657; SAMN44812658; SAMN44812659; SAMN44812660; SAMN44812661; SAMN44812663; SAMN44812664; SAMN44812665; SAMN44812666; SAMN44812667; SAMN44812670; SAMN44812671; SAMN44812672; SAMN44812673; SAMN44812674; SAMN44812675; SAMN44812676; SAMN44812679; SAMN44812680; SAMN44812682; SAMN44812683; SAMN44812684; SAMN44812685; SAMN44812686; SAMN44812691; SAMN44812692; SAMN44812693; SAMN44812694; SAMN44812695; SAMN44812696; SAMN44812697; SAMN44812699; SAMN44812700; SAMN44812701; SAMN44812702; SAMN44812711; SAMN44812712; SAMN44812713; SAMN44812714; SAMN44812715; SAMN44812716; SAMN44812717; SAMN44812718; SAMN44812719; SAMN44812721; SAMN44812722; SAMN44812723; SAMN44812724; SAMN44812725; SAMN44812726; SAMN44812727; SAMN44812728; SAMN44812729; SAMN44812733; SAMN44812734; SAMN44812735; SAMN44812736; SAMN44812742; SAMN44812743; SAMN44812744; SAMN44812745; SAMN44812746; SAMN44812750; SAMN44812751; SAMN44812752; SAMN44812753; SAMN44812754; SAMN44812755; SAMN44812761; SAMN44812763; SAMN44812765

wild (basis paper): P1 sequenced "3 zoo individuals and 139 free-ranging individuals"; the zoo animals are the three Tierpark Berlin rows, so every other red deer row of Table S1 is free-ranging. Iran samples are museum specimens of the same free-ranging group.

**Rationale**  
paper sampling description covers these rows

**Evidence**  
P1 Methods (Sample Collection) and Table S1; P4 section 2.1 for the UDI samples  
Policy 19

## DEC4

**Is the Table S1 longitude 5467 for Iran2 usable?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN44812667

Corrected to 54.67 (location_basis judgement): an obvious missing decimal point; the other Iran rows give the same place (Qoroq, Golestan) at 36.87, 54.67.

**Rationale**  
obvious entry error

**Evidence**  
P1 Table S1  
Policy 9

## DEC5

**Are Sika1 and Sika2 red deer?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN44812730; SAMN44812731

No: other species: Cervus nippon (direct identification by P1 and the BioProject; genetics separate both from all 90 red deer, IBS0 0.0549-0.0785 against a red-red maximum of 0.0293). Excluded from kinship. Typed wild with the note introduced population (Scotland).

**Rationale**  
paper identification plus genetic separation; independent reviewer agreed (high)

**Evidence**  
P1 Methods; BioProject PRJNA1187868; P5; exploratory kinship run recorded in calls.md  
Policy 27

## DEC7

**What origin and provenance does the reference individual (Thistle) have?**

Other · Settled by an agent · 2026-12-20 · Affects SAMEA7523615

wild (basis paper): born on the Isle of Rum in 1993, hand-reared and moved to Reediehill Deer Farm; provenance Isle of Rum with de Jong et al.'s island point; farm coordinates kept out of provenance.

**Rationale**  
genome note gives birthplace

**Evidence**  
P2 Background and Methods; P1 Table S1 (Rum3)  
Policy 19, 9

## DEC8

**What origin does the CerEla1.0 stag have?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN05196248

bred line (basis paper): "bred in the Bőszénfa Deer Farm", a venison deer farm; no provenance (only the farm is known; de Jong et al.'s point for this accession is unexplained). The independent reviewer preferred bred line (possible) because a wild-caught calf is conceivable; "bred in" the farm states the farm bred him.

**Rationale**  
paper states farm-bred

**Evidence**  
P3 Materials and methods, Results, Fig. 1; P1 Table S1 (Hungary1)  
Policy 19, 9

## DEC9

**Are Turkey4's current genotypes usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN44812763

Fail by judgement: widespread allele-balance distortion (excess skewed heterozygous calls). About 40% of its heterozygous calls are allele-imbalanced extras, on all 33 autosomes and all substitution classes, with corroborating read-level anomalies (89% proper pairs, highest non-10x missingness, P1 filtered depth 21% lower). Cause not established (foreign or cross-sample reads favoured over damage, population or depth).

**Rationale**  
compelling widespread distortion surviving regional, depth, population and damage checks; independent reviewer leaned fail (low-moderate)

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; QC VCF checks in calls.md; P1 Table S2  
Policy 23

## DEC12

**How should the two failing Serbian samples be flagged?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN44812728; SAMN44812729

Both fail by rule. Serbia2 also gets flag: genetically divergent (homozygous non-reference at 74% of called sites, far beyond the sika; no named species) and both get flag: insufficient kinship information (Serbia2 uninterpretable, Serbia1 sparse).

**Rationale**  
divergence without identification; sparse or uninterpretable kinship

**Evidence**  
kinship/samples_stats.tsv; QC VCF check in calls.md; P1 Table S2  
Policy 27, 25

## DEC13

**How are Sardinia1 and Sardinia2 related?**

Relatedness · Settled by an agent · 2026-12-20 · Affects SAMN44812717; SAMN44812718

close relative (first degree), separate; different animals (female and male).

**Rationale**  
KING 0.301, IBS0 0.0008, stable across settings; independent reviewer agreed (high)

**Evidence**  
kinship/pairs_stats.tsv; kinship/kinship.html; Sardinian background run in calls.md  
Policy 25, 14

## DEC15

**Do the BioSample sex conflicts indicate swapped samples?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN44812697; SAMN44812699; SAMN44812729

No change: for all three the X-chromosome genotypes agree with the sex in P1 Table S1 under the name match, so the BioSample sex values are submission errors; identities and localities follow the name match; sex labels left as recorded and the conflict noted in attention.

**Rationale**  
genetic sex agrees with the paper table

**Evidence**  
kinship/chromosome_stats.tsv (OU343077.2); P1 Table S1  
Policy 9

## DEC16

**With per-sample private-site counts and a run without the sites polymorphic only because of Serbia2, how do filtered KING, IBS0 and F behave, and which relationships can be resolved?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Calibration of [DEC1](#dec1) stands: strong range-wide structure (median filtered KING about -0.26), within-site pairs of outbred mainland populations at KING -0.11 to +0.027, isolated inbred populations resolvable to first degree only, one clear first-degree pair (Sardinia1-Sardinia2), no same-genome pair. No pools (ExcessHet applied as usual; the GATK hard filters alone remove no site under the standard setting). Serbia2 makes 57,298 of the 58,916 private sites (97%); removing the 59,412 QC SNPs polymorphic only because of it leaves every pair's filtered KING unchanged, multiplies IBS0 by about 2.6 with ranks kept (Spearman 0.999), and lowers every sample's filtered F by 0.08-0.24 (cohort median 0.38 to 0.18, ranks kept, Spearman 0.998). Absolute IBS0 and filtered F in this cohort are therefore diluted or inflated by Serbia2; comparisons and rankings are unaffected and no pair, QC or cohort call changes. The new genotype-level diagnostics reproduce the known patterns (Turkey4 most extreme on allele-balance tails, the reference individual highest het_ratio) and raise no new call.

**Rationale**  
private-site count and drop-private sensitivity run reproduce the earlier conclusion

**Evidence**  
kinship/kinship.html; kinship/samples_stats.tsv (private_sites); kinship/filters.md; kinship.py --drop-private-of SAMN44812729 run (calls.md Reassessment); kinship/pairs_stats.tsv; kinship/qc_comparisons.tsv  
Policy 25, 34, 45, 55

<details>
<summary>Earlier decisions · DEC1</summary>

**DEC1** · 2026-12-20 · agent  
Calibrated within the cohort. Strong range-wide structure: median filtered KING over all pairs about -0.27 and between distant populations down to -2. Within-site pairs of outbred mainland populations span KING -0.11 to +0.027 and IBS0 0.0048-0.0081 (Spain, Poland, Scotland, France, Luxembourg, Slovenia); a pair clearly above both is a relative lead. Isolated inbred populations (Mesola, Sardinia, Norway, Iran, Barbary zoo deer, Ireland) have within-population KING from -0.40 to +0.05 driven partly by heterozygote-count imbalance, so only first-degree relationships are resolvable there. One clear first-degree pair (Sardinia1-Sardinia2). No same-genome pair. Whole-row shifts: Serbia2 (divergent, uninterpretable), Serbia1 (sparse), Turkey4 (divergent lineage plus allele-balance distortion), the reference individual (reference bias and 10x missingness). Absolute IBS0 is diluted about twofold by some 49,000 panel sites polymorphic only because of Serbia2; rankings and KING are unaffected.

</details>

## DEC17

**Under POLICY 41, which reviewed pairs are likely first-degree relatives, which weaker ties are recorded, and is any extended family over-sampled?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN44812652; SAMN44812654; SAMN44812659; SAMN44812660; SAMN44812673; SAMN44812674; SAMN44812676; SAMN44812692; SAMN44812693; SAMN44812688; SAMN44812689; SAMN44812666; SAMN44812667; SAMN44812711; SAMN44812712; SAMEA7523615

None of them is likely first degree. In this cohort first degree shows as Sardinia1-Sardinia2 ([DEC13](#dec13): KING 0.301, 33 opposite homozygotes, five times the next pair, reconfirmed). GermanyNE1-GermanyNE3 and Greece2-Greece3 (more distant relative) and Italy1-Italy2 and NorwayCE2-NorwayCE3 (uncertain, leaning a weaker relationship) have KING 0.038-0.059 with 103-219 opposite homozygotes: record, at no cost to the cohort. NorthAfrica2-NorthAfrica3: record (herd tie, captive). Italy1-Italy4, Iran1-Iran2, Thistle-Rum1 and Thistle-Rum2: none. No extended family: the weak within-site links (Mesola, Cáceres, Slovenia, Darss) are isolated pairs or within the outbred background, so nothing is thinned.

**Rationale**  
first-degree standard calibrated on the cohort's one first-degree pair; weaker ties recorded

**Evidence**  
kinship/pairs_stats.tsv; kinship/kinship.html; pairs.tsv; [DEC1](#dec1); [DEC13](#dec13); [DEC16](#dec16); calls.md Reassessment  
Policy 25, 41

<details>
<summary>Earlier decisions · DEC14</summary>

**DEC14** · 2026-12-20 · agent  
prefer separate: GermanyNE1-GermanyNE3 and Greece2-Greece3 (more distant relatives), Italy1-Italy2, NorwayCE2-NorwayCE3 and NorthAfrica2-NorthAfrica3 (uncertain, leaning related). No restriction: Italy1-Italy4 and Iran1-Iran2 (uncertain, leaning population background), Thistle-Rum1 and Thistle-Rum2 (unrelated or distant, low confidence), all other leads.

</details>

## DEC18

**Under POLICY 48, which red deer carry evidence of recent crossing with sika and which only scattered introgression?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN44812641; SAMN44812723; SAMN44812714

CzechiaWest and Scotland3 keep flag: hybrid between Cervus elaphus and Cervus nippon: long coherent tracts (CzechiaWest 7 tracts of 6-29 Mb, 126 of 148 called sika-diagnostic sites inside them heterozygous; Scotland3 2 tracts of 12-13 Mb, 29 of 30) with balanced allele fractions point to crossing a few generations back; they stay withheld and projected. Russia1 has 25 balanced heterozygotes at sika-diagnostic sites scattered over 13 autosomes with no tract (95 of the 99 other called diagnostic sites within 1.5 Mb are homozygous red): only scattered or old introgression, donor not identified (sika or another eastern Cervus lineage). The possible-hybrid flag is replaced by the note introgression: ...; Russia1 enters the default cohort and is fitted in the PCA.

**Rationale**  
tract test against the two identified sika; Fable independent: introgression note for Russia1 (about 75%)

**Evidence**  
investigations/sika_diagnostic_tracts.py; QC VCF; P1 Methods (sika identification); P5 (Kintyre admixture); calls.md Reassessment  
Policy 28, 48

<details>
<summary>Earlier decisions · DEC11</summary>

**DEC11** · 2026-12-20 · agent  
Yes: CzechiaWest and Scotland3 get flag: hybrid between Cervus elaphus and Cervus nippon (long tracts in which 92-100% of sika-diagnostic sites are heterozygous with balanced allele fractions); Russia1 gets flag: possible hybrid (25 scattered sika-like heterozygotes, no tracts). All three leave the default subset.

</details>

## DEC19

**Under POLICY 49, what origin do the two Tierpark Berlin Barbary deer have?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN44812688; SAMN44812689

captive, basis paper, note zoo animal; no provenance. They were sampled from the zoo's Barbary deer herd (hair of several females and tissue of a deceased male came from Tierpark Berlin, P1). No source records a birthplace or any import, and nothing suggests a recent wild import; their very high filtered F (0.73-0.75) fits a closed captive herd. The origin-unknown note is removed.

**Rationale**  
established zoo herd with no sign of a recent wild import (POLICY 49); Fable independent: captive (about 80%)

**Evidence**  
P1 Methods (Sample Collection) and Table S1; kinship/samples_stats.tsv; calls.md Reassessment  
Policy 9, 19, 49

<details>
<summary>Earlier decisions · DEC6</summary>

**DEC6** · 2026-12-20 · agent  
captive (possible), basis judgement, with notes zoo animal and origin unknown: may be wild-born or captive-bred; no provenance. The independent reviewer preferred captive (paper); SPEC 6.1.1 gives captive (possible) when a zoo animal's birthplace is not recorded.

</details>

## DEC23

**Which broadest biologically defensible populations can the red deer be assigned to under POLICY 42?**

Other · Settled by an agent · 2026-12-21 · Affects species

Twelve, covering 90 of 94 samples. New: Continental Europe (46 animals from France to western Russia and south to Slovenia, Croatia, Hungary and Romania), which P1 describes as an isolation-by-distance gradient without pronounced discontinuities and our data show as one PCA arc with F_ST at most 0.050 between its parts; Greece (Parnitha), a drifted isolate (F_ST 0.13-0.18 to continental groups, half their diversity); Caspian (Iran), P1's divergent Caspian lineage, which our data separate (F_ST 0.27-0.30, raised absolute divergence); Anatolia (Turkey4, P1's direct assignment). Kept: Iberia, Mainland Scotland, Isle of Rum, Killarney, Scandinavia, Mesola, Sardinia, Barbary deer (zoo), with residual structure stated. Unassigned: Serbia1 (too sparse to place), Serbia2 (divergent) and the two sika.

**Rationale**  
published groupings checked against PCA and group F_ST; continuous gradient kept as one group; drifted isolates with independent histories separated

**Evidence**  
P1 Results, Discussion, Fig. 1, Table S1, Supplementary Table S3; P4; pca/pca.tsv; investigations/group_fst.py; populations.tsv; calls.md Reassessment  
Policy 42

## DEC25

**Under POLICY 56, do Serbia2's current genotypes support ordinary population genomics now that its former reviewer-dependent failure no longer applies?**

Other · Settled by an agent · 2026-12-23 · Affects SAMN44812729

Pass with notes. Both numerical criteria pass (F_MISS 0.258, depth 5.98x). Its divergence is a property of the sequenced genome, not of effective depth: genotype depth at called sites is 7 (as Turkey4), the homozygous-ALT share (1.000 at its 54,154 private-site calls with DP &gt;= 3, 0.22-0.26 at shared sites) and the heterozygote rate (0.007-0.009, where red deer rise with depth) are flat across depth bins and all 33 autosomes, it carries the sika allele at 30% of sika-diagnostic sites (Serbia1 0.2%) and private-site Ti/Tv is 2.06. No second genome: REF reads at 0.35% of its homozygous-ALT calls at DP &gt;= 10, as in clean red deer. Its missingness (27% of sites variable in other deer), 70% proper pairs, 87% mapping and 2.24 Gb covered breadth (Serbia1 covers 2.92 Gb at 4.6x) are reference mismatch from that divergence. P1's 0.3x filtered depth is after alignment-score &gt;= 100 and concordant-pair filters against a wapiti genome, which these calls do not apply, so it does not describe them, and it corroborates the divergence. The near-absence of heterozygotes on the panel is partly ascertainment (a variant on one allele copy fails AF &gt;= 0.01), so allele-balance tests have little power. REV1's fail (PCA, missingness, duplicates, proper pairs) is identity plus reference mismatch, not demonstrated distortion. The existing divergent, PCA-outlier and insufficient-kinship flags ([DEC12](#dec12)) stand and keep it out of the default cohort.

**Rationale**  
depth-stratified and phylogenetic checks separate divergence from depth; no genotype-level distortion; independent reviewer (Fable) pass with notes, about 70%

**Evidence**  
investigations/serbia2_depth_divergence.py; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; congen-metadata qc_report.tsv, individuals.idepth and individuals.imiss; P1 Methods and Table S2; reviews.json REV1, REV2; calls.md "Reassessment under POLICY 56"  
Policy 23, 56

## DEC21

**Under POLICY 52, are the Table S1 points of the six rows whose locality reads unknown usable provenance?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN44812664; SAMN44812665; SAMN44812713; SAMN44812725; SAMN44812726; SAMN44812727

Location and coordinates otherwise from P1 Table S1 matched by sample name, as in [DEC3](#dec3); zoo deer get no provenance. Five unknown-locality points are used because nothing marks them as odd: HungaryNorth (47.96, 19.63, northern Hungary, population HN), Scotland5-7 (56.55, -4.35, central Scottish Highlands, population SC) and RumaniaCE1 (46.24, 23.09, Romania; its specimen ID "C.e. brasov spec" may name Brasov, about 200 km east, or a collection there, which is noted). HungarySouth's point (46.39, 20.17) lies about 100 km east of Gemenc, the place both its population code (HS, "South/ Gemenc" in P4) and its ID "GEM8" name, so it is odd and left out; the place stays Hungary: Gemenc.

**Rationale**  
points checked against population code, sampling and described site

**Evidence**  
P1 Table S1 and S2; P4 section 2.1; papers_notes.md; calls.md Reassessment  
Policy 9, 52

<details>
<summary>Earlier decisions · DEC3</summary>

**DEC3** · 2026-12-20 · agent  
Location and coordinates from P1 Table S1 matched by sample name (four SRA names add "CE"). Where the Table S1 locality is "unknown" (HungaryNorth, HungarySouth, RumaniaCE1, Scotland5-7) the coordinates are left out and only the country (and Gemenc for HungarySouth, from population code HS in P4) is kept. Zoo deer get no provenance.

</details>
